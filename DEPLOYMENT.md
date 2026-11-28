# Развёртывание на VPS: Docker и CI/CD

Инструкция рассчитана на Ubuntu 24.04, домен и VPS с публичным IP. Сайт собирается как статический Next.js-проект, упаковывается в Docker-образ с Nginx, а Caddy обеспечивает HTTPS. GitHub Actions проверяет проект, публикует образ в GHCR и обновляет контейнер на сервере.

Итоговая схема:

```text
GitHub (push в main)
        |
        v
GitHub Actions: lint -> test -> build -> Docker image -> GHCR
                                                   |
                                                   v
VPS: Caddy (80/443, TLS) -> web (Nginx + статические файлы)
```

## 0. Что нужно исправить до Docker

В текущей версии проекта есть три несоответствия:

1. `next.config.ts` использует `output: "export"`, поэтому `next build` создаёт каталог `out`, а не `.next/standalone`.
2. Текущий `Dockerfile` пытается запустить `.next/standalone/server.js`, но в режиме статического экспорта такого файла нет.
3. `package.json` содержит устаревшую команду `next export`. В Next.js 16 её больше нет; экспорт выполняется через `next build` при `output: "export"`.

Инструкция ниже переводит контейнер на правильную для текущего проекта статическую схему.

Также production-сборка требует пометить metadata-маршруты как статические. Добавьте в начало `src/app/robots.ts` и `src/app/sitemap.ts`:

```ts
export const dynamic = "force-static";
```

Например:

```ts
import type { MetadataRoute } from "next";
import { siteConfig } from "@/data/profile";

export const dynamic = "force-static";

export default function robots(): MetadataRoute.Robots {
  // ...
}
```

Удалите из `package.json` скрипт:

```json
"export": "next export"
```

Проверьте сборку локально:

```powershell
$env:NEXT_PUBLIC_SITE_URL="https://example.com"
npm run build
Test-Path .\out\index.html
```

Последняя команда должна вывести `True`.

## 1. Подготовьте домен и VPS

Создайте DNS-запись:

```text
Тип: A
Имя: @
Значение: <ПУБЛИЧНЫЙ_IP_СЕРВЕРА>
```

Инструкция ниже настраивает основной домен без `www`. Если позже понадобится `www`, для него нужно отдельно расширить `Caddyfile`. Не добавляйте AAAA-запись, пока у сервера реально не настроен IPv6.

Минимальные ресурсы сервера: 1 CPU, 1 GB RAM и 10 GB диска. Сборка происходит в GitHub Actions, поэтому VPS в основном только скачивает и запускает готовый образ.

Подключитесь к серверу:

```bash
ssh <ПОЛЬЗОВАТЕЛЬ>@<IP_СЕРВЕРА>
```

Установите Docker:

```bash
sudo apt update
sudo apt install -y ca-certificates curl
curl -fsSL https://get.docker.com | sudo sh
sudo usermod -aG docker "$USER"
newgrp docker
docker --version
docker compose version
```

Откройте SSH, HTTP и HTTPS. Если используется UFW:

```bash
sudo ufw allow OpenSSH
sudo ufw allow 80/tcp
sudo ufw allow 443/tcp
sudo ufw allow 443/udp
sudo ufw enable
sudo ufw status
```

Те же порты должны быть открыты в firewall панели облачного провайдера.

Создайте каталог приложения:

```bash
sudo mkdir -p /opt/portfolio
sudo chown "$USER":"$USER" /opt/portfolio
```

## 2. Замените Dockerfile

Создайте `Dockerfile` со следующим содержимым:

```dockerfile
FROM node:24-alpine AS deps
WORKDIR /app

COPY package.json package-lock.json ./
RUN npm ci


FROM node:24-alpine AS builder
WORKDIR /app

COPY --from=deps /app/node_modules ./node_modules
COPY . .

ARG NEXT_PUBLIC_SITE_URL
ENV NEXT_PUBLIC_SITE_URL=$NEXT_PUBLIC_SITE_URL
ENV NEXT_TELEMETRY_DISABLED=1

RUN test -n "$NEXT_PUBLIC_SITE_URL" \
    && npm run build \
    && test -f out/index.html


FROM nginx:1.29-alpine AS runner

COPY nginx/default.conf /etc/nginx/conf.d/default.conf
COPY --from=builder /app/out /usr/share/nginx/html

EXPOSE 80

HEALTHCHECK --interval=30s --timeout=5s --start-period=10s --retries=3 \
  CMD wget -q --spider http://127.0.0.1/healthz || exit 1
```

Создайте каталог `nginx` и файл `nginx/default.conf`:

```nginx
server {
    listen 80;
    server_name _;

    root /usr/share/nginx/html;
    index index.html;

    location = /healthz {
        access_log off;
        add_header Content-Type text/plain;
        return 200 "ok";
    }

    location /_next/static/ {
        try_files $uri =404;
        add_header Cache-Control "public, max-age=31536000, immutable";
    }

    location / {
        try_files $uri $uri.html $uri/ =404;
    }

    error_page 404 /404.html;

    location = /404.html {
        internal;
    }
}
```

Конструкция `try_files $uri $uri.html $uri/` позволяет открывать прямые ссылки вида `/projects/my-project`, даже если Next.js создал файл `projects/my-project.html`.

## 3. Настройте Docker Compose

Замените `docker-compose.yml`:

```yaml
name: portfolio

services:
  web:
    image: ${IMAGE:?Set IMAGE in .env}:${IMAGE_TAG:-latest}
    build:
      context: .
      args:
        NEXT_PUBLIC_SITE_URL: ${NEXT_PUBLIC_SITE_URL:?Set NEXT_PUBLIC_SITE_URL in .env}
    restart: unless-stopped
    init: true
    expose:
      - "80"
    healthcheck:
      test: ["CMD", "wget", "-q", "--spider", "http://127.0.0.1/healthz"]
      interval: 30s
      timeout: 5s
      retries: 3
      start_period: 10s
    logging:
      driver: json-file
      options:
        max-size: "10m"
        max-file: "3"

  caddy:
    image: caddy:2.10-alpine
    restart: unless-stopped
    depends_on:
      web:
        condition: service_healthy
    ports:
      - "80:80"
      - "443:443"
      - "443:443/udp"
    environment:
      SITE_DOMAIN: ${SITE_DOMAIN:?Set SITE_DOMAIN in .env}
    volumes:
      - ./Caddyfile:/etc/caddy/Caddyfile:ro
      - caddy_data:/data
      - caddy_config:/config
    logging:
      driver: json-file
      options:
        max-size: "10m"
        max-file: "3"

volumes:
  caddy_data:
  caddy_config:
```

Порт приложения `80` намеренно не публикуется на хост. Снаружи доступен только Caddy, поэтому обойти HTTPS не получится.

Создайте `Caddyfile`:

```caddyfile
{
    acme_ca https://acme-v02.api.letsencrypt.org/directory
}

{$SITE_DOMAIN} {
    encode zstd gzip
    reverse_proxy web:80
}
```

Caddy сам получит и будет продлевать сертификат Let's Encrypt. Certbot для этой схемы не нужен.

## 4. Подготовьте SSH-ключ для GitHub Actions

На локальном компьютере выполните в PowerShell:

```powershell
ssh-keygen -t ed25519 -C "github-actions-portfolio" -f "$env:USERPROFILE\.ssh\portfolio_deploy"
```

Добавьте публичный ключ на сервер:

```powershell
Get-Content "$env:USERPROFILE\.ssh\portfolio_deploy.pub" |
  ssh <ПОЛЬЗОВАТЕЛЬ>@<IP_СЕРВЕРА> "mkdir -p ~/.ssh && chmod 700 ~/.ssh && cat >> ~/.ssh/authorized_keys && chmod 600 ~/.ssh/authorized_keys"
```

Проверьте подключение без пароля:

```powershell
ssh -i "$env:USERPROFILE\.ssh\portfolio_deploy" <ПОЛЬЗОВАТЕЛЬ>@<IP_СЕРВЕРА>
```

Если SSH работает не на порту 22, добавьте `-p <ПОРТ>`.

## 5. Добавьте секреты и переменную в GitHub

В репозитории откройте:

`Settings -> Secrets and variables -> Actions`

Добавьте repository secrets:

| Имя | Значение |
| --- | --- |
| `VPS_HOST` | публичный IP или DNS-имя сервера |
| `VPS_USER` | пользователь для SSH |
| `VPS_PORT` | SSH-порт, обычно `22` |
| `VPS_SSH_KEY` | полное содержимое `portfolio_deploy` без `.pub` |
| `VPS_KNOWN_HOSTS` | вывод `ssh-keyscan -p <ПОРТ> <IP_СЕРВЕРА>` |

Получить значение для `VPS_KNOWN_HOSTS` можно так:

```powershell
ssh-keyscan -p 22 <IP_СЕРВЕРА>
```

Добавьте repository variable:

| Имя | Значение |
| --- | --- |
| `NEXT_PUBLIC_SITE_URL` | `https://example.com`, без завершающего `/` |

`NEXT_PUBLIC_SITE_URL` встраивается в HTML, sitemap и metadata во время сборки. После смены домена нужно пересобрать образ, простого перезапуска контейнера недостаточно.

## 6. Добавьте GitHub Actions workflow

Создайте `.github/workflows/deploy.yml`:

```yaml
name: Build and deploy

on:
  push:
    branches: [main]
  workflow_dispatch:

permissions:
  contents: read
  packages: write

env:
  IMAGE_NAME: ghcr.io/rythmez/artamonov-web-site

concurrency:
  group: portfolio-production
  cancel-in-progress: false

jobs:
  quality:
    runs-on: ubuntu-latest
    steps:
      - name: Checkout
        uses: actions/checkout@v4

      - name: Set up Node.js
        uses: actions/setup-node@v4
        with:
          node-version: 24
          cache: npm

      - name: Install dependencies
        run: npm ci

      - name: Lint
        run: npm run lint

      - name: Test
        run: npm test

      - name: Production build
        env:
          NEXT_PUBLIC_SITE_URL: ${{ vars.NEXT_PUBLIC_SITE_URL }}
        run: |
          test -n "$NEXT_PUBLIC_SITE_URL"
          npm run build

  docker:
    needs: quality
    runs-on: ubuntu-latest
    steps:
      - name: Checkout
        uses: actions/checkout@v4

      - name: Set up Docker Buildx
        uses: docker/setup-buildx-action@v3

      - name: Log in to GHCR
        uses: docker/login-action@v3
        with:
          registry: ghcr.io
          username: ${{ github.actor }}
          password: ${{ secrets.GITHUB_TOKEN }}

      - name: Build and push
        uses: docker/build-push-action@v6
        with:
          context: .
          push: true
          tags: |
            ${{ env.IMAGE_NAME }}:${{ github.sha }}
            ${{ env.IMAGE_NAME }}:latest
          build-args: |
            NEXT_PUBLIC_SITE_URL=${{ vars.NEXT_PUBLIC_SITE_URL }}
          cache-from: type=gha
          cache-to: type=gha,mode=max

  deploy:
    needs: [quality, docker]
    runs-on: ubuntu-latest
    environment: production
    steps:
      - name: Configure SSH
        env:
          VPS_HOST: ${{ secrets.VPS_HOST }}
          VPS_PORT: ${{ secrets.VPS_PORT }}
          VPS_SSH_KEY: ${{ secrets.VPS_SSH_KEY }}
          VPS_KNOWN_HOSTS: ${{ secrets.VPS_KNOWN_HOSTS }}
        run: |
          install -m 700 -d "$HOME/.ssh"
          printf '%s\n' "$VPS_SSH_KEY" > "$HOME/.ssh/deploy_key"
          chmod 600 "$HOME/.ssh/deploy_key"
          printf '%s\n' "$VPS_KNOWN_HOSTS" > "$HOME/.ssh/known_hosts"
          chmod 600 "$HOME/.ssh/known_hosts"

      - name: Upload Compose files
        env:
          VPS_HOST: ${{ secrets.VPS_HOST }}
          VPS_USER: ${{ secrets.VPS_USER }}
          VPS_PORT: ${{ secrets.VPS_PORT }}
        run: |
          scp -i "$HOME/.ssh/deploy_key" -P "$VPS_PORT" \
            docker-compose.yml Caddyfile \
            "$VPS_USER@$VPS_HOST:/opt/portfolio/"

      - name: Authenticate server to GHCR
        env:
          VPS_HOST: ${{ secrets.VPS_HOST }}
          VPS_USER: ${{ secrets.VPS_USER }}
          VPS_PORT: ${{ secrets.VPS_PORT }}
          GHCR_TOKEN: ${{ github.token }}
        run: |
          printf '%s' "$GHCR_TOKEN" |
            ssh -i "$HOME/.ssh/deploy_key" -p "$VPS_PORT" \
              "$VPS_USER@$VPS_HOST" \
              "docker login ghcr.io -u '${{ github.actor }}' --password-stdin"

      - name: Deploy
        env:
          VPS_HOST: ${{ secrets.VPS_HOST }}
          VPS_USER: ${{ secrets.VPS_USER }}
          VPS_PORT: ${{ secrets.VPS_PORT }}
          IMAGE_NAME: ${{ env.IMAGE_NAME }}
          IMAGE_TAG: ${{ github.sha }}
        run: |
          ssh -i "$HOME/.ssh/deploy_key" -p "$VPS_PORT" \
            "$VPS_USER@$VPS_HOST" "
              set -eu
              cd /opt/portfolio
              IMAGE='$IMAGE_NAME' IMAGE_TAG='$IMAGE_TAG' docker compose pull web
              IMAGE='$IMAGE_NAME' IMAGE_TAG='$IMAGE_TAG' \
                docker compose up -d --remove-orphans --wait --wait-timeout 90
              docker compose ps
            "
```

Если репозиторий или владелец переименован, измените `IMAGE_NAME` на путь в нижнем регистре:

```text
ghcr.io/<owner>/<repository>
```

Workflow использует короткоживущий `GITHUB_TOKEN` и для публикации, и для авторизации сервера при скачивании закрытого GHCR-образа. Сохранять персональный токен на VPS не требуется.

## 7. Выполните первый деплой

Работать нужно из корня проекта. Сначала один раз создайте `.env` на сервере:

```powershell
ssh -i "$env:USERPROFILE\.ssh\portfolio_deploy" <ПОЛЬЗОВАТЕЛЬ>@<IP_СЕРВЕРА>
```

На сервере:

```bash
cd /opt/portfolio
nano .env
```

Содержимое `.env`:

```dotenv
SITE_DOMAIN=artamonovsergey.pro
NEXT_PUBLIC_SITE_URL=https://artamonovsergey.pro
IMAGE=ghcr.io/rythmez/artamonov-web-site
IMAGE_TAG=latest
```

Ограничьте доступ к файлу:

```bash
chmod 600 .env
```

`.env` уже исключён в `.gitignore`; не добавляйте его в репозиторий.

Запушьте изменения в `main`:

```powershell
git add Dockerfile docker-compose.yml Caddyfile nginx/default.conf `
  .github/workflows/deploy.yml DEPLOYMENT.md `
  package.json src/app/robots.ts src/app/sitemap.ts
git commit -m "Add Docker deployment and CI/CD"
git push origin main
```

Откройте вкладку `Actions` в GitHub. Должны последовательно завершиться проверки, сборка образа и деплой.

Первый выпуск TLS-сертификата может занять до нескольких минут. Для него должны быть одновременно доступны порты 80 и 443, а DNS должен уже указывать на сервер.

## 8. Проверьте результат

На сервере:

```bash
cd /opt/portfolio
docker compose ps
docker compose logs --tail=100 web
docker compose logs --tail=100 caddy
curl -fsS http://127.0.0.1/healthz
```

С локального компьютера:

```powershell
curl.exe -I https://example.com
curl.exe -I https://example.com/projects/<slug>
curl.exe -I https://example.com/sitemap.xml
curl.exe -I https://example.com/robots.txt
```

Что проверить вручную:

- главная открывается по HTTPS;
- карточка проекта открывается прямой ссылкой после обновления страницы;
- изображения и CSS загружаются без ошибок 404;
- в браузере нет ошибок Mixed Content;
- `sitemap.xml` и `robots.txt` содержат production-домен;
- контейнер `web` имеет статус `healthy`.

## 9. Как работают обновления

После каждого push в `main` GitHub Actions автоматически:

1. устанавливает зависимости через `npm ci`;
2. запускает ESLint и тесты;
3. собирает production-версию;
4. публикует образ с тегами `latest` и полным SHA коммита;
5. копирует актуальные `docker-compose.yml` и `Caddyfile` на VPS;
6. скачивает образ с конкретным SHA и перезапускает контейнер.

Если проверки не прошли, новый образ не публикуется и production остаётся на прежней версии.

## 10. Откат версии

У каждого успешного деплоя есть неизменяемый тег с SHA коммита. Посмотреть историю можно в GHCR или через SHA успешного запуска Actions.

На сервере:

```bash
cd /opt/portfolio
IMAGE_TAG=<ПОЛНЫЙ_SHA_СТАРОГО_КОММИТА> docker compose pull web
IMAGE_TAG=<ПОЛНЫЙ_SHA_СТАРОГО_КОММИТА> docker compose up -d web
docker compose ps
```

Следующий push в `main` снова развернёт новую версию.

## 11. Частые ошибки

### `next export` завершается ошибкой

В Next.js 16 команда удалена. Не используйте её. Достаточно `output: "export"` в `next.config.ts` и команды `npm run build`; результат появится в `out/`.

### `COPY --from=builder /app/.next/standalone ...` не находит файлы

Нельзя одновременно ожидать `.next/standalone` и использовать `output: "export"`. В этой инструкции применяется Nginx и каталог `out`. Если в будущем понадобятся API Routes, SSR или серверные действия, переключите проект на `output: "standalone"` и используйте Node.js-образ, но это отдельная схема.

### Сборка падает на `/robots.txt` или `/sitemap.xml`

Добавьте `export const dynamic = "force-static";` в соответствующий metadata-маршрут.

### Caddy не выпускает сертификат

Проверьте:

- A-запись домена уже указывает на публичный IP;
- порты 80/TCP и 443/TCP открыты в UFW и у облачного провайдера;
- в `SITE_DOMAIN` указан домен без `https://` и без `/`;
- `docker compose logs caddy` не содержит ошибок challenge.

### Сайт открывается по IP, но не по домену

Проверьте DNS и `SITE_DOMAIN`. После изменения `.env` перезапустите Caddy:

```bash
docker compose up -d --force-recreate caddy
```

### Прямая ссылка на проект возвращает 404

Проверьте, что используется конфигурация Nginx из этой инструкции с `try_files $uri $uri.html $uri/ =404` и что контейнер создан из нового образа, а не из старого локального кеша.

### `docker compose` пишет, что переменная не задана

На VPS в `/opt/portfolio/.env` должны быть `SITE_DOMAIN`, `NEXT_PUBLIC_SITE_URL`, `IMAGE` и `IMAGE_TAG`. В CI значения `IMAGE` и `IMAGE_TAG` передаются напрямую в команду.

### Healthcheck контейнера не проходит

Проверьте логи и вручную запросите health endpoint:

```bash
docker compose logs --tail=200 web
docker compose exec web wget -qO- http://127.0.0.1/healthz
```

## 12. Минимальная эксплуатация

Полезные команды:

```bash
cd /opt/portfolio
docker compose ps
docker compose logs -f --tail=100 caddy web
docker compose restart web
docker compose pull web
docker compose up -d --remove-orphans
```

Раз в неделю или месяц проверяйте свободное место и обновляйте систему:

```bash
df -h
docker system df
sudo apt update
sudo apt upgrade
```

Резервная копия базы данных не нужна: базы данных в проекте нет. Основные восстанавливаемые данные находятся в Git и GHCR. Caddy хранит сертификаты в Docker volume `portfolio_caddy_data`; при удалении volume сертификат будет выпущен заново.
