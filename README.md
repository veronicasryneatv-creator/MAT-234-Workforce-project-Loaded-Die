# Loaded Die Auditor — MAT 234

## Research Question

Is a die fair? We use regression to test whether the six faces are equally likely, for an unweighted die and a weighted die.

## Project Overview

The rig uses an Arduino Nano, an SG90 servo, a TCS34725 color sensor, and a push button. The servo tips a paper cup onto a sloped tray, where the die settles in a corner pocket beneath the sensor. Colored stickers identify the six faces. The Arduino classifies the upward-facing color and sends one CSV record per roll to a Python logger.

## Finished Build

<img width="5712" height="4284" alt="finished_build" src="https://github.com/user-attachments/assets/fe4b04d3-fcd6-405c-a3d1-98df9b84a48f" />


## Wiring Table

| Component pin or wire | Connection |
|---|---|
| TCS34725 VIN | 5V positive rail |
| TCS34725 GND | Negative rail (GND) |
| TCS34725 SDA | Arduino A4 |
| TCS34725 SCL | Arduino A5 |
| TCS34725 LED | Unconnected |
| SG90 brown | Negative rail (GND) |
| SG90 red | 5V positive rail |
| SG90 orange | Arduino D9 |
| Push button, one leg | Arduino D2 |
| Push button, diagonal leg | Negative rail (GND) |
| Arduino 5V | Positive rail |
| Arduino GND | Negative rail |

The button uses the Arduino's internal pull-up resistor. Disconnect power before changing wiring. If the servo causes resets, use a separate regulated 5V servo supply with a shared ground.

## How to Run

1. Install Arduino IDE 2 and the Adafruit TCS34725 library, including its dependencies.
2. Connect the Nano via USB, select Arduino Nano and ATmega328P, select the correct port, and upload the sketch in `firmware/`.
3. Adjust the HOLD and TIP angles as needed (the supplied modified sketch uses 100° and 0°). Use the same six distinct sticker colors on both dice.
4. Open Serial Monitor at 115200 baud. Place each face beneath the sensor and send `c1` through `c6` to calibrate. Validate classification against 30 manually observed rolls before collecting experimental data.
5. Install the Python serial dependency and create the output directory:

   ```bash
   python3 -m pip install pyserial
   mkdir -p data/raw
   ```

6. Close Serial Monitor and start the logger from the repository root (replace the example port with your actual port):

   ```bash
   python3 logger.py /dev/cu.usbserial-XXXX data/raw/experimental_trials.csv
   ```

   On Windows, use the appropriate COM port instead. The supplied logger appends to the output file and only reads serial messages; it does not send commands. To select the die or calibrate while logging, use a serial terminal that supports both sending commands and recording output, or modify the logger to support sending commands. Opening the port may reset the Nano to die ID 1 and roll number 0.
7. Send `d1` for the unweighted die and `d2` for the weighted die using a bidirectional serial terminal. Reload the cup and press the button for each roll, collecting at least 300 rolls per die. Keep lighting consistent. Stop the logger with Ctrl+C when finished. Preserve new experimental data separately from the supplied dataset.

## Data Cleaning

**Data Cleaning:** The raw CSV file contained three non-data lines: an Arduino startup instruction message and two messages indicating which die was selected. These lines were removed because they were not trial observations and would interfere with CSV parsing and statistical analysis. All 600 trial records and the original column headers were preserved. No numerical values were modified, and no individual rolls were excluded.

## Results

**Data note:** The supplied dataset was generated using AI. It represents simulated rolls, not physical measurements, so these results do not establish the fairness of the physical dice or validate the hardware.

For each die (300 rolls), we fit a Poisson regression of face counts on face, with a log link. The null hypothesis of fairness is that all five face coefficients (relative to face 1) equal zero. We compare this model with the intercept-only model using a likelihood-ratio test (5 degrees of freedom, significance level 0.05, critical value 11.070).

| Die | Counts for faces 1–6 | G² | p-value | Decision |
|---|---|---|---|---|
| Unweighted | 53, 54, 52, 42, 47, 52 | 2.184 | 0.823 | Fail to reject H0 |
| Weighted | 34, 33, 42, 52, 48, 91 | 40.854 | 1.004 × 10⁻⁷ | Reject H0 |

An intercept-only logistic regression estimated the probability of face six as 17.33% for the unweighted die (95% Wald CI: 13.46%–22.04%) and 30.33% for the weighted die (95% Wald CI: 25.40%–35.77%), compared with the expected 16.67%. The weighted interval is exploratory because face six was chosen after seeing the data.

The unweighted results are consistent with fairness, which does not prove the die is fair. The weighted results show that the six faces are not equally likely.
