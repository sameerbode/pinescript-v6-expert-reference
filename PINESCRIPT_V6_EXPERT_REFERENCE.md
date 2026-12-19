# Pine Script v6 - Expert Reference Manual
## The Complete Senior Engineer's Guide

> **Version**: 6.0 (2024-2026)  
> **Source**: Official TradingView Pine Script v6 User Manual  
> **Purpose**: Single-file expert reference for building production-grade indicators, strategies, and libraries

---

# TABLE OF CONTENTS
1. [Script Architecture](#1-script-architecture)
2. [Execution Model & Time Series](#2-execution-model--time-series)
3. [Type System Deep Dive](#3-type-system-deep-dive)
4. [Variables & Memory Management](#4-variables--memory-management)
5. [Control Structures](#5-control-structures)
6. [Functions & Methods](#6-functions--methods)
7. [User-Defined Types (UDTs) & Objects](#7-user-defined-types-udts--objects)
8. [Enums & Type Safety](#8-enums--type-safety)
9. [Collections: Arrays, Matrices, Maps](#9-collections-arrays-matrices-maps)
10. [Visual System: Plots, Drawings, Tables, Tiles](#10-visual-system-plots-drawings-tables-tiles)
11. [Multi-Timeframe & Dynamic Requests](#11-multi-timeframe--dynamic-requests)
12. [Strategies & Backtesting](#12-strategies--backtesting)
13. [Anti-Repainting Patterns](#13-anti-repainting-patterns)
14. [Libraries & Modularity](#14-libraries--modularity)
15. [Migration: v5 → v6 Breaking Changes](#15-migration-v5--v6-breaking-changes)
16. [Performance Optimization](#16-performance-optimization)
17. [Senior Patterns & Templates](#17-senior-patterns--templates)
18. [Quick Syntax Reference](#18-quick-syntax-reference)
19. [Development Workflow & Pre-Compile Checklist](#19-development-workflow--pre-compile-checklist)

---

# 1. SCRIPT ARCHITECTURE

## 1.1 Required Structure
```pine
//@version=6                                    // Compiler annotation (MUST be first)
indicator("Name", overlay=true,                 // Declaration statement
    max_lines_count=500, max_labels_count=500,
    max_boxes_count=500, max_polylines_count=100)
// OR
strategy("Name", overlay=true,
    initial_capital=10000, currency=currency.USD,
    commission_type=strategy.commission.percent, commission_value=0.1,
    default_qty_type=strategy.percent_of_equity, default_qty_value=10,
    margin_long=100, margin_short=100,
    calc_on_every_tick=false, calc_on_order_fills=false)
// OR
library("LibName", overlay=true)                // For reusable libraries
```

## 1.2 Recommended Code Organization
```pine
// 1. LICENSE
// This source code is subject to the terms of the Mozilla Public License 2.0...

// 2. VERSION
//@version=6

// 3. DECLARATION
indicator("My Indicator", overlay=true)

// 4. IMPORTS
import "user/lib" as lib

// 5. CONSTANTS (const keyword, SNAKE_CASE)
const float PI = 3.14159
const int MAX_LOOKBACK = 5000
const color BULL_COLOR = color.green

// 6. INPUTS (grouped, suffixed with Input)
grp_main = "Main Settings"
lenInput = input.int(14, "Length", minval=1, group=grp_main)
srcInput = input.source(close, "Source", group=grp_main)

grp_visual = "Visuals"
colorInput = input.color(color.blue, "Color", group=grp_visual)

// 7. USER-DEFINED TYPES & ENUMS
type TradeInfo
    int entryTime
    float entryPrice
    float qty
    string side = "long"
    
    method pnl(TradeInfo this, float currentPrice) =>
        this.side == "long" ? (currentPrice - this.entryPrice) * this.qty
                            : (this.entryPrice - currentPrice) * this.qty

enum Signal
    BUY = "Buy"
    SELL = "Sell"
    HOLD = "Hold"

// 8. FUNCTIONS (documented)
/**
 * Calculates adaptive RSI with dynamic levels
 * @param src Source series
 * @param len Lookback length
 * @param lookback Percentile lookback
 * @returns IndicatorResult with value, levels, signal
 */
adaptiveRSI(float src, int len, int lookback) =>
    float rsi = ta.rsi(src, len)
    float ob = ta.percentile(rsi, lookback, 80)
    float os = ta.percentile(rsi, lookback, 20)
    Signal sig = rsi > ob ? Signal.SELL : rsi < os ? Signal.BUY : Signal.HOLD
    [rsi, ob, os, sig]

// 9. CALCULATIONS
float rsi = ta.rsi(srcInput, lenInput)
[macd, signal, hist] = ta.macd(close, 12, 26, 9)

// 10. STRATEGY CALLS (if strategy)
// strategy.entry(), strategy.exit(), etc.

// 11. VISUALS
plot(rsi, "RSI", colorInput, display=display.pane)

// 12. ALERTS
alertcondition(ta.crossover(rsi, 70), "RSI Overbought", "RSI crossed above 70")
```

## 1.3 Compiler Annotations
```pine
//@version=6                    // Required
//@description "Lib desc"       // Library description
//@function                     // Function docs
//@param name "description"     // Parameter docs
//@returns "description"        // Return docs
//@type                         // UDT docs
//@enum                         // Enum docs
//@field name "description"     // Field docs
//@variable "description"       // Variable docs
//@strategy_alert_message "msg" // Default alert message
//#region Name ... #endregion    // Collapsible regions
```

---

# 2. EXECUTION MODEL & TIME SERIES

## 2.1 Core Principles
| Concept | Behavior |
|---------|----------|
| **Bar-by-bar** | Script executes once per historical bar (left→right), then on each realtime tick |
| **Time Series** | Every variable's value on each bar automatically saved to internal series |
| **History Access** | Use `[]` operator: `close[1]`, `myVar[5]` |
| **Persistence** | `var` = persists on bar close; `varip` = persists on every tick |

## 2.2 Variable Lifecycle
```pine
//@version=6
indicator("Execution Demo")

// RE-DECLARED every bar (resets each execution)
int x = 0
x += 10
plot(x, "Reset")  // Always 10

// PERSISTS across bars (initializes on first bar only)
var int y = 0
y += 10
plot(y, "Persist")  // 10, 20, 30, 40...

// PERSISTS across TICKS (initializes on first tick only)
varip int z = 0
if barstate.isrealtime
    z += 1  // Increments on every realtime tick
```

## 2.3 Bar States (Critical for Anti-Repainting)
```pine
barstate.ishistory              // True on historical bars
barstate.isrealtime             // True on realtime (open) bar
barstate.isconfirmed            // True on confirmed (closed) bars
barstate.isfirst                // True on very first bar
barstate.islast                 // True on last available bar
barstate.islastconfirmedhistory // True on last confirmed historical bar
```

## 2.4 Realtime Rollback Mechanism
```
On realtime bar:
  1. New tick arrives
  2. ALL variables/expressions RESET to state at bar open (ROLLBACK)
  3. Script re-executes with latest OHLCV
  4. On bar close: state commits, no more rollback
  
Use varip for values that should NOT rollback:
varip float realtimeHigh = na
if barstate.isrealtime
    realtimeHigh := math.max(realtimeHigh, high)  // Accumulates without rollback
```

---

# 3. TYPE SYSTEM DEEP DIVE

## 3.1 Type Hierarchy
```
Fundamental (Value) Types:
  int, float, bool, color, string
  └─ Qualifiers: const < input < simple < series

Special (Reference) Types:
  line, label, box, polyline, table
  array<T>, matrix<T>, map<K,V>
  chart.point, footprint, volume_row
  tile.table, tile.chart, tile.chart.plot
  UDT instances
  └─ Always have "series" qualifier
```

## 3.2 Qualifier Rules
```pine
// const - Compile time, never changes
const int CONST_VAL = 100

// input - User configurable, changes only on settings change
int lenInput = input.int(14, "Length")

// simple - First bar runtime, then constant
var int simpleVar = bar_index  // Only set once

// series - Changes every bar (default for most runtime values)
float seriesVar = close / open

// FUNCTION PARAMETER COMPATIBILITY:
// Parameter: simple int  → Accepts: const int, input int, simple int
// Parameter: simple int  → REJECTS: series int
myFunc(simple int len) => ta.sma(close, len)
// myFunc(14) ✓  myFunc(lenInput) ✓  myFunc(bar_index) ✗
```

## 3.3 Type Templates (Generics)
```pine
array<float>      // Array of floats
matrix<int>       // Matrix of ints
map<string, float> // Map: string keys, float values
```

## 3.4 NA Value
```pine
na  // Generic "not available" value, type inferred from context
float f = na
int i = na
color c = na
// Use nz() to replace na with default: nz(f, 0.0)
```

---

# 4. VARIABLES & MEMORY MANAGEMENT

## 4.1 Declaration Modes
```pine
// Default: re-declared every execution
int x = 10
float y = close

// Persistent across bars (initializes once on first bar)
var int counter = 0
var float[] prices = array.new<float>(0)
var TradeInfo trade = na

// Persistent across ticks (initializes once on first tick)
varip int tickCounter = 0
varip float realtimeVWAP = 0.0

// Constant (compile-time, cannot reassign)
const float RISK_PCT = 2.0

// Explicit type annotation
array<float> arr = array.new<float>(10)
map<string, int> m = map.new<string, int>()
```

## 4.2 Reassignment (Use `:=`, not `=`)
```pine
var int counter = 0
counter := counter + 1      // Correct
counter += 1                // Compound assignment
counter -= 1
counter *= 2
counter /= 2
counter %= 3
```

## 4.3 Tuple Declarations
```pine
[macd, signal, hist] = ta.macd(close, 12, 26, 9)
[float macd, float signal, float hist] = ta.macd(close, 12, 26, 9)  // With types
```

## 4.4 Memory Best Practices
```pine
// ✅ GOOD: Heavy objects created once with var
var array<float> bigBuffer = array.new<float>(10000)
var matrix<float> corrMatrix = matrix.new<float>(20, 20, 0.0)

// ❌ BAD: Recreated every bar (performance killer)
array<float> badBuffer = array.new<float>(10000)  // Don't do this!

// ✅ GOOD: Limit drawing objects
indicator("Name", max_lines_count=500, max_labels_count=200, max_boxes_count=100)
```

---

# 5. CONTROL STRUCTURES

## 5.1 If-Else (Expression & Statement)
```pine
// Expression form (returns value)
color c = close > open ? color.green : color.red
color c = if close > open
    color.green
else
    color.red

// Statement form (no return, for side effects)
if longCondition
    strategy.entry("Long", strategy.long)
else if shortCondition
    strategy.entry("Short", strategy.short)
// No else needed
```

## 5.2 Switch (Expression & Statement)
```pine
// Expression form
string trend = switch
    ta.sma(close, 50) > ta.sma(close, 200) => "Bullish"
    ta.sma(close, 50) < ta.sma(close, 200) => "Bearish"
    => "Neutral"

// Statement form
switch signal
    Signal.BUY => strategy.entry("Long", strategy.long)
    Signal.SELL => strategy.entry("Short", strategy.short)
    =>  // Default: do nothing
```

## 5.3 Loops (v6 Critical Changes!)

### For Loop - Traditional
```pine
// ⚠️ v6: BOUNDARY RE-EVALUATED EACH ITERATION!
var array<int> arr = array.new<int>()
for i = 0 to array.size(arr)  // DANGER: Infinite loop! Size grows each iteration
    arr.push(i)

// ✅ FIX: Cache boundary BEFORE loop
int size = array.size(arr)
for i = 0 to size
    arr.push(i)

// ✅ BETTER: Use for...in (preferred for collections)
for val in arr
    // process val
```

### For Loop Variants
```pine
for i = 0 to 10           // 0,1,2...10
for i = 0 to 100 by 2     // 0,2,4...100 (step)
for i = 10 to 0           // 10,9,8...0 (reverse)
```

### While Loop
```pine
int i = 0
while i < 10
    // body
    i += 1
```

### For...In Loop (Preferred)
```pine
// Arrays
for item in array
    // item
for [i, item] in array    // With index
    // i, item

// Matrices
for row in matrix
    for val in row
        // ...

// Maps
for [key, val] in map
    // key, val
```

### Loop Control
```pine
for i = 0 to 100
    if i == 50
        continue  // Skip to next iteration
    if i == 75
        break     // Exit loop entirely
```

### Loop Return Values
```pine
// Last expression in body is returned
float result = for i = 1 to 10
    i * 2
// result = 20 (last iteration's value)

// ⚠️ var + loop = RUNS ONLY ONCE!
var float wrong = for i = 1 to 10  // Only first iteration executes!
    i * 2

// ✅ Fix: Declare first, then assign
var float correct = 0.0
correct := for i = 1 to 10
    i * 2
```

---

# 6. FUNCTIONS & METHODS

## 6.1 User-Defined Functions

### Single-Line
```pine
add(a, b) => a + b
zScore(src, len) => 
    mean = ta.sma(src, len), 
    sd = ta.stdev(src, len), 
    (src - mean) / sd
```

### Multi-Line
```pine
//@function Calculates custom indicator
//@param src Source series
//@param len Length
//@returns Indicator value
customIndicator(float src, int len) =>
    float sum = 0.0
    for i = 0 to len - 1
        sum += src[i]
    sum / len

// Call
float val = customIndicator(close, 14)
```

### Default Parameters & Named Arguments
```pine
myFunc(int len = 14, float mult = 2.0) => ta.sma(close, len) * mult

myFunc()            // Uses defaults
myFunc(20)          // len=20, mult=2.0
myFunc(20, 3.0)     // len=20, mult=3.0
myFunc(mult=3.0)    // Named argument
```

### Function Restrictions
- Cannot modify parameters or global variables
- Cannot call itself (no recursion)
- Cannot call functions requiring global scope
- Each call creates independent scope with independent history
- Return type must be consistent across all executions

## 6.2 Methods (v6 Major Feature)

### Built-in Methods (Dot Notation)
```pine
// Instead of array.get(arr, 0)
float first = arr.get(0)

// Instead of array.push(arr, val)
arr.push(val)

// Instead of label.set_text(lbl, "text")
lbl.set_text("text")

// Chaining
arr.push(1.0).push(2.0).push(3.0)
```

### Custom Methods for UDTs
```pine
type TradeInfo
    int entryTime
    float entryPrice
    float qty
    string side
    
    method pnl(TradeInfo this, float currentPrice) =>
        this.side == "long" 
            ? (currentPrice - this.entryPrice) * this.qty
            : (this.entryPrice - currentPrice) * this.qty
    
    method updateTrailing(TradeInfo this, float price) =>
        if this.side == "long" and price > this.entryPrice
            this.entryPrice := price  // Trailing stop logic

// Usage
float profit = trade.pnl(close)
trade.updateTrailing(high)
```

### Custom Methods for Built-in Types
```pine
// Method for array<float>
method fixedQueue(array<float> arr, float val, int maxSize) =>
    arr.push(val)
    while arr.size() > maxSize
        arr.shift()
    arr

// Method for matrix<float>
method rowSum(matrix<float> mat, int row) =>
    float sum = 0.0
    for val in mat.get_row(row)
        sum += val
    sum

// Usage
arr.fixedQueue(close, 20)
float sum = mat.rowSum(0)
```

### Method Overloading
```pine
method describe(int this) => "int: " + str.tostring(this)
method describe(float this) => "float: " + str.tostring(this)
method describe(string this) => "string: " + this

int a = 1
float b = 1.0
a.describe()  // "int: 1"
b.describe()  // "float: 1.0"
```

---

# 7. USER-DEFINED TYPES (UDTs) & OBJECTS

## 7.1 Defining UDTs
```pine
// Basic UDT
type TradeInfo
    int entryTime
    float entryPrice
    float qty
    string side = "long"  // Default value

// UDT with Methods
type TradeInfo
    int entryTime
    float entryPrice
    float qty
    string side
    
    method pnl(TradeInfo this, float currentPrice) =>
        this.side == "long" 
            ? (currentPrice - this.entryPrice) * this.qty
            : (this.entryPrice - currentPrice) * this.qty

// UDT with const fields (enum-like)
type Session
    const string ASIA = "Asia"
    const string LONDON = "London"
    const string NY = "New York"
```

## 7.2 Creating Objects
```pine
// Using new() - positional
var TradeInfo trade = na
trade := TradeInfo.new(time, close, 1.0, "long")

// Using new() - named parameters
trade := TradeInfo.new(entryTime=time, entryPrice=close, qty=1.0, side="long")

// Placeholder (na)
TradeInfo emptyTrade = na
```

## 7.3 Field Access & Mutation
```pine
// Read
float price = trade.entryPrice

// Write (use := for reassignment)
trade.qty := 2.0
trade.side := "short"
```

## 7.4 Persistence with var/varip
```pine
// var applies to ALL fields automatically
var TradeInfo persistentTrade = TradeInfo.new()

// varip on fields requires explicit declaration in type
type Counter
    int bars = 0
    varip int ticks = 0  // Note: varip in type definition

var Counter c = Counter.new()
c.bars += 1   // Rolls back on realtime
c.ticks += 1  // Does NOT rollback on realtime ticks
```

## 7.5 Copying Objects
```pine
// Shallow copy (reference types shared)
TradeInfo copy1 = trade.copy()

// Deep copy (manual)
method deepCopy(TradeInfo this) =>
    TradeInfo.new(this.entryTime, this.entryPrice, this.qty, this.side)

TradeInfo copy2 = trade.deepCopy()
```

## 7.6 Collections of Objects
```pine
var array<TradeInfo> trades = array.new<TradeInfo>()

if strategy.position_size != 0
    TradeInfo t = TradeInfo.new(time, close, strategy.position_size, 
                                strategy.position_size > 0 ? "long" : "short")
    trades.push(t)

for t in trades
    float p = t.pnl(close)
```

---

# 8. ENUMS & TYPE SAFETY

## 8.1 Declaration
```pine
//@enum Signal types for trading
//@field buy Buy signal
//@field sell Sell signal
//@field hold No signal
enum Signal
    BUY = "Buy Signal"
    SELL = "Sell Signal"
    HOLD = "Hold"

// Usage
Signal currentSignal = Signal.HOLD
currentSignal := Signal.BUY

// In switch (exhaustive checking)
string desc = switch currentSignal
    Signal.BUY => "Going long"
    Signal.SELL => "Going short"
    => "Waiting"

// Enum input (dropdown shows titles!)
Signal inputSignal = input.enum(Signal.HOLD, "Signal Type")
```

## 8.2 Enum with Maps (Strict Keys)
```pine
enum Signal
    BUY
    SELL
    HOLD

map<Signal, int> signalCount = map.new<Signal, int>()
signalCount.put(Signal.BUY, 0)
signalCount.put(Signal.SELL, 0)
// Compile-time safety: cannot use wrong enum!
```

## 8.3 Field Titles
```pine
enum Exchange
    BINANCE = "Binance"
    COINBASE = "Coinbase"

enum Pair
    BTCUSDT = "BTC/USDT"
    ETHUSDT = "ETH/USDT"

// Retrieve titles for display/requests
string symbol = str.tostring(exchangeInput) + ":" + str.tostring(pairInput)
request.security(symbol, timeframe.period, close)
```

---

# 9. COLLECTIONS: ARRAYS, MATRICES, MAPS

## 9.1 Arrays

### Creation
```pine
array.new<float>(10)           // Size 10, filled with na
array.new<float>(5, close)     // Size 5, filled with close
array.from(1.0, 2.0, 3.0)      // From values
array.copy(otherArr)           // Copy
```

### Access & Mutation
```pine
// Read
float val = arr.get(0)
float val = arr.get(-1)        // v6: Negative indices! Last element
float first = arr.first()
float last = arr.last()

// Write
arr.set(0, 100.0)

// Add/Remove
arr.push(1.0)                  // Add to end
arr.unshift(1.0)               // Add to beginning
arr.insert(2, 1.0)             // Insert at index
float popped = arr.pop()       // Remove & return last
float shifted = arr.shift()    // Remove & return first
arr.remove(2)                  // Remove at index
arr.clear()                    // Remove all
```

### Properties & Search
```pine
int size = arr.size()
bool empty = arr.is_empty()
int idx = arr.indexof(1.0)
int idx = arr.lastindexof(1.0)
bool has = arr.includes(1.0)
```

### Math & Statistics (Optimized C++)
```pine
arr.sum()
arr.avg()
arr.min()
arr.max()
arr.stdev()
arr.variance()
```

### Sorting
```pine
arr.sort()                    // Ascending
arr.sort(descending=true)     // Descending
```

### Slicing
```pine
array<float> slice = arr.slice(0, 5)  // Elements 0-4
```

## 9.2 Matrices

### Creation
```pine
matrix.new<float>(3, 4, 0.0)   // 3 rows, 4 cols
matrix.from([[1,2], [3,4]])    // From 2D array
```

### Access
```pine
float val = mat.get(0, 1)      // Row 0, Col 1
mat.set(0, 1, 100.0)

array<float> row = mat.get_row(0)
array<float> col = mat.get_col(1)
mat.set_row(0, array.from(1,2,3,4))
mat.set_col(1, array.from(10,20,30))
```

### Properties & Math
```pine
mat.rows(), mat.cols(), mat.size()
mat.add(other), mat.sub(other)
mat.mul(other)          // Matrix multiplication
mat.mul(2.0)            // Scalar multiplication
matrix<float> t = mat.transpose()
float det = mat.det()   // Square only
matrix<float> inv = mat.inv()  // Square only
```

## 9.3 Maps

### Operations
```pine
map.new<string, float>()

m.put("key", 1.0)
float val = m.get("key")           // Returns na if not found
float val = m.get("key", 0.0)      // With default
bool has = m.contains("key")
m.remove("key")
m.clear()
m.size()
m.keys()    // Array of keys
m.values()  // Array of values

// Iteration
for [key, val] in m
    // ...

// v6: Enum keys allowed!
enum Signal { BUY, SELL }
map<Signal, int> counts = map.new<Signal, int>()
counts.put(Signal.BUY, 5)
```

---

# 10. VISUAL SYSTEM

## 10.1 Plots
```pine
// Basic
plot(close, "Close", color.blue, 2)
plot(open, "Open", color.red, 1, plot.style_circles)
plot(high, "High", color.green, 1, plot.style_cross)
plot(low, "Low", color.orange, 1, plot.style_stepline)
plot(volume, "Volume", color.gray, 2, plot.style_histogram)

// Styles
plot.style_line, plot.style_stepline, plot.style_histogram
plot.style_cross, plot.style_circles, plot.style_area, plot.style_columns

// Conditional
plot(condition ? value : na, "Label", color.blue)

// Offset (v6: MUST be const/simple int!)
plot(close, offset = -5)  // 5 bars in past

// Display control
plot(close, display = display.all - display.status_line)
```

## 10.2 Lines, Boxes, Polylines
```pine
// Lines (two overloads)
line.new(x1, y1, x2, y2, xloc, extend, color, style, width, force_overlay)
line.new(p1, p2, xloc, extend, color, style, width)  // chart.points

// Box
box.new(left, top, right, bottom, border_color, border_width, border_style, bgcolor, xloc)

// Polyline
polyline.new(array<chart.point> points, closed, color, style, width)

// Chart Points
chart.point.now(price)                    // Current bar
chart.point.from_index(index, price)      // Specific bar index
chart.point.from_time(time, price)        // Specific timestamp

// Modification
line.set_x1(id, x1), line.set_y1(id, y1)
line.set_color(id, color.red)
line.delete(id)

// Constants
xloc.bar_index, xloc.bar_time
extend.none, extend.left, extend.right, extend.both
line.style_solid, line.style_dashed, line.style_dotted
```

## 10.3 Labels
```pine
label.new(x, y, text, xloc, yloc, color, style, textcolor, size, textalign, tooltip)

// Styles
label.style_label_up, label.style_label_down, label.style_flag
label.style_circle, label.style_square, label.style_arrowup
label.style_arrowdown, label.style_none

// Y Location
yloc.price, yloc.abovebar, yloc.belowbar
```

## 10.4 Tables
```pine
// Creation
var table tbl = table.new(position.top_right, 2, 3,
    border_width=1, border_color=color.white,
    frame_width=2, frame_color=color.gray)

// Cells
table.cell(tbl, 0, 0, "Header", text_color=color.white, bgcolor=color.blue)
table.cell(tbl, 1, 0, str.tostring(close, format.mintick))

// Merge
table.merge_cells(tbl, 0, 0, 1, 0)

// Positions
position.top_left, position.top_center, position.top_right
position.middle_left, position.middle_center, position.middle_right
position.bottom_left, position.bottom_center, position.bottom_right
```

## 10.5 Tiles (v6 NEW - Off-Chart Visuals)
```pine
// Tile Chart
tile.chart chart = tile.chart("Title", "Description",
    x_format=tile.format.datetime, y_format=tile.format.number)
var tile.chart.plot plot = chart.plot("Name", style=plot.style_columns, color=color.blue)

// Add data
chart.push_x(time)
plot.set_y(chart.length() - 1, value, value > 0 ? color.green : color.red)

// Tile Table
tile.table.header_cell h1 = tile.table.header_cell("Metric", tile.format.string)
tile.table.header_cell h2 = tile.table.header_cell("Value", tile.format.number)
tile.table table = tile.table("Stats", "Description", headers=[h1, h2])
table.cell(0, 0, "Total Return")
table.cell(1, 0, 15.5)

// Formats
tile.format.datetime, tile.format.number, tile.format.percent, tile.format.volume
```

---

# 11. MULTI-TIMEFRAME & DYNAMIC REQUESTS

## 11.1 request.security (v6: Dynamic by Default!)
```pine
// Basic
float htfClose = request.security(syminfo.tickerid, "1D", close,
    lookahead=barmerge.lookahead_off,  // Default, no repaint
    gaps=barmerge.gaps_off,            // Default
    calc_bars_count=100)               // Limit history

// Multiple values
[o, h, l, c] = request.security(sym, tf, [open, high, low, close])

// With expressions
request.security(sym, tf, ta.rsi(close, 14))

// ⚠️ DYNAMIC REQUESTS (v6: Works in loops, conditionals, functions!)
var array<string> symbols = array.from("BINANCE:BTCUSDT", "BINANCE:ETHUSDT")
array<float> closes = array.new<float>()
for sym in symbols
    float c = request.security(sym, "1D", close)  // ✅ Works in v6!
    closes.push(c)

// In functions (v6: No dynamic_requests=true needed!)
myFunc(string sym, string tf) =>
    request.security(sym, tf, close)
```

## 11.2 Other Request Functions
```pine
request.dividends(symbol, tf, field)
request.splits(symbol, tf, field)
request.earnings(symbol, tf, field)
request.quandl(symbol, tf, field)
request.cboe(symbol, tf, field)
request.financial(symbol, tf, field)
request.currency_rates(base, quote)
request.economic(country, field)
```

## 11.3 Timeframe Helpers
```pine
timeframe.period      // Current TF: "1D", "4H", "5M" (always with multiplier!)
timeframe.multiplier  // Multiplier: 1, 4, 5
timeframe.isseconds, timeframe.isminutes, timeframe.ishours
timeframe.isdaily, timeframe.isweekly, timeframe.ismonthly
```

---

# 12. STRATEGIES & BACKTESTING

## 12.1 Declaration
```pine
strategy("My Strategy", overlay=true,
    initial_capital=10000, currency=currency.USD,
    commission_type=strategy.commission.percent, commission_value=0.1,
    default_qty_type=strategy.percent_of_equity, default_qty_value=10,
    margin_long=100, margin_short=100,           // v6 default: 100%
    pyramiding=0,
    calc_on_every_tick=false,                    // v6 default: false
    calc_on_order_fills=false,
    backtest_fill_limits_assumption=0,
    fill_orders_on_standard_ohlc=false)
```

## 12.2 Order Placement
```pine
// Market entries (reverses position)
strategy.entry("Long", strategy.long, qty=1)
strategy.entry("Short", strategy.short, qty=1)

// Limit/Stop orders (does not reverse)
strategy.order("Limit Long", strategy.long, limit=close*0.99, qty=1)
strategy.order("Stop Long", strategy.long, stop=close*1.01, qty=1)

// Exits (v6: respects BOTH absolute and relative params!)
strategy.exit("Exit Long", "Long",
    limit=takeProfit,      // Absolute take profit
    stop=stopLoss,         // Absolute stop loss
    trail_price=trailActivation,  // Trailing activation price
    trail_offset=trailDistance,   // Trailing distance
    profit=2.0,            // Relative % take profit (NEW in v6: works with limit!)
    loss=1.0)              // Relative % stop loss (NEW in v6: works with stop!)

// Close
strategy.close("Long", qty=1, comment="Close")
strategy.close_all(comment="Close All")

// Cancel
strategy.cancel("OrderID")
strategy.cancel_all()
```

## 12.3 Strategy Variables
```pine
// Position
strategy.position_size          // +long, -short, 0
strategy.position_avg_price     // Average entry price

// Trades
strategy.closedtrades           // Array of closed trades
strategy.opentrades             // Array of open trades
strategy.closedtrades.profit(i)
strategy.opentrades.entry_price(i)

// Account
strategy.equity
strategy.initial_capital
strategy.netprofit
strategy.max_drawdown
strategy.winrate
```

## 12.4 Risk Management Patterns
```pine
// Position sizing: 2% risk, 2% stop
qty = strategy.equity * 0.02 / (close * 0.02)

// Pyramiding
strategy.entry("Add", strategy.long, qty=1)  // Adds to existing position

// Trailing stop
strategy.exit("Trail", "Entry", trail_price=entry*1.02, trail_offset=entry*0.01)
```

## 12.5 Deep Backtesting
- Enable in Strategy Tester settings
- Uses 1-minute intrabar data for accurate simulation
- Required for `calc_on_every_tick=true`

---

# 13. ANTI-REPAINTING PATTERNS

## 13.1 What Causes Repainting
1. `lookahead=barmerge.lookahead_on` in request.security
2. Calculating/plotting on realtime bar without `barstate.isconfirmed`
3. Using future data in calculations
4. Strategy recalculating on every tick (`calc_on_every_tick=true`)

## 13.2 Proven Anti-Repainting Patterns

### Pattern 1: Confirmed Bars Only
```pine
plot(barstate.isconfirmed ? myValue : na, "Value")
```

### Pattern 2: HTF with lookahead_off (Default in v6)
```pine
float htfClose = request.security(sym, "1D", close, 
    lookahead=barmerge.lookahead_off)
```

### Pattern 3: varip for Realtime Accumulation
```pine
varip float realtimeHigh = na
if barstate.isrealtime
    realtimeHigh := math.max(realtimeHigh, high)
else
    realtimeHigh := high
```

### Pattern 4: Strategy on Close Only
```pine
strategy("Name", calc_on_every_tick=false)  // Default in v6
```

### Pattern 5: History Refs Only on Global Scope
```pine
// ❌ WRONG: Local scope history ref
if condition
    x := close
plot(x[1])  // Repaints!

// ✅ CORRECT: Global scope variable
float gClose = close
if condition
    // use gClose
plot(gClose[1])  // Safe
```

---

# 14. LIBRARIES & MODULARITY

## 14.1 Creating a Library
```pine
//@version=6
//@description "My Utility Library"
library("MyLib", overlay=true)

// Export functions
export myFunc(int len) => ta.sma(close, len)

// Export UDTs
export type MyType
    int field1
    float field2

// Export enums
export enum MyEnum
    VAL1 = "Value 1"
    VAL2 = "Value 2"

// Export constants
export const float MY_CONST = 3.14

// Export request.security functions (v6: dynamic by default)
export htfClose(string sym, string tf) =>
    request.security(sym, tf, close)
```

## 14.2 Using a Library
```pine
//@version=6
indicator("Using Library")
import "username/mylib" as mylib

float ma = mylib.myFunc(14)
mylib.MyType obj = mylib.MyType.new(1, 2.0)
mylib.MyEnum val = mylib.MyEnum.VAL1
```

---

# 15. MIGRATION: v5 → v6 BREAKING CHANGES

## 15.1 Must-Fix Breaking Changes

| # | v5 Code | v6 Fix |
|---|---------|--------|
| 1 | `if bar_index` | `if bool(bar_index)` |
| 2 | `if volume` | `if bool(volume)` |
| 3 | `bool b = na` | `bool b = false` |
| 4 | `na(myBool)` | `not myBool` |
| 5 | `nz(myBool)` | `myBool` |
| 6 | `and`/`or` eager | Now lazy (short-circuit) |
| 7 | `dynamic_requests=true` | **Remove** (default now) |
| 8 | `strategy.entry(..., when=cond)` | `if cond; strategy.entry(...)` |
| 9 | `const int / const int` | Returns `float` (use `int()`) |
| 10| Default margin 0% | Default 100% (add `margin_long=0`) |
| 11| `strategy.exit` ignores relative with absolute | Now respects both |
| 12| `100[1]` or `udt.field[1]` | Use temp variable first |
| 13| `plot(..., color=red, color=blue)` | Single argument only |
| 14| `plot(..., offset=series)` | Offset must be const int |
| 15| `plot(..., color=na)` | Use explicit color or ternary |
| 16| `timeframe.period == "D"` | Now `"1D"` (always has multiplier) |
| 17| `transp=50` | `color.new(color.blue, 50)` |
| 18| `for i = 0 to arr.size()` with `push` | Cache size: `size = arr.size()` |

## 15.2 Migration Steps
1. Open in Pine Editor → "Manage script" → "Convert code to v6"
2. Fix compilation errors using table above
3. Test historical + realtime behavior
4. Verify strategy results match
5. Optimize with new v6 features

---

# 16. PERFORMANCE OPTIMIZATION

## 16.1 Use Built-in TA (C++ Optimized)
```pine
// ✅ FAST
ta.sma(close, 20)
ta.rsi(close, 14)
ta.macd(close, 12, 26, 9)
ta.bb(close, 20, 2.0)
ta.atr(14)
ta.crossover(a, b)

// ❌ SLOW: Manual loops
float sum = 0
for i = 0 to 19
    sum += close[i]
```

## 16.2 Cache Repeated Calculations
```pine
// ❌ BAD: Calculates RSI twice
if ta.rsi(close, 14) > 70
    // ...
if ta.rsi(close, 14) < 30
    // ...

// ✅ GOOD: Calculate once
float rsi14 = ta.rsi(close, 14)
if rsi14 > 70
    // ...
if rsi14 < 30
    // ...
```

## 16.3 Use var for Heavy Objects
```pine
// ✅ Created once
var array<float> bigBuffer = array.new<float>(10000)
var matrix<float> corr = matrix.new<float>(50, 50, 0.0)
```

## 16.4 Limit Drawings
```pine
indicator("Name", 
    max_lines_count=500, 
    max_labels_count=200, 
    max_boxes_count=100,
    max_polylines_count=50)
```

## 16.5 Profiling
- **Ctrl+Shift+P** in Pine Editor → Pine Profiler
- Identify slow functions, optimize

---

# 17. SENIOR PATTERNS & TEMPLATES

## 17.1 Pattern: State Machine with Enums
```pine
enum State
    FLAT
    LONG
    SHORT
    WAITING_ENTRY

var State currentState = State.FLAT

switch currentState
    State.FLAT =>
        if longCondition
            currentState := State.WAITING_ENTRY
    State.WAITING_ENTRY =>
        if entryTrigger
            strategy.entry("Long", strategy.long)
            currentState := State.LONG
        else if invalidation
            currentState := State.FLAT
    State.LONG =>
        if exitCondition
            strategy.close("Long")
            currentState := State.FLAT
```

## 17.2 Pattern: Multi-Timeframe Analysis
```pine
string htf = input.timeframe("4H", "HTF")
[htfO, htfH, htfL, htfC] = request.security(
    syminfo.tickerid, htf, [open, high, low, close],
    lookahead=barmerge.lookahead_off)

bool htfBullish = ta.sma(htfC, 50) > ta.sma(htfC, 200)
bool ltfEntry = ta.crossover(ta.rsi(close, 14), 30)

bool longSignal = ltfEntry and htfBullish
```

## 17.3 Pattern: Dynamic Support/Resistance
```pine
int lb = input.int(10, "Left")
int rb = input.int(10, "Right")

float ph = ta.pivothigh(lb, rb)
float pl = ta.pivotlow(lb, rb)

var line res = na
var line sup = na

if not na(ph)
    res := line.new(bar_index - rb, ph, bar_index, ph, 
        extend=extend.right, color=color.red, width=2)
    line.delete(res[1])

if not na(pl)
    sup := line.new(bar_index - rb, pl, bar_index, pl,
        extend=extend.right, color=color.green, width=2)
    line.delete(sup[1])
```

## 17.4 Pattern: Trade Management with UDTs
```pine
type TradePlan
    string id
    string side
    float entry, sl, tp, trail
    float qty
    bool active

var array<TradePlan> trades = array.new<TradePlan>()

// Entry
if longCond
    TradePlan p = TradePlan.new("L_" + bar_index, "long", close, 
        close*0.98, close*1.04, close, calcQty(), true)
    trades.push(p)
    strategy.entry(p.id, strategy.long, qty=p.qty)

// Management
for p in trades
    if p.active
        if p.side == "long"
            p.trail := math.max(p.trail, high - atr*1.5)
            if low <= p.sl or high >= p.tp or close <= p.trail
                strategy.close(p.id)
                p.active := false
```

## 17.5 Pattern: Session-Based Logic
```pine
type Session
    string name
    int startH, startM, endH, endM

Session asia = Session.new("Asia", 0, 0, 8, 0)
Session london = Session.new("London", 8, 0, 16, 0)
Session ny = Session.new("NY", 13, 0, 21, 0)

inSession(Session s) =>
    int h = hour(time, "UTC"), m = minute(time, "UTC")
    int curr = h * 60 + m
    int start = s.startH * 60 + s.startM
    int end = s.endH * 60 + s.endM
    curr >= start and curr < end

bool asiaActive = inSession(asia)
```

## 17.6 Pattern: Rich Alerts
```pine
if longCond
    strategy.entry("Long", strategy.long)
    alert("LONG " + syminfo.ticker + " @ " + str.tostring(close, format.mintick) +
          " | SL: " + str.tostring(close*0.98, format.mintick) +
          " | TP: " + str.tostring(close*1.04, format.mintick),
          alert.freq_once_per_bar_close)

// Default message for strategy alerts
strategy("Name", default_alert_message = 
    "{{strategy.order.action}} {{strategy.market_position}} @ {{close}} | P&L: {{strategy.closedtrades.profit}}")
```

---

# 18. QUICK SYNTAX REFERENCE

## 18.1 Keywords
```
Declaration: indicator strategy library import export
Types: int float bool color string line label box polyline table array matrix map chart.point
Variables: var varip const
Control: if else switch for while break continue return type enum method
Inputs: input.int input.float input.bool input.color input.source input.string input.time input.timeframe input.symbol input.enum
```

## 18.2 Essential Built-ins

### TA Namespace
```pine
ta.sma, ta.ema, ta.rsi, ta.macd, ta.bb, ta.atr, ta.adx, ta.dmi
ta.crossover, ta.crossunder, ta.cross
ta.highest, ta.lowest, ta.highestbars, ta.lowestbars
ta.change, ta.percentchange, ta.percentrank, ta.percentile
ta.stdev, ta.variance, ta.correlation
```

### Math Namespace
```pine
math.min, math.max, math.abs, math.sum, math.avg
math.stdev, math.sqrt, math.pow, math.log, math.exp
math.round, math.floor, math.ceil
math.sin, math.cos, math.tan
```

### Array Methods
```pine
arr.get(i), arr.set(i, v), arr.push(v), arr.pop()
arr.unshift(v), arr.shift(), arr.insert(i, v), arr.remove(i)
arr.size(), arr.sum(), arr.avg(), arr.min(), arr.max()
arr.stdev(), arr.sort(), arr.indexof(v), arr.slice(f, t)
```

### String
```pine
str.tostring(v, format.mintick)
str.format("Price: {0}", close)
str.split("a,b,c", ",")
str.replace("hello", "l", "x")
```

### Time
```pine
time(tf), timeframe.period, timeframe.multiplier
hour(t), minute(t), dayofweek(t), month(t), year(t)
timestamp("2024-01-01 09:30")
```

### Chart Info
```pine
syminfo.tickerid, syminfo.ticker, syminfo.prefix
syminfo.mintick, syminfo.type
chart.fg_color, chart.bg_color
```

### Bar State
```pine
barstate.ishistory, barstate.isrealtime, barstate.isconfirmed
barstate.isfirst, barstate.islast, barstate.islastconfirmedhistory
```

## 18.3 Common Gotchas & Fixes

| Error | Fix |
|-------|-----|
| `Cannot use 'series' as 'simple'` | Restructure or use dynamic requests |
| Infinite loop | `size = arr.size(); for i = 0 to size` |
| Variable not initialized | `var float x = 0.0` |
| Repainting realtime | `barstate.isconfirmed` or `varip` |
| `[]` on UDT field | `temp = obj.field; temp[1]` |
| `bool` cannot be `na` | `bool b = false` |
| Offset not `const` | Use literal: `offset=-5` |
| Max drawings exceeded | Increase `max_lines_count` etc. |

## 18.4 Pine Editor Shortcuts
- `Ctrl+/` - Comment/uncomment
- `Ctrl+Shift+P` - Profiler
- `Ctrl+S` - Save
- `Ctrl+Enter` - Add to chart
- `Alt+Click` - Multi-cursor

---

# 19. DEVELOPMENT WORKFLOW & PRE-COMPILE CHECKLIST

## 19.1 The Hard Truth: No Local Compiler
**Pine Script only compiles in TradingView's Pine Editor.** There is no:
- ❌ Official CLI compiler (`pinescript` command)
- ❌ npm package for compilation
- ❌ Language Server Protocol (LSP)
- ❌ GitHub Actions integration
- ❌ TradingView API for compilation

The compiler is proprietary and cloud-only.

## 19.2 Recommended Workflow
```bash
# 1. Write/edit in your IDE (VS Code, Cursor, etc.)
# 2. Copy entire file: Ctrl+A → Ctrl+C
# 3. Paste into Pine Editor: Ctrl+V
# 4. Compile & test: Ctrl+Enter ("Add to chart")
# 5. If error → fix in IDE → repeat from step 2
```

### Keyboard Shortcuts for Speed
| Action | Pine Editor | VS Code / IDE |
|--------|-------------|---------------|
| Select all | `Ctrl+A` | `Ctrl+A` |
| Copy | `Ctrl+C` | `Ctrl+C` |
| Paste | `Ctrl+V` | `Ctrl+V` |
| Add to chart (compile) | `Ctrl+Enter` | — |
| Save | `Ctrl+S` | `Ctrl+S` |

## 19.3 Pre-Compile Checklist (Run Before Every Paste)

### Scope & Visuals
- [ ] All `plot()`, `fill()`, `hline()`, `plotshape()`, `plotchar()` in **global scope** (not in `if`/`for`/`function`)
- [ ] `barcolor()`, `bgcolor()` can be in local scope ✓
- [ ] No duplicate `plot()` calls for same series (store ID once, reuse)

### v6 Breaking Changes
- [ ] No `transp` parameter → use `color.new(color, opacity)`
- [ ] No `bool` assigned `na` → initialize `bool b = false`
- [ ] No `na(boolVar)` → use `not boolVar`
- [ ] No `when` parameter in `strategy.entry()` → use `if condition`
- [ ] `offset` is literal `const int` (not series)
- [ ] `timeframe.period` compared to `"1D"` not `"D"`
- [ ] Loop boundaries cached: `size = arr.size(); for i = 0 to size`

### Type Safety
- [ ] Function params with `simple`/`const` not passed `series` values
- [ ] Enum values used consistently (no mixing different enums)
- [ ] UDT fields accessed via variable, not directly with `[]`

### Anti-Repainting
- [ ] HTF requests use `lookahead=barmerge.lookahead_off` (default in v6)
- [ ] Realtime calculations wrapped in `if barstate.isconfirmed`
- [ ] `varip` used for tick-persistent values
- [ ] Strategy uses `calc_on_every_tick=false` (default)

### Performance
- [ ] Heavy objects (`array`, `matrix`) created with `var`
- [ ] Repeated TA calculations cached in variables
- [ ] Drawing limits set: `max_lines_count`, `max_labels_count`, etc.

## 19.4 Common Error Codes Quick Fix

| Error Code | Typical Cause | Fix |
|------------|---------------|-----|
| CE10188 | `fill()`/`plot()` in local scope | Move to global scope, use ternary for conditional color |
| CE10101 | Type mismatch (series vs simple) | Restructure or enable dynamic requests |
| CE10117 | `offset` not const int | Use literal: `offset=-5` |
| CW10003 | `transp` parameter used | Replace with `color.new(color, opacity)` |
| CW10026 | `bool` used with `na`/`nz()` | Initialize `bool b = false` |
| RE10139 | Array index out of bounds | Check `arr.size()` before access |
| RE10143 | Division by zero | Guard with `denom != 0 ? num/denom : na` |

## 19.5 Pro Tip: Use This Reference as Your Linter
Every error in **Section 18.3 (Common Gotchas)** and **Section 19.4** is a real compiler error from the official docs. Follow these patterns → clean compiles 99% of the time.

---

# APPENDIX: COMPLETE TRADING SYSTEM TEMPLATE

```pine
//@version=6
strategy("Complete System Template", overlay=true,
    initial_capital=10000, currency=currency.USD,
    commission_type=strategy.commission.percent, commission_value=0.04,
    default_qty_type=strategy.percent_of_equity, default_qty_value=10,
    pyramiding=3, calc_on_every_tick=false)

// ============ INPUTS ============
grp_trend = "Trend Filter"
trendLen = input.int(200, "Trend MA", group=grp_trend)
useTrend = input.bool(true, "Use Trend", group=grp_trend)

grp_entry = "Entry"
entryLen = input.int(20, "Length", group=grp_entry)
entryMult = input.float(2.0, "ATR Mult", group=grp_entry)

grp_exit = "Exit"
useTP = input.bool(true, "Take Profit", group=grp_exit)
tpMult = input.float(2.0, "TP Mult", group=grp_exit)
useSL = input.bool(true, "Stop Loss", group=grp_exit)
slMult = input.float(1.5, "SL Mult", group=grp_exit)
useTrail = input.bool(true, "Trailing", group=grp_exit)
trailMult = input.float(1.0, "Trail Mult", group=grp_exit)

grp_risk = "Risk"
riskPct = input.float(1.0, "Risk %", minval=0.1, maxval=5.0, group=grp_risk)
maxPos = input.int(3, "Max Positions", minval=1, group=grp_risk)

// ============ INDICATORS ============
float atr = ta.atr(14)
float trendMA = ta.sma(close, trendLen)
bool upTrend = close > trendMA
bool downTrend = close < trendMA
float upper = ta.highest(high, entryLen)
float lower = ta.lowest(low, entryLen)
bool longSig = close > upper[1] and (not useTrend or upTrend)
bool shortSig = close < lower[1] and (not useTrend or downTrend)

// ============ SIZING ============
calcSize(float entry, float stop) =>
    float risk = strategy.equity * (riskPct / 100)
    float rpu = math.abs(entry - stop)
    rpu > 0 ? risk / rpu : 0

// ============ STATE ============
type PosInfo
    string id, side
    float entry, sl, tp, trail, qty
    int bar

var array<PosInfo> positions = array.new<PosInfo>()
var int counter = 0

// ============ ENTRY ============
if longSig and positions.size() < maxPos and strategy.position_size >= 0
    counter += 1
    float e = close, s = useSL ? e - atr * slMult : na
    float t = useTP ? e + atr * tpMult : na
    float tr = useTrail ? e : na
    float q = calcSize(e, s)
    if q > 0
        PosInfo p = PosInfo.new("L_" + counter, "long", e, s, t, tr, q, bar_index)
        positions.push(p)
        strategy.entry(p.id, strategy.long, qty=q)

if shortSig and positions.size() < maxPos and strategy.position_size <= 0
    counter += 1
    float e = close, s = useSL ? e + atr * slMult : na
    float t = useTP ? e - atr * tpMult : na
    float tr = useTrail ? e : na
    float q = calcSize(e, s)
    if q > 0
        PosInfo p = PosInfo.new("S_" + counter, "short", e, s, t, tr, q, bar_index)
        positions.push(p)
        strategy.entry(p.id, strategy.short, qty=q)

// ============ MANAGEMENT ============
for p in positions
    if p.side == "long"
        if useTrail and high > p.trail
            p.trail := high - atr * trailMult
        if (useSL and low <= p.sl) or (useTP and high >= p.tp) or (useTrail and close <= p.trail)
            strategy.close(p.id)
            p.side := "closed"
    else if p.side == "short"
        if useTrail and low < p.trail
            p.trail := low + atr * trailMult
        if (useSL and high >= p.sl) or (useTP and low <= p.tp) or (useTrail and close >= p.trail)
            strategy.close(p.id)
            p.side := "closed"

// Cleanup
array<PosInfo> open = array.new<PosInfo>()
for p in positions
    if p.side != "closed"
        open.push(p)
positions := open

// ============ VISUALS ============
plot(trendMA, "Trend", color.gray)
plot(upper, "Upper", color.green)
plot(lower, "Lower", color.red)
plotshape(longSig, "Long", shape.triangleup, location.belowbar, color.green)
plotshape(shortSig, "Short", shape.triangledown, location.abovebar, color.red)

// ============ ALERTS ============
alertcondition(longSig, "Long", "Long entry")
alertcondition(shortSig, "Short", "Short entry")
```

---

## 📌 HOW TO USE THIS REFERENCE

1. **Bookmark this file** - Single source of truth for Pine Script v6
2. **Search (Ctrl+F)** for specific topics: "arrays", "strategies", "repainting", etc.
3. **Copy templates** from Section 17 for new projects
4. **Reference Section 15** when migrating v5 code
5. **Use Section 18** as daily syntax cheatsheet

---

*Last Updated: Based on Pine Script v6 User Manual (2024-2026)*  
*Official Docs: https://www.tradingview.com/pine-script-docs/*  
*Reference: https://www.tradingview.com/pine-script-reference/v6/*