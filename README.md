# Real Time

In Transport Fever 3 the vehicles move at a normal pace, but the calendar races ahead: a short train ride eats up months, even on the slowest calendar speed. Real Time lets you set a date and a time of day, then calendar and day/night cycle run in real time. One minute in game is one real minute.

## Features

- Set date and time of day in a small window, or take the time from your PC clock
- Calendar and lighting run together in real time, the date changes at midnight
- Time lapse from 10x up to 3600x (one hour per second), only the clock speeds up, vehicles keep their normal speed
- Game speed (pause, 2x, 4x) applies to the clock too, so travel times always match the clock
- Clock shown in the game bar, one click opens the settings
- German, English and French

## Good to know

While real time is active the game calendar is paused and the mod advances the date itself at midnight. Because of that, durations in the finance window (for example loan terms) are shown in real time instead of calendar years. Loans themselves work normally.

## For mod authors

Other mods can read the current calendar day length from the game script state of `nalathan_echtzeit::/echtzeit/echtzeit.gs`: the field `dayMs` holds the simulation milliseconds per calendar day while real time is active, and is empty when the base game calendar runs. A calendar year is `dayMs * 365.25`. The economy year of the game (income, running costs, finance window per year) is not changed by this mod and stays `api.util.getDefaultYearDuration()`.

## Installation

Copy the folder `nalathan_echtzeit` into your Transport Fever 3 local mods folder and activate "Real Time" when loading a savegame.

## Feedback

Bug reports and feature requests are welcome through GitHub Issues. Please include mod version, game version and a short description of what happened. `stdout.txt` from the `crash_dump` folder helps if the game shows a Lua error.

## Download

Available on mod.io, also directly in game via the Mod Hub:

https://mod.io/g/transportfever3/m/real-time1

## Links

- Website: https://www.nalathan.de/
- YouTube: https://www.youtube.com/@nalathangaming
- mod.io: https://mod.io/g/transportfever3/m/real-time1
- Issues: https://github.com/Nalathan01/TF3_RealTime/issues
