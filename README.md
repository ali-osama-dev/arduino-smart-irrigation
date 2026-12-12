# Arduino Smart Irrigation

A university team prototype that reads soil moisture and uses an Arduino to control a DC water pump. An LCD alternates between the soil sensor reading and the air temperature and humidity measured by a DHT11.

## How it works

When the raw soil reading is above 450, the pump runs for one second. The controller checks the sensor again on the next cycle. At 450 or below, it leaves the pump off. The threshold is specific to the prototype and should be calibrated for other setups.

## My contribution

I independently assembled and wired the hardware for the team project. Our team used Arduino code from a video tutorial and received AI assistance during the project.
