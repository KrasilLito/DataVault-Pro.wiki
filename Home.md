# DataVault Pro – Documentation

**DataVault Pro** is a professional data management module for Roblox. It provides reliable, secure, and high‑performance DataStore integration with automatic profile loading, client synchronization, validation, and anti‑abuse features.

**Module location:** `ReplicatedStorage → DefaultVault Pro → LibrarySettings`  
**Author:** [KrasilLito](https://github.com/KrasilLito)

---

## 🌐 Language

| 🇬🇧 English | 🇷🇺 Русский |
|-------------|------------|
| [ENG-Home](ENG-Home) | [RU-Home](RU-Home) |

---

## 🚀 Quick Start

1.  **Install** – Get the model from [Roblox Library](https://create.roblox.com/store/asset/139972737359660/DataVault-Pro) or copy code into `ReplicatedStorage.DefaultVault Pro.LibrarySettings`.
2.  **Enable DataStore** – `Game Settings → Security → Enable Studio Access to DataStore`.
3.  **Require module** –
    `local DataVault = require(game.ReplicatedStorage["DefaultVault Pro"].LibrarySettings)`
4.  **Create profile** –
    `local profile = DataVault.getProfile(player, { gold = 0 }, true)`
5.  **Subscribe on client** –
    `DataVault.subscribe("gold", function(new) print("Gold:", new) end)`

[Full installation guide →](Installation)

---

## 📌 Important Links

- [GitHub Repository](https://github.com/KrasilLito/DataFramework)
- [MIT License](License)
- [Report an Issue](https://github.com/KrasilLito/DataFramework/issues)
- [Changelog](Changelog)

---

© 2026 DataVault Pro – Documentation by KrasilLito (MIT License)