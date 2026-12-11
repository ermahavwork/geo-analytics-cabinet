# Версии языков и библиотек

> Файл генерирует `~/ai-ops/scripts/repo-versions-md.py` и обновляет автоматически, руками не правится.
> Дата: 2026-12-11. Версия — установленная (venv, node_modules), иначе зафиксированная (uv.lock,
> package-lock.json, go.mod), иначе указанная в манифесте.

**Языки и фреймворки:** TypeScript 6 · Node 26 · NestJS 12 · Next.js 16 · Playwright · React 19 · Tailwind CSS 4 · TypeORM · Vite 8 · Docker

## Рантаймы

| Где | Что | Версия | Источник |
|---|---|---|---|
| `.github/workflows/ci.yml` | node-version | 26 | CI |
| `apps/api/Dockerfile` | образ | node:26-alpine | FROM |
| `apps/web/Dockerfile` | образ | node:26-alpine | FROM |

## Библиотеки верхнего уровня

### `apps/api` (Node)

| Пакет | Версия | Источник |
|---|---|---|
| @nestjs/common | 12.6.3 | node_modules |
| @nestjs/core | 12.6.3 | node_modules |
| @nestjs/jwt | 12.0.5 | node_modules |
| @nestjs/platform-express | 12.6.3 | node_modules |
| @nestjs/swagger | 12.1.3 | node_modules |
| @nestjs/throttler | 6.8.0 | node_modules |
| @nestjs/typeorm | 12.0.3 | node_modules |
| bcryptjs | 3.0.3 | node_modules |
| cookie-parser | 1.4.7 | node_modules |
| helmet | 9.0.0 | node_modules |
| pg | 8.23.1 | node_modules |
| reflect-metadata | 0.2.2 | node_modules |
| rxjs | 7.8.2 | node_modules |
| typeorm | 1.1.4 | node_modules |
| zod | 4.6.7 | node_modules |
| @nestjs/cli | 12.0.15 | node_modules |
| @nestjs/schematics | 12.0.17 | node_modules |
| @nestjs/testing | 12.6.3 | node_modules |
| @testcontainers/postgresql | 12.2.2 | node_modules |
| @types/cookie-parser | 1.4.10 | node_modules |
| @types/express | 5.0.6 | node_modules |
| @types/node | 26.6.12 | node_modules |
| @types/supertest | 7.2.1 | node_modules |
| oxlint | 1.97.0 | node_modules |
| oxlint-tsgolint | 7.0.2009 | node_modules |
| prettier | 3.10.2 | node_modules |
| supertest | 7.3.2 | node_modules |
| typescript | 6.0.3 | node_modules |
| vite | 8.4.2 | node_modules |
| vitest | 5.1.2 | node_modules |

### `apps/web` (Node)

| Пакет | Версия | Источник |
|---|---|---|
| @fontsource-variable/geologica | 5.3.1 | node_modules |
| @fontsource-variable/golos-text | 5.3.1 | node_modules |
| @tanstack/react-query | 5.108.7 | node_modules |
| next | 16.5.1 | node_modules |
| react | 19.3.1 | node_modules |
| react-dom | 19.3.1 | node_modules |
| recharts | 3.11.3 | node_modules |
| @playwright/test | 1.66.0 | node_modules |
| @tailwindcss/turbopack | 4.3.5 | node_modules |
| @types/node | 26.6.12 | node_modules |
| @types/react | 19.3.3 | node_modules |
| @types/react-dom | 19.3.0 | node_modules |
| eslint | 10.16.0 | node_modules |
| eslint-config-next | 16.5.1 | node_modules |
| tailwindcss | 4.3.5 | node_modules |
| typescript | 6.0.3 | node_modules |
