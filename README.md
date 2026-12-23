# Analog Clap Counter

A sound-activated counter that detects hand claps and shows the count from 00 to 99 on two 7-segment displays, without a microcontroller.

*EEE307 Analog Electronics Laboratory final project, Izmir Katip Celebi University, January 2026.*

![Clap counter on a breadboard, with both displays showing 0](docs/images/breadboard.jpg)

## How it works

```mermaid
flowchart LR
    A[MAX4466<br/>microphone module] --> B[NE555<br/>monostable]
    B --> C[CD4026<br/>ones]
    C -- carry out --> D[CD4026<br/>tens]
    C --> E[7-segment display]
    D --> F[7-segment display]
```

1. **Sense and amplify:** a clap gives only a few millivolts at the microphone (estimated at about 6 mV). The MAX4466 module amplifies it to a level that can trigger the timer. Its gain is adjustable.
2. **Clean up:** the NE555 triggers when its input drops below one third of the supply, which is about 1.67 V at 5 V. It then gives one pulse of fixed length, however long or loud the clap was.
3. **Count:** each rising edge of the pulse adds one to the first CD4026. Its carry output clocks the second CD4026 after every ten claps.
4. **Display:** the CD4026 also decodes the count, so each one drives its display directly.

A push button resets the count to 00, and an LED lights during each pulse.

### Why one clap counts once

A single clap creates echoes and several voltage spikes, which would be counted more than once. The NE555 ignores them while its pulse is active. The pulse length is set by a 10 kΩ resistor and a 47 µF capacitor:

$$T = 1.1 \times R \times C = 1.1 \times 10\ \text{k}\Omega \times 47\ \mu\text{F} \approx 0.52\ \text{s}$$

In testing, a larger capacitor made the counter more resistant to noise but slower to respond. A smaller one made it more sensitive but caused more false counts.

## Schematic

![Proteus schematic of the clap counter](docs/images/schematic.png)

In this simulation, the push button on the left takes the place of the microphone module.

## Hardware

| Part | Quantity | Purpose |
|---|:---:|---|
| MAX4466 microphone module | 1 | Sensing and amplification |
| NE555 timer | 1 | One pulse per clap |
| CD4026 counter and display driver | 2 | Ones and tens |
| 7-segment display, common cathode (5161AH) | 2 | Count from 00 to 99 |
| 10 kΩ resistor | 3 | Timing, trigger pull-up, reset pull-down |
| 220 Ω resistor and LED | 1 | Pulse indicator |
| 47 µF capacitor | 1 | Timing |
| Push button | 1 | Reset |

The circuit runs from a regulated 5 V supply.

## Results

- Each clap increased the count by one, at different clap intensities.
- The circuit ran steadily through extended tests, without unwanted resets or overheating.

## Limitations

- The trigger depends only on loudness, so other sharp sounds, such as a knock on a table, are sometimes counted. A band-pass filter or automatic gain control would help.
- Claps less than about half a second apart are counted as one.

## Repository structure

```
docs/images/    Photo and schematic used in this README
```

## Team

Barbaros Atıf Tunçer, Yahya Orçun Bilsel, Yusuf Baran Gazioğulları
