# Setup
See the [setup table details](https://github.com/sysl-dev/Patchwork/wiki/Library:-Quilt-Utilities) on the main page.

# clock_format
Creates the following function:
```lua
Utilities.number.clock_format(time_seconds, settings)
```
This will take a number and convert it to a formatted string.
```lua
Utilities.number.clock_format(61)
-- 00:01:01
Utilities.number.clock_format(62, {hour_minute = true})
-- 01:02
Utilities.number.clock_format(62, {hour_minute = true})
-- 00:01
Utilities.number.clock_format(62, {minute_second = true})
-- 01:02
Utilities.number.clock_format(62, {second = true})
-- 02
```

# cash_format
Creates the following function:
```lua
Utilities.number.cash_format(money_value, settings)
```
This will take a number and convert it to a formatted string.
```lua
Utilities.number.cash_format(1000.95, {no_cents = true})
-- 1,000
Utilities.number.cash_format(1000.95)
-- 1,000.95
```