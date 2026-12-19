# Pine Script v6 - Complete Reference Guide for Senior Engineers

*Comprehensive documentation based on official TradingView Pine Script v6 User Manual*

---

## Table of Contents

1. [Script Structure](#script-structure)
2. [Execution Model](#execution-model)
3. [Type System](#type-system)
4. [Variable Declarations](#variable-declarations)
5. [Operators](#operators)
6. [Conditional Structures](#conditional-structures)
7. [Loops](#loops)
8. [User-Defined Functions](#user-defined-functions)
8. [Objects & User-Defined Types (UDTs)](#objects--user-defined-types-udts)
9. [Enums](#enums)
10. [Methods](#methods)
11. [Arrays, Matrices & Maps](#arrays-matrices--maps)
12. [Visuals (Plots, Drawings, Tables, Tiles)](#visuals-plots-drawings-tables-tiles)
13. [Strategies & Backtesting](#strategies--backtesting)
14. [Dynamic Requests & Multi-Timeframe](#dynamic-requests--multi-timeframe)
15. [Repainting & Anti-Repainting](#repainting--anti-repainting)
16. [Libraries](#libraries)
17. [Migration from v5 to v6](#migration-from-v5-to-v6)
18. [Style Guide & Best Practices](#style-guide--best-practices)
19. [Advanced Patterns](#advanced-patterns)
20. [Performance Optimization](#performance-optimization)

---

## Script Structure

```pine
//@version=6
indicator("Script Name", overlay=true, max_lines_count=500, max_labels_count=500, max_boxes_count=500)
// or
strategy("Strategy Name", overlay=true, initial_capital=10000, currency=currency.USD, 
         commission_type=strategy.commission.percent, commission_value=0.1,
         default_qty_type=strategy.percent_of_equity, default_qty_value=10,
// or
library("Library Name")

// Script organization (recommended order):
// 1. License
// 2. Version annotation
// 3. Declaration statement
// 4. Import statements
// 5. Constant declarations
// 6. Inputs
// 7. Function declarations
// 8. Calculations
// 9. Strategy calls (for strategies)
// 10. Visuals
// 11. Alerts
```

### Compiler Annotations
```pine
//@version=6                    // Required at top
//@description "Library desc"   // For libraries
//@function                     // Document functions
//@param name "description"     // Document parameters
//@returns "description"        // Document return value
//@type                         // Document UDT
//@enum                         // Document enum
//@field name "description"     // Document UDT/enum fields
//@variable "description"       // Document variables
//#region Name ... #endregion    // Collapsible code regions
```

---

## Execution Model

### Core Principles

1. **Bar-by-bar execution**: Script runs once per historical bar (left to right), then on each tick of realtime bar
2. **Time series**: Each variable's value on each bar is automatically saved to an internal time series
3. **History referencing**: Use `[]` operator to access past values: `close[1]`, `myVar[5]`
4. **Variable persistence**: Use `var` (persists on bar close) or `varip` (persists on every tick)

```pine
//@version=6
indicator("Execution Model Demo")

// Re-declared every bar - resets to 0 each bar
int x = 0
x += 10
plot(x) // Always plots 10

// Persists across bars - increments each bar
var int y = 0
y += 10
plot(y) // Plots 10, 20, 30, 40...

// Persists on every realtime tick
varip int z = 0
z += 1
```

### Bar States
```pine
barstate.ishistory      // True on historical bars
barstate.isrealtime     // True on realtime bar
barstate.isconfirmed    // True on confirmed (closed) bars
barstate.isfirst        // True on first bar
barstate.islast         // True on last bar
barstate.islastconfirmedhistory // True on last confirmed historical bar
```

### Realtime Behavior (Rollback)
- On realtime bar, script executes on **every tick**
- Before each tick, all variables/expressions **reset** to their state at bar open
- Use `varip` for variables that should NOT rollback on ticks
- Use `barstate.isconfirmed` to detect confirmed bar closes

---

## Type System

### Fundamental Types
| Type | Description | Literals |
|------|-------------|----------|
| `int` | Integers | `1`, `-1`, `42` |
| `float` | Floating point | `1.0`, `3.14`, `6.02E-23` |
| `bool` | Boolean | `true`, `false` |
| `color` | Colors | `#FF55C6`, `#FF55C6ff`, `color.red` |
| `string` | Text | `"text"`, `'text'`, `"""multi\nline"""` |

### Special Types (Reference Types)
- `line`, `label`, `box`, `polyline`, `table`
- `array<T>`, `matrix<T>`, `map<K,V>`
- `chart.point`, `footprint`, `volume_row`
- `tile.table`, `tile.chart`, `tile.chart.plot`

### Type Qualifiers (Hierarchy: const < input < simple < series)

| Qualifier | When Available | Can Change? |
|-----------|---------------|-------------|
| `const` | Compile time | Never |
| `input` | Input time (settings) | Only when user changes settings |
| `simple` | First bar runtime | Never after first bar |
| `series` | Runtime (every bar) | **Yes, every bar** |

**Key Rule**: A parameter accepting "simple int" also accepts "input int" and "const int" but **NOT** "series int"

```pine
//@version=6
indicator("Type Qualifiers")

// const - compile time
const int CONST_VAL = 100
const string CONST_STR = "Hello"

// input - user configurable
int lengthInput = input.int(14, "Length")
color colorInput = input.color(color.blue, "Color")

// simple - first bar only
var int simpleVar = bar_index  // Only set on first bar

// series - changes every bar
float seriesVar = close / open  // Different every bar

// Function parameter with explicit qualifier
myFunc(simple int len) => ta.sma(close, len)
// Can call with: myFunc(14), myFunc(lengthInput), myFunc(CONST_VAL)
// CANNOT call with: myFunc(bar_index) - bar_index is "series int"
```

### Type Templates (Generics)
```pine
array<float>      // Array of floats
matrix<int>       // Matrix of ints
map<string, float> // Map with string keys, float values
```

### User-Defined Types (UDTs)
```pine
// Define UDT
type PivotPoint
    int time
    float price
    string label = "Pivot"

// Create instances
var PivotPoint pivot = na
pivot := PivotPoint.new(time, high)
pivot := PivotPoint.new(time = time, price = high, label = "High Pivot")

// Access fields
pivot.time
pivot.price := newPrice  // Reassignment with :=
```

---

## Variable Declarations

### Declaration Modes
```pine
// Default - re-declared every bar
int x = 0

// Persists across bars (initializes on first bar only)
var int x = 0

// Persists across ticks (initializes on first tick only)
varip int x = 0

// Constant - cannot be reassigned
const float PI = 3.14159

// With explicit type
float myVar = close
var int[] myArray = array.new<int>(0)
```

### Reassignment
```pine
// Use := for reassignment (not =)
var int counter = 0
counter := counter + 1

// Compound assignment
counter += 1
counter -= 1
counter *= 2
counter /= 2
counter %= 3
```

### Tuple Declarations
```pine
[macdLine, signalLine, histLine] = ta.macd(close, 12, 26, 9)
[float, float, float] = ta.macd(close, 12, 26, 9)  // With explicit types
```

---

## Operators

### Arithmetic
```pine
+  -  *  /  %  // Modulo
```

### Comparison
```pine
==  !=  <  >  <=  >=
```

### Logical (v6: Lazy Evaluation!)
```pine
and  or  not
// v6: and/or evaluate LAZILY (short-circuit)
// v5: evaluated eagerly
```

### History Referencing `[]`
```pine
close[1]        // Previous bar close
high[10]        // High 10 bars ago
myArray[0]      // First element (arrays use .get()/.set() methods)
// v6: Cannot use [] on literals or UDT fields directly
// WRONG: 100[1] or myUDT.field[1]
// CORRECT: Use variables
```

### Ternary
```pine
condition ? valueIfTrue : valueIfFalse
color c = close > open ? color.green : color.red
```

### Bitwise
```pine
&  |  ^  ~  <<  >>
```

---

## Conditional Structures

### if-else
```pine
// Single line
color c = close > open ? color.green : color.red

// Multi-line (returns value)
color c = if close > open
    color.green
else
    color.red

// As statement (no return)
if close > open
    // long block
    strategy.entry("Long", strategy.long)
else if close < open
    strategy.entry("Short", strategy.short)
else
    // do nothing
```

### switch
```pine
// Expression form (returns value)
string trend = switch
    ta.sma(close, 50) > ta.sma(close, 200) => "Bullish"
    ta.sma(close, 50) < ta.sma(close, 200) => "Bearish"
    => "Neutral"

// Statement form
switch close > open
    true => label.new(bar_index, high, "Up")
    false => label.new(bar_index, low, "Down")
```

---

## Loops

### for Loop (v6: Dynamic Boundary Evaluation!)
```pine
// Traditional for (v6: evaluates boundary EACH iteration)
for i = 0 to 10
    // body

// With step
for i = 0 to 100 by 2
    // body

// Reverse
for i = 10 to 0
    // body

// v6 IMPORTANT: Boundary re-evaluated each iteration!
var array<int> arr = array.new<int>()
for i = 0 to array.size(arr)  // DANGER: Infinite loop! Array grows each iteration
    array.push(arr, i)

// FIX: Cache boundary
size = array.size(arr)
for i = 0 to size
    array.push(arr, i)
```

### while Loop
```pine
int i = 0
while i < 10
    // body
    i += 1
```

### for...in Loop (Preferred for Collections)
```pine
// Arrays
array<float> prices = array.from(1.0, 2.0, 3.0)
for price in prices
    // price is each element

// With index
for [i, price] in prices
    // i = index, price = value

// Matrices
matrix<float> mat = matrix.new<float>(2, 3, 0.0)
for row in mat
    for val in row
        // ...

// Maps
map<string, float> m = map.new<string, float>()
m.put("key", 1.0)
for [key, val] in m
    // ...
```

### Loop Control
```pine
for i = 0 to 100
    if i == 50
        continue  // Skip rest of this iteration
    if i == 75
        break     // Exit loop entirely
```

### Loop Return Values
```pine
// Last expression in loop body is returned
float sum = 0.0
float result = for i = 1 to 10
    sum += i
    sum  // This is returned

// Assign to variable
float total = for i = 1 to 10
    i * 2
// total = 20 (last iteration's value)

// With var: loop runs ONLY ONCE!
var float wrong = for i = 1 to 10  // Only runs once!
    i * 2

// Fix: declare first, then assign
var float correct = 0.0
correct := for i = 1 to 10
    i * 2
```

---

## User-Defined Functions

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
//@param src (float) Source series
//@param len (int) Length
//@returns (float) Indicator value
customIndicator(float src, int len) =>
    float sum = 0.0
    for i = 0 to len - 1
        sum += src[i]
    float avg = sum / len
    avg  // Return value (last expression)

// Call
float val = customIndicator(close, 14)
```

### Function with Default Parameters
```pine
myFunc(int len = 14, float mult = 2.0) =>
    ta.sma(close, len) * mult

// Calls
myFunc()           // Uses defaults
myFunc(20)         // len=20, mult=2.0
myFunc(20, 3.0)    // len=20, mult=3.0
myFunc(mult=3.0)   // Named argument
```

### Exported Functions (Libraries)
```pine
// In library script
export myLibFunc(int len) => ta.rsi(close, len)

// In consumer script
import "username/libname" as lib
lib.myLibFunc(14)
```

### Function Restrictions
- Cannot modify parameters or global variables
- Cannot call itself (no recursion)
- Cannot call functions requiring global scope
- Each call creates new independent scope with independent history

---

## Objects & User-Defined Types (UDTs)

### Defining UDTs
```pine
// Basic UDT
type TradeInfo
    int entryTime
    float entryPrice
    float qty
    string direction = "long"

// With methods
type TradeInfo
    int entryTime
    float entryPrice
    float qty
    string direction
    
    method pnl(TradeInfo this, float currentPrice) =>
        this.direction == "long" 
            ? (currentPrice - this.entryPrice) * this.qty
            : (this.entryPrice - currentPrice) * this.qty

// Enum-like UDT with const fields
type Session
    const string ASIA = "Asia"
    const string LONDON = "London"
    const string NY = "New York"
```

### Creating Objects
```pine
// Using new()
var TradeInfo trade = na
trade := TradeInfo.new(time, close, 1.0, "long")

// Using named parameters
trade := TradeInfo.new(entryTime = time, entryPrice = close, qty = 1.0)

// Placeholder
TradeInfo emptyTrade = na
```

### Object Persistence with var/varip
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

### Copying Objects
```pine
// Shallow copy (reference types shared)
TradeInfo copy1 = trade.copy()

// Deep copy (manual)
method deepCopy(TradeInfo this) =>
    TradeInfo.new(this.entryTime, this.entryPrice, this.qty, this.direction)
    
TradeInfo copy2 = trade.deepCopy()
```

### Collections of Objects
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

## Enums

### Declaration
```pine
//@enum Signal types for trading
//@field buy Buy signal
//@field sell Sell signal
//@field neutral No signal
enum Signal
    buy = "Buy Signal"
    sell = "Sell Signal"
    neutral = "Neutral"

// Usage
Signal currentSignal = Signal.neutral
currentSignal := Signal.buy

// In switch
string desc = switch currentSignal
    Signal.buy => "Going long"
    Signal.sell => "Going short"
    => "Waiting"

// Enum input (shows titles in dropdown)
Signal inputSignal = input.enum(Signal.neutral, "Signal Type")
```

### Enum with Maps (Strict Keys)
```pine
enum Signal
    buy
    sell
    neutral

map<Signal, int> signalCount = map.new<Signal, int>()
signalCount.put(Signal.buy, 0)
signalCount.put(Signal.sell, 0)
```

---

## Methods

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

### User-Defined Methods
```pine
// Method for array<float>
method maintainQueue(array<float> arr, float val, bool take = true) =>
    if take
        arr.push(val)
        arr.shift()
    arr

// Method for UDT
method pnl(TradeInfo this, float currentPrice) =>
    this.direction == "long" 
        ? (currentPrice - this.entryPrice) * this.qty
        : (this.entryPrice - currentPrice) * this.qty

// Usage
arr.maintainQueue(close)
float profit = trade.pnl(close)

// Method overloading
method describe(int this) => "int: " + str.tostring(this)
method describe(float this) => "float: " + str.tostring(this)
method describe(string this) => "string: " + this

int a = 1
float b = 1.0
a.describe()  // "int: 1"
b.describe()  // "float: 1.0"
```

---

## Arrays, Matrices & Maps

### Arrays
```pine
// Creation
array<float> arr = array.new<float>(10)           // Size 10, filled with na
array<float> arr = array.new<float>(5, close)     // Size 5, filled with close
array<float> arr = array.from(1.0, 2.0, 3.0)      // From values
array<float> arr = array.copy(otherArr)           // Copy

// Access
float val = arr.get(0)        // Get element
arr.set(0, 100.0)             // Set element
float first = arr.first()     // First element
float last = arr.last()       // Last element

// Modification
arr.push(1.0)                 // Add to end
arr.unshift(1.0)              // Add to beginning
arr.insert(2, 1.0)            // Insert at index
float popped = arr.pop()      // Remove and return last
float shifted = arr.shift()   // Remove and return first
arr.remove(2)                 // Remove at index
arr.clear()                   // Remove all

// Properties
int size = arr.size()
bool empty = arr.is_empty()

// Search
int idx = arr.indexof(1.0)    // First index of value
int idx = arr.lastindexof(1.0)

// Math
float sum = arr.sum()
float avg = arr.avg()
float min = arr.min()
float max = arr.max()
float stdev = arr.stdev()
float variance = arr.variance()

// Sorting
arr.sort()                    // Ascending
arr.sort(descending = true)   // Descending

// Slicing
array<float> slice = arr.slice(0, 5)  // Elements 0-4

// Negative indices (v6+)
arr.get(-1)   // Last element
arr.get(-2)   // Second to last
```

### Matrices
```pine
// Creation
matrix<float> mat = matrix.new<float>(3, 4, 0.0)  // 3 rows, 4 cols
matrix<float> mat = matrix.from([[1,2], [3,4]])   // From 2D array

// Access
float val = mat.get(0, 1)      // Row 0, Col 1
mat.set(0, 1, 100.0)

// Row/Column operations
array<float> row = mat.get_row(0)
array<float> col = mat.get_col(1)
mat.set_row(0, array.from(1,2,3,4))
mat.set_col(1, array.from(10,20,30))

// Properties
int rows = mat.rows()
int cols = mat.cols()
int elements = mat.size()

// Math
mat.add(otherMat)
mat.sub(otherMat)
mat.mul(otherMat)          // Matrix multiplication
mat.mul(2.0)               // Scalar multiplication
matrix<float> transposed = mat.transpose()
float det = mat.det()      // Determinant (square only)
matrix<float> inv = mat.inv() // Inverse (square only)
```

### Maps
```pine
// Creation
map<string, float> m = map.new<string, float>()

// Operations
m.put("key", 1.0)           // Insert/update
float val = m.get("key")    // Get (returns na if not found)
float val = m.get("key", 0.0) // Get with default
bool exists = m.contains("key")
m.remove("key")
m.clear()

// Properties
int size = m.size()
bool empty = m.is_empty()

// Iteration
for [key, val] in m
    // ...

// Keys/Values as arrays
array<string> keys = m.keys()
array<float> vals = m.values()

// v6: Enum keys allowed
enum Signal { buy, sell }
map<Signal, int> counts = map.new<Signal, int>()
counts.put(Signal.buy, 5)
```

---

## Visuals (Plots, Drawings, Tables, Tiles)

### Plots
```pine
// Basic plots
plot(close, "Close", color.blue, 2)
plot(open, "Open", color.red, 1, plot.style_circles)
plot(high, "High", color.green, 1, plot.style_cross)
plot(low, "Low", color.orange, 1, plot.style_stepline)
plot(volume, "Volume", color.gray, 2, plot.style_histogram, force_overlay=false)

// Plot types
plot.style_line
plot.style_stepline
plot.style_histogram
plot.style_cross
plot.style_circles
plot.style_area
plot.style_columns

// Conditional plotting
plot(condition ? value : na, "Label", color.blue)

// Plot with offset (v6: offset cannot be series!)
plot(close, offset = -5)  // Plot 5 bars in past

// Display control
plot(close, display = display.all - display.status_line)
```

### Lines, Boxes, Polylines
```pine
// Lines (two overloads)
line.new(x1, y1, x2, y2, xloc, extend, color, style, width, force_overlay)
line.new(chart.point p1, chart.point p2, xloc, extend, color, style, width, force_overlay)

// Box
box.new(left, top, right, bottom, border_color, border_width, border_style, 
        bgcolor, xloc, force_overlay)

// Polyline
polyline.new(array<chart.point> points, closed, color, style, width, force_overlay)

// Chart points
chart.point.now(price)                    // Current bar
chart.point.from_index(index, price)      // Specific bar index
chart.point.from_time(time, price)        // Specific timestamp

// Line styles
line.style_solid
line.style_dashed
line.style_dotted

// Extend
extend.none
extend.left
extend.right
extend.both

// X location
xloc.bar_index
xloc.bar_time
```

### Labels & Text
```pine
label.new(x, y, text, xloc, yloc, color, style, textcolor, size, textalign, tooltip, force_overlay)

// Label styles
label.style_label_up
label.style_label_down
label.style_flag
label.style_circle
label.style_square
label.style_arrowup
label.style_arrowdown
label.style_none

// Y location
yloc.price
yloc.abovebar
yloc.belowbar
```

### Tables
```pine
// Creation
var table tbl = table.new(position.top_right, 2, 3, 
                          border_width=1, border_color=color.white,
                          frame_width=2, frame_color=color.gray)

// Set cells
table.cell(tbl, 0, 0, "Header 1", text_color=color.white, bgcolor=color.blue)
table.cell(tbl, 1, 0, "Header 2", text_color=color.white, bgcolor=color.blue)
table.cell(tbl, 0, 1, "Row 1 Col 1")
table.cell(tbl, 1, 1, str.tostring(close, format.mintick))

// Merge cells
table.merge_cells(tbl, 0, 0, 1, 0)

// v6: Move to bottom panel via UI or table.new(..., position = position.bottom)
// Tables in bottom panel stack vertically
```

### Tiles (v6 New!)
```pine
// Tile Chart
tile.chart chart = tile.chart("My Chart", "Description", 
    x_format=tile.format.datetime, y_format=tile.format.percent)
var tile.chart.plot plot = chart.plot("Series", style=plot.style_columns)

// Add data
chart.push_x(time)
plot.set_y(chart.length() - 1, value, color)

// Tile Table
tile.table.header_cell h1 = tile.table.header_cell("Col1", tile.format.number)
tile.table.header_cell h2 = tile.table.header_cell("Col2", tile.format.percent)
tile.table table = tile.table("Stats", "Description", headers=[h1, h2])
table.cell(0, 0, "Value 1")
table.cell(1, 0, 12.5)

// Formats
tile.format.datetime
tile.format.number
tile.format.percent
tile.format.volume
```

---

## Strategies & Backtesting

### Declaration
```pine
strategy("My Strategy", 
    overlay=true,
    initial_capital=10000,
    currency=currency.USD,
    commission_type=strategy.commission.percent,
    commission_value=0.1,
    default_qty_type=strategy.percent_of_equity,
    default_qty_value=10,
    margin_long=100,
    margin_short=100,
    process_orders_on_close=true,
    close_entries_rule="ANY",
    pyramiding=0,
    calc_on_every_tick=false,
    calc_on_order_fills=false,
    backtest_fill_limits_assumption=0,
    fill_orders_on_standard_ohlc=false)
```

### Order Placement
```pine
// Market orders
strategy.entry("Long", strategy.long, qty=1, limit=na, stop=na, when, comment)
strategy.entry("Short", strategy.short, qty=1)

// Limit/Stop orders
strategy.order("Limit Long", strategy.long, limit=close*0.99, qty=1)
strategy.order("Stop Long", strategy.long, stop=close*1.01, qty=1)

// Exit orders
strategy.exit("Exit Long", "Long", 
    limit=close*1.02,      // Take profit
    stop=close*0.98,       // Stop loss
    trail_price=close*0.01, // Trailing stop activation
    trail_offset=close*0.005 // Trailing offset
)

// Close positions
strategy.close("Long", qty=1, comment="Close Long")
strategy.close_all(comment="Close All")

// Cancel orders
strategy.cancel("Order ID")
strategy.cancel_all()
```

### Strategy Variables
```pine
// Position info
strategy.position_size      // Current position size (+long, -short, 0)
strategy.position_avg_price // Average entry price
strategy.position_size * strategy.position_avg_price // Position value

// Trade info
strategy.closedtrades       // Array of closed trades
strategy.opentrades         // Array of open trades
strategy.closedtrades.profit(i)   // Profit of i-th closed trade
strategy.opentrades.entry_price(i) // Entry price of i-th open trade

// Account
strategy.equity             // Current equity
strategy.initial_capital    // Initial capital
strategy.netprofit          // Net profit
strategy.max_drawdown       // Max drawdown
strategy.winrate            // Win rate

// Order info
strategy.orders             // Array of orders
```

### Risk Management
```pine
// Position sizing
qty = strategy.equity * 0.02 / (close * 0.02)  // 2% risk, 2% stop

// Pyramiding
strategy.entry("Add", strategy.long, qty=1)  // Adds to position

// Stop loss / Take profit
strategy.exit("Exit", "Entry", stop=entryPrice*0.98, limit=entryPrice*1.04)
```

### Deep Backtesting
- Enable in Strategy Tester settings
- Uses intrabar data (1-minute bars) for more accurate simulation
- Required for strategies using `calc_on_every_tick=true`

---

## Dynamic Requests & Multi-Timeframe

### request.security (v6: Dynamic by Default!)
```pine
// Basic usage
[htfOpen, htfHigh, htfLow, htfClose] = request.security(syminfo.tickerid, "1D", 
    [open, high, low, close], lookahead=barmerge.lookahead_on)

// Dynamic symbol/timeframe (v6+)
string symbol = input.symbol("BINANCE:BTCUSDT", "Symbol")
string tf = input.timeframe("4H", "Timeframe")
float htfClose = request.security(symbol, tf, close)

// In loops (v6+)
var array<string> symbols = array.from("BINANCE:BTCUSDT", "BINANCE:ETHUSDT")
array<float> closes = array.new<float>()
for sym in symbols
    float c = request.security(sym, "1D", close)
    closes.push(c)

// With expressions
request.security(syminfo.tickerid, timeframe.period, ta.rsi(close, 14))

// Parameters
lookahead=barmerge.lookahead_on      // Use future data (repainting!)
lookahead=barmerge.lookahead_off     // No future data (default)
gaps=barmerge.gaps_on                // Keep gaps
gaps=barmerge.gaps_off               // Fill gaps (default)
calc_bars_count=100                  // Limit historical bars
```

### Other Request Functions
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

---

## Repainting & Anti-Repainting

### What Causes Repainting?
1. **Using `lookahead=barmerge.lookahead_on`** in request.security
2. **Calculating on realtime bar** and plotting without `barstate.isconfirmed`
3. **Using future data** in calculations
4. **Strategy recalculating** on every tick (use `calc_on_every_tick=false`)

### Anti-Repainting Patterns
```pine
// 1. Only plot on confirmed bars
plot(barstate.isconfirmed ? myValue : na, "Value")

// 2. Use barstate.isconfirmed for calculations
if barstate.isconfirmed
    // Calculations here don't repaint

// 3. For HTF data, use lookahead_off (default in v6)
float htfClose = request.security(syminfo.tickerid, "1D", close, 
    lookahead=barmerge.lookahead_off)

// 4. Force strategy to calculate on close only
strategy("Name", calc_on_every_tick=false)

// 5. Use varip for realtime calculations that persist
varip float realtimeHigh = na
if barstate.isrealtime
    realtimeHigh := math.max(realtimeHigh, high)
else
    realtimeHigh := high

// 6. Historical reference only on global scope variables
// WRONG: if condition; x := close; endif; plot(x[1])
// CORRECT: x = close; if condition; plot(x[1])
```

---

## Libraries

### Creating a Library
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
    val1 = "Value 1"
    val2 = "Value 2"

// Export constants
export const float MY_CONST = 3.14
```

### Using a Library
```pine
//@version=6
indicator("Using Library")
import "username/mylib" as mylib

float ma = mylib.myFunc(14)
mylib.MyType obj = mylib.MyType.new(1, 2.0)
mylib.MyEnum val = mylib.MyEnum.val1
```

### Library with request.security
```pine
// In library (v6+)
export htfClose(string symbol, string tf) =>
    request.security(symbol, tf, close)

// Consumer doesn't need dynamic_requests=true
```

---

## Migration from v5 to v6

### Breaking Changes

| v5 | v6 |
|----|----|
| Implicit int/float → bool | **Explicit cast required**: `bool(bar_index)` |
| bool can be `na` | **bool cannot be `na`** (only true/false) |
| `na()`, `nz()`, `fixnan()` accept bool | **No longer accept bool** |
| `and`/`or` eager evaluation | **Lazy evaluation** (short-circuit) |
| `request.*()` needs `dynamic_requests=true` | **Dynamic by default** |
| `const int / const int` → int | **Returns float** (fractional) |
| `strategy.*()` has `when` parameter | **`when` parameter removed** |
| Default margin 0% | **Default margin 100%** |
| `strategy.exit` ignores relative params with absolute | **Now respects both** |
| `[]` on literals/UDT fields | **Not allowed** |
| Multiple args for same parameter | **Not allowed** |
| `plot()` offset accepts series | **Offset cannot be series** |
| `na` for built-in constants | **Not allowed** |
| `timeframe.period` = "D" | **Now "1D" (always has multiplier)** |
| Array negative indices | **Now supported** |
| `for` loop boundary fixed | **Dynamic evaluation each iteration** |
| `transp` parameter | **Removed** (use `color.new()`) |
| Some default colors changed | **Updated values** |

### Auto-Conversion
1. Open script in Pine Editor
2. Click "Manage script" → "Convert code to v6"
3. Fix any remaining errors manually

### Common Fixes
```pine
// v5: bool from int
if bar_index  // v5: works
// v6: explicit cast
if bool(bar_index)

// v5: bool na handling
bool b = na
if na(b)
// v6: bool cannot be na
bool b = false
if not b

// v5: dynamic requests
indicator("Name", dynamic_requests=true)
// v6: automatic (remove parameter)

// v5: strategy when
strategy.entry("Long", strategy.long, when=condition)
// v6: use if
if condition
    strategy.entry("Long", strategy.long)

// v5: transp
plot(close, transp=50)
// v6: color.new
plot(close, color=color.new(color.blue, 50))
```

---

## Style Guide & Best Practices

### Naming Conventions
```pine
// Variables/functions: camelCase
maLengthInput
calculateRSI()
bullColor

// Constants: SNAKE_CASE
MAX_LOOKBACK
BULL_COLOR
DEFAULT_LENGTH

// Suffixes for clarity
lengthInput      // Input variable
maPlotID         // Plot ID
levelsArray      // Array
signalsMap       // Map
tradeObj         // UDT object
```

### Code Organization
```pine
// 1. License
// This source code is subject to the terms of the Mozilla Public License 2.0...

// 2. Version
//@version=6

// 3. Declaration
indicator("Name", overlay=true)

// 4. Imports
import "user/lib" as lib

// 5. Constants
const int MAX_BARS = 5000
const color BULL = color.green

// 6. Inputs (grouped with sections)
grp_main = "Main Settings"
lenInput = input.int(14, "Length", group=grp_main)
srcInput = input.source(close, "Source", group=grp_main)

grp_visual = "Visuals"
colorInput = input.color(color.blue, "Color", group=grp_visual)

// 7. Functions
//@function Description
//@param src Source series
//@returns Calculated value
myFunc(float src, int len) =>
    // ...

// 8. Calculations
float ma = ta.sma(srcInput, lenInput)

// 9. Visuals
plot(ma, "MA", colorInput)

// 10. Alerts
alertcondition(ta.crossover(close, ma), "Cross Over", "Price crossed above MA")
```

### Documentation Annotations
```pine
//@function Calculates custom oscillator
//@param src (float) Source series
//@param len (int) Lookback length
//@param mult (float) Multiplier
//@returns (float) Oscillator value
customOsc(float src, int len, float mult) =>
    // ...

//@type Trade information container
//@field entryTime Entry timestamp
//@field entryPrice Entry price
//@field qty Position size
type TradeInfo
    int entryTime
    float entryPrice
    float qty

//@enum Signal direction
//@field buy Buy signal
//@field sell Sell signal
enum Signal
    buy = "Buy"
    sell = "Sell"
```

### Performance Tips
```pine
// 1. Use built-in TA functions (optimized C++)
// SLOW:
float sum = 0.0
for i = 0 to len - 1
    sum += close[i]
float avg = sum / len

// FAST:
float avg = ta.sma(close, len)

// 2. Cache repeated calculations
float rsi14 = ta.rsi(close, 14)
float rsi14_1 = rsi14[1]  // Don't call ta.rsi again!

// 3. Use var for heavy objects
var array<float> bigArray = array.new<float>(10000)
// Don't recreate every bar!

// 4. Limit drawing objects
indicator("Name", max_lines_count=500, max_labels_count=500)

// 5. Use methods for chaining (cleaner, same performance)
arr.push(1).push(2).push(3)

// 6. Profile with Pine Profiler (Ctrl+Shift+P in Editor)
```

---

## Advanced Patterns

### Pattern 1: State Machine with Enums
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

### Pattern 2: Multi-Timeframe Analysis
```pine
//@version=6
indicator("MTF Analysis", overlay=true)

string htf = input.timeframe("4H", "HTF")
[htfOpen, htfHigh, htfLow, htfClose] = request.security(
    syminfo.tickerid, htf, [open, high, low, close],
    lookahead=barmerge.lookahead_off)

// HTF trend
htfTrend = ta.sma(htfClose, 50) > ta.sma(htfClose, 200)

// LTF entry with HTF filter
longEntry = ta.crossover(ta.rsi(close, 14), 30) and htfTrend
shortEntry = ta.crossunder(ta.rsi(close, 14), 70) and not htfTrend

plotshape(longEntry, "Long", shape.triangleup, location.belowbar, color.green)
plotshape(shortEntry, "Short", shape.triangledown, location.abovebar, color.red)
```

### Pattern 3: Dynamic Support/Resistance with Lines
```pine
//@version=6
indicator("Dynamic S/R", overlay=true, max_lines_count=500)

int leftBars = input.int(10, "Left Bars")
int rightBars = input.int(10, "Right Bars")

float ph = ta.pivothigh(leftBars, rightBars)
float pl = ta.pivotlow(leftBars, rightBars)

var line resistance = na
var line support = na

if not na(ph)
    resistance := line.new(bar_index - rightBars, ph, bar_index, ph, 
        extend=extend.right, color=color.red, width=2)
    line.delete(resistance[1])  // Delete previous

if not na(pl)
    support := line.new(bar_index - rightBars, pl, bar_index, pl,
        extend=extend.right, color=color.green, width=2)
    line.delete(support[1])
```

### Pattern 4: Trade Management with UDTs
```pine
type TradePlan
    float entryPrice
    float stopLoss
    float takeProfit
    float qty
    string id
    int entryTime

var array<TradePlan> activeTrades = array.new<TradePlan>()

// Entry
if longCondition
    TradePlan plan = TradePlan.new(
        entryPrice = close,
        stopLoss = close * 0.98,
        takeProfit = close * 1.04,
        qty = calcQty(),
        id = "Long_" + str.tostring(bar_index),
        entryTime = time
    )
    activeTrades.push(plan)
    strategy.entry(plan.id, strategy.long, qty=plan.qty)

// Management (run on every bar)
for [i, plan] in activeTrades
    if plan.id != ""
        // Check stop loss
        if low <= plan.stopLoss
            strategy.exit(plan.id + "_SL", plan.id, stop=plan.stopLoss)
            plan.id := ""  // Mark as closed
        // Check take profit
        else if high >= plan.takeProfit
            strategy.exit(plan.id + "_TP", plan.id, limit=plan.takeProfit)
            plan.id := ""

// Cleanup closed trades
// (In practice, use a separate loop or filter)
```

### Pattern 5: Custom Session Logic
```pine
//@version=6
indicator("Session Logic")

// Define sessions
type Session
    string name
    int startHour
    int startMin
    int endHour
    int endMin

Session asia = Session.new("Asia", 0, 0, 8, 0)
Session london = Session.new("London", 8, 0, 16, 0)
Session ny = Session.new("NY", 13, 0, 21, 0)

bool inSession(Session s) =>
    int currHour = hour(time, "UTC")
    int currMin = minute(time, "UTC")
    int startMin = s.startHour * 60 + s.startMin
    int endMin = s.endHour * 60 + s.endMin
    int currMinOfDay = currHour * 60 + currMin
    currMinOfDay >= startMin and currMinOfDay < endMin

bool asiaSession = inSession(asia)
bool londonSession = inSession(london)
bool nySession = inSession(ny)

// Session-specific logic
float asiaHigh = ta.highest(high, 240)  // 4H
float asiaLow = ta.lowest(low, 240)

plot(asiaSession ? asiaHigh : na, "Asia High", color.blue)
plot(asiaSession ? asiaLow : na, "Asia Low", color.red)
```

### Pattern 6: Alert System with Rich Data
```pine
//@version=6
strategy("Alert Strategy")

// Condition
longCond = ta.crossover(ta.sma(close, 10), ta.sma(close, 30))

if longCond
    strategy.entry("Long", strategy.long)
    // Alert with rich message
    alert("LONG ENTRY: " + syminfo.ticker + " @ " + str.tostring(close, format.mintick) +
          " | SL: " + str.tostring(close * 0.98, format.mintick) +
          " | TP: " + str.tostring(close * 1.04, format.mintick),
          alert.freq_once_per_bar_close)

// Using strategy.alert_message for default
strategy("My Strat", 
    default_alert_message = "{{strategy.order.action}} {{strategy.market_position}} @ {{close}}")

// alertcondition (for indicators)
alertcondition(longCond, "Long Signal", "RSI crossed above 30")
```

---

## Performance Optimization

### 1. Use Built-in Functions
```pine
// TA namespace (C++ optimized)
ta.sma(), ta.ema(), ta.rsi(), ta.macd(), ta.bb(), ta.atr()
ta.crossover(), ta.crossunder(), ta.cross()
ta.highest(), ta.lowest(), ta.highestbars(), ta.lowestbars()
ta.change(), ta.percentchange(), ta.log()
```

### 2. Math Namespace
```pine
math.abs(), math.min(), math.max(), math.sum(), math.avg()
math.stdev(), math.variance(), math.corr()
math.sqrt(), math.pow(), math.log(), math.exp()
math.sin(), math.cos(), math.tan()
math.round(), math.floor(), math.ceil()
```

### 3. Array Methods (v6+)
```pine
// Instead of loops
arr.sum(), arr.avg(), arr.min(), arr.max()
arr.stdev(), arr.variance()
arr.sort(), arr.sort(descending=true)
arr.indexof(val), arr.lastindexof(val)
arr.includes(val)
```

### 4. String Functions
```pine
str.tostring(val, format.mintick)
str.format("Price: {0}, Change: {1}%", close, change)
str.split("a,b,c", ",")
str.replace("hello", "l", "x")
str.contains("hello", "ell")
```

### 5. Time Functions
```pine
time(timeframe)           // Current bar time in TF
timeframe.period          // Current TF string ("1D", "4H")
timeframe.multiplier      // TF multiplier (1, 4, etc.)
timeframe.isseconds, .isminutes, .ishours, .isdaily, .isweekly, .ismonthly
second(), minute(), hour(), dayofweek(), month(), year()
```

### 6. Chart Info
```pine
syminfo.tickerid          // Full symbol (BINANCE:BTCUSDT)
syminfo.ticker            // Symbol only (BTCUSDT)
syminfo.prefix            // Exchange prefix (BINANCE)
syminfo.session           // Session type
syminfo.mintick           // Minimum tick size
syminfo.type              // Symbol type (crypto, stock, etc.)
chart.fg_color            // Chart foreground color
chart.bg_color            // Chart background color
```

---

## Quick Reference: v6 Keywords

### Declaration Keywords
```pine
indicator  strategy  library  import  export
```

### Type Keywords
```pine
int  float  bool  color  string
line  label  box  polyline  table
array  matrix  map
chart.point  footprint  volume_row
tile.table  tile.chart  tile.chart.plot
```

### Variable Keywords
```pine
var  varip  const
```

### Structure Keywords
```pine
if  else  switch  for  while  break  continue  return
type  enum  method
```

### Input Keywords
```pine
input.int  input.float  input.bool  input.color  input.string
input.source  input.time  input.timeframe  input.symbol  input.enum
```

### Request Keywords
```pine
request.security  request.dividends  request.splits
request.earnings  request.quandl  request.cboe
request.financial  request.currency_rates  request.economic
```

### Bar State
```pine
barstate.ishistory  barstate.isrealtime  barstate.isconfirmed
barstate.isfirst  barstate.islast  barstate.islastconfirmedhistory
```

---

## Common Gotchas & Solutions

| Issue | Solution |
|-------|----------|
| "Cannot use 'series' as 'simple'" | Use `request.security` with dynamic requests, or restructure logic |
| "Loop runs infinitely" | Cache array size before loop: `size = arr.size()` |
| "Variable not initialized" | Use `var` with initial value: `var float x = 0.0` |
| "Repainting on realtime" | Wrap in `if barstate.isconfirmed` or use `varip` |
| "UDT field cannot use []" | Store in variable first: `temp = obj.field; temp[1]` |
| "bool cannot be na" | Initialize bool explicitly: `bool b = false` |
| "Offset cannot be series" | Use `plot(..., offset = -5)` with const int |
| "Max lines/labels exceeded" | Increase `max_lines_count` in declaration, or delete old objects |

---

## Resources

- **Official Docs**: https://www.tradingview.com/pine-script-docs/
- **Reference**: https://www.tradingview.com/pine-script-reference/v6/
- **Migration Guide**: https://www.tradingview.com/pine-script-docs/migration-guides/to-pine-version-6/
- **Release Notes**: https://www.tradingview.com/pine-script-docs/release-notes/
- **Pine Editor**: Built into TradingView (Ctrl+/ to comment, Ctrl+Shift+P for profiler)

---

*This guide is based on Pine Script v6 documentation as of 2024-2026. Features may continue to evolve.*