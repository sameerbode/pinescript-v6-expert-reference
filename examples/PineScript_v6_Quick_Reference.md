# Pine Script v6 - Quick Reference Card

## Script Template
```pine
//@version=6
indicator("Name", overlay=true, max_lines_count=500, max_labels_count=500)
// or
strategy("Name", overlay=true, initial_capital=10000, currency=currency.USD,
         commission_type=strategy.commission.percent, commission_value=0.1,
         default_qty_type=strategy.percent_of_equity, default_qty_value=10)
```

## Variable Declarations
```pine
// Basic
int x = 10
float y = 1.5
bool z = true
color c = color.red
string s = "text"

// Persistent (across bars)
var int persistent = 0
varip int tickPersistent = 0

// Constant (compile-time)
const float PI = 3.14159

// With type annotation
array<float> arr = array.new<float>(10)
map<string, int> m = map.new<string, int>()
```

## Inputs
```pine
// Basic
input.int(14, "Length", minval=1)
input.float(2.0, "Mult", step=0.1)
input.bool(true, "Show")
input.color(color.blue, "Color")
input.source(close, "Source")
input.string("AAPL", "Symbol", options=["AAPL","MSFT"])
input.timeframe("1D", "Timeframe")
input.time(timestamp("2024-01-01"), "Time")
input.symbol("BINANCE:BTCUSDT", "Symbol")
input.enum(MyEnum.val1, "Enum")

// Grouped & Inlined
grp = "Settings"
input.int(10, "A", inline="row1", group=grp)
input.int(20, "B", inline="row1", group=grp)
```

## Type System (Qualifiers: const < input < simple < series)
```pine
// Function accepting simple (also takes const, input)
myFunc(simple int len) => ta.sma(close, len)

// Cannot pass series to simple parameter
// myFunc(bar_index)  // ERROR: bar_index is series
```

## Control Structures
```pine
// if-else (expression)
color c = close > open ? color.green : color.red
color c = if close > open
    color.green
else
    color.red

// if-else (statement)
if condition
    // do something
else if otherCondition
    // do other
else
    // default

// switch (expression)
string s = switch x
    1 => "One"
    2 => "Two"
    => "Other"

// switch (statement)
switch trend
    1 => strategy.entry("Long", strategy.long)
    -1 => strategy.entry("Short", strategy.short)

// for loop (v6: dynamic boundary!)
for i = 0 to 10
    // body
for i = 0 to 100 by 2
    // step
for i = 10 to 0
    // reverse

// for...in (preferred for collections)
for item in array
    // item
for [i, item] in array
    // index & item
for [key, val] in map
    // key & value

// while
while condition
    // body
```

## Loops - Key v6 Changes
```pine
// ⚠️ DANGER: Boundary re-evaluated each iteration!
var array<int> arr = array.new<int>()
for i = 0 to array.size(arr)  // INFINITE LOOP!
    arr.push(i)

// ✅ FIX: Cache boundary
int size = array.size(arr)
for i = 0 to size
    arr.push(i)

// ✅ BETTER: Use for...in
for val in arr
    // process val

// Loop returns last expression value
float sum = for i = 1 to 10
    i * 2
// sum = 20

// var + loop = runs ONCE only!
var float wrong = for i = 1 to 10  // Only first iteration!
    i * 2

// Fix:
var float right = 0.0
right := for i = 1 to 10
    i * 2
```

## Functions
```pine
// Single-line
add(a, b) => a + b

// Multi-line
myFunc(int len, float mult) =>
    float sum = 0.0
    for i = 0 to len - 1
        sum += close[i]
    sum / len * mult

// With defaults
myFunc(int len = 14, float mult = 2.0) => ta.sma(close, len) * mult

// Call with named args
myFunc(len=20, mult=3.0)

// Tuple return
[macd, signal, hist] = ta.macd(close, 12, 26, 9)

// Documentation
//@function Description
//@param len Length
//@returns SMA value
```

## User-Defined Types (UDTs)
```pine
// Definition
type TradeInfo
    int entryTime
    float entryPrice
    float qty
    string side = "long"
    
    method pnl(TradeInfo this, float currentPrice) =>
        this.side == "long" ? (currentPrice - this.entryPrice) * this.qty
                            : (this.entryPrice - currentPrice) * this.qty

// Creation
var TradeInfo trade = na
trade := TradeInfo.new(time, close, 1.0, "long")
trade := TradeInfo.new(entryTime=time, entryPrice=close, qty=1.0)

// Access
trade.entryPrice
trade.qty := 2.0  // Reassignment with :=

// Collections of UDTs
var array<TradeInfo> trades = array.new<TradeInfo>()
trades.push(trade)
for t in trades
    float p = t.pnl(close)
```

## Enums
```pine
// Definition
enum Signal
    BUY = "Buy Signal"
    SELL = "Sell Signal"
    HOLD = "Hold"

// Usage
Signal current = Signal.HOLD
current := Signal.BUY

// In switch
string desc = switch current
    Signal.BUY => "Long"
    Signal.SELL => "Short"
    => "Flat"

// Enum input (dropdown shows titles)
Signal inputSig = input.enum(Signal.HOLD, "Signal")

// Map with enum keys (type-safe!)
map<Signal, int> counts = map.new<Signal, int>()
counts.put(Signal.BUY, 5)
```

## Methods
```pine
// Built-in (dot notation)
arr.get(0)           // instead of array.get(arr, 0)
arr.push(1.0)        // instead of array.push(arr, 1.0)
lbl.set_text("Hi")   // instead of label.set_text(lbl, "Hi")

// Custom method for UDT
method describe(TradeInfo this) =>
    this.side + " @ " + str.tostring(this.entryPrice)

// Custom method for built-in type
method fixedQueue(array<float> arr, float val, int maxSize) =>
    arr.push(val)
    while arr.size() > maxSize
        arr.shift()
    arr

// Usage
arr.fixedQueue(close, 20)
trade.describe()
```

## Arrays
```pine
// Creation
array.new<float>(10)           // size 10, filled with na
array.new<float>(5, close)     // size 5, filled with close
array.from(1.0, 2.0, 3.0)      // from values
array.copy(otherArr)           // copy

// Access
arr.get(0)         // first
arr.get(-1)        // last (v6+)
arr.first()        // first
arr.last()         // last
arr.set(0, 100.0)  // set

// Modify
arr.push(1.0)      // add to end
arr.unshift(1.0)   // add to start
arr.insert(2, 1.0) // insert at index
arr.pop()          // remove & return last
arr.shift()        // remove & return first
arr.remove(2)      // remove at index
arr.clear()        // remove all

// Properties
arr.size()
arr.is_empty()

// Search
arr.indexof(1.0)
arr.lastindexof(1.0)
arr.includes(1.0)

// Math
arr.sum()
arr.avg()
arr.min()
arr.max()
arr.stdev()
arr.variance()

// Sort
arr.sort()
arr.sort(descending=true)

// Slice
arr.slice(0, 5)  // elements 0-4
```

## Matrices
```pine
matrix.new<float>(3, 4, 0.0)  // 3 rows, 4 cols
matrix.from([[1,2],[3,4]])

mat.get(0, 1)        // row 0, col 1
mat.set(0, 1, 100.0)
mat.get_row(0)       // array of row 0
mat.get_col(1)       // array of col 1
mat.rows(), mat.cols()
mat.add(other), mat.mul(other), mat.mul(2.0)
mat.transpose()
mat.det(), mat.inv()  // square only
```

## Maps
```pine
map.new<string, float>()

m.put("key", 1.0)
m.get("key")           // returns na if not found
m.get("key", 0.0)      // with default
m.contains("key")
m.remove("key")
m.clear()
m.size()
m.keys()    // array of keys
m.values()  // array of values

// Iteration
for [key, val] in m
    // ...
```

## Drawing Objects
```pine
// Lines
line.new(x1, y1, x2, y2, xloc, extend, color, style, width)
line.new(p1, p2, xloc, extend, color, style, width)  // chart.points
line.set_x1(id, x1), line.set_y1(id, y1), etc.
line.delete(id)
line.all  // array of all lines

// Boxes
box.new(left, top, right, bottom, border_color, border_width, border_style, bgcolor, xloc)

// Polylines
polyline.new(array<chart.point> points, closed, color, style, width)

// Chart Points
chart.point.now(price)              // current bar
chart.point.from_index(index, price) // specific bar
chart.point.from_time(time, price)   // specific time

// Labels
label.new(x, y, text, xloc, yloc, color, style, textcolor, size)
label.set_text(id, "New text")
label.delete(id)

// Constants
xloc.bar_index, xloc.bar_time
extend.none, extend.left, extend.right, extend.both
line.style_solid, line.style_dashed, line.style_dotted
label.style_label_up, label.style_circle, label.style_arrowup, etc.
yloc.price, yloc.abovebar, yloc.belowbar
```

## Tables
```pine
// Creation
var table tbl = table.new(position.top_right, cols, rows,
    border_width=1, border_color=color.white,
    frame_width=2, frame_color=color.gray)

// Cells
table.cell(tbl, col, row, "text", 
    text_color=color.white, bgcolor=color.blue,
    text_size=size.normal, text_align=text.align_center)

// Merge
table.merge_cells(tbl, col1, row1, col2, row2)

// Positions
position.top_left, position.top_center, position.top_right
position.middle_left, position.middle_center, position.middle_right
position.bottom_left, position.bottom_center, position.bottom_right
```

## Tiles (v6 New!)
```pine
// Tile Chart
tile.chart chart = tile.chart("Title", "Desc", 
    x_format=tile.format.datetime, y_format=tile.format.number)
tile.chart.plot plot = chart.plot("Name", style=plot.style_columns)
chart.push_x(time)
plot.set_y(chart.length()-1, value, color)

// Tile Table
tile.table.header_cell h = tile.table.header_cell("Col", tile.format.number)
tile.table table = tile.table("Title", "Desc", headers=[h])
table.cell(col, row, "value")

// Formats
tile.format.datetime, tile.format.number, tile.format.percent, tile.format.volume
```

## Request Functions (Multi-Timeframe)
```pine
// Basic
request.security(symbol, timeframe, expression, 
    lookahead=barmerge.lookahead_off,  // default
    gaps=barmerge.gaps_off,            // default
    calc_bars_count=100)

// Multiple values
[o, h, l, c] = request.security(sym, tf, [open, high, low, close])

// Dynamic (v6 default - works in loops, conditionals!)
for sym in symbols
    request.security(sym, "1D", close)  // ✅ Works in v6!

// Other request functions
request.dividends(symbol, tf, field)
request.splits(symbol, tf, field)
request.earnings(symbol, tf, field)
request.currency_rates(base, quote)
request.economic(country, field)
```

## Strategy Commands
```pine
// Entries
strategy.entry("ID", strategy.long, qty=1, limit=na, stop=na)
strategy.entry("ID", strategy.short, qty=1)

// Orders (limit/stop)
strategy.order("ID", strategy.long, limit=price, qty=1)
strategy.order("ID", strategy.short, stop=price, qty=1)

// Exits
strategy.exit("ExitID", "EntryID", 
    limit=takeProfit, stop=stopLoss,
    trail_price=trailActivation, trail_offset=trailDistance,
    profit=2.0, loss=1.0)  // relative %

// Close
strategy.close("ID", qty=1, comment="Close")
strategy.close_all(comment="Close All")

// Cancel
strategy.cancel("ID")
strategy.cancel_all()

// Position info
strategy.position_size      // +long, -short, 0
strategy.position_avg_price
strategy.equity
strategy.netprofit
strategy.closedtrades
strategy.opentrades
```

## Key Built-ins
```pine
// TA
ta.sma(src, len), ta.ema(src, len), ta.rsi(src, len)
ta.macd(src, fast, slow, signal)
ta.bb(src, len, mult)
ta.atr(len), ta.adx(len), ta.dmi(len, len)
ta.crossover(a, b), ta.crossunder(a, b), ta.cross(a, b)
ta.highest(src, len), ta.lowest(src, len)
ta.change(src, len), ta.percentchange(src, len)

// Math
math.min(a, b), math.max(a, b), math.abs(x)
math.sum(src, len), math.avg(src, len)
math.stdev(src, len), math.sqrt(x), math.pow(x, y)
math.round(x), math.floor(x), math.ceil(x)

// String
str.tostring(val, format.mintick)
str.format("Price: {0}", close)
str.split("a,b,c", ",")
str.replace("hello", "l", "x")

// Time
time(timeframe), timeframe.period, timeframe.multiplier
hour(time), minute(time), dayofweek(time), month(time), year(time)
timestamp("2024-01-01 09:30")

// Chart Info
syminfo.tickerid, syminfo.ticker, syminfo.prefix
syminfo.mintick, syminfo.type
chart.fg_color, chart.bg_color

// Bar State
barstate.ishistory, barstate.isrealtime, barstate.isconfirmed
barstate.isfirst, barstate.islast, barstate.islastconfirmedhistory
```

## Anti-Repainting Patterns
```pine
// 1. Only plot on confirmed bars
plot(barstate.isconfirmed ? value : na)

// 2. HTF with lookahead_off (default)
request.security(sym, tf, close, lookahead=barmerge.lookahead_off)

// 3. varip for realtime without rollback
varip float realtimeHigh = na
if barstate.isrealtime
    realtimeHigh := math.max(realtimeHigh, high)

// 4. Strategy: calc_on_every_tick=false (default)
strategy("Name", calc_on_every_tick=false)

// 5. History refs only on global scope
float gClose = close  // Global
if condition
    plot(gClose[1])  // Safe
```

## Performance Tips
```pine
// ✅ Use built-in TA (C++ optimized)
ta.sma(close, 20)

// ❌ Avoid manual loops for standard calculations
float sum = 0
for i = 0 to 19
    sum += close[i]

// ✅ Cache repeated calculations
float rsi14 = ta.rsi(close, 14)
float rsi14_1 = rsi14[1]

// ✅ Use var for heavy objects
var array<float> bigArr = array.new<float>(10000)

// ✅ Limit drawings
indicator("Name", max_lines_count=500, max_labels_count=200)

// ✅ Profile: Ctrl+Shift+P in Pine Editor
```

## Common Gotchas
| Issue | Solution |
|-------|----------|
| `series` where `simple` needed | Restructure or use dynamic requests |
| Infinite loop | Cache array size before `for` loop |
| Variable not initialized | Use `var` with initial value |
| Repainting on realtime | Use `barstate.isconfirmed` or `varip` |
| `[]` on UDT field | Store in temp variable first |
| `bool` cannot be `na` | Initialize explicitly: `bool b = false` |
| Offset not `const` | Use literal int |
| Max drawings exceeded | Increase `max_lines_count` etc. |

## Keyboard Shortcuts (Pine Editor)
- `Ctrl+/` - Comment/uncomment
- `Ctrl+Shift+P` - Open Profiler
- `Ctrl+S` - Save
- `Ctrl+Enter` - Add to chart
- `Alt+Click` - Multi-cursor