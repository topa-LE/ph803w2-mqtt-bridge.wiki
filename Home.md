# 🚀 PH803W2 MQTT Bridge

[![VERSION](https://img.shields.io/docker/v/topale707/ph803w2-mqtt-bridge?sort=semver&label=VERSION&style=for-the-badge)](https://hub.docker.com/r/topale707/ph803w2-mqtt-bridge)
[![DOCKER PULLS](https://img.shields.io/docker/pulls/topale707/ph803w2-mqtt-bridge?label=DOCKER%20PULLS&style=for-the-badge)](https://hub.docker.com/r/topale707/ph803w2-mqtt-bridge)
[![DOCKER STARS](https://img.shields.io/docker/stars/topale707/ph803w2-mqtt-bridge?label=DOCKER%20STARS&style=for-the-badge)](https://hub.docker.com/r/topale707/ph803w2-mqtt-bridge)
[![GHCR](https://img.shields.io/badge/GHCR-ghcr.io%2Ftopa--le%2Fph803w2--mqtt--bridge-blue?style=for-the-badge)](https://ghcr.io/topa-le/ph803w2-mqtt-bridge)

---

## 📦 Container Images

| Registry     | Image |
|-------------|------|
| 🐳 Docker Hub | `topale707/ph803w2-mqtt-bridge:latest` |
| 🧊 GHCR       | `ghcr.io/topa-le/ph803w2-mqtt-bridge:latest` |

---

## 🚀 Quick Start

```bash
docker run -d \
  --name ph803w2-mqtt-bridge \
  --restart unless-stopped \
  -e MQTT_HOST=192.168.178.100 \
  -e MQTT_PORT=1883 \
  -e PH803W_IP=192.168.178.163 \
  topale707/ph803w2-mqtt-bridge:latest
```
---

## ⚙️ Supported Architectures
- amd64
- arm64

---

## 🔖 Versioning

This project follows Semantic Versioning:

- v1.0
- v1.1
- v2.0

---

## 📡 MQTT Topic Structure

The bridge publishes all data under the configured base topic:

```bash
<MQTT_TOPIC>/
pool/ph803w2/
```

---

## 📊 Published Topics

| Topic                              | Description           | Unit |
|------------------------------------|-----------------------|------|
| `<MQTT_TOPIC>/ph`                  | Measured pH value     | pH   |
| `<MQTT_TOPIC>/orp`                 | Redox / ORP value     | mV   |
| `<MQTT_TOPIC>/temperature`         | Water temperature     | °C   |
| `<MQTT_TOPIC>/status`              | Device status         | -    |
| `<MQTT_TOPIC>/last_update`         | Last update timestamp | ISO 8601 |

---

## 🧾 Example Topics

- pool/ph803w2/ph
- pool/ph803w2/orp
- pool/ph803w2/temperature
- pool/ph803w2/status
- pool/ph803w2/last_update

---

## 🧠 Optional JSON Payload 

```bash
{
"ph": 7.07,
"orp": 745,
"temperature": 24.8,
"status": "online",
"timestamp": "2026-04-19T18:45:00Z"
}
```

## 🔗 Links

- 🌐 Docker Hub: https://hub.docker.com/r/topale707/ph803w2-mqtt-bridge
- 🧊 GHCR: https://ghcr.io/topa-le/ph803w2-mqtt-bridge
- 📦 GitHub Repo: [https://github.com/topa-LE/ph803w2-mqtt-bridge](https://github.com/topa-LE/ph803w2-mqtt-bridge)


