# <img src="https://img.icons8.com/fluency/48/000000/database.png" width="40" height="40" align="center"> DataVault Pro – Official Documentation

**DataVault Pro** is a professional data management module for Roblox that provides a reliable, secure, and high‑performance solution for working with DataStore. It automates profile loading and saving, client synchronization, data validation, and protection against abuse.

> **Module location:** `ReplicatedStorage → DefaultVault Pro → LibrarySettings`  
> **Author:** [KrasilLito](https://github.com/KrasilLito)

---

## 🌐 Language

| [🇬🇧 English](ENG-Home) | [🇷🇺 Русский](RU-Home) |
|--------------------------|------------------------|

---

## 📚 Quick Navigation

<div align="center">

| ⚡ **Getting Started** | 🔧 **Core Concepts** | 📖 **API Reference** |
|------------------------|----------------------|----------------------|
| [Installation](Installation) <br> [First Steps](First-Steps) <br> [Basic Example](Basic-Example) | [Player Profiles](Player-Profiles) <br> [Global Objects](Global-Objects) <br> [Path Notation](Path-Notation) <br> [Validators](Validators) | [Server API](Server-API) <br> [Client API](Client-API) <br> [Object Methods](Object-Methods) |

| 💡 **Examples** | 🛡️ **Security** | ❓ **Help** |
|------------------|-------------------|-------------|
| [Inventory System](Inventory-Example) <br> [Admin List](Admin-Example) <br> [Data Validation](Validation-Example) | [Rate Limiting](Rate-Limit) <br> [Anti-Cheat](Anti-Cheat) <br> [Best Practices](Best-Practices) | [FAQ](FAQ) <br> [Troubleshooting](Troubleshooting) <br> [Support](Support) |

</div>

---

## 🚀 Quick Start

### 1️⃣ Install the module
- Get the model from [Roblox Library](LINK) or manually copy the code into `ReplicatedStorage.DefaultVault Pro.LibrarySettings`.

### 2️⃣ Enable DataStore access
- Go to **Game Settings → Security → Enable Studio Access to DataStore**.

### 3️⃣ Require the module
    local DataVault = require(game.ReplicatedStorage["DefaultVault Pro"].LibrarySettings)

### 4️⃣ Create a player profile
    game.Players.PlayerAdded:Connect(function(player)
        local profile = DataVault.getProfile(player, { gold = 0, level = 1 }, true)
        print("Profile loaded for", player.Name)
    end)

### 5️⃣ Subscribe to changes on the client
    local DataVault = require(game.ReplicatedStorage["DefaultVault Pro"].LibrarySettings)
    DataVault.subscribe("gold", function(newGold)
        print("Your gold:", newGold)
    end)

👉 [**Full installation guide →**](Installation)

---

## 📌 Important Links

- [GitHub Repository](https://github.com/KrasilLito/DataVaultPro)
- [MIT License](License)
- [Report an Issue](https://github.com/KrasilLito/DataVaultPro/issues)
- [Changelog](Changelog)

---

## 👤 About the Author

Created with ❤️ by **KrasilLito**.  
If you find this library useful, consider starring the repository or contributing!

---

<div align="center">
<sub>© 2025 DataVault Pro. Documentation licensed under MIT.</sub>
</div>