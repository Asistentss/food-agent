# Основные потоки

## 1. Создание плана

```text
1. Пользователь задаёт дни, профили и цели КБЖУ.
2. SPA отправляет POST /api/v1/mealplans.
3. FastAPI валидирует запрос через Pydantic.
4. Planner загружает рецепты и продукты из SQLite.
5. Для каждого слота считаются цели и порции.
6. Сначала используются остатки открытых партий.
7. Если остатка нет, выбирается новый рецепт.
8. План, партии и предупреждения сохраняются.
9. SPA показывает карточки по людям и общий вес партии.
```

## 2. Расчёт порции

```text
target_day → target_slot (share)
recipe per gram → relative ratios
optimal grams → clamp to portion limits
nutrition = grams × recipe density
```

Порция ограничивается разумными рамками слота. Если цель недостижима, появляется предупреждение, а не гигантская тарелка.

## 3. Batch-first

```text
открытая партия?
  ├── да → остаток в том же слоте
  │        └── срок хранения не истёк
  └── нет → новая партия
           └── servings, shelf life, repeat penalty
```

Партия хранит:

- рецепт;
- базовую порцию;
- приготовленный вес;
- использованный вес;
- остаток;
- коэффициент масштабирования ингредиентов.

## 4. Сборка покупок

```text
для каждой партии:
  scale = cooked_grams / dish_grams
  ingredient_raw × scale
  суммировать по ингредиенту
  округлить упаковки вверх
```

Если товар не найден или его нет в наличии, он попадает в `missing`/`unavailable`, а не исчезает молча.

## 5. Перенос в магазин

```text
preview:
  shopping list → store search → SKU + qty + total

confirm:
  выбранные SKU → живая сессия Chrome → корзина
```

Сервер не хранит cookies магазина. В текущем MVP используется CDP к Chrome пользователя; в v2 — браузерное расширение.

## 6. Админский импорт

```text
recipe text
  → Qwen Structured Outputs
  → Pydantic validation
  → nutrition checks
  → ingredient matching
  → store candidates
  → manual approval
  → SQLite
```

LLM разбирает текст, Python проверяет числа и ограничения.
