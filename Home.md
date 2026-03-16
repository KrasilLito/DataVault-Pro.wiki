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

## 📚 Quick Navigation

| ⚡ Getting Started | 🔧 Core Concepts | 📖 API Reference |
|--------------------|-------------------|-------------------|
| [Installation](Installation) • [First Steps](First-Steps) • [Basic Example](Basic-Example) | [Player Profiles](Player-Profiles) • [Global Objects](Global-Objects) • [Path Notation](Path-Notation) • [Validators](Validators) | [Server API](Server-API) • [Client API](Client-API) • [Object Methods](Object-Methods) |

| 💡 Examples | 🛡️ Security | ❓ Help |
|--------------|--------------|---------|
| [Inventory System](Inventory-Example) • [Admin List](Admin-Example) • [Data Validation](Validation-Example) | [Rate Limiting](Rate-Limit) • [Anti-Cheat](Anti-Cheat) • [Best Practices](Best-Practices) | [FAQ](FAQ) • [Troubleshooting](Troubleshooting) • [Support](Support) |

---

## 🚀 Quick Start

1. **Install** – Get the model from [Roblox Library](LINK) or copy code into `ReplicatedStorage.DefaultVault Pro.LibrarySettings`.  
2. **Enable DataStore** – `Game Settings → Security → Enable Studio Access to DataStore`.  
3. **Require module** –  
   `local DataVault = require(game.ReplicatedStorage["DefaultVault Pro"].LibrarySettings)`  
4. **Create profile** –  
   `local profile = DataVault.getProfile(player, { gold = 0 }, true)`  
5. **Subscribe on client** –  
   `DataVault.subscribe("gold", function(new) print("Gold:", new) end)`

[Full installation guide →](Installation)

---

## 📌 Important Links

- [GitHub Repository](https://github.com/KrasilLito/DataVaultPro)
- [MIT License](License)
- [Report an Issue](https://github.com/KrasilLito/DataVaultPro/issues)
- [Changelog](Changelog)

---

© 2025 DataVault Pro – Documentation by KrasilLito (MIT License)