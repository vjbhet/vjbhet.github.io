# Smart Thermostat — setup and source versions

The repository contains the original CS 350 source and the three successive CS 499 enhancements as submitted milestone archives. Each enhanced archive includes its source code and original submission files.

## Hardware and software

- Raspberry Pi running Linux (the capstone used Ubuntu Server with Python 3.12).
- AHT20 temperature/humidity sensor on I2C; 16 × 2 LCD; physical buttons; LEDs; serial connection to the thermostat hardware.
- Python dependencies imported by the project: Flask (enhancements), Adafruit Blinka, Adafruit CircuitPython AHTx0, Adafruit CircuitPython Character LCD, pySerial, gpiozero, and python-statemachine. SQLite is provided by Python's standard library.
- Configure the hardware wiring using the pin assignments and serial settings in the source code before running.

## Running the application

On the configured Raspberry Pi, activate the Python environment with the dependencies installed and run `python Thermostat.py` from the selected enhancement directory. The enhanced application includes the Flask server; the separate `app.py` is an earlier standalone Flask test application. Do not run both servers on the same port. Access the enhanced dashboard from a browser on the same local network using the Raspberry Pi address and the port in the program.

The final enhancement initializes its SQLite database and saves new readings while the program runs. The complete submitted database archive is available on the portfolio. Previously saved readings persist after the thermostat stops.

## Troubleshooting and integration

The capstone involved recovering SSH access, creating a virtual environment, resolving serial-port and GPIO access permissions, and integrating Flask, the sensor, and the physical thermostat. Hardware permissions depend on the operating system and device configuration; grant only the access needed. The dashboard is intended for a trusted local network, not direct exposure to the public internet. The code was tested on the original Raspberry Pi during the capstone; the archived source files have not been independently hardware-tested.

GitHub Pages hosts the portfolio and code documentation rather than executing the Raspberry Pi application.
