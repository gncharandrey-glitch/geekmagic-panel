# GeekMagic Weather Panel (ESPHome)

An animated full-scene weather clock for the **GeekMagic** smart clock
(ESP8266 / ESP12E) with a 240×240 **ST7789** SPI display. The whole screen is
one living picture — no widgets, just a landscape that changes with the real
world:

- **Sun and moon travel along an arc** from sunrise to sunset; the schedule
  comes from Home Assistant (`sun.sun`), so it is always correct for *your*
  location.
- **Sky colour follows the real solar elevation**: blue at midday, orange
  around 0°, fading to black as the sun sinks below −18°.
- **Seasons on the ground**: green spring grass, deep summer green, autumn
  gold, winter snow field — with matching foliage colour on the tree.
- **Weather-driven animation**: real 7×7-pixel snowflakes fall at two depths,
  slanted rain streaks (ready to be tied to wind speed), everything gets
  denser as intensity grows.
- **Analog clock** with triangular hands and a second hand, auto-contrasting
  dial (dark steel on bright skies, light lines at night).
- **Temperature** top-right with an outlined font, **date and weekday**
  bottom-left, and a **connection LED** top-left (green = Home Assistant API
  connected).

## What it looks like

**Day** — sun on its arc, blue sky, green field:

![GeekMagic panel, day scene](day.jpg)

**Night** — moon, dark dial, stars out:

![GeekMagic panel, night scene](night.jpg)  

## Live preview

**[Open the live preview](https://gncharandrey-glitch.github.io/geekmagic-panel/preview.html)** —
it is a pixel-exact emulation of the render lambda (the same constants,
formulas and colour math, 1 canvas pixel = 1 device pixel). Sliders let you
scrub time, date, weather condition and cloud cover to see every scene the
device can draw. The page is served by GitHub Pages from this repository, so
it stays in sync with the code.

## Requirements

- GeekMagic clock (ESP8266, ESP-12E) or any ESP8266 with an ST7789 240×240
  display wired to the same pins
- Home Assistant 2024+ with the ESPHome integration
- ESPHome 2026.8+ (earlier versions may work, untested)

### Wiring / pins (as configured)

| Function      | GPIO   |
|---------------|--------|
| SPI CLK       | GPIO14 |
| SPI MOSI      | GPIO13 |
| Display DC    | GPIO00 |
| Display Reset | GPIO02 |
| Backlight PWM | GPIO05 (inverted) |

## Installation

1. Put `geekmagic.yaml` into your ESPHome config folder.
2. Create `secrets.yaml` with your `wifi_ssid` / `wifi_password`.
3. Edit the `substitutions:` block — this is the only required configuration:

```yaml
substitutions:
  utc_offset_sec: "32400"    # your civil UTC offset in seconds (UTC+9 = 32400)
  weather_entity: "weather.forecast_home_assistant"  # your weather entity id
```

4. Flash over USB once, then everything updates over Wi-Fi (OTA).

No other setup is needed: the clock, sunrise/sunset and solar elevation are
read from Home Assistant automatically. If `sun.sun` is unavailable, the
panel falls back to 08:10 / 16:20 until the API connects.

## How it works (notes for tinkerers)

- **Timezone**: HA always reports `next_rising` / `next_setting` in UTC. The
  device runs its time component at `UTC0` and applies your civil offset
  (`utc_offset_sec`) in the render lambda, so the sun position and the clock
  hands always agree.
- **Performance**: a full frame takes ~650 ms on ESP8266 at 80 MHz. The
  config deliberately avoids unscheduled redraws (rare sensors do not call
  `component.update`; the frame refreshes on the 1 s interval tick instead)
  and skips rendering entirely until time is synchronised — this keeps the
  main loop responsive enough for Wi-Fi and the API connection.
- **Monitoring**: the firmware publishes a Wi-Fi RSSI sensor and logs
  `free_heap` every minute — watch those graphs if you suspect instability.
- **Animation timing**: snow/rain move by *elapsed time* (px/s), not per
  frame, so animation speed is stable even when the frame rate wobbles.

## Files

| File            | Purpose                                          |
|-----------------|--------------------------------------------------|
| `geekmagic.yaml`| ESPHome configuration (flash this)               |
| [`preview.html`](https://gncharandrey-glitch.github.io/geekmagic-panel/preview.html) | Browser preview of the screen, pixel-exact (live) |
| `README.md`     | This file                                        |

## License

MIT — do whatever you like, attribution appreciated.
