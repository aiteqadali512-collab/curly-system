//@version=5
strategy("ATR Mean Reversion Strategy", overlay=true, initial_capital=10000, default_qty_type=strategy.percent_of_equity, default_qty_value=100, commission_type=strategy.commission.percent, commission_value=0.1)

// Inputs
SLx = input.float(1.5, "SL Multiplier", tooltip = "Multiplies ATR to widen stop on volatile assets, Higher values reduce risk:reward but increase winrate, Values below 1.2 are not recommended")
src = input(close, title="Source")
period = input.int(10, "ATR & MA PERIOD")

// Time Filter
i_startTime = input.time(title="Start Filter", defval=timestamp("01 Jan 1995 13:30 +0000"), group="Time Filter", tooltip="Start date & time to begin searching for setups")
i_endTime = input.time(title="End Filter", defval=timestamp("1 Jan 2099 19:30 +0000"), group="Time Filter", tooltip="End date & time to stop searching for setups")

// Trading Days & Hours Filter
useDaysFilter = input.bool(true, "Trading Days & Hours Filter", group="Session Filter")
tradeMon = input.bool(true, "Mon", inline="days", group="Session Filter")
tradeTue = input.bool(true, "Tue", inline="days", group="Session Filter")
tradeWed = input.bool(true, "Wed", inline="days", group="Session Filter")
tradeThu = input.bool(true, "Thu", inline="days", group="Session Filter")
tradeFri = input.bool(true, "Fri", inline="days", group="Session Filter")
tradeSat = input.bool(true, "Sat", inline="days", group="Session Filter")
tradeSun = input.bool(true, "Sun", inline="days", group="Session Filter")

sessionTime1 = input.bool(true, "Session 1", inline="s1", group="Session Filter")
session1Start = input.session("0000-2359", "", inline="s1", group="Session Filter")
sessionTime2 = input.bool(false, "Session 2", inline="s2", group="Session Filter")
session2Start = input.session("0200-0330", "", inline="s2", group="Session Filter")
sessionTime3 = input.bool(false, "Session 3", inline="s3", group="Session Filter")
session3Start = input.session("0600-0700", "", inline="s3", group="Session Filter")
sessionTime4 = input.bool(false, "Session 4", inline="s4", group="Session Filter")
session4Start = input.session("0400-0430", "", inline="s4", group="Session Filter")
sessionTime5 = input.bool(false, "Session 5", inline="s5", group="Session Filter")
session5Start = input.session("0800-1100", "", inline="s5", group="Session Filter")

closePosition = input.bool(false, "Close Position Outside Session", group="Session Filter")

// TP/SL Settings
tpSlType = input.string("Fixed TP/SL", "TP/SL Exit Type", options=["Fixed TP/SL", "Percentage", "ATR Based"], group="TP/SL Settings")
takeProfitPoints = input.float(2000, "Take Profit Target", group="TP/SL Settings")
useTakeProfit = input.bool(true, "Enable TP", inline="tp", group="TP/SL Settings")
stopLossPoints = input.float(500, "Stop Loss Target", group="TP/SL Settings")
useStopLoss = input.bool(true, "Enable SL", inline="sl", group="TP/SL Settings")

// Trailing Stop Settings
useTrailing = input.bool(false, "Enable Trailing Stop", group="Trailing Settings")
trailingTrigger = input.float(500, "Trailing Stop Trigger (Points)", group="Trailing Settings", tooltip="Profit in points before trailing activates")
trailingDistance = input.float(100, "Trailing Stop Distance (Points)", group="Trailing Settings", tooltip="Distance trailing stop follows price")
trailingStep = input.float(100, "Trailing Stop Step (Points)", group="Trailing Settings", tooltip="Minimum price movement to update trail")
disableTakeProfit = input.bool(false, "Disable Take Profit", group="Trailing Settings")

// Visual Settings
showBuyLabels = input.bool(true, "Show Buy Signals", group="Visual Settings")
showSellLabels = input.bool(true, "Show Sell Signals", group="Visual Settings")
showStopLabels = input.bool(true, "Show Stop Loss Signals", group="Visual Settings")

// Day filter
isDayAllowed = (tradeMon and dayofweek == dayofweek.monday) or 
               (tradeTue and dayofweek == dayofweek.tuesday) or 
               (tradeWed and dayofweek == dayofweek.wednesday) or 
               (tradeThu and dayofweek == dayofweek.thursday) or 
               (tradeFri and dayofweek == dayofweek.friday) or 
               (tradeSat and dayofweek == dayofweek.saturday) or 
               (tradeSun and dayofweek == dayofweek.sunday)

// Session filter
inSession1 = sessionTime1 ? not na(time(timeframe.period, session1Start)) : false
inSession2 = sessionTime2 ? not na(time(timeframe.period, session2Start)) : false
inSession3 = sessionTime3 ? not na(time(timeframe.period, session3Start)) : false
inSession4 = sessionTime4 ? not na(time(timeframe.period, session4Start)) : false
inSession5 = sessionTime5 ? not na(time(timeframe.period, session5Start)) : false

inSession = inSession1 or inSession2 or inSession3 or inSession4 or inSession5

// Combined filter
f_dateFilter = time >= i_startTime and time <= i_endTime
f_sessionFilter = useDaysFilter ? (isDayAllowed and inSession) : true
f_allowTrade = f_dateFilter and f_sessionFilter

// Calculations
atr = ta.atr(period)
emaValue = ta.ema(src, period)

// Convert points to price for current symbol
pointValue = syminfo.mintick * 10  // 1 point = 10 ticks typically
trailingTriggerPrice = trailingTrigger * syminfo.mintick
trailingDistancePrice = trailingDistance * syminfo.mintick
trailingStepPrice = trailingStep * syminfo.mintick

// Plot ATR bands and EMA
plot(open + atr, "Upper ATR Band", color=color.new(color.red, 50))
plot(open - atr, "Lower ATR Band", color=color.new(color.green, 50))
plot(emaValue, title="Mean", color=color.white, linewidth=2)

// Position tracking for labels and plots
var float entryPrice = na
var float currentStopPrice = na
var bool justEntered = false
var bool justExited = false
var bool hitStop = false

// Buy condition
buyCondition = low < (open - atr) and f_allowTrade

// Sell conditions (when in position)
inPosition = strategy.position_size > 0
sellCondition = (high > emaValue and inPosition and close < low[1]) or (high > (open + atr) and inPosition)

// Calculate stop loss
stopPrice = inPosition and not na(entryPrice) ? (entryPrice - SLx * atr) : na
stopCondition = inPosition and low < stopPrice

// Close position outside session
closeOutsideSession = closePosition and inPosition and not f_sessionFilter

// Strategy execution
if buyCondition and not inPosition
    // Calculate TP/SL levels
    var float tpLevel = na
    var float slLevel = na
    
    if useTakeProfit and not (useTrailing and disableTakeProfit)
        if tpSlType == "Fixed TP/SL"
            tpLevel := open + takeProfitPoints
        else if tpSlType == "Percentage"
            tpLevel := open * (1 + takeProfitPoints / 100)
        else if tpSlType == "ATR Based"
            tpLevel := open + (takeProfitPoints * atr)
    
    if useStopLoss
        if tpSlType == "Fixed TP/SL"
            slLevel := open - stopLossPoints
        else if tpSlType == "Percentage"
            slLevel := open * (1 - stopLossPoints / 100)
        else if tpSlType == "ATR Based"
            slLevel := open - (stopLossPoints * atr)
    
    // Entry
    strategy.entry("BUY", strategy.long)
    
    // Set exit strategy based on settings
    if useTrailing
        // Trailing stop with optional TP and initial SL
        trailTriggerLevel = open + trailingTriggerPrice
        
        if disableTakeProfit or na(tpLevel)
            // Trailing only with initial stop
            if not na(slLevel)
                strategy.exit("Exit", "BUY", stop=slLevel, trail_price=trailTriggerLevel, trail_offset=trailingDistancePrice)
            else
                strategy.exit("Exit", "BUY", trail_price=trailTriggerLevel, trail_offset=trailingDistancePrice)
        else
            // Trailing with TP
            if not na(slLevel)
                strategy.exit("Exit", "BUY", limit=tpLevel, stop=slLevel, trail_price=trailTriggerLevel, trail_offset=trailingDistancePrice)
            else
                strategy.exit("Exit", "BUY", limit=tpLevel, trail_price=trailTriggerLevel, trail_offset=trailingDistancePrice)
    else
        // Regular TP/SL without trailing
        if not na(slLevel) and not na(tpLevel)
            strategy.exit("Exit", "BUY", limit=tpLevel, stop=slLevel)
        else if not na(slLevel)
            strategy.exit("Exit", "BUY", stop=slLevel)
        else if not na(tpLevel)
            strategy.exit("Exit", "BUY", limit=tpLevel)
    
    entryPrice := open
    justEntered := true
    justExited := false
    hitStop := false
else
    justEntered := false

if sellCondition
    strategy.close("BUY", comment="SELL")
    justExited := true
    hitStop := false
    entryPrice := na
    
if stopCondition
    strategy.close("BUY", comment="STOP")
    justExited := true
    hitStop := true
    entryPrice := na

if closeOutsideSession
    strategy.close("BUY", comment="Session Close")
    justExited := true
    hitStop := false
    entryPrice := na

// Update stop price for plotting
if inPosition and not na(entryPrice)
    currentStopPrice := entryPrice - SLx * atr
else
    currentStopPrice := na

// Plot entry and stop levels
plot(inPosition ? entryPrice : na, "Entry Price", color=color.lime, style=plot.style_linebr, linewidth=2)
plot(currentStopPrice, "Stop Loss", color=color.red, style=plot.style_linebr, linewidth=2)

// Plot session background
bgcolor(useDaysFilter and not f_sessionFilter ? color.new(color.red, 95) : na, title="Outside Session")

// Labels
if justEntered and showBuyLabels
    label.new(bar_index, low, "BUY", style=label.style_label_up, color=color.green, textcolor=color.white, size=size.small)

if justExited and not hitStop and showSellLabels
    label.new(bar_index, high, "SELL", style=label.style_label_down, color=color.blue, textcolor=color.white, size=size.small)

if justExited and hitStop and showStopLabels
    label.new(bar_index, low, "STOP", style=label.style_label_down, color=color.red, textcolor=color.white, size=size.small)
