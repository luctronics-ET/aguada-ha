# aguada-ha — Home Assistant Configuration (CMASM)

Home Assistant configuration for the **Aguada** reservoir telemetry system at CMASM (Ilha do Engenho).

Receives water level data from ESP32-C3 ultrasonic sensor nodes via the ESP32-S3 gateway over **WiFi/MQTT**.

## Device Inventory

| node_id | alias | Reservoir | sensors |
|---------|-------|-----------|---------|
| 0x7758 | CON | Castelo de Consumo | 1 |
| 0xEE02 | CAV | Castelo de Incêndio | 1 |
| 0x2EC4 | CB31/CB32 | Casa de Bombas Nº3 | 2 |
| 0x9EAC | CIE1/CIE2 | Cisterna IE | 2 |
| 0x3456 | CBIF1/CBIF2 | Casa de Bombas IF | 2 |

## Files

| File | Description |
|------|-------------|
| `configuration.yaml` | Main HA configuration |
| `mqtt_sensors.yaml` | MQTT sensor entities |
| `mqtt_gateway_sensors.yaml` | Gateway status sensors |
| `template_sensors.yaml` | Template/derived sensors |
| `statistics_sensors.yaml` | Statistics sensors |
| `automations.yaml` | Automation rules |
| `dashboard.yaml` | Lovelace dashboard |
| `input_*.yaml` | Input helpers |
| `img_cmsm_googleEarth/` | Site photos and maps |

## Related

- Firmware: [luctronics-ET/aguada-firmware](https://github.com/luctronics-ET/aguada-firmware)
