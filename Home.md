# DataFramework Wiki
Добро пожаловать в документацию DataFramework – мощного модуля для управления данными в Roblox. Здесь вы найдёте всё необходимое для интеграции и использования фреймворка в своих проектах.

Оглавление
Введение

**_`Установка`_**

Основные концепции

Профили игроков

Глобальные объекты

Пути (path)

Автосохранение

Валидаторы

Rate limit

Асинхронное сохранение

API

Глобальные функции

Методы объектов (Profile / GlobalObject)

Клиентское API

Примеры использования

Простой профиль игрока

Инвентарь и квесты

Глобальный список администраторов

Валидаторы и защита

Работа с массивами и множествами

Безопасность и производительность

Заключение

Введение
DataFramework – это гибкое и безопасное решение для работы с DataStore в Roblox. Он предоставляет:

Автоматическую загрузку и сохранение профилей игроков.

Удобный доступ к вложенным данным через точечную нотацию.

Методы для работы с числами, массивами и множествами.

Встроенную защиту от читов и спама (валидаторы, rate limit).

Асинхронное сохранение, не блокирующее игру.

Клиентскую синхронизацию с подписками на изменения.

Установка
Скопируйте код модуля (последняя версия доступна в репозитории) в новый ModuleScript внутри ReplicatedStorage. Назовите его DataFramework.

В настройках игры (Game Settings → Security) включите опцию Enable Studio Access to DataStore – это необходимо для тестирования в студии.

Фреймворк автоматически создаст три RemoteEvent в ReplicatedStorage:

DataFrameworkRequest – для запросов от клиента.

DataFrameworkUpdate – для отправки обновлений клиентам.

DataFrameworkError – для уведомлений об ошибках.

Не изменяйте и не удаляйте эти события вручную.

Основные концепции
Профили игроков
Каждый игрок имеет свой профиль, который хранится в DataStore под ключом "Profile_" .. UserId. Профиль загружается при первом обращении и автоматически синхронизируется с клиентом.

Глобальные объекты
Общие для всего сервера данные. Ключ в DataStore: "Global_" .. имя. Не синхронизируются с клиентами автоматически (во избежание утечек).

Пути (path)
Для доступа к вложенным полям используется точечная нотация:

"stats.gold"

"inventory.items.2.name" (если items – массив)

"quests.daily.completed"

Числовые индексы массивов также поддерживаются.

Автосохранение
У каждого объекта есть флаг autoSave. Если true, любое изменение сразу ставит объект в очередь на сохранение. Если false, объект помечается как «грязный» (dirty) и сохраняется только при вызове :save() или при выходе игрока.

Валидаторы
Функции, которые проверяют корректность новых значений перед записью. Регистрируются на сервере и применяются к каждому клиентскому запросу. Позволяют, например, запретить отрицательное золото или урон выше 100.

Rate limit
Защита от спама: не более 10 запросов в секунду на каждый тип действия (set, increment и т.д.) с одного клиента. Превышение лимита возвращает ошибку.

Асинхронное сохранение
Все сохранения выполняются в отдельном потоке, не блокируя основной сервер. Объекты ставятся в очередь и сохраняются по одному с паузами.

API
Глобальные функции
DataFramework.getProfile(player, defaultData, autoSave)
Создаёт или возвращает профиль игрока.

Параметр	Тип	Описание
player	Player	Объект игрока
defaultData	table	Данные по умолчанию (если нет сохранения)
autoSave	boolean?	Включить автосохранение (по умолч. true)
Возвращает: объект Profile.

lua
local profile = DataFramework.getProfile(player, { gold = 100 }, true)
DataFramework.getGlobal(name, defaultData, autoSave)
Создаёт или возвращает глобальный объект.

Параметр	Тип	Описание
name	string	Уникальное имя глобала
defaultData	table	Данные по умолчанию
autoSave	boolean?	Включить автосохранение (по умолч. true)
Возвращает: объект GlobalObject.

lua
local settings = DataFramework.getGlobal("Settings", { volume = 50 }, true)
DataFramework.registerValidator(path, validator)
Регистрирует валидатор для указанного пути.

Параметр	Тип	Описание
path	string	Путь к полю (например, "stats.gold")
validator	function	function(player, oldValue, newValue) -> (ok, newValueOrError)
lua
DataFramework.registerValidator("stats.gold", function(player, old, new)
    if new < 0 then return false, "Gold cannot be negative" end
    return true, new
end)
DataFramework.requestSave()
Принудительно сохраняет все «грязные» объекты. Обычно вызывается автоматически при завершении сервера.

lua
DataFramework.requestSave()
Методы объектов
Все методы доступны как для Profile, так и для GlobalObject.

Метод	Описание
:get(path)	Возвращает значение по пути
:set(path, value)	Устанавливает значение по пути
:update(changes)	Применяет несколько изменений
:increment(path, amount)	Увеличивает число на amount
:addToArray(path, value)	Добавляет элемент в массив (с дубликатами)
:addToSet(path, value)	Добавляет элемент в массив без дубликатов
:removeFromArray(path, predicate)	Удаляет элементы по условию
:save()	Принудительно сохраняет объект
:setAutoSave(enabled)	Включает/отключает автосохранение
Примеры:

lua
profile:set("stats.gold", 500)
profile:increment("stats.gold", 50)
profile:addToArray("inventory.items", { id = "sword" })
profile:addToSet("achievements", "win_1")
profile:removeFromArray("inventory.items", function(item) return item.id == "potion" end)
profile:save()
profile:setAutoSave(false)
Клиентское API
Функция	Описание
DataFramework.subscribe(path, callback)	Подписывается на изменения пути
DataFramework.getValue(path)	Возвращает значение из локального кэша
DataFramework.getData()	Возвращает весь локальный кэш
DataFramework.requestSet(path, value)	Отправляет запрос на установку значения
DataFramework.requestIncrement(path, amount)	Отправляет запрос на увеличение числа
DataFramework.requestAddToArray(path, value)	Отправляет запрос на добавление в массив
DataFramework.requestAddToSet(path, value)	Отправляет запрос на добавление без дубликатов
DataFramework.requestRemoveFromArray(path, value)	Отправляет запрос на удаление элемента
Пример:

lua
DataFramework.subscribe("stats.gold", function(new, old)
    print("Gold:", old, "->", new)
end)

DataFramework.requestIncrement("stats.gold", 10)
Обработка ошибок:

lua
game.ReplicatedStorage.DataFrameworkError.OnClientEvent:Connect(function(msg)
    warn("DataFramework error:", msg)
end)
Примеры использования
Простой профиль игрока
Сервер (ServerScriptService):

lua
local DataFramework = require(game.ReplicatedStorage.DataFramework)

game.Players.PlayerAdded:Connect(function(player)
    local profile = DataFramework.getProfile(player, { gold = 100, level = 1 }, true)
    print(player.Name, "gold:", profile:get("gold"))
end)
Клиент (StarterPlayerScripts):

lua
local DataFramework = require(game.ReplicatedStorage.DataFramework)

DataFramework.subscribe("gold", function(newGold)
    print("Your gold:", newGold)
end)

game:GetService("UserInputService").InputBegan:Connect(function(input)
    if input.KeyCode == Enum.KeyCode.E then
        DataFramework.requestIncrement("gold", 5)
    end
end)
Инвентарь и квесты
Сервер:

lua
game.Players.PlayerAdded:Connect(function(player)
    local default = {
        inventory = { items = {}, sword = { damage = 10 } },
        quests = {}
    }
    local profile = DataFramework.getProfile(player, default, true)

    if #profile:get("inventory.items") == 0 then
        profile:addToArray("inventory.items", { name = "Меч", id = 1 })
    end

    if not profile:get("quests.first") then
        profile:set("quests.first", { name = "Убить 10 монстров", progress = 0 })
    end
end)
Клиент:

lua
DataFramework.subscribe("inventory.items", function(items)
    print("Предметов:", #items)
end)

DataFramework.requestRemoveFromArray("inventory.items", { name = "Зелье" })
Глобальный список администраторов
lua
local admins = DataFramework.getGlobal("Admins", { list = {} }, true)

-- Добавить администратора
admins:addToSet("list", "KrasilLito")

-- Проверить при входе
game.Players.PlayerAdded:Connect(function(player)
    if table.find(admins:get("list") or {}, player.Name) then
        print(player.Name, "is admin")
    end
end)
Валидаторы и защита
lua
DataFramework.registerValidator("stats.gold", function(player, old, new)
    if type(new) ~= "number" then return false, "Must be number" end
    if new < 0 then return false, "Cannot be negative" end
    if new > 10000 then return false, "Cap is 10000" end
    return true, new
end)
Работа с массивами и множествами
lua
profile:addToSet("achievements", "win_1")  -- уникально
profile:removeFromArray("inventory.items", function(item)
    return item.type == "potion"
end)
Безопасность и производительность
Все изменения данных происходят только на сервере – клиент лишь отправляет запросы.

Rate limit защищает от спама (10 запросов/сек на действие).

Валидаторы позволяют реализовать любую бизнес-логику проверки.

Асинхронная очередь сохранений не блокирует сервер.

Слабые ссылки на профили (__mode = "k") предотвращают утечки памяти.

Оптимизированные методы не создают излишней нагрузки.

Заключение
DataFramework – это надёжный фундамент для сохранений в вашей игре. Благодаря гибкости, безопасности и производительности он подходит для проектов любого масштаба. Используйте приведённые примеры и API для создания собственных механик.