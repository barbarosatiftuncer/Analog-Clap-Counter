# Analog Clap Counter

A sound-activated counter that detects hand claps and shows the count on a 7-segment display, without a microcontroller.

*EEE307 Analog Electronics Laboratory final project, Izmir Katip Celebi University.*

<img width="605" alt="Clap counter circuit" src="https://github.com/user-attachments/assets/2e8249c9-f3b9-4fa9-86d7-aa75fc8491c8" />

## How it works

| Stage | Part | What it does |
|---|---|---|
| 1. Sense and amplify | MAX4466 microphone module | Raises the microphone signal from about 6 mV to several hundred millivolts |
| 2. Clean up | NE555, monostable mode | Turns each clap into one pulse of about 0.52 s |
| 3. Count and display | CD4026 | Counts the pulses from 0 to 9 and drives the display directly |

A single clap creates echoes and several voltage spikes, which would be counted more than once. The NE555 ignores them while its pulse is active. The pulse length is set by a 10 kΩ resistor and a 47 µF capacitor:

$$T = 1.1 \times R \times C = 1.1 \times 10\ \text{k}\Omega \times 47\ \mu\text{F} \approx 0.52\ \text{s}$$

## Schematic

<img width="605" alt="Clap counter schematic" src="https://github.com/user-attachments/assets/6a3d6057-f6bc-4dce-a240-316fe92571ba" />

## Hardware

- MAX4466 microphone preamplifier module
- NE555 timer
- CD4026 decade counter and 7-segment driver
- Common-cathode 7-segment display
- Resistors: 10 kΩ, 2.2 kΩ, 330 Ω, 100 Ω
- 47 µF capacitor
- 5 V DC supply

## Testing

The NE555 pulse and the CD4026 counting were verified in Proteus before the circuit was built on a breadboard.

## Limitations

- The trigger depends only on loudness, so other sharp sounds, such as a knock on a table, are also counted. A band-pass filter or automatic gain control would help.
- Claps less than about half a second apart are counted as one.
