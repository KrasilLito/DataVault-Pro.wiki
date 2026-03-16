# DataFramework – Полное руководство

**DataFramework** – это мощный, безопасный и производительный модуль для управления данными в Roblox. Он берёт на себя всю работу с DataStore, синхронизацию, валидацию и защиту от читов.

[Репозиторий на GitHub](https://github.com/KrasilLito/DataFramework) | Лицензия MIT

---

## Содержание

- [Особенности](#особенности)
- [Установка](#установка)
- [Основные концепции](#основные-концепции)
- [API](#api)
- [Примеры](#примеры)
- [Безопасность и производительность](#безопасность-и-производительность)
- [Часто задаваемые вопросы](#часто-задаваемые-вопросы)
- [Участие в разработке](#участие-в-разработке)
- [Заключение](#заключение)

---

## Особенности

- Автоматическая загрузка/сохранение – данные игроков загружаются при входе и сохраняются при выходе.
- Глобальные данные – общие для всего сервера настройки, лидерборды и т.д.
- Точечная нотация – удобный доступ к вложенным полям: `"stats.gold"`, `"inventory.items.2.name"`.
- Гибкое автосохранение – можно включить или отключить для каждого объекта.
- Валидаторы – защита от невалидных значений (например, отрицательное золото).
- Rate Limit – защита от спама запросами (10 запросов/сек на действие).
- Асинхронное сохранение – не блокирует сервер, операции ставятся в очередь.
- Клиентская синхронизация – подписки на изменения, мгновенное обновление UI.
- Безопасность – все изменения только на сервере, клиент только запрашивает.

---

## Установка

### 1. Добавление модуля в проект

Скопируйте код из файла `DataFramework.lua` (из репозитория) в новый **ModuleScript**, который вы создадите внутри `ReplicatedStorage` в вашем проекте Roblox Studio. Назовите его **`DataFramework`**.

> **Для обычного использования Git не требуется.** Он нужен только если вы хотите участвовать в разработке или всегда иметь актуальную версию из репозитория.

### 2. Настройка студии

1. Включите доступ к DataStore: **Game Settings → Security → Enable Studio Access to DataStore**. Это обязательно для тестирования сохранений в студии.
2. **Важно!** Фреймворк автоматически создаст три события в `ReplicatedStorage` при первом запуске:
   - `DataFrameworkRequest` – для запросов от клиента.
   - `DataFrameworkUpdate` – для отправки обновлений клиентам.
   - `DataFrameworkError` – для уведомлений об ошибках.
   
   ⚠️ Не удаляйте и не переименовывайте эти события!

---

## Основные концепции

### Профили игроков

Каждый игрок имеет собственный профиль, который хранится в DataStore под ключом `"Profile_" .. UserId`. Профиль загружается при первом обращении и автоматически синхронизируется с клиентом.

### Глобальные объекты

Общие для всего сервера данные (например, настройки, топы). Ключ: `"Global_" .. имя`. Не синхронизируются с клиентами (во избежание утечек).

### Пути (path)

Для доступа к вложенным полям используется точечная нотация:

- `"stats.gold"`
- `"inventory.items.2.name"` (если `items` – это массив)
- `"quests.daily.completed"`
- Числовые индексы массивов тоже работают: `"actions.3"`.

### Автосохранение

У каждого объекта есть флаг `autoSave`:

- `true` – любое изменение сразу ставит объект в очередь на сохранение.
- `false` – объект помечается как «грязный» (dirty) и сохраняется только при вызове `:save()` или при выходе игрока.

### Валидаторы

Функции, которые проверяют корректность новых значений перед записью. Регистрируются на сервере и применяются к каждому клиентскому запросу.

### Rate Limit

Защита от спама: не более 10 запросов в секунду на каждый тип действия (`set`, `increment` и т.д.) с одного клиента. Превышение ведёт к ошибке.

### Асинхронное сохранение

Все сохранения выполняются в отдельном потоке, не блокируя основной сервер. Объекты ставятся в очередь и сохраняются по одному с паузами.

---

## API

### Глобальные функции (Server-Side)

#### `DataFramework.getProfile(player, defaultData, autoSave)`

Создаёт или возвращает профиль игрока.

- `player` (Player) – объект игрока.
- `defaultData` (table) – данные по умолчанию, если у игрока ещё нет сохранения.
- `autoSave` (boolean?, по умолчанию `true`) – включить автосохранение.
- **Возвращает:** объект `Profile`.

    local profile = DataFramework.getProfile(player, { gold = 100, level = 1 }, true)

#### `DataFramework.getGlobal(name, defaultData, autoSave)`

Создаёт или возвращает глобальный объект.

- `name` (string) – уникальное имя глобала.
- `defaultData` (table) – данные по умолчанию.
- `autoSave` (boolean?, по умолчанию `true`) – включить автосохранение.
- **Возвращает:** объект `GlobalObject`.

    local settings = DataFramework.getGlobal("Settings", { volume = 50 }, true)

#### `DataFramework.registerValidator(path, validator)`

Регистрирует валидатор для указанного пути.

- `path` (string) – путь к полю, например `"stats.gold"`.
- `validator` (function) – функция вида:

    function(player, oldValue, newValue) → (ok, newValueOrError)

    Должна вернуть `true` и новое значение, если валидация пройдена, иначе `false` и сообщение об ошибке.

    DataFramework.registerValidator("stats.gold", function(player, old, new)
        if new < 0 then return false, "Gold cannot be negative" end
        return true, new
    end)

#### `DataFramework.requestSave()`

Принудительно сохраняет все «грязные» объекты. Автоматически вызывается при завершении сервера.

    DataFramework.requestSave()

### Методы объектов (Profile / GlobalObject)

Все методы доступны как для `Profile`, так и для `GlobalObject`.

| Метод                   | Описание                                                      | Пример                                                            |
| :---------------------- | :------------------------------------------------------------ | :---------------------------------------------------------------- |
| `:get(path)`            | Возвращает значение по пути                                   | `profile:get("stats.gold")`                                       |
| `:set(path, value)`     | Устанавливает значение по пути                                | `profile:set("stats.gold", 500)`                                  |
| `:update(changes)`      | Применяет несколько изменений сразу                           | `profile:update({["stats.gold"]=1000, ["stats.level"]=5})`        |
| `:increment(path, amount)` | Увеличивает числовое значение на `amount`                    | `profile:increment("stats.gold", 50)`                             |
| `:addToArray(path, value)` | Добавляет элемент в массив (дубликаты разрешены)             | `profile:addToArray("inventory.items", {id=1, name="sword"})`     |
| `:addToSet(path, value)` | Добавляет элемент в массив без дубликатов (для простых типов) | `profile:addToSet("achievements", "win_1")`                       |
| `:removeFromArray(path, predicate)` | Удаляет элементы, для которых `predicate` возвращает `true` | `profile:removeFromArray("items", function(i) return i.id==1 end)` |
| `:save()`               | Принудительно сохраняет объект                                | `profile:save()`                                                  |
| `:setAutoSave(enabled)` | Включает или отключает автосохранение                         | `profile:setAutoSave(false)`                                      |

### Клиентское API (Client-Side)

| Функция                                               | Описание                                                                                 |
| :---------------------------------------------------- | :--------------------------------------------------------------------------------------- |
| `DataFramework.subscribe(path, callback)`             | Подписывается на изменения пути. `callback(newValue, oldValue)` вызывается при обновлении. |
| `DataFramework.getValue(path)`                        | Возвращает текущее значение из локального кэша.                                          |
| `DataFramework.getData()`                             | Возвращает весь локальный кэш данных профиля.                                            |
| `DataFramework.requestSet(path, value)`               | Отправляет запрос на установку значения.                                                 |
| `DataFramework.requestIncrement(path, amount)`        | Отправляет запрос на увеличение числа.                                                   |
| `DataFramework.requestAddToArray(path, value)`        | Отправляет запрос на добавление в массив.                                                |
| `DataFramework.requestAddToSet(path, value)`          | Отправляет запрос на добавление без дубликатов.                                          |
| `DataFramework.requestRemoveFromArray(path, value)`   | Отправляет запрос на удаление элемента (сравнение **по значению**).                      |

**Пример использования на клиенте:**

    local DataFramework = require(game.ReplicatedStorage.DataFramework)

    -- Подписка на изменение золота
    DataFramework.subscribe("stats.gold", function(new, old)
        print("Gold:", old, "->", new)
    end)

    -- Отправка запроса на увеличение золота при нажатии клавиши "E"
    game:GetService("UserInputService").InputBegan:Connect(function(input)
        if input.KeyCode == Enum.KeyCode.E then
            DataFramework.requestIncrement("stats.gold", 10)
        end
    end)

    -- Обработка ошибок от сервера
    game.ReplicatedStorage.DataFrameworkError.OnClientEvent:Connect(function(msg)
        warn("DataFramework error:", msg)
    end)

---

## Примеры

### 1. Простой профиль игрока

**Сервер (ServerScriptService):**

    local DataFramework = require(game.ReplicatedStorage.DataFramework)

    game.Players.PlayerAdded:Connect(function(player)
        local profile = DataFramework.getProfile(player, { gold = 100, level = 1 }, true)
        print(player.Name, "gold:", profile:get("gold"))
    end)

**Клиент (StarterPlayerScripts):**

    local DataFramework = require(game.ReplicatedStorage.DataFramework)

    DataFramework.subscribe("gold", function(newGold)
        print("Your gold:", newGold)
    end)

### 2. Инвентарь и квесты

**Сервер:**

    game.Players.PlayerAdded:Connect(function(player)
        local default = {
            inventory = { items = {}, sword = { damage = 10 } },
            quests = {}
        }
        local profile = DataFramework.getProfile(player, default, true)

        -- Выдаём стартовый меч, если инвентарь пуст
        if #profile:get("inventory.items") == 0 then
            profile:addToArray("inventory.items", { name = "Меч", id = 1 })
        end

        -- Выдаём первый квест, если его нет
        if not profile:get("quests.first") then
            profile:set("quests.first", { name = "Убить 10 монстров", progress = 0 })
        end
    end)

**Клиент:**

    DataFramework.subscribe("inventory.items", function(items)
        print("Предметов в инвентаре:", #items)
    end)

    -- Использовать зелье (удалить из инвентаря по имени)
    DataFramework.requestRemoveFromArray("inventory.items", { name = "Зелье" })

### 3. Глобальный список администраторов

    local admins = DataFramework.getGlobal("Admins", { list = {} }, true)

    -- Добавить администратора (на сервере)
    admins:addToSet("list", "KrasilLito")

    -- Проверить при входе игрока
    game.Players.PlayerAdded:Connect(function(player)
        if table.find(admins:get("list") or {}, player.Name) then
            print(player.Name, "is admin")
        end
    end)

### 4. Валидаторы и защита

    DataFramework.registerValidator("stats.gold", function(player, old, new)
        if type(new) ~= "number" then return false, "Must be number" end
        if new < 0 then return false, "Cannot be negative" end
        if new > 10000 then return false, "Cap is 10000" end
        return true, new
    end)

### 5. Работа с массивами и множествами

    -- Уникальные достижения (Set)
    profile:addToSet("achievements", "win_1")  -- добавится
    profile:addToSet("achievements", "win_1")  -- проигнорируется (уже есть)

    -- Удалить все зелья из инвентаря (по условию)
    profile:removeFromArray("inventory.items", function(item)
        return item.type == "potion"
    end)

---

## Безопасность и производительность

- Все изменения данных происходят только на сервере – клиент лишь отправляет запросы.
- Rate limit – не более 10 запросов/сек на действие.
- Валидаторы – полный контроль над значениями, входящими в DataStore.
- Асинхронное сохранение – очередь не блокирует сервер.
- Слабые ссылки (`__mode = "k"`) – автоматическая очистка памяти для профилей вышедших игроков.
- Оптимизированные методы – минимальная нагрузка на сервер.

---

## Часто задаваемые вопросы (FAQ)

**Q: Почему данные не сохраняются при перезапуске сервера в студии?**

**A:** Проверьте, включён ли доступ к DataStore: **Game Settings → Security → Enable Studio Access to DataStore**.

**Q: Как добавить уникальность для таблиц в массиве?**

**A:** `addToSet` сравнивает по ссылкам, поэтому для таблиц он работать не будет. Используйте словарь (где ключ — уникальный ID) или проверяйте вручную перед добавлением через `:get()` и `:set()`.

**Q: Можно ли отключить автосохранение для конкретного объекта?**

**A:** Да. Передайте `false` третьим аргументом в `getProfile`/`getGlobal` или вызовите метод `:setAutoSave(false)` у уже созданного объекта.

**Q: Как защитить данные от взлома через клиент?**

**A:** Никогда не доверяйте клиенту. Все критически важные изменения должны проходить через серверные скрипты. Используйте валидаторы и rate limit, которые предоставляет DataFramework.

---

## Участие в разработке (Contributing)

Мы приветствуем ваш вклад в развитие проекта! Чтобы внести изменения:

1. **Форкните** репозиторий на GitHub.
2. **Клонируйте** свой форк:

       git clone https://github.com/ВАШ_АККАУНТ/DataFramework.git
       cd DataFramework

3. **Создайте новую ветку** для ваших изменений:

       git checkout -b feature/ваше-улучшение

4. Внесите изменения в код и **закоммитьте** их с понятным описанием:

       git add .
       git commit -m "Добавлена новая функция: ..."

5. **Запушьте** ветку в свой форк:

       git push origin feature/ваше-улучшение

6. Откройте **Pull Request** на GitHub из вашей ветки в основной репозиторий.

Пожалуйста, следуйте общим правилам оформления кода и добавляйте комментарии к новым функциям.

---

## Заключение

**DataFramework** – это готовое, проверенное решение для управления данными в Roblox. Благодаря гибкости, безопасности и производительности он подходит для проектов любого масштаба.

Если у вас возникли вопросы или предложения, создавайте **issue** в [репозитории проекта](https://github.com/KrasilLito/DataFramework/issues).

Приятной разработки!