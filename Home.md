# Comelit SimpleHome and Comelit Vedo integration for Home Assistant

[![GitHub Release](https://img.shields.io/github/release/gicamm/homeassistant-comelit.svg?style=flat-square)](https://github.com/gicamm/homeassistant-comelit/releases)
[![GitHub Release](https://img.shields.io/github/commit-activity/y/gicamm/homeassistant-comelit.svg?style=flat-square)](https://github.com/gicamm/homeassistant-comelit/commits)
[![Test Coverage](https://img.shields.io/codecov/c/gh/gicamm/homeassistant-comelit?style=flat-square)](https://app.codecov.io/gh/gicamm/homeassistant-comelit/)
[![License](https://img.shields.io/github/license/gicamm/homeassistant-comelit.svg?style=flat-square)](LICENSE)


[![Open your Home Assistant instance and open a repository in the Marketplace.](https://my.home-assistant.io/badges/marketplace_repository.svg)](https://my.home-assistant.io/redirect/marketplace_repository/?owner=gicamm&repository=homeassistant-comelit&category=integration)

Comelit SimpleHome and Comelit Vedo integration lets you connect your Home Assistant instance to Comelit Simple Home and Vedo systems. 

### Installation
- Install from the Home Assistant Marketplace (Home Assistant 2026.11 or later): go to **Settings** > **Marketplace**,
  search for "Comelit" and select **Install**, or use the button above.
  - On Home Assistant 2026.10 or older, install it
    with [HACS](https://my.home-assistant.io/redirect/hacs_repository/?owner=gicamm&repository=homeassistant-comelit&category=integration).
    If you already installed it with HACS, the Marketplace migrates it automatically after you upgrade Home Assistant.
  - Or copy the contents of `custom_components/comelit/` to `<your config dir>/custom_components/comelit/`.
- Add the following to your `<your config dir>/configuration.yaml` file:

```yaml
# Comelit Hub/Vedo
comelit:
  hub:
    host: HUB IP ADDRES
    port: 1883
    mqtt-user: hsrv-user
    mqtt-password: sf1nE9bjPc
    username: 'HUB USER'
    password: 'HUB PASSWORD'
    serial: HUB SERIAL
    client: homeassistant
    scan_interval: 2
  vedo:
    host: VEDO IP ADDRESS
    port: 80
    password: 'VEDO PASSWORD'
    scan_interval: 30
    binary_sensors: disable

```
**NOTE:** Comelit Vedo motion sensors are disabled by default.
- Restart Home Assistant

### How to find the hub serial?
#### Comelit app
- Open the Comelit app
- Scan for a new hub device
- Copy the serial (remove all non-numeric characters, i.e. 'hsrv-0123456789' -> '0123456789' )

![app](https://user-images.githubusercontent.com/1204975/191560728-dda63f2a-1703-41c7-b4cd-2f5df02b5c23.png)


### Supported features
- Lights
- Shutters
- Energy Production
- Energy Consumption
- Temperature/Humidity
- Automation
- Scenario
- Alarm

The integration also exports the alarm sensor as a presence detector. 
It allows presence-based lights, scenes, and so on.


#### Comelit scenario
The integration supports the comelit scenario. It exports the scenario as a scene. 
A scene can be useful for exporting some VIP features (such as opening the door) which, otherwise, 
cannot be fully reachable through the Hub.  

### Lovelace example
Below is an example of lovelace:

```yaml
- type: entities
  title: Test
  entities:

# lights
  - entity: light.comelit_light_garage
    name: Garage
  - entity: light.comelit_light_bathroom
    name: Bathroom

# power
  - entity: sensor.comelit_power_prod_ftv
    name: Production
  - entity: sensor.comelit_power_cons
    name: Consume

# door lock
  - entity: scene.comelit_doorlock
    name: Door lock
    icon: mdi:key

# switch
  - entity: switch.comelit_switch1
    name: Switch1
    
# clima
  - entity: climate.comelit_bathroom
    name: Bathroom
  - entity: climate.comelit_living
    name: Living

# humidity
  - entity: sensor.comelit_humidity_bathroom
    name: Bathroom
  - entity: sensor.comelit_humidity_living
    name: Living
    
# temperature
  - entity: sensor.comelit_temperature_bathroom
    name: Bathroom
  - entity: sensor.comelit_temperature_living
    name: Living

# shutters
  - entity: cover.comelit_living
    name: Living
  - entity: cover.comelit_kitchen_sx
    name: Kitchen

# vedo Alarm
  - entity: binary_sensor.comelit_vedo_garage
    name: Garage
  - entity: alarm_control_panel.comelit_vedo_garage
    name: Garage

```

### Comelit VIP
#### Open the door
Opening the door requires creating a scenario from the simple prog.
First, you need to create the new scenario 'opendoor'. The scenario activates the relay (onboard of the external VIP unit)

![scenario](https://user-images.githubusercontent.com/1204975/218319729-a5cdbee8-76de-43d9-898c-abd98b91ec92.png)

Then, the comelit integration will automatically discover the new entity 'scene.comelit_opendoor'
Below is an example, in lovelace, for calling the service
```
  - type: button
    icon: mdi:door
    name: Door
    tap_action:
      action: call-service  
      service: scene.turn_on
      service_data:
        entity_id: scene.comelit_opendoor
```

