# LootTable Lite — Free Browser Loot-Table, Gacha Pity & Monte Carlo Simulator

**▶ Try the free live demo:** https://junwen0521.github.io/loottable-lite/

**🛒 Get LootTable Pro ($7.99):** https://wuyoung.gumroad.com/l/loottable-pro

[![LootTable Pro Demo](demo.gif)](https://junwen0521.github.io/loottable-lite/)

**LootTable Lite** is a free, single-file browser tool for designing **weighted drop tables** and **gacha pity rules**, then verifying them with a **10,000-roll Monte Carlo simulation**. Everything runs **locally in your browser** — no install, no account, no uploads.

## What you can do in the free demo

- Edit **1 drop table** with item weights, live normalized drop chances, quantity ranges and nested sub-tables
- Start from built-in game presets such as **ARPG Boss Drop**, **Roguelike Relic Chest**, **Gacha Banner (Soft 74 / Hard 90)** and **Survival Scavenge Crate**
- Configure **soft pity** (weight ramp after a set number of rolls) and **hard pity** (guaranteed drop at a cap roll), with a reset-on-hit option
- Run **up to 10,000 Monte Carlo rolls** and see observed drop rates, rarity shares, pity trigger counts and the **Table Opens-to-Target (P50 / P90 / P99)** pity curve (1 iteration = 1 table open of defaultRollCount draws)
- Test single rolls and 10-roll bursts with a live pity counter
- Export the table as **Unity LootTablePro JSON**

## Lite vs. LootTable Pro

| Feature | Lite (free) | LootTable Pro |
| --- | --- | --- |
| Weighted drop-table & pity editing in the browser | ✅ (1 table) | ✅ (multi-table) |
| Monte Carlo simulation | ✅ up to 10,000 rolls | ✅ up to 100,000 rolls |
| Table Opens-to-Target pity curve (P50 / P90 / P99) & live roll testing | ✅ | ✅ |
| Unity LootTablePro JSON export | ✅ | ✅ |
| CSV, C# ScriptableObject and Godot 4 exports | ❌ | ✅ |
| 100% offline HTML5 Pro Studio | ❌ | ✅ |
| Unity 2022.3 LTS+ / Unity 6 C# runtime (deterministic seeded PRNG, ScriptableObject loot tables, pity state save/load) | ❌ | ✅ |
| Unity Editor *Probability Studio* window and LootTableAsset Inspector with Roll x1 / Roll x10 | ❌ | ✅ |

**[Get LootTable Pro on Gumroad — $7.99](https://wuyoung.gumroad.com/l/loottable-pro)**

LootTable Pro is also coming to the **Unity Asset Store**.

## Links

- Live demo: https://junwen0521.github.io/loottable-lite/
- LootTable Pro on Gumroad: https://wuyoung.gumroad.com/l/loottable-pro
- Unity Asset Store: coming soon
- Author: Zhang Jun Wen — https://junwen0521.itch.io/

## Keywords

Unity loot table, drop table, gacha pity, soft pity, hard pity, Monte Carlo simulation, probability simulator, RPG, roguelike, indie game development
