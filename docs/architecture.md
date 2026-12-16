# Архитектура Food Agent

## 1. Контекст

Food Agent — локальное приложение для планирования питания и покупок. Пользователь задаёт цели по КБЖУ, количество дней и профили, а система строит меню, считает порции, планирует партии и собирает корзину.

Проект разделён на два контура:

- **runtime** — быстрые пользовательские запросы: Python, SQLite, каталог, планировщик;
- **offline/admin** — подготовка данных: импорт рецептов, каталога и SKU, локальная LLM.

Главный принцип: LLM помогает разбирать неструктурированные данные, но не считает КБЖУ и не принимает финансовые решения.

## 2. Схема

```mermaid
flowchart LR
    User[Пользователь] --> UI[SPA<br/>Vanilla JavaScript]
    UI -->|REST /api/v1| API[FastAPI]
    API --> Planner[Python planner]
    API --> Recipes[Recipe catalog]
    API --> Store[Store service]
    API --> DB[(SQLite<br/>WAL)]
    Planner --> DB
    Recipes --> DB
    Store -->|CDP| Chrome[Chrome пользователя<br/>живая сессия]
    API --> Qwen[Локальная Qwen<br/>через Ollama]

    Admin[Offline admin worker] -->|structured JSON| API

    Qwen -.->|v2: только бэк-офис| Admin
    Store -.->|v2: Chrome extension| Ext[Browser extension]
```

Исходники: [`architecture.mmd`](architecture.mmd) · [`architecture.puml`](architecture.puml).

## 3. Компоненты

### SPA

Отвечает за формы, карточки меню, статусы и локальное состояние. Не содержит бизнес-расчётов: все КБЖУ и количества приходят с сервера.

### FastAPI

- принимает запросы;
- валидирует контракты через Pydantic;
- собирает план;
- отдаёт корзину и статусы;
- не хранит cookies магазина.

### Python planner

Чистые функции и детерминированные расчёты:

- сетка приёмов пищи;
- цели по слотам;
- подбор рецептов;
- batch-first;
- персональные граммовки;
- ограничения порций;
- предупреждения.

### SQLite

Локальная база в WAL-режиме:

- продукты и алиасы;
- рецепты и ингредиенты;
- планы и партии;
- корзина;
- служебные настройки.

### Store service

Адаптер магазина:

- поиск товаров;
- чтение корзины;
- добавление позиций;
- статус сессии.

В текущем MVP используется Playwright и CDP к обычному Chrome. В v2 эта зона выносится в браузерное расширение.

### Local Qwen

Используется для:

- разбора страниц магазина;
- извлечения структуры рецепта;
- выбора подходящего товара;
- нормализации данных.

Все ответы модели проходят Pydantic-валидацию и проверку Python.

## 4. Поток запроса меню

```mermaid
sequenceDiagram
    participant U as Пользователь
    participant UI as SPA
    participant API as FastAPI
    participant P as Planner
    participant DB as SQLite

    U->>UI: дни, профили, цели КБЖУ
    UI->>API: POST /mealplans
    API->>DB: рецепты и продукты
    API->>P: plan_meals(request)
    P->>P: фильтры, порции, партии
    P-->>API: meals + batches + warnings
    API->>DB: сохранить план
    API-->>UI: план, КБЖУ, корзина
```

## 5. Поток корзины

```mermaid
sequenceDiagram
    participant UI as SPA
    participant API as FastAPI
    participant DB as SQLite
    participant C as Chrome

    UI->>API: POST /mealplans/{id}/transfer (preview)
    API->>DB: список покупок
    API->>C: поиск товаров в сессии
    C-->>API: карточки и цены
    API-->>UI: preview: SKU, qty, total
    UI->>API: POST transfer (confirm)
    API->>C: добавление в корзину
    C-->>API: подтверждение
    API-->>UI: итоговый результат
```

## 6. Границы безопасности

- `.env` и cookies не попадают в репозиторий;
- сервер не хранит пароли магазина;
- CDP использует уже открытую сессию пользователя;
- demo-данные синтетические;
- админские операции требуют отдельного токена;
- публичная витрина не содержит пользовательских данных.

## 7. Целевой v2

- каталог и цены обновляются офлайн-воркером;
- Qwen используется только в админском контуре;
- Chrome-расширение забирает только `SKU + qty`;
- в runtime остаются Python, SQLite и кэш;
- появляются пользовательские сессии и seed на основе даты.

Подробнее: [`v2-roadmap.md`](v2-roadmap.md).



