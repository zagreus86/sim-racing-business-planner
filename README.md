# Sim Racing Business Planner

A simple, browser-based planning tool for a small, single-rig sim racing business. AI coded (I'm lazy, man).

**[Open the planner](https://zagreus86.github.io/sim-racing-business-planner/)**

## Why use it?

Real visitors won't follow the plan. Some days will be packed and others empty, so don't treat the numbers as a forecast. Use it to answer "what if" questions:

- How many bookings a day do I need to cover costs?
- What happens to profit if business is quiet?
- Is a price change or rig upgrade worth it?
- Can one rig handle the demand I'm hoping for?

Then compare the estimates with your actual bookings and adjust.

## Features

- **Simple layout** that's easy to read on desktop and phone
- **Summary card** with monthly net profit, payback period and daily bookings needed to break even
- **Rig usage bar** that warns when bookings exceed your open hours
- **Scenario previews** (Quiet, Normal, Busy) that update the whole page and keep your booking mix
- **Light and dark modes**
- **Motorsport-inspired themes**, plus a shuffle option
- **Smoother transitions and animations**, reduced if your device asks for less motion
- **Saved settings** in your browser, with a reset button

## Usage

1. Open the planner using the link above. No installation needed.
2. Enter your daily bookings, prices, schedule and costs.
3. Review the estimates, then try the scenarios.

Use a recent version of your browser so the themes display properly.

## Currency

The planner uses Philippine pesos (₱) by default since I'm a Philippine man. To use another currency, edit `index.html`:

1. Find and replace every `₱` with your currency symbol.
2. Update the prices and costs in the `defaults` list to fit your currency.
3. Optional: replace `en-PH` with your locale (for example, `ja-JP`) to change number formatting.

There's no currency converter. If you've already used the planner in your browser, click **Reset everything to defaults** to load your new values.

## How it calculates

- **Gross revenue** = (30-minute bookings × price + 1-hour bookings × price) × open days
- **Expenses** = daily electricity × open days + other monthly costs
- **Net profit** = gross revenue − expenses
- **Payback period** = total investment ÷ monthly net profit

## Transparency

- Coded with AI: GPT and Claude and assisted by me.
- The code was checked in an automated Chromium browser at desktop and phone widths. It hasn't been tested on every browser or device.
- The planner has no accounts or tracking. Your numbers are stored only in your own browser.

## Disclaimer

- Results are estimates based on what you enter, not financial, tax or legal advice.
- Net profit excludes taxes, financing and owner pay. It also excludes any cost you don't enter, such as rent or maintenance.
- Actual demand and earnings may differ. Keep proper business records and check the numbers before spending money.
- Team and brand themes are fan-inspired color schemes. This project is not affiliated with or endorsed by any team or brand. All names and trademarks belong to their owners.

## License

Copyright (c) 2026 Orion John

This project is licensed under the MIT License. See [LICENSE](LICENSE) for details.

You are free to use, modify, distribute and adapt this project, as long as you keep the copyright and license notice.
