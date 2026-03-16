# DataVault Pro – Official Documentation

**DataVault Pro** is a professional data management module for Roblox that provides a reliable, secure, and high‑performance solution for working with DataStore. It automates profile loading and saving, client synchronization, data validation, and protection against abuse.

> **Module location:** `ReplicatedStorage → DefaultVault Pro → LibrarySettings`  
> After installation, access the module via:
> 
>     local DataVault = require(game.ReplicatedStorage["DefaultVault Pro"].LibrarySettings)

---

## Table of Contents

1. [Features](#features)
2. [Installation](#installation)  
   2.1. [Installation via Roblox Library Model](#installation-via-roblox-library-model)  
   2.2. [Manual Installation (Code Copy)](#manual-installation-code-copy)  
   2.3. [Studio Configuration](#studio-configuration)
3. [Core Concepts](#core-concepts)  
   3.1. [Player Profiles](#player-profiles)  
   3.2. [Global Objects](#global-objects)  
   3.3. [Path Notation](#path-notation)  
   3.4. [Auto‑Save](#auto‑save)  
   3.5. [Validators](#validators)  
   3.6. [Rate Limit](#rate-limit)  
   3.7. [Asynchronous Saving](#asynchronous-saving)
4. [Server API](#server-api)  
   4.1. [Global Functions](#global-functions)  
   4.2. [Object Methods](#object-methods)  
       - [`:get(path)`](#getpath)  
       - [`:set(path, value)`](#setpath-value)  
       - [`:update(changes)`](#updatechanges)  
       - [`:increment(path, amount)`](#incrementpath-amount)  
       - [`:addToArray(path, value)`](#addtoarraypath-value)  
       - [`:addToSet(path, value)`](#addtosetpath-value)  
       - [`:removeFromArray(path, predicate)`](#removefromarraypath-predicate)  
       - [`:save()`](#save)  
       - [`:setAutoSave(enabled)`](#setautosaveenabled)
5. [Client API](#client-api)  
   5.1. [Data Access Functions](#data-access-functions)  
   5.2. [Subscribing to Changes](#subscribing-to-changes)  
   5.3. [Sending Requests](#sending-requests)
6. [Usage Examples](#usage-examples)  
   6.1. [Basic Player Profile](#basic-player-profile)  
   6.2. [Inventory and Quests](#inventory-and-quests)  
   6.3. [Global Admin List](#global-admin-list)  
   6.4. [Validation and Protection](#validation-and-protection)  
   6.5. [Working with Arrays and Sets](#working-with-arrays-and-sets)
7. [Security and Performance](#security-and-performance)
8. [Frequently Asked Questions (FAQ)](#frequently-asked-questions-faq)
9. [Contributing](#contributing)
10. [Conclusion](#conclusion)

---

## Features

- **Automatic Loading and Saving** – player data loads on first access and saves on exit or change.
- **Global Data** – server‑wide objects (settings, leaderboards, lists).
- **Dot Notation** – convenient access to nested fields: `"stats.gold"`, `"inventory.items.2.name"`.
- **Flexible Auto‑Save** – can be enabled or disabled per object.
- **Validators** – register functions that check values before writing (e.g., preventing negative gold).
- **Rate Limit** – protection against spam: no more than 10 requests per second per action type from a single client.
- **Asynchronous Saving** – save operations are queued, not blocking the server.
- **Client Synchronization** – subscribe to changes and instantly update UI.
- **Security** – all data changes occur only on the server; the client only sends requests.

---

## Installation

### Installation via Roblox Library Model

The easiest way to install DataVault Pro is to use the ready‑made model from the Roblox library.

1. Go to the model link: **https://create.roblox.com/dashboard/creations/store/139972737359660/configure**
2. On the model page, click the **Get** button.
3. Open your project in Roblox Studio.
4. Open the **Toolbox** (View → Toolbox).
5. In the Toolbox, switch to the **Inventory** tab and select **My Models**.
6. Find the **DataVault Pro** model and click it once – it will appear in Workspace.
7. Move the module to the correct location:
   - In Explorer, locate the model in Workspace.
   - Expand it – inside you'll find a Folder named **DefaultVault Pro** containing a ModuleScript named **LibrarySettings**.
   - Drag the **DefaultVault Pro** folder into **ReplicatedStorage**.
8. Delete the empty model from Workspace.

The module is now installed at `ReplicatedStorage.DefaultVault Pro.LibrarySettings`.

### Manual Installation (Code Copy)

If you prefer to install manually:

1. Copy the full module code from the repository.
2. In Roblox Studio, create a **Folder** inside **ReplicatedStorage** and name it **DefaultVault Pro**.
3. Inside that folder, create a new **ModuleScript** and name it **LibrarySettings**.
4. Paste the copied code into this ModuleScript.

### Studio Configuration

To work with DataStore in Studio, you must enable access:

- Go to **Game Settings** (Home → Settings).
- Navigate to the **Security** section.
- Enable **Enable Studio Access to DataStore**.

> ⚠️ **Important!** Without this, data will not save during testing.

On first run, the framework will automatically create three RemoteEvents in `ReplicatedStorage`:
- `DataVaultRequest`
- `DataVaultUpdate`
- `DataVaultError`

⚠️ **Do not delete or rename these events** – they are required for client‑server communication.

---

## Core Concepts

### Player Profiles

A player profile is an object containing all data for a specific user. The DataStore key is `"Profile_" .. UserId`. The profile loads on first access via `getProfile` and automatically synchronizes with the client.

### Global Objects

Global objects are for server‑wide data (settings, admin lists, leaderboards). DataStore key: `"Global_" .. name`. Global objects **do not sync with clients** to prevent information leaks.

### Path Notation

Dot notation is used to access nested fields. Examples:
- `"stats.gold"` – access the `gold` field in the `stats` table.
- `"inventory.items.2.name"` – access the `name` field of the third element (index 2) in the `items` array.
- `"quests.daily.completed"` – access the `completed` field in the `daily` table within `quests`.

Numeric array indices are supported: `"actions.3"` – the fourth element of the `actions` array.

### Auto‑Save

Each object has an `autoSave` flag:
- `true` (default) – any change (via `set`, `increment`, `addToArray`, etc.) immediately queues the object for saving.
- `false` – the object is marked as "dirty" and saves only on `:save()` call or game shutdown (for profiles – on player exit). Useful for batch operations.

### Validators

Validators are server‑side functions that check new values before writing. They register for specific paths and trigger on every change attempt (both server‑side and via client requests).

Validator signature:

    function(player, oldValue, newValue) → (ok, newValueOrError)

- `player` – player object (for profiles; for globals may be `nil`).
- `oldValue` – current value.
- `newValue` – proposed new value.
- Returns:
  - `true, newValue` – if validation passes (value may be modified).
  - `false, errorMessage` – if value is invalid; client receives error message.

> **Validators are essential for anti‑cheat protection** (e.g., preventing negative gold, capping maximum level).

### Rate Limit

To prevent spam and abuse, a rate limit is enforced:
- No more than 10 requests per second per **action type** (`set`, `increment`, `addToArray`, etc.) from a single client.
- Tracked by key `UserId_action`.
- Exceeding the limit rejects the request and sends an error to the client via `DataVaultError`.

### Asynchronous Saving

All save operations (`:save()` or auto‑save) execute asynchronously:
- Objects are placed in a `saveQueue`.
- A background thread processes the queue sequentially, saving one object at a time with pauses.
- This ensures the server never blocks during DataStore writes and reduces conflict probability.

---

## Server API

All server functions are available only in server‑side scripts (e.g., `ServerScriptService`).  
To use the module, require it at the top of your script:

    local DataVault = require(game.ReplicatedStorage["DefaultVault Pro"].LibrarySettings)

### Global Functions

#### `DataVault.getProfile(player, defaultData, autoSave)`

Creates or returns a player profile. If the profile already exists, returns the existing object.

**Parameters:**
- `player` (Player) – player object.
- `defaultData` (table) – default data if the player has no save yet.
- `autoSave` (boolean, optional) – enable auto‑save. Default `true`.

**Returns:** `Profile` object.

**Example:**

    local DataVault = require(game.ReplicatedStorage["DefaultVault Pro"].LibrarySettings)

    game.Players.PlayerAdded:Connect(function(player)
        local profile = DataVault.getProfile(player, { gold = 0, level = 1 }, true)
        print("Profile loaded for", player.Name)
    end)

#### `DataVault.getGlobal(name, defaultData, autoSave)`

Creates or returns a global object. If an object with this name already exists, returns it.

**Parameters:**
- `name` (string) – unique global object name.
- `defaultData` (table) – default data if the object doesn't exist.
- `autoSave` (boolean, optional) – enable auto‑save. Default `true`.

**Returns:** `GlobalObject`.

**Example:**

    local settings = DataVault.getGlobal("GameSettings", { volume = 50, difficulty = "normal" }, true)

#### `DataVault.registerValidator(path, validator)`

Registers a validator for the specified path. The validator triggers on any attempt to change the value at this path.

**Parameters:**
- `path` (string) – field path, e.g., `"stats.gold"`.
- `validator` (function) – validator function with the signature described above.

**Example:**

    DataVault.registerValidator("stats.gold", function(player, old, new)
        if new < 0 then
            return false, "Gold cannot be negative"
        end
        if new > 10000 then
            return false, "Maximum gold is 10000"
        end
        return true, new
    end)

#### `DataVault.requestSave()`

Forces saving of all "dirty" objects (those with `autoSave = false` that have been modified). Automatically called on server shutdown.

**Example:**

    -- After batch updates
    DataVault.requestSave()

### Object Methods (Profile and GlobalObject)

All methods below are available for both `Profile` and `GlobalObject` objects.

#### `:get(path)`

Returns the value at the specified path. If the path doesn't exist, returns `nil`.

**Parameters:**
- `path` (string) – field path.

**Returns:** value at path or `nil`.

**Examples:**

    local gold = profile:get("stats.gold")
    local itemName = profile:get("inventory.items.2.name")

#### `:set(path, value)`

Sets the value at the specified path. Intermediate tables are created automatically if missing. If a validator is registered for this path, it is called before writing; if validation fails, the value won't change.

**Parameters:**
- `path` (string) – field path.
- `value` (any) – new value.

**Examples:**

    profile:set("stats.gold", 500)
    profile:set("inventory.items.3", { id = 5, name = "Sword" })

#### `:update(changes)`

Applies multiple changes at once. Useful for atomic updates.

**Parameters:**
- `changes` (table) – table of the form `{ [path] = value, ... }`.

**Example:**

    profile:update({
        ["stats.gold"] = 1000,
        ["stats.level"] = 5,
        ["inventory.items.1.name"] = "New Sword"
    })

#### `:increment(path, amount)`

Increments a numeric value at the specified path by the given amount. If the value doesn't exist or isn't a number, it initializes to 0 and then increments.

**Parameters:**
- `path` (string) – field path.
- `amount` (number) – increment amount (can be negative for decrement).

**Examples:**

    profile:increment("stats.gold", 50)   -- add 50 gold
    profile:increment("stats.gold", -10)  -- remove 10 gold

#### `:addToArray(path, value)`

Adds an element to an array at the specified path. If no array exists, it's created. Duplicates are allowed.

**Parameters:**
- `path` (string) – path to array.
- `value` (any) – value to add.

**Example:**

    profile:addToArray("inventory.items", { id = 3, name = "Potion" })

#### `:addToSet(path, value)`

Adds an element to an array only if it doesn't already exist (strict equality `==` check). Works correctly for simple types (numbers, strings, booleans). For tables, comparison is by reference, so table duplicates may still be added; use this method only for simple values or ensure table uniqueness.

**Parameters:**
- `path` (string) – path to array.
- `value` (any) – value to add.

**Example:**

    profile:addToSet("achievements", "win_1")  -- adds
    profile:addToSet("achievements", "win_1")  -- ignored

#### `:removeFromArray(path, predicate)`

Removes from the array all elements for which the `predicate` function returns `true`.

**Parameters:**
- `path` (string) – path to array.
- `predicate` (function) – function of form `function(item) → boolean`, returning `true` for items to remove.

**Examples:**

    -- Remove item with id = 1
    profile:removeFromArray("inventory.items", function(item)
        return item.id == 1
    end)

    -- Remove all potions
    profile:removeFromArray("inventory.items", function(item)
        return item.type == "potion"
    end)

#### `:save()`

Forces saving the object to DataStore, even if auto‑save is disabled. The object is queued and saved asynchronously.

**Example:**

    if profile.dirty then
        profile:save()
    end

#### `:setAutoSave(enabled)`

Enables or disables auto‑save for this object.

**Parameters:**
- `enabled` (boolean) – `true` to enable, `false` to disable.

**Example:**

    profile:setAutoSave(false)   -- disable for batch operations
    -- perform many changes
    profile:save()               -- save manually
    profile:setAutoSave(true)    -- re-enable

---

## Client API

Client functions are available in any `LocalScript` (e.g., `StarterPlayerScripts`, `StarterGui`). They allow data retrieval, subscription to changes, and sending requests to the server.

Require the module on the client as well:

    local DataVault = require(game.ReplicatedStorage["DefaultVault Pro"].LibrarySettings)

### Data Access Functions

#### `DataVault.getData()`

Returns a complete copy of the current profile data cached on the client. Useful for debugging or when all data is needed at once.

**Returns:** table – full profile data.

**Example:**

    local allData = DataVault.getData()
    print("Gold:", allData.stats.gold)

#### `DataVault.getValue(path)`

Returns the value at the specified path from the local cache. Faster than `getData()` when only one field is needed.

**Parameters:**
- `path` (string) – field path.

**Returns:** value at path or `nil` if path doesn't exist.

**Example:**

    local gold = DataVault.getValue("stats.gold")
    print("Current gold:", gold)

### Subscribing to Changes

#### `DataVault.subscribe(path, callback)`

Subscribes to changes at the specified path. On every data update from the server, `callback(newValue, oldValue)` is called. If data is already loaded, the callback triggers immediately with `newValue` and `oldValue = nil`.

**Parameters:**
- `path` (string) – path to watch.
- `callback` (function) – function of form `function(newValue, oldValue)`.

**Example:**

    DataVault.subscribe("stats.gold", function(newGold, oldGold)
        print("Gold changed:", oldGold, "→", newGold)
        -- Update UI
    end)

### Sending Requests

All functions send requests to the server via the `DataVaultRequest` RemoteEvent. The server processes the request, applies changes (respecting validators and rate limit), and sends updates via `DataVaultUpdate`.

#### `DataVault.requestSet(path, value)`

Request to set a value at the specified path.

**Parameters:**
- `path` (string) – path.
- `value` (any) – new value.

**Example:**

    DataVault.requestSet("stats.gold", 500)

#### `DataVault.requestIncrement(path, amount)`

Request to increment a numeric value.

**Parameters:**
- `path` (string) – path.
- `amount` (number) – increment amount.

**Example:**

    DataVault.requestIncrement("stats.gold", 10)

#### `DataVault.requestAddToArray(path, value)`

Request to add an element to an array.

**Parameters:**
- `path` (string) – path to array.
- `value` (any) – value to add.

**Example:**

    DataVault.requestAddToArray("inventory.items", { id = 3, name = "Potion" })

#### `DataVault.requestAddToSet(path, value)`

Request to add an element to a set (no duplicates). On the server, this uses `addToSet`.

**Parameters:**
- `path` (string) – path to array.
- `value` (any) – value to add.

**Example:**

    DataVault.requestAddToSet("achievements", "win_1")

#### `DataVault.requestRemoveFromArray(path, value)`

Request to remove an element from an array. On the server, comparison is by value `==` (for simple types). For conditional removal, use the server-side `:removeFromArray` method.

**Parameters:**
- `path` (string) – path to array.
- `value` (any) – value to remove.

**Example:**

    DataVault.requestRemoveFromArray("inventory.items", { name = "Potion" })

### Error Handling

Clients receive errors from the server via the `DataVaultError` RemoteEvent.

    game.ReplicatedStorage.DataVaultError.OnClientEvent:Connect(function(message)
        warn("DataVault error:", message)
    end)

---

## Usage Examples

### Basic Player Profile

**Server** (`ServerScriptService`):

    local DataVault = require(game.ReplicatedStorage["DefaultVault Pro"].LibrarySettings)

    game.Players.PlayerAdded:Connect(function(player)
        local profile = DataVault.getProfile(player, { gold = 100, level = 1 }, true)
        print(player.Name, "gold:", profile:get("gold"))
    end)

**Client** (`StarterPlayerScripts`):

    local DataVault = require(game.ReplicatedStorage["DefaultVault Pro"].LibrarySettings)

    DataVault.subscribe("gold", function(newGold)
        print("Your gold:", newGold)
    end)

    -- Pressing E adds 5 gold
    game:GetService("UserInputService").InputBegan:Connect(function(input)
        if input.KeyCode == Enum.KeyCode.E then
            DataVault.requestIncrement("gold", 5)
        end
    end)

### Inventory and Quests

**Server:**

    game.Players.PlayerAdded:Connect(function(player)
        local default = {
            inventory = { items = {}, sword = { damage = 10 } },
            quests = {}
        }
        local profile = DataVault.getProfile(player, default, true)

        -- Give starter sword if inventory empty
        if #profile:get("inventory.items") == 0 then
            profile:addToArray("inventory.items", { name = "Sword", id = 1, type = "weapon" })
        end

        -- Create first quest if missing
        if not profile:get("quests.first") then
            profile:set("quests.first", { name = "Kill 10 monsters", progress = 0 })
        end
    end)

**Client:**

    DataVault.subscribe("inventory.items", function(items)
        print("Items in inventory:", #items)
    end)

    -- Use potion (remove by name)
    DataVault.requestRemoveFromArray("inventory.items", { name = "Potion" })

### Global Admin List

**Server** (e.g., initialization script):

    local admins = DataVault.getGlobal("Admins", { list = {} }, true)

    -- Add admin (e.g., from config)
    admins:addToSet("list", "KrasilLito")

    game.Players.PlayerAdded:Connect(function(player)
        if table.find(admins:get("list") or {}, player.Name) then
            print(player.Name, "is an admin")
            -- Grant admin privileges
        end
    end)

### Validation and Protection

**Server:**

    DataVault.registerValidator("stats.gold", function(player, old, new)
        if type(new) ~= "number" then
            return false, "Value must be a number"
        end
        if new < 0 then
            return false, "Gold cannot be negative"
        end
        if new > 10000 then
            return false, "Maximum gold is 10000"
        end
        return true, new
    end)

    DataVault.registerValidator("stats.level", function(player, old, new)
        if new > 100 then
            return false, "Maximum level is 100"
        end
        return true, new
    end)

### Working with Arrays and Sets

**Server:**

    -- Unique achievements (Set)
    profile:addToSet("achievements", "win_1")  -- adds
    profile:addToSet("achievements", "win_1")  -- ignored

    -- Remove all potions from inventory
    profile:removeFromArray("inventory.items", function(item)
        return item.type == "potion"
    end)

    -- Remove item with specific id
    profile:removeFromArray("inventory.items", function(item)
        return item.id == 3
    end)

---

## Security and Performance

- **All changes happen on the server** – the client only sends requests, preventing direct data manipulation.
- **Rate limit** restricts request frequency from a single client, preventing DoS attacks and spam.
- **Validators** give full control over what values can be written, critical for anti‑cheat and error prevention.
- **Asynchronous saving** doesn't block the main thread, improving server responsiveness.
- **Weak references** (`__mode = "k"` for the profile table) allow the garbage collector to automatically remove profiles of disconnected players, saving memory.
- **Minimal overhead** – all operations are optimized, using simple algorithms and data structures.

---

## Frequently Asked Questions (FAQ)

**Q: Why isn't data saving when restarting the server in Studio?**  
**A:** Check that DataStore access is enabled: **Game Settings → Security → Enable Studio Access to DataStore**. Also ensure you have an active internet connection.

**Q: How do I add uniqueness for tables in an array?**  
**A:** The `addToSet` method compares by reference, so it doesn't work for tables. Use a dictionary (where the key is a unique ID) or manually check before adding via `:get()` and `:set()`.

**Q: Can I disable auto‑save for a specific object?**  
**A:** Yes. Pass `false` as the third argument to `getProfile`/`getGlobal`, or call the `:setAutoSave(false)` method on an existing object.

**Q: How do I protect data from client‑side cheating?**  
**A:** Always use validators for critical fields, configure rate limits, and never perform data changes directly on the client. DataVault Pro is designed so all changes go through the server.

**Q: What happens if a client exceeds the rate limit?**  
**A:** The client receives an error message via `DataVaultError`, and the request is ignored. This protects the server from excessive load.

**Q: How do I get notified of successful saving?**  
**A:** The framework doesn't send success notifications as saving is asynchronous. You can rely on data being saved (on player exit or `requestSave`). For critical cases, implement your own confirmation system using separate RemoteEvents.

**Q: Does the framework support automatic data migration?**  
**A:** No, automatic migration isn't built‑in. You can implement it manually by checking data structure after loading and updating as needed.

---

## Contributing

We welcome community contributions! To report bugs, suggest improvements, or add new features, follow these steps:

1. **Fork** the repository on GitHub.
2. **Clone** your fork locally:

       git clone https://github.com/YOUR_USERNAME/DataVaultPro.git
       cd DataVaultPro

3. **Create a new branch** for your changes:

       git checkout -b feature/feature-name

4. Make changes to the code and add comments where necessary.
5. **Commit** changes with a clear message:

       git add .
       git commit -m "Added feature: ..."

6. **Push** the branch to your fork:

       git push origin feature/feature-name

7. Open a **Pull Request** on GitHub from your branch to the main repository, explaining your changes in detail.

Please follow the project's coding style and add tests if possible.

---

## Conclusion

**DataVault Pro** provides Roblox developers with a powerful, secure, and convenient tool for data management. With its thoughtful architecture, flexible configuration, and comprehensive protection, it's suitable for projects of any scale – from small games to large multiplayer worlds.

If you have questions, found a bug, or want to suggest an improvement, create an **issue** in the [project repository](https://github.com/KrasilLito/DataVaultPro/issues). We appreciate your feedback!

Happy developing!