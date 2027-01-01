# ThermPort: a Mac temperature monitor that shows CPU and GPU temperature and fan speed in the menu bar

[简体中文](README.md) · **English**

![ThermPort in the Mac menu bar, showing temperature, fan, memory, CPU, GPU and more](https://thermport.com/screenshots/hero-menubar.png)

ThermPort is a system monitor for the Mac that we make. We wanted one that looks good, is simple to set up and stays light: the menu bar is something you see all day, so how it looks matters as much as what it can do.

It puts ten metrics in the menu bar, among them temperature, CPU, GPU, memory and fan speed. Click any of them for a live chart and the details. For M1–M6 Macs with macOS 14 or later, with a 14-day free trial and no sign-up.

- Website with an interactive menu bar: <https://thermport.com/>
- Download the trial (2.9 MB): <https://thermport.com/ThermPort-1.3.dmg>
- Guides: <https://thermport.com/guides/>

Or install it with Homebrew:

```bash
brew install --cask thermport/tap/thermport
```

## What it shows

| Metric | In the menu bar | In its panel |
|---|---|---|
| Temperature | CPU temperature | Every sensor, GPU temperature, thermal pressure, change over the last hour |
| Fan | Speed (rpm or percent) | Current and target speed of each fan |
| CPU | Usage | Load of each core, top processes, load average |
| GPU | Usage | GPU power, video memory, GPU temperature |
| Memory | Usage | Memory pressure, what uses it, swap, top processes |
| Battery | Charge | Health, cycle count, charging or discharging power, battery temperature |
| Network | Upload and download speed | Speed and IP address of each interface |
| Disk | Space used | Read and write speed, each volume, SSD temperature and health |
| Power | Whole-system power (watts) | Power of the CPU, GPU and memory |
| Wi-Fi | Signal strength | Signal and noise, rate, channel and band |

Every panel has a live chart, from the last 30 minutes to 24 hours.

You choose what to show, in which order, at what text size and how often it refreshes. There are 15 color themes, and you can set the color ranges of each metric yourself: values change color with load and temperature and adapt to the brightness behind the menu bar, so they stay readable on any wallpaper. You can also set an alert for any metric.

![Click the temperature in the menu bar for its live chart and the reading of every sensor](https://thermport.com/screenshots/temp-panel.png)

## How to see the temperature on a Mac

macOS does not show the temperature anywhere. Activity Monitor has tabs for CPU, memory, energy, disk and network, but none for temperature, and the chip's sensors can only be read by third-party apps.

**Without installing anything**, Terminal can tell you whether the Mac is being slowed down because of heat:

```bash
pmset -g therm
```

A `CPU_Speed_Limit` below 100 in the output means macOS is limiting the CPU. It shows no degrees, and a missing record is not proof that no throttling took place.

The often-quoted `sudo powermetrics --samplers smc` prints temperature and fan speed on Intel Macs only. Apple Silicon Macs do not have that sampler, so the command fails there.

**To see the degrees** with ThermPort:

1. Download it from the website, open the file and double-click ThermPort.
2. Temperature, fan, memory, CPU and other readouts appear in the menu bar.
3. Click the temperature for its chart and the reading of every sensor on the chip.

## What is normal

Typical ranges for a MacBook with an M1 to M5 chip:

| Situation | Typical CPU temperature |
|---|---|
| Idle, screen on | 35 to 45 °C |
| Browsing, writing, video calls | 50 to 70 °C |
| Exporting video, compiling, gaming | 85 to 100 °C |

Apple Silicon is designed to run close to 100 °C under sustained heavy load and to slow itself down long before any damage is possible. The number to watch is not the peak but whether the temperature comes back down when the load stops. More in [What is a normal CPU temperature for a MacBook?](https://thermport.com/guides/normal-cpu-temperature-macbook/)

## History and reports

We care about long-term data. How hot did the Mac get during last night's job? What was the load like over the past month? Did better cooling make a difference? Live readings alone can't answer that.

ThermPort keeps about 400 days of one-minute history and makes PDF or HTML reports for a day, week, month, quarter, year or any date range, covering hardware load, usage habits and active hours. It can email them to you on a schedule.

## How it compares with other Mac temperature monitors

There are several, each with its own focus:

- **Stats**: free and open source, covers a lot, for Intel and Apple Silicon. It has many settings, so the first setup takes a while.
- **Hot**: free and open source, shows only the CPU temperature and the thermal pressure. For people who want one number.
- **Macs Fan Control**: the free version shows every sensor and controls the fans. Its focus is the fans, not system monitoring.
- **iStat Menus**: paid, shows the most. For heavy users who want one tool for everything.
- **TG Pro**: paid, about temperature and fans, with the most options for controlling fans.
- **ThermPort**: paid. Worth a look if you care about how the menu bar looks, low resource use and long-term history. It cannot control fans and does not run on Intel Macs.

A fuller comparison is in [Mac menu bar monitors compared](https://thermport.com/guides/mac-menu-bar-system-monitors-compared/).

## Footprint and privacy

- Less than 4 MB on disk and about 20 MB of memory at idle.
- No background daemon.
- Does not collect usage data.
- 18 interface languages.

## Price and trial

One-time purchase: $3.99 for one Mac (Single), $7.99 for up to 3 Macs (Family), $19.90 for up to 10 Macs (Group). You can try it free for 14 days first, with every feature and no sign-up.

## Questions

**Can Activity Monitor show the CPU temperature?**
No. macOS has no built-in temperature display; a third-party app has to read the sensors.

**Is 90 °C dangerous for a Mac's CPU?**
Not in itself. Apple Silicon is designed to run close to 100 °C under sustained load and throttles itself for protection. Look at the thermal pressure as well: Nominal or Fair is within the normal working range.

**Why does another app show a different temperature?**
The chip has a dozen or more temperature sensors, and apps summarize them differently: some show the hottest one, some an average of the CPU sensors, and the two can differ by 5 to 10 °C under load. ThermPort shows the average in the menu bar and lists every sensor in the panel.

**What if the menu bar of a MacBook with a notch has no room?**
The metrics that do not fit go behind a button such as "+4"; click it to see them. With a display connected, the large display shows all of your metrics and the MacBook's own display as many as fit (this needs macOS 27).

**Can it control the fan speed?**
No. ThermPort only reads; it does not change the fans. For that, use Macs Fan Control or TG Pro.

## Feedback

This page is kept by the ThermPort team. ThermPort is not open source; the page is here to describe the app and to collect feedback. If you run into a problem or have a suggestion, open an issue here or write to <contact@thermport.com>.
