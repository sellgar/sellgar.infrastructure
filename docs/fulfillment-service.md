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

Подготовка выполняется; фактические CI run/source/digest и readiness будут внесены
после завершения rollout. На основании наличия этих файлов сервис не считается
развёрнутым.
