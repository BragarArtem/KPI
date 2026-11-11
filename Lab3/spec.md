# Spec UC-02

## UC
### UC-02 "Відфільтрувати рецепти за смаком"
### Customer хоче отримати Recipe за обраними Taste і режимом "Строге дотримання фільтру" (вимкнений режим дає рецепти, що мають хоча б один з обраних смаків (REQ-01), а ввімкнений дає лише ті, що мають усі обрані). В результаті отримує список рецептів, які відповідають обраним смакам, а у випадку, якщо за вказаними критеріями не знайдено жодного Recipe, Customer отримає повідомлення "Рецептів за обраними смаками не знайдено". RecipeTaste.Intensity не впливає на отриманий результат.

## Сценарії

### SC-01 Нестрогий режим показує рецепти з будь-яким із обраних смаків
Базовий сценарій: нестрогий режим, рецепти з хоча б одним із обраних смаків.
### SC-02 Строгий режим показує лише рецепти з усіма обраними смаками
Відрізняється від SC-01: ланцюжок майже не змінюється, змінюється вхідний параметр-boolean в RecipeFilter. В залежності від результату Customer отримує рецепти що мають в атрибутах хоча б один з смаків, чи тільки ті рецепти, де фігурують всі вказані смаки.
### SC-03 Строгий режим: смаки існують окремо, але не разом
Відрізняється від SC-02: послідовність викликів однакова до моменту, коли RecipeFilter повертає результат. Далі ShowResult перевіряє чи було знайдено рецепти: якщо так, спрацьовує гілка "список не порожній" виводячи результат користувачу, якщо ні, спрацьовує гілка "список порожній" виводячи Label "Рецептів за обраними смаками не знайдено".
### SC-04 Інтенсивність не впливає на відбір
Відрізняється від SC-01: ланцюжок не змінюється. Сценарії відрізняються наявністю в SC-04 двох рецептів D і E з однаковими смаками але різною інтенсивністю, що демонструє REQ-04: Intensity не читається RecipeFilter з БД. Intensity немає ні в параметрах, ні у відповіді і на діаграмі це зафіксовано приміткою з посиланням на REQ-04.

## Учасники
| Учасник | Звідки в ER | Чому він тут |
|---|---|---|
| Customer | Актор з UC-02. Не є сутністю з ER: поля сутності Customer у UC-02 не потрібні. | Ініціює дію: обирає смаки та режим |
| UI | Інтерфейс. Працює з Recipe.RecipeID та Recipe.Name з метою відображення їх Customer | Єдиний хто спілкується з користувачем |
| RecipeFilter | Сервіс без власної сутності в ER. Обробляє Recipe, RecipeTaste, Taste й передає інформацію про Recipe що пройшли перевірку UI | Знає як відбирати, але не знає де лежать дані |
| RecipeRepository | Сховище. Працює з сутностями Recipe, RecipeTaste, Taste | Знає де лежать дані, але не знає правил відбору |

Не використані сутності: Order, ItemQuantity, Ingredient, Category, RecipeItemQuantity, Customer

## Кроки сценаріїв

### SC-01 Нестрогий режим показує рецепти з будь-яким із обраних смаків
Діаграма: [sc-01.md](sc-01.md)
1. Customer -> UI: selectTastes(tasteIDs, strict = false)
2. UI -> RecipeFilter: findRecipes(tasteIDs, strict = false)
3. RecipeFilter -> RecipeRepository: getRecipesByTaste(tasteIDs)
4. RecipeRepository --> RecipeFilter: recipesWithSelectedTastes
5. RecipeFilter -> RecipeFilter: getRecipesByMode(recipesWithSelectedTastes, tasteIDs, strict = false)
6. RecipeFilter --> UI: RecipeIDs, Recipe.Name
7. Фрагмент alt:
    - alt[список не порожній]: UI -> UI: ShowResult(RecipeIDs, Recipe.Name)
    - else[список порожній]: UI -> UI: ShowResult("Рецептів за обраними смаками не знайдено")

### SC-02 Строгий режим показує лише рецепти з усіма обраними смаками
Діаграма: [sc-02.md](sc-02.md)
1. Customer -> UI: selectTastes(tasteIDs, strict = true)
2. UI -> RecipeFilter: findRecipes(tasteIDs, strict = true)
3. RecipeFilter -> RecipeRepository: getRecipesByTaste(tasteIDs)
4. RecipeRepository --> RecipeFilter: recipesWithSelectedTastes
5. RecipeFilter -> RecipeFilter: getRecipesByMode(recipesWithSelectedTastes, tasteIDs, strict = true)
6. RecipeFilter --> UI: RecipeIDs, Recipe.Name
7. Фрагмент alt:
    - alt[список не порожній]: UI -> UI: ShowResult(RecipeIDs, Recipe.Name)
    - else[список порожній]: UI -> UI: ShowResult("Рецептів за обраними смаками не знайдено")

### SC-03 Строгий режим: смаки існують окремо, але не разом
Діаграма: [sc-03.md](sc-03.md)
1. Customer -> UI: selectTastes(tasteIDs, strict = true)
2. UI -> RecipeFilter: findRecipes(tasteIDs, strict = true)
3. RecipeFilter -> RecipeRepository: getRecipesByTaste(tasteIDs)
4. RecipeRepository --> RecipeFilter: recipesWithSelectedTastes
5. RecipeFilter -> RecipeFilter: getRecipesByMode(recipesWithSelectedTastes, tasteIDs, strict = true)
6. RecipeFilter --> UI: список порожній
7. Фрагмент alt:
    - alt[список не порожній]: UI -> UI: ShowResult(RecipeIDs, Recipe.Name)
    - else[список порожній]: UI -> UI: ShowResult("Рецептів за обраними смаками не знайдено")

### SC-04 Інтенсивність не впливає на відбір
Діаграма: [sc-04.md](sc-04.md)
1. Customer -> UI: selectTastes(tasteIDs, strict = false)
2. UI -> RecipeFilter: findRecipes(tasteIDs, strict = false)
3. RecipeFilter -> RecipeRepository: getRecipesByTaste(tasteIDs)
4. RecipeRepository --> RecipeFilter: recipesWithSelectedTastes
5. RecipeFilter -> RecipeFilter: getRecipesByMode(recipesWithSelectedTastes, tasteIDs, strict = false)
6. RecipeFilter --> UI: RecipeIDs, Recipe.Name
7. Фрагмент alt:
    - alt[список не порожній]: UI -> UI: ShowResult(RecipeIDs, Recipe.Name)
    - else[список порожній]: UI -> UI: ShowResult("Рецептів за обраними смаками не знайдено")