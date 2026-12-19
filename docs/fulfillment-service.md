# Fulfillment: первый dev rollout

Запрос пользователя от 2026-12-19 разрешает исправления после аудита и dev-доставку
для ручного тестирования. При необходимости разрешена очистка тестовых заказов;
для текущего catalog foundation переход Order/Store не выполняется, очистка не нужна.

Репозиторий `sellgar/sellgar.fulfillment.service`, рабочая ветка development.
Общий `delivery-v0.7.0`: unit → build → publish → migrate → deploy.
Release `fulfillment-service`, namespace `sellgar-dev`, HTTP/Service 8080,
Ingress отсутствует. Существующий organization runner `sellgar-dev` сохраняется.
Application Helm values/ConfigMap принадлежат сервису; Argo CD управляет платформой.

## Подготовка

1. Проверить Ansible syntax и targeted check:
   `secrets.yml --tags fulfillment --check`, затем разрешённое применение.
   Создаются только отсутствующие `fulfillment-database` и `fulfillment-pagination`;
   существующие credentials не ротируются, значения не выводятся и не коммитятся.
2. Опубликовать platform-конфигурацию и дождаться CNPG Database/роли
   `fulfillment_srv`: login без superuser, `databaseReclaimPolicy: retain`.
3. Добавить только новый репозиторий к Selected repositories существующей runner group,
   сохраняя ограничения workflows внешних contributors и текущий список.
   Проверить доступ reusable workflows, recursive submodules и GHCR.
4. Сначала доставить совместимое сохранение UUID Shop; затем Fulfillment,
   Admin Gateway и Admin UI. Старые открытые админские клиенты перезагрузить
   до создания точек Fulfillment: старый массив без UUID означает новые адреса.
5. Дождаться полного CI success и проверить source/digest, миграции, `/health`,
   bootstrap Shop и реальные события. Успешная сборка не заменяет runtime evidence.

## Предел ручного среза

Доступны существующая форма магазина со стабильными UUID адресов и Admin HTTP API
`/v1/fulfillment` под административной сессией. Формы справочников, покупательский
маршрут и полный процесс заказа ещё не входят в этот rollout. Production, реальные
банковские операции, чужие данные и независимые приложения не затрагиваются.

## Результат

Проверено 2026-12-19:

- Ansible targeted check/apply выполнены: созданы только два отсутствующих Secret,
  credentials других приложений не изменены. Platform revision
  `680c6f9e4ba4ff583b3c8f04786d7f47dc6b8c4f` — Argo Synced/Healthy;
  CNPG `fulfillment-database.status.applied=true`.
- Shop: [CI success](https://github.com/sellgar/sellgar.shop.service/actions/runs/50501870626),
  source `aaee3dff0491f0456221c4a5acf220b4b80d129b`, ready 1/1.
- Admin Gateway: [CI success](https://github.com/sellgar/sellgar.admin.gateway/actions/runs/50502027065),
  source `48423d608382372491ca37ae5d32b1c941873515`, ready 1/1.
- Admin UI: [CI success](https://github.com/sellgar/sellgar.ui.admin/actions/runs/50502028298),
  source `2289613dcbc5b3e34d3be3415f01af14b311f094`, ready 1/1.
- Фактические source annotations и образы Kubernetes совпадают с результатами CI.
  Админка `/sign-in` отвечает 200; `/api/admin/v1/fulfillment/methods` без сессии
  возвращает 401. Авторизованный browser smoke не выполнялся: в браузере нет
  административной сессии.
- Fulfillment source `64b626db8600fe7c6b82d4b14f627d97801d9ab1`:
  [CI, attempt 2](https://github.com/sellgar/sellgar.fulfillment.service/actions/runs/50502021317).
  Unit, build и publish прошли. Первая публикация завершилась `registry: denied`;
  связь пакета с репозиторием и его Actions Admin access были корректны,
  повтор прошёл без изменения source или permissions. Причина первого отказа
  не установлена.
- Миграция Fulfillment ожидает runner: существующая group `Default` допускает
  15 selected repositories, новый репозиторий ещё не добавлен. Изменение доступа
  предложено пользователю отдельно; без подтверждения оно не выполнено.
  Fulfillment пока не развёрнут, live health/bootstrap не проверены.
- Защита веток `development` и `master` нового репозитория сохранена:
  PR и одно approval, force push и deletion запрещены; существующий admin bypass
  соответствует принятому workflow. Ограничения запуска внешних contributors
  сохранены.

Образы доставленных приложений:

| Приложение | Репозиторий GHCR | Digest |
| --- | --- | --- |
| Shop | `ghcr.io/sellgar/sellgar.shop.service` | `sha256:fd2df3d9fc479f687f11dd52dac9869ce8baa9ccf16eb777a46ed10b751718de` |
| Admin Gateway | `ghcr.io/sellgar/sellgar.admin.gateway` | `sha256:0a9bd1477f797f4a481e9ba0491def6b9e36e4af691d8dae557ce77ecb44439e` |
| Admin UI | `ghcr.io/sellgar/sellgar.ui.admin` | `sha256:395dbc47eb6ab67484b912a51686bce99967ff985463dde52ae12aadf711896a` |

После разрешения доступа runner необходимо дождаться migrate/deploy success,
проверить Fulfillment digest/readiness, три миграции, bootstrap и Shop projection.
Само наличие образов и подготовленной БД не означает готовый rollout.
