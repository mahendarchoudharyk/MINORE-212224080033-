# EXPERIMENT 6: MQTT Broker Setup and ESP32 Publish/Subscribe Communication

## Aim
To configure an MQTT broker and demonstrate publish/subscribe communication between an ESP32 and an MQTT client using an Industrial Furnace Monitoring System.

## Components / Tools Used
- ESP32 Development Board
- EMQX MQTT Broker
- MQTTX Client
- Wi-Fi Network
- Industrial Furnace Monitoring Project
- Arduino IDE
- PubSubClient MQTT Library

## MQTT Communication Architecture

**ESP32 → EMQX Broker → MQTTX / Monitoring Dashboard**

**MQTTX → EMQX Broker → ESP32**

## MQTT Topics

| Topic | Purpose |
|---|---|
| `furnace/temperature` | Temperature monitoring |
| `furnace/energy` | Energy consumption monitoring |
| `furnace/status` | Furnace operating status |
| `furnace/control` | Furnace control commands |
| `furnace/target` | Target temperature |

## Procedure
1. Configure and start the EMQX MQTT broker.
2. Connect the ESP32 to a Wi-Fi network.
3. Configure the MQTT broker connection details in the ESP32 program.
4. Establish an MQTT connection between the ESP32 and EMQX broker.
5. Publish furnace monitoring data to the configured MQTT topics.
6. Open MQTTX and connect it to the same MQTT broker.
7. Subscribe to the furnace monitoring topics in MQTTX.
8. Observe incoming temperature, energy, and furnace status data.
9. Publish a control message from MQTTX to the furnace control topic.
10. Verify that the ESP32 receives the published command.

## Working Principle
MQTT is a lightweight messaging protocol that follows the publish/subscribe communication model.

The ESP32 publishes furnace monitoring data to the EMQX broker. MQTTX subscribes to the relevant topics and receives the published data. Similarly, MQTTX can publish control commands to the broker, which forwards them to the ESP32 through its subscription.

This enables two-way communication between the furnace monitoring system and the MQTT client.

## Expected Output
- ESP32 successfully connects to the MQTT broker.
- Furnace temperature data is published to the broker.
- Energy consumption and furnace status are displayed in MQTTX.
- MQTTX successfully receives messages from subscribed topics.
- ESP32 receives control messages published from MQTTX.

 ##output
 <img width="1366" height="768" alt="Screenshot (128)" src="https://github.com/user-attachments/assets/94283abf-8b0d-4827-acea-0e339873fec5" />


## Result
Successfully configured MQTT-based communication using the EMQX broker and demonstrated ESP32 publish/subscribe messaging through the Industrial Furnace Monitoring System.
