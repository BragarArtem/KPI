## Трасування компонентів
### UI
- Дані: Recipe.RecipeID, Recipe.Name
- Вимоги: UC-02, REQ-01, REQ-02, REQ-03, REQ-08
- Взаємодія: учасник UI в sc-01, sc-02, sc-03, sc-04
- Процес: lane UI
### API
- Дані: немає
- Вимоги: UC-02, NFR-01
- Взаємодія: немає
- Процес: немає
### RecipeFilter
- Дані: Recipe, RecipeTaste, Taste
- Вимоги: UC-02, REQ-01, REQ-2, REQ-04
- Взаємодія: учасник RecipeFilter в sc-01, sc-02, sc-03, sc-04
- Процес: lane RecipeFilter
### RecipeRepository
- Дані: Recipe, RecipeTaste, Taste
- Вимоги: UC-02, REQ-04
- Взаємодія: Учасник RecipeRepository в sc-01, sc-02, sc-03, sc-04
- Процес: немає
### БД
- Дані: Recipe, RecipeTaste, Taste
- Вимоги: UC-02
- Взаємодія: немає
- Процес: немає
### PaymentWebhookController
- Дані: немає
- Вимоги: UC-12, REQ-08, NFR-05, NFR-06, SC-09
- Взаємодія: немає
- Процес: немає
### PaymentService
- Дані: немає
- Вимоги: UC-12, REQ-08, NFR-05, NFR-06, SC-09
- Взаємодія: немає;
- Процес: немає
### Платіжний сервіс
- Дані: немає
- Вимоги: актор "Платіжний сервіс"; UC-12, REQ-08, NFR-06
- Взаємодія: немає
- Процес: немає

## Трасування Залежностей
- UI --> API;
- API --> RecipeFilter;
- RecipeFilter --> RecipeRepository;
- RecipeRepository --> БД;
- Платіжний сервіс --> PaymentWebhookController;
- PaymentWebhookController --> PaymentService;
## Межа системи
Всередині межі: UI, API, PaymentWebhookController, RecipeFilter, PaymentService, RecipeRepository, БД.
БД лежить всередині межі: звичайно, що це окремий процес, але дані й схема належать системі.

Поза межою:
- Платіжний сервіс: GooglePay та ApplePay є її різновидами.
- Customer: актор. Користується системою через UI.

Перетин межі:
- UI -> API: REST/api.
- Платіжний сервіс -> PaymentWebhookController: Webhook.

## Інтерфейси

### REST/api
- Надає: API
- Потребує: UI
- Що з себе представляє: HTTP запити з браузера на сервер
- Трасується до: NFR-01, UC-02

### Webhook
- Надає: PaymentWebhookController
- Потребує: Платіжний сервіс
- Що з себе представляє: повідомлення системі від платіжного сервісу про результат оплати
- Трасується до: UC-12, REQ-08, NFR-06

### SQL
- Надає: БД
- Потребує: RecipeRepository
- Що з себе представляє: Запити на читання рецептів і смаків
- Трасується до: UC-02; Recipe, RecipeTaste, Taste

## Топ 3 розбіжності
1. API є на діаграмі компонентів, але його немає в sequence Lab3. У sequence UI напряму викликав RecipeFilter, але UI працює в браузері а RecipeFilter на сервері, тож потрібен компонент, що приймає HTTP запит. Вирішив додати компонент API.
2. PaymentWebhookController & PaymentService є на діаграмі, але не трасуються до sequence Lab3 і process Lab4, бо обидві були про UC-02. Вирішив трасувати ці компоненти до Lab2(UC-12, REQ-08, NFR-05, NFR-06, SC-09).