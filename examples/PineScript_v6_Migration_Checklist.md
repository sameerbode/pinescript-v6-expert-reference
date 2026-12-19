# Pine Script v5 → v6 Migration Checklist

## 🔴 Breaking Changes (Must Fix)

### 1. Boolean Logic
| v5 Code | v6 Fix |
|---------|--------|
| `if bar_index` | `if bool(bar_index)` |
| `if volume` | `if bool(volume)` |
| `bool b = na` | `bool b = false` |
| `na(myBool)` | `not myBool` (bool cannot be na) |
| `nz(myBool)` | `myBool` (returns false if was na) |
| `fixnan(myBool)` | `myBool` |

### 2. Logical Operators (Lazy Evaluation)
```pine
// v5: Both sides evaluated
condition1 and condition2

// v6: Short-circuit (condition2 NOT evaluated if condition1 is false)
// This can CHANGE behavior if condition2 has side effects!
// Fix: Move side effects out of condition
```

### 3. Dynamic Requests (Automatic in v6)
```pine
// v5: Required explicit enable
indicator("Name", dynamic_requests=true)

// v6: REMOVE this parameter (enabled by default)
// If you need old behavior:
indicator("Name", dynamic_requests=false)
```

### 4. Strategy Changes
```pine
// v5: when parameter
strategy.entry("Long", strategy.long, when=condition)

// v6: REMOVED - use if statement
if condition
    strategy.entry("Long", strategy.long)

// v5: Default margin 0%
// v6: Default margin 100% - ADD explicitly if needed
strategy("Name", margin_long=0, margin_short=0)

// v5: strategy.exit ignores relative params when absolute provided
// v6: Now respects BOTH - review your exit logic
strategy.exit("Exit", "Entry", 
    limit=takeProfit,      // absolute
    profit=2.0,            // relative % - NOW WORKS TOGETHER
    stop=stopLoss,         // absolute
    loss=1.0)              // relative % - NOW WORKS TOGETHER
```

### 5. History Referencing Operator `[]`
```pine
// v5: Allowed on literals
100[1]  // ERROR in v6

// v5: Allowed on UDT fields directly
myUDT.field[1]  // ERROR in v6

// FIX: Assign to variable first
float temp = myUDT.field
float prev = temp[1]
```

### 6. Function Call Arguments
```pine
// v5: Multiple args for same param (last wins)
plot(close, color=color.red, color=color.blue)

// v6: COMPILATION ERROR - use only one
plot(close, color=color.blue)
```

### 7. Plot Offset
```pine
// v5: offset could be series
plot(close, offset=bar_index > 100 ? -10 : 0)

// v6: offset MUST be const/simple int
plot(close, offset=-10)  // const only
```

### 8. NA for Built-in Constants
```pine
// v5: Allowed
plot(close, color=na)

// v6: NOT ALLOWED - use explicit color
plot(close, color=color.blue)
// For conditional: plot(condition ? close : na, color=color.blue)
```

### 9. Timeframe Period Format
```pine
// v5: "D", "W", "M"
// v6: ALWAYS includes multiplier: "1D", "1W", "1M"

string tf = timeframe.period
// v5: tf == "D"
// v6: tf == "1D"  -- UPDATE YOUR COMPARISONS!
if tf == "1D"  // not "D"
```

### 10. Transparency Parameter
```pine
// v5: transp parameter
plot(close, transp=50)

// v6: REMOVED - use color.new()
plot(close, color=color.new(color.blue, 50))
bgcolor(color.new(color.red, 70))
```

### 11. Default Colors Changed
```pine
// Some default color values updated
// Check: color.blue, color.red, color.green, etc. may look different
// Explicitly set colors if exact match needed
```

### 12. For Loop Boundary (Dynamic Evaluation)
```pine
// v5: Boundary evaluated once
for i = 0 to array.size(arr)
    array.push(arr, i)  // Worked in v5

// v6: Boundary re-evaluated EACH iteration - INFINITE LOOP!
// FIX: Cache the boundary
int size = array.size(arr)
for i = 0 to size
    array.push(arr, i)
```

### 13. Array Negative Indices (New Feature - but watch for logic)
```pine
// v6: Negative indices now work
arr.get(-1)  // Last element
arr.get(-2)  // Second to last

// If you had bounds checking that assumed negative = error, update it
```

### 14. Const Variable Detection
```pine
// v5: Some mutable vars incorrectly marked const
// v6: Fixed - may cause "cannot assign to const" errors
// Fix: Remove const keyword or make truly constant
```

---

## 🟡 Behavioral Changes (Review & Test)

### 1. Division of Const Ints
```pine
// v5: 5 / 2 = 2 (int division)
// v6: 5 / 2 = 2.5 (float result)
// Fix: Use int() if needed: int(5 / 2)
```

### 2. Strategy Trade Limit (9000)
```pine
// v5: Error when exceeded
// v6: Trims oldest orders automatically
// Review: Your trade analysis may show fewer trades
```

### 3. Request Security Gaps
```pine
// Default gaps behavior may differ
// Explicitly set: gaps=barmerge.gaps_off (or _on)
```

---

## 🟢 New Features to Leverage

### 1. Dynamic Requests by Default
```pine
// Now works without dynamic_requests=true
for sym in symbols
    request.security(sym, "1D", close)  // In loops!
```

### 2. Methods (Dot Notation)
```pine
// Instead of array.get(arr, 0)
arr.get(0)

// Instead of array.push(arr, val)
arr.push(val)

// Custom methods for UDTs
myObject.myMethod()
```

### 3. Enums for Type Safety
```pine
enum Signal { BUY, SELL, HOLD }
Signal current = Signal.HOLD
// Compile-time checking!
```

### 4. Tiles (Off-Chart Visuals)
```pine
tile.chart myChart = tile.chart("Title", "Desc")
tile.table myTable = tile.table("Stats", "Desc", headers=[...])
```

### 5. Chart Points for Drawings
```pine
chart.point p1 = chart.point.now(high)
chart.point p2 = chart.point.from_index(bar_index - 10, low[10])
line.new(p1, p2)
```

### 6. Improved Line Wrapping
```pine
// Any indentation in parentheses/brackets
plot(
    series = close,
    title = "Close",
    color = color.blue
)
```

### 7. Input Alignment
```pine
// Automatic alignment for inline inputs
input.int(14, "Length", inline="grp", group="Main")
input.color(color.blue, "", inline="grp", group="Main")
```

---

## 📋 Migration Steps

### Step 1: Auto-Convert
1. Open script in Pine Editor
2. Click **"Manage script"** → **"Convert code to v6"**
3. Save as new version

### Step 2: Fix Compilation Errors
Run through this checklist in order:
1. Boolean casts (`bool()`)
2. Boolean na handling
3. `when` parameter removal
4. `[]` on literals/UDT fields
5. Duplicate function arguments
6. `offset` parameter
7. `transp` parameter
8. `timeframe.period` comparisons
9. Loop boundary caching
10. Const variable issues

### Step 3: Test Behavior
- [ ] Run on historical data
- [ ] Check realtime behavior
- [ ] Verify strategy results match (if strategy)
- [ ] Test alerts
- [ ] Check multi-timeframe requests

### Step 4: Optimize (Optional)
- [ ] Add methods for cleaner code
- [ ] Use enums for type safety
- [ ] Add tiles for dashboards
- [ ] Use chart.points for drawings
- [ ] Leverage dynamic requests in loops

---

## 🔍 Common Error Messages & Fixes

| Error | Cause | Fix |
|-------|-------|-----|
| `Cannot call 'na' with 'bool'` | `na(boolVar)` | Use `not boolVar` |
| `Cannot use 'series int' as 'simple int'` | Dynamic request context | Enable dynamic_requests or restructure |
| `The 'offset' parameter requires 'const int'` | Series offset | Use const int |
| `Cannot use '[]' on literal` | `100[1]` | Use variable |
| `More than one argument for parameter` | Duplicate args | Keep only one |
| `Cannot assign to 'const' variable` | Mutable var marked const | Remove const or fix logic |
| `Loop may not terminate` | Dynamic boundary | Cache boundary before loop |

---

## 📚 Resources
- [Official Migration Guide](https://www.tradingview.com/pine-script-docs/migration-guides/to-pine-version-6/)
- [Release Notes](https://www.tradingview.com/pine-script-docs/release-notes/)
- [Pine Editor Converter](https://www.tradingview.com/pine-editor/) - "Manage script" → "Convert code to v6"