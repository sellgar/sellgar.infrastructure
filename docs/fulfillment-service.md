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
  возвращает 401. Авторизованный HTTP smoke пока не подтверждён: при прямой навигации
  на API URL браузер показывает PWA со страницей «Страница не найдена». Это не результат
  HTTP-запроса формы; административных форм Fulfillment пока нет.
- Fulfillment source `64b626db8600fe7c6b82d4b14f627d97801d9ab1`:
  [CI success, attempt 2](https://github.com/sellgar/sellgar.fulfillment.service/actions/runs/50502021317).
  Unit, build, publish, migrate и deploy прошли. Первая публикация завершилась `registry: denied`;
  связь пакета с репозиторием и его Actions Admin access были корректны,
  повтор прошёл без изменения source или permissions. Причина первого отказа
  не установлена.
- Пользователь отдельно подтвердил добавление Fulfillment к разрешённым репозиториям
  dev runner. Group `Default` теперь содержит 16 selected repositories; прежние 15,
  ограничения public repositories/workflows и существующий runner сохранены.
  Ожидавшая миграция продолжилась автоматически, повтор CI не потребовался.
- Migration Job успешно применила три миграции: `FulfillmentFoundation1797630000000`,
  `ReceivingOptions1797630001000`, `ProjectionRecoveryScheduling1797630002000`.
  В runtime `current_database()` и `current_user` — `fulfillment_srv`.
- Deployment `fulfillment-service` ready 1/1, pod без рестартов; фактический image ID
  соответствует digest CI. `/health` возвращает 200 и
  `{ service: 'fulfillment_srv', status: 'ok' }`.
- Через настоящий RMQ проверены `fulfillment.deliveryMethod.list` (pickup/shipping),
  `fulfillment.carrier.list` и `shop.getAll`. Проекция единственного магазина
  совпадает с источником по UUID и версии; действующих адресов у магазина 0,
  unresolved sync_issue — 0. Проверка полей адресов на dev с непустыми данными
  не выполнялась; изменения адресов покрыты изолированным HTTP/RMQ/SQL smoke.
- Из опубликованного Shop outbox взято настоящее schema-v3 событие. Его минимальный
  снимок дважды доставлен только в event queue Fulfillment: одна inbox-строка,
  status ignored, версия проекции не изменилась. Это проверка приёма события и
  повтора после bootstrap, без изменения магазина и публикации другим consumers.
- Бизнес-данные и заказы не очищались, credentials не ротировались.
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
| Fulfillment application | `ghcr.io/sellgar/sellgar.fulfillment.service` | `sha256:393a148700ff9f431420033b9f87d710118667969b142add535df8e9eed761a8` |
| Fulfillment migration | `ghcr.io/sellgar/sellgar.fulfillment.service` | `sha256:a63c868468bb09ff8737ad91b015878c44db4293980ed1c75fcf93a4a643be83` |

Задача №1 — dev-деплой текущего сервиса — завершена: CI success, миграции, digest,
readiness, bootstrap, внутренний API и event consumer проверены на VM.
Следующая отдельная задача — формы справочников и их авторизованный HTTP-сценарий.
Полное исполнение Order/Store и покупательская история ещё не реализованы;
завершение этого rollout не означает завершение всей разработки Fulfillment.
