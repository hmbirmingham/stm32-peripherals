# 04-spi: BME280 sensor and SSD1306 display, both over I2C

**The folder name is wrong, and it is kept only because the commits are under
it.** This project does not use SPI. It reads a BME280 environmental sensor
over I2C1, on the same bus as the SSD1306 display from `03-i2c`. SPI is where I
meant to take the BME280, since the part supports both, and the name was set
before I wired it. Nothing in this folder touches an SPI register:
`RCC_APB2ENR_SPI1EN` and `SPI_TIMEOUT` are defined and never used, and one dead
branch still carries a comment about MISO floating. Treat all of that as
leftovers, not as evidence of a driver.

If you are looking for SPI in this repository, there isn't any yet.

## What it does

Reads temperature, pressure and humidity from a BME280 and shows them on the
OLED, refreshed about every 250 ms. Before that it runs an I2C bus scan and
prints every address that acknowledges, which is the part I actually wanted:
it tells you whether the wiring is right before you start blaming the driver.

## Hardware

- STM32 Nucleo-F411RE
- BME280 breakout (I2C address 0x76 with SDO tied to GND, 0x77 if SDO is high
  or floating)
- SSD1306 128x64 OLED breakout (0x3C, or 0x3D if SA0 is high)
- 4.7 kOhm pull-ups on SDA and SCL to 3.3 V, unless the breakouts already carry
  them

**Connections:**

| Nucleo pin | BME280 | OLED |
|---|---|---|
| PB8 (D15) | SCL | SCL |
| PB9 (D14) | SDA | SDA |
| PA8 (D7)  | CSB | |
| 3V3       | VCC | VCC |
| GND       | GND, SDO | GND |

Both devices sit on I2C1, PB8 and PB9 in AF4, open-drain, at 100 kHz standard
mode off a 16 MHz PCLK1.

### Why PA8 is driven high

A BME280 picks its interface from the CSB pin: high at power-up means I2C, low
means SPI. The sensible wiring is CSB straight to the 3.3 V rail. Mine was
plugged into D7 from when I expected to use it as a chip select, so the firmware
drives PA8 high at startup to hold CSB high and keep the part in I2C mode. If
you wire CSB to the rail instead, PA8 is free and you can drop that line.

## Demo

On reset the display shows:

```
I2C scan:
```

followed by every address that ACKs, or `No devices found` if the bus is silent.
If the scan passes but the sensor does not identify itself, you get
`BME280 not found` with the raw value read from the chip ID register, which is
`0xD0` and should read `0x60` on a real BME280. `0x58` means you have a BMP280,
which has no humidity sensor.

Once it is talking, the display shows a `STM32 04-SPI` label and three lines of
readings, for example `T: 25.08 C`, with pressure and humidity under it.

## Build and flash

```
cd 04-spi
make
make flash
```

## Host test (compensation math, no board needed)

```
cd 04-spi
make test
```

Runs Bosch's worked example from the BME280 datasheet, section 4.2.3, Table 2,
through the compensation routines. Temperature has an exact expected value of
25.08 degC from the datasheet and is checked exactly. Pressure and humidity are
checked against the datasheet's approximate values, since the published figures
are rounded.

This is the only part of the project currently verified. It verifies the
arithmetic, not the bus, and it runs without a board attached.

## Bench confirmation checklist

Nothing below has been done yet. Until it is, this project is written and not
proven, and nothing about it should be described as working on hardware.

- [ ] I2C scan lists 0x76 (or 0x77) and the display's 0x3C (or 0x3D)
- [ ] `bme280_addr` holds the address the scan found
- [ ] Chip ID register 0xD0 reads 0x60
- [ ] `i2c_err_bus == 0` and `i2c_err_timeout == 0` in the debugger after a few
      minutes of running
- [ ] Temperature reads plausibly against a second thermometer in the same room
- [ ] Pressure reads plausibly against the local station pressure for the day
- [ ] Humidity responds in the right direction when breathed on, and settles
- [ ] Logic analyzer confirms 100 kHz SCL on PB8 (optional)

Record the results here with the date when they are done, the way
`02-uart/README.md` does.
