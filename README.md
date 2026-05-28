# X-Sense Smoke Detectors in openHAB via MQTT

Integrate X-Sense XS01-M (and compatible) smoke detectors into openHAB using the built-in MQTT/Home Assistant Discovery feature of the X-Sense base station.

## Prerequisites

- X-Sense base station with firmware ≥ 1.7.3
- MQTT broker (e.g. Mosquitto) reachable from the base station
- openHAB 4.x or 5.x with:
  - MQTT Binding installed
  - JSONPath Transformation installed
  - MAP Transformation installed (optional, for human-readable labels)

## Step 1: Configure X-Sense Base Station

1. Open the **X-Sense app**
2. Go to **Base Station Settings** → **Mit Home Assistant verbinden** (Connect to Home Assistant)
3. Enter your MQTT broker details:
   - Host: IP address of your MQTT broker (e.g. `192.168.37.100`)
   - Port: `1883` (default)
   - Username/Password: if required by your broker
4. Save — the base station will start publishing to `homeassistant/` topics

## Step 2: Verify MQTT Messages

Subscribe to the broker to confirm messages are arriving:

```bash
mosquitto_sub -h <broker-ip> -t 'homeassistant/#' -v
```

You should see `config` and `state` topics for each detector:

```
homeassistant/binary_sensor/<device_id>/<entity_id>/config   ← Discovery metadata (retained)
homeassistant/binary_sensor/<device_id>/<entity_id>/state    ← Current state (retained)
```

### Topic Structure

```
homeassistant/binary_sensor/<base_station_id>_<detector_number>/<entity_id>/config|state
```

Example: `homeassistant/binary_sensor/SBS501459B28B_00000001/SBS501459B28B_00000001_smokealarm/state`

### Entities per Detector

| Suffix | Meaning | Values |
|--------|---------|--------|
| `_online` | Connectivity | Online / Offline |
| `_battery` | Battery status | Low / Normal |
| `_lifeend` | End of life | EOL / Normal |
| `_smokealarm` | Smoke detected | Detected / Cleared |
| `_smokefault` | Sensor fault | Fault / Normal |

### State Payload Format

```json
{"status": "Cleared"}
```

## Step 3: openHAB Things Configuration

Create a `.things` file (e.g. `things/mqtt-xsense.things`).

If your MQTT broker bridge is **UI-managed**, define a separate file-based bridge:

```java
Bridge mqtt:broker:XSenseBroker "MQTT Broker (X-Sense)" [host="192.168.37.100", secure=false] {
    Thing topic XSense01 "X-Sense Rauchmelder EG" {
    Channels:
        Type contact : smoke    [stateTopic="homeassistant/binary_sensor/<DEVICE_ID>/<DEVICE_ID>_smokealarm/state", transformationPattern="JSONPATH:$.status", on="Detected", off="Cleared"]
        Type contact : online   [stateTopic="homeassistant/binary_sensor/<DEVICE_ID>/<DEVICE_ID>_online/state", transformationPattern="JSONPATH:$.status", on="Online", off="Offline"]
        Type contact : battery  [stateTopic="homeassistant/binary_sensor/<DEVICE_ID>/<DEVICE_ID>_battery/state", transformationPattern="JSONPATH:$.status", on="Low", off="Normal"]
        Type contact : fault    [stateTopic="homeassistant/binary_sensor/<DEVICE_ID>/<DEVICE_ID>_smokefault/state", transformationPattern="JSONPATH:$.status", on="Fault", off="Normal"]
    }
    // Repeat for each detector, adjusting DEVICE_ID and Thing ID
}
```

> **Note:** Replace `<DEVICE_ID>` with your actual device ID (e.g. `SBS501459B28B_00000001`).
> The device IDs can be found in the MQTT `config` topics or in the X-Sense app.

If your MQTT bridge is **file-managed**, you can nest the Things directly under your existing bridge.

## Step 4: openHAB Items Configuration

Create `items/xsense.items`:

```java
Group   gSmoke          "Rauchmelder"           <smoke>     ["SmokeDetector"]
Group   gSmokeBattery   "Rauchmelder Batterie"  <battery>   (gSmoke)
Group   gSmokeOnline    "Rauchmelder Online"    <network>   (gSmoke)

Contact XS_EG_Smoke     "Rauch EG [MAP(xsense.map):%s]"                    <smoke>   (gSmoke)    {channel="mqtt:topic:XSenseBroker:XSense01:smoke"}
Contact XS_EG_Online    "Rauchmelder EG Online [MAP(xsense-online.map):%s]"          (gSmokeOnline) {channel="mqtt:topic:XSenseBroker:XSense01:online"}
Contact XS_EG_Battery   "Rauchmelder EG Batt. [MAP(xsense.map):%s]"                 (gSmokeBattery) {channel="mqtt:topic:XSenseBroker:XSense01:battery"}
Contact XS_EG_Fault     "Rauchmelder EG Störung [MAP(xsense.map):%s]"               (gSmoke)    {channel="mqtt:topic:XSenseBroker:XSense01:fault"}
```

## Step 5: Transform Maps

`transform/xsense.map` — for smoke, battery, fault (OPEN = bad):

```
OPEN=Alarm ⚠️
CLOSED=OK ✅
NULL=Unbekannt
-=Unbekannt
```

`transform/xsense-online.map` — for online status (OPEN = good):

```
OPEN=Online ✅
CLOSED=Offline ⚠️
NULL=Unbekannt
-=Unbekannt
```

## Step 6: Alarm Rule (optional)

Create `automation/js/xsense-alarm.js` for push notifications on smoke or offline events:

```javascript
function sendPushover(message) {
  const po = actions.get("pushover", "pushover:pushover-account:<YOUR_ACCOUNT_ID>");
  if (po !== null) {
    po.sendMessage(message, "openHAB");
  }
}

rules.when().item("XS_EG_Smoke").changed().or()
  .item("XS_EG_Online").changed()
  // add .or().item("XS_XX_Smoke").changed() for each detector
  .then(event => {
    const label = items.getItem(event.itemName).label.replace(/ \[.*/, "");
    if (event.itemName.endsWith("_Smoke")) {
      if (event.newState == "OPEN") {
        sendPushover("🔥 RAUCH erkannt: " + label);
      } else if (event.newState == "CLOSED") {
        sendPushover("✅ Rauch Entwarnung: " + label);
      }
    } else if (event.itemName.endsWith("_Online")) {
      if (event.newState == "CLOSED") {
        sendPushover("⚠️ Rauchmelder offline: " + label);
      } else if (event.newState == "OPEN") {
        sendPushover("✅ Rauchmelder wieder online: " + label);
      }
    }
  })
  .build("X-Sense Rauchmelder Alarm");
```

## How It Works

```
X-Sense Detector → Base Station → MQTT Broker → openHAB MQTT Binding → Items
                                                                        ↓
                                                              JS Rule → Pushover
```

- The base station publishes **retained** messages (QoS 1) using the **Home Assistant MQTT Discovery** protocol
- All state is available immediately on openHAB startup (no need to wait for events)
- Detectors only publish on state change — no periodic heartbeat
- Offline detection is handled by the base station (monitors RF link to each detector)

## Limitations

- No periodic heartbeat from detectors — you rely on the base station's offline detection
- If the base station loses power/internet, no updates are published (and no LWT is set)
- The `_lifeend` entity is not mapped in this example (add if needed for EOL monitoring)

## Tested With

- X-Sense XS01-M detectors
- X-Sense base station SBS50 (firmware v1.7.3+)
- openHAB 5.1.3
- MQTT Binding 4.3.x
- Mosquitto 1.6.x

## License

MIT
