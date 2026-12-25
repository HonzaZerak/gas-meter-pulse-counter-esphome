# Gas meter → Home Assistant: pulse counter with the reading stored in flash (ESPHome)

Counts the **pulse output of a gas meter** (reed / dry contact, e.g. Elster BK-G4 with a pulse sensor),
1 pulse = 0.01 m³. The **meter reading is counted in the ESP and stored in flash**, so no pulses are lost when
Wi-Fi or Home Assistant restarts (max. 15 min of pulses lost on a power failure).

> ☕ **Like it? Support the project:** [ko-fi.com/honza26255](https://ko-fi.com/honza26255) ☕ – thank you!

## Features
* "Reading" – meter reading in m³ (device_class gas, state_class total_increasing → works in the HA Energy dashboard)
* "Set reading" – number entity to correct the reading to match the meter
* Safety takeover on boot: if the HA helper `input_number.gas_meter_m3` is ahead by ≤ 1 m³, the ESP takes it over
  (adapt the entity or remove that block)
* Raw contact binary sensor for diagnostics

![Entities in Home Assistant](docs/ha-entities.png)
*What you get in Home Assistant – real entities and values from my installation.*

![Gas consumption per day](docs/ha-gas-daily.png)
![Gas consumption per hour](docs/ha-gas-hourly.png)
*Real data from my house (December, heating + hot water): daily consumption from the Energy / statistics card and
hourly sums on one day – this is what the pulse counter gives you in Home Assistant.*

## Hardware used
* **ESP8266 NodeMCU**, powered from a USB charger
* **Reed contact** at the end of the cable, sitting in the holder on the gas meter (two-wire, dry contact – no power
  needed). Mine is a small SMD reed contact (MEDER) **taken out of a Sonoff door/window sensor** – it has to be
  **desoldered** from the sensor PCB.
* **~15 m of UTP cable** from the gas meter to the ESP – connected **directly** to the ESP pins, no extra parts
  (the ESP's internal pull-up + 20 ms debounce in the YAML are enough, even over this length)

![Gas meter with the reed holder](docs/gas-meter.jpg)
*Elster BK-G4 (1 imp = 0.01 m³) with a 3D-printed holder (orange) in the meter's sensor slot under the counter,
reed contact inside, cable to the ESP.*

### Reed contact from a Sonoff door sensor
![Reed contact from a Sonoff Zigbee door sensor – where it is, where to desolder, how to connect](docs/reed-from-sonoff.png)
*Illustration. The Sonoff Zigbee door/window sensor (CC2530 board) has a small SMD reed contact (MEDER) along the
edge of its PCB. Remove the battery, desolder both ends, solder it to one pair of the UTP cable, insulate with
heat-shrink and push it into the 3D-printed holder. The reed is normally open and closes each time the magnet in
the last digit wheel of the meter passes by.*

### Reed holder (3D print)
Most gas meters with a pulse output (Elster / Honeywell BK-G4, BK-G2.5, BK-G6 …) have a slot under the counter for a
pulse sensor – a magnet in the last counter digit closes a reed contact placed there. There are **many free
3D-printable holders for different meter types** – search Printables / Thingiverse / MakerWorld for
"*<your meter type> reed holder*" and pick the one that fits your meter. Examples for the BK-G4:

* [Elster BK-G4 Gas Meter Sensor](https://stlfinder.com/model/elster-bk-g4-gas-meter-sensor-LZtc9EEV/2439284) – simple reed holder
* [Extended BK-G4 sensor holder](https://3dgo.app/models/thingiverse/5158546) – longer version
* [D1 mini v3.0 reed sensor case for BK-G4](https://www.printables.com/model/334614-d1-mini-v30-reed-sensor-case-for-a-bk-g4-gas-meter) – holder with the ESP mounted right on the meter
* [Aqara gas meter holder (BK-G4)](https://stlfinder.com/model/aquara-gas-meter-holder-europe-bk-g4-RScbJv3a/5189676) – for a reed taken from an Aqara door sensor

Check the pulse value on your meter's label (`1 imp = 0.01 m³` on the BK-G4) and adjust the YAML if it differs.

## Wiring
![Wiring schematic](docs/wiring.png)

| Signal | ESP (NodeMCU) |
|---|---|
| Reed contact wire 1 (via UTP) | D7 (GPIO13), internal pull-up |
| Reed contact wire 2 (via UTP) | GND |

Set `initial_value` of `gas_litres` to your current reading in litres (m³ × 1000), or set it later in HA.

## Code
The complete ESPHome firmware is in **[`gas-meter.yaml`](gas-meter.yaml)**.

1. In the ESPHome Device Builder (Home Assistant add-on) create a new device and replace its YAML with the content of `gas-meter.yaml`
   (or copy the file into your `esphome/` folder).
2. Add these keys to your ESPHome `secrets.yaml`: `wifi_ssid`, `wifi_password`, `api_encryption_key`, `ota_password`, `ap_password`
   (only the ones the YAML uses – look for `!secret`).
3. Adjust the pins / sensor addresses marked in the comments, then **Install** (first time over USB, later over Wi-Fi).
4. Home Assistant discovers the device automatically (ESPHome integration).

## Home Assistant examples
Add `sensor.gas_meter_reading` to the **Energy dashboard** (Settings → Dashboards → Energy → Gas consumption).

Daily and monthly consumption:
```yaml
utility_meter:
  gas_daily:
    source: sensor.gas_meter_reading
    cycle: daily
  gas_monthly:
    source: sensor.gas_meter_reading
    cycle: monthly
```
Dashboard card:
```yaml
type: entities
title: Gas meter
entities:
  - sensor.gas_meter_reading
  - sensor.gas_daily
  - sensor.gas_monthly
  - number.gas_meter_set_reading
```

## Troubleshooting
* **No pulses** – watch `binary_sensor.gas_meter_pulse_contact` while gas is used; if it never changes, the reed is not
  in the right position (the magnet is in the last counter digit).
* **Double counting** – increase the debounce (`delayed_on` / `delayed_off`) in the YAML.
* **Reading differs from the meter** – correct it with the "Set reading" number entity.

## ⚠️ Safety & disclaimer
* The gas meter is not opened or modified – the reed sits in the meter's external sensor slot.
* Do not drill into or tamper with the gas meter or its seals. **At your own risk.**

## More projects by OLAF

* [bosch-oven-dbus-esphome](https://github.com/Olaf-laboratory/bosch-oven-dbus-esphome) – Bosch Serie 8 oven without Home Connect – BSH D-Bus 2 decoded
* [samsung-washer-ww90ta-esphome](https://github.com/Olaf-laboratory/samsung-washer-ww90ta-esphome) – Samsung WW90TA washer – panel line sniffer
* [aeg-dryer-macs-esphome](https://github.com/Olaf-laboratory/aeg-dryer-macs-esphome) – AEG/Electrolux condenser dryer – MACS bus
* [acer-projector-rs232-esphome](https://github.com/Olaf-laboratory/acer-projector-rs232-esphome) – Acer projector – RS232 control & lamp hours
* [viessmann-vitodens-opentherm-esphome](https://github.com/Olaf-laboratory/viessmann-vitodens-opentherm-esphome) – Viessmann Vitodens 111-W boiler – OpenTherm control (DIYLESS shield)
* [grundfos-upm3-pwm-monitor-esphome](https://github.com/Olaf-laboratory/grundfos-upm3-pwm-monitor-esphome) – Grundfos UPM3 circulation pump monitor (PWM feedback)
* [tigo-taptap-usr-dr134-home-assistant](https://github.com/Olaf-laboratory/tigo-taptap-usr-dr134-home-assistant) – Tigo optimizers without cloud – USR-DR134 + TapTap
* [wattrouter-eco-usb-reader](https://github.com/Olaf-laboratory/wattrouter-eco-usb-reader) – WATTrouter ECO – USB read-only reader
* [electricity-meter-dlms-esphome](https://github.com/Olaf-laboratory/electricity-meter-dlms-esphome) – Smart electricity meter EG.D (DLMS RS485, RJ-12)
* [tapo-c200-unbrick-uart-recovery](https://github.com/Olaf-laboratory/tapo-c200-unbrick-uart-recovery) – Tapo C200 v1 unbrick – UART console + hidden Ethernet recovery
* [solax-ev-charger-solar-home-assistant](https://github.com/Olaf-laboratory/solax-ev-charger-solar-home-assistant) – SolaX X3-HAC EV charger – smart solar & off-peak charging (blueprints)
* [home-assistant-voice-pe-custom-wake-word](https://github.com/Olaf-laboratory/home-assistant-voice-pe-custom-wake-word) – Voice PE – train your own wake word (Home Assistant add-on)

## Author

**OLAF** – ☕ [ko-fi.com/honza26255](https://ko-fi.com/honza26255)

## License

MIT – see [LICENSE](LICENSE).
