# ha-utility

A Home Assistant report that shows what makes up each power and gas bill at my house. It splits the bill into groups like the homelab, the kitchen and laundry appliances, the car and everything else, projects what the current bill will come to, and keeps a breakdown of every bill after it closes.

A utility bill is one big number, and this shows what's inside it. It works from smart plugs, appliance data, run times and the bills themselves. The numbers in the worked examples below are made up.

## What it does

- **Splits the current bill.** A donut chart for power and one for gas, with a tile for each group and appliance showing how much it used and what that cost.
- **Projects the final bill.** It estimates where the bill will land, next to the same bill a year ago and the change in dollars and percent.
- **Rolls over on its own.** When a new bill cycle starts, the finished one is saved and the meters go back to zero.
- **Keeps a bill history.** Pick any past bill to see its total, its rate, the year over year change and, for bills since the measuring started, the full breakdown.
- **Tunes itself.** Each real bill corrects the estimate for the part nothing measures.
- **Charts heating and cooling.** Furnace and AC hours by day, or by the hour for one day.

## Measured or estimated

Nothing here reads the breaker panel, so the split is by appliance or power strip, not by breaker.

**Power**

| What | How it's figured |
|---|---|
| Lab power strip | Measured by a metering smart plug |
| TV and living room strip | Measured by a metering smart plug |
| Fridge, washer, dryer | Measured by the appliances, read through SmartThings |
| Server rack | Estimated from the load percent the battery backup reports |
| Car charging | Calculated from the voltage and current the car reports, counted only when the voltage matches the outlet at home |
| AC and furnace blower | Estimated as run time from the thermostat times a fixed wattage |
| Lights | Estimated from which smart lights are on, how bright they are and a typical LED wattage |
| Everything else | Not measured, covered by a per day estimate |

**Gas**

| What | How it's figured |
|---|---|
| Furnace | Estimated as heating hours from the thermostat times its rated gas use |
| Oven and stove | Estimated as the hours the range says it's on times one average rate, since it doesn't report flame size |
| Water heater and fireplace | Not measured, covered by a per day estimate |

The power chart has four slices: office and lab, appliances and TV, the car, and general household. General household is whatever is left after the other three, so it holds the AC, blower, lights, kitchen, outlets and anything else.

## How it works

```
plugs, appliances, car, thermostat
              │
              ▼
   power and run time sensors  ──>  running totals  ──>  this cycle meters
                                                              │
                          unmeasured per day estimate  ──>    │
                                                              ▼
   Bill History  <──  new cycle starts  <──  projected bill and charts
        │
        └──>  the real bill is entered  ──>  estimate gets tuned
```

- **Sensors:** template sensors turn raw readings into watts or hours on, and integral helpers add those up over time.
- **Meters:** utility meter helpers count each one since the cycle started. Bill cycles don't line up with calendar months, so an automation resets them.
- **Bill History:** a Home Assistant to-do list. Each finished bill is one item, with the dates, cost, usage and meter readings packed into its description.

## The projected bill

Each part is projected in the way that suits it:

- **Things that come and go** (appliances, car, AC, blower, lights, furnace, oven and stove) are assumed to keep this cycle's pace.
- **The lab** runs all day, so it's the use so far plus its current watts for the days left.
- **The unmeasured part** is the per day estimate times the whole cycle.

The total is then priced as a fixed charge plus a price per unit. That fits a real bill better than one average rate, because the fixed charge is there no matter how little you use.

Example, on day 10 of a 30 day power cycle:

| Part | Math | kWh |
|---|---|---|
| Things that come and go | 80 kWh so far, times 30 / 10 | 240 |
| Lab | 40 kWh so far, plus 150 W for 20 more days | 112 |
| Unmeasured | 12 kWh a day, times 30 | 360 |
| **Projected** | | **712** |

With an example fixed charge of $10 and $0.15 per kWh, that's 10 + 0.15 × 712 = **$116.80**.

Gas works the same way. If the furnace, oven and stove used 8 therms by day 10 and the unmeasured part is 0.5 therm a day, the projection is 8 × 3 + 0.5 × 30 = 39 therms. At an example $8 fixed and $1.20 per therm, that's **$54.80**.

For the first two days of a cycle the pace means very little, so the page shows last year's usage for the same bill instead.

## When a bill cycle ends

1. Each cycle has a start date and an expected next start date. Once a day, and again whenever Home Assistant starts, an automation checks whether the next one has arrived.
2. If it has, that date becomes the new start date. The finished cycle is saved to Bill History with its meter readings, and the meters reset.
3. The next start date is set using the length of the same bill a year earlier, or 30 days if there isn't one.
4. The real bill shows up later. When I type in its cost and usage, they're filled in on the newest saved bill. Until then that bill shows up as estimated.

Bills outside 20 to 45 days are treated as date typos and not saved, and the same bill can't be saved twice.

In Bill History, general household is the real bill total minus the other three groups, and the water heater and fireplace are the real gas total minus the furnace, oven and stove. The parts add up to what I was billed, and any error in the other slices ends up in those two.

## How the unmeasured part tunes itself

When a real bill's usage is entered, the automation works out what nobody measured: the bill minus everything Home Assistant counted, divided by the days. Then it moves the per day estimate halfway toward that number and posts a notification with the math.

Example: a 30 day bill comes in at 900 kWh and Home Assistant counted 480. That leaves 420 kWh, or 14 a day. If the estimate was 12, it becomes 13.

Going halfway keeps one odd bill from throwing off the next projection, and a real change still catches up after a few bills.

## Limits

- **Samsung appliance data now needs a paid SmartThings API plan.** Without one, the fridge, washer, dryer and range stop reporting to Home Assistant. Their use goes missing from the current cycle, so the projection runs low. Once the real bill is in, it shows up under general household, or under the water heater for gas.
- **A device that goes quiet skews the tuning.** Its missing use looks unmeasured, so the next bill pushes the per day estimate up.
- **The projection leaves out the TV strip for now.** The strip is measured and shown, but its use isn't added to the projected total or the used so far number, so both run a little low.
- **Stove burner time isn't counted right now.** The range's burner sensor changed in Home Assistant, and the run time helper still needs to be pointed at the new one.
- **Run time estimates are rough.** The AC, blower, furnace, oven and stove use one fixed rate each, no matter how hard they're working.
- **Some upkeep is by hand.** Bills are typed in, prices need updating when rates change, and the list behind last year's numbers on the current page needs new bills added.

## Things I learned

- **An appliance that goes offline can lose energy.** My washer drops off the network when idle and often comes back with a higher total. The utility meter treated that as a new starting point and skipped the jump. A small sensor that holds the last good value fixed it.
- **Dropdowns filled by an automation don't survive a restart.** The bill pickers are rebuilt from Bill History each time Home Assistant starts.

## Built with

Home Assistant (template sensors, integral and utility meter helpers, automations, scripts and a to-do list), with [button-card](https://github.com/custom-cards/button-card), [ApexCharts Card](https://github.com/RomRider/apexcharts-card) and [card-mod](https://github.com/thomasloven/lovelace-card-mod) for the dashboard.

This is a personal project and isn't affiliated with Samsung, SmartThings or any utility company.
