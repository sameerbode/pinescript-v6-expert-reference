# Pine Script v6 Expert Reference & Toolkit

> **Complete senior engineer reference for TradingView Pine Script v6** — syntax, patterns, templates, and production-ready examples.

## 📚 Contents

| File | Description |
|------|-------------|
| [`PINESCRIPT_V6_EXPERT_REFERENCE.md`](PINESCRIPT_V6_EXPERT_REFERENCE.md) | **Main reference** — 18 sections covering all v6 syntax, patterns, migration, and templates |
| [`PineScript_v6_Complete_Reference.md`](PineScript_v6_Complete_Reference.md) | Extended reference with additional explanations |
| [`examples/PineScript_v6_Examples.pine`](examples/PineScript_v6_Examples.pine) | 9 practical examples: MTF analyzer, advanced strategy, library, tiles, anti-repainting, collections, methods, trading system |
| [`examples/PineScript_v6_Migration_Checklist.md`](examples/PineScript_v6_Migration_Checklist.md) | v5→v6 breaking changes table + step-by-step migration guide |
| [`examples/PineScript_v6_Quick_Reference.md`](examples/PineScript_v6_Quick_Reference.md) | One-page syntax cheatsheet for daily coding |

## 🚀 Quick Start

### For New Projects
1. Copy the **trading system template** from the expert reference (Appendix)
2. Or start with **Example 9** (`examples/PineScript_v6_Examples.pine`) — complete strategy with trend filter, ATR entries, risk sizing, trailing stops, pyramiding

### For Migration
Use [`examples/PineScript_v6_Migration_Checklist.md`](examples/PineScript_v6_Migration_Checklist.md) — 18 breaking changes with before/after code.

### For Daily Coding
Keep [`examples/PineScript_v6_Quick_Reference.md`](examples/PineScript_v6_Quick_Reference.md) open — search (Ctrl+F) for any syntax.

## 🎯 Key v6 Senior Patterns Included

- **State Machines** with enums for clean strategy logic
- **Multi-Timeframe** analysis with dynamic requests (v6 default!)
- **Dynamic S/R** with pivot detection and line management
- **Trade Management** using UDTs with methods (`trade.pnl(close)`)
- **Session-Based** logic (Asia/London/NY) with type-safe enums
- **Anti-Repainting** — 5 proven patterns
- **Tiles** (v6 new) for off-chart dashboards
- **Custom Methods** for UDTs and built-in types

## 📖 Reference Structure (Expert File)

```
1. Script Architecture
2. Execution Model & Time Series
3. Type System Deep Dive
4. Variables & Memory Management
5. Control Structures (v6 loop changes!)
6. Functions & Methods
7. UDTs & Objects
8. Enums & Type Safety
9. Collections: Arrays, Matrices, Maps
10. Visual System: Plots, Drawings, Tables, Tiles
11. Multi-Timeframe & Dynamic Requests
12. Strategies & Backtesting
13. Anti-Repainting Patterns
14. Libraries & Modularity
15. Migration: v5 → v6 Breaking Changes
16. Performance Optimization
17. Senior Patterns & Templates (6 production patterns)
18. Quick Syntax Reference
Appendix: Complete Trading System Template
```

## 🔗 Official Resources

- [Pine Script v6 User Manual](https://www.tradingview.com/pine-script-docs/)
- [Pine Script v6 Reference](https://www.tradingview.com/pine-script-reference/v6/)
- [Migration Guide](https://www.tradingview.com/pine-script-docs/migration-guides/to-pine-version-6/)
- [Release Notes](https://www.tradingview.com/pine-script-docs/release-notes/)

## 💡 Usage with AI Assistants

Feed the expert reference to any AI (Claude, GPT, etc.) for instant Pine Script v6 expertise:

> "Use the Pine Script v6 expert reference in this repo to build a [your idea]"

---

*Based on Pine Script v6 User Manual (2024-2026)*