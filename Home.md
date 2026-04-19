# 🚀 PH803W2 MQTT Bridge

[![VERSION](https://img.shields.io/docker/v/topale707/ph803w2-mqtt-bridge?sort=semver&label=VERSION&style=for-the-badge)](https://hub.docker.com/r/topale707/ph803w2-mqtt-bridge)
[![DOCKER PULLS](https://img.shields.io/docker/pulls/topale707/ph803w2-mqtt-bridge?label=DOCKER%20PULLS&style=for-the-badge)](https://hub.docker.com/r/topale707/ph803w2-mqtt-bridge)
[![DOCKER STARS](https://img.shields.io/docker/stars/topale707/ph803w2-mqtt-bridge?label=DOCKER%20STARS&style=for-the-badge)](https://hub.docker.com/r/topale707/ph803w2-mqtt-bridge)
[![GHCR](https://img.shields.io/badge/GHCR-ghcr.io%2Ftopa--le%2Fph803w2--mqtt--bridge-blue?style=for-the-badge)](https://ghcr.io/topa-le/ph803w2-mqtt-bridge)
[![GitHub Release](https://img.shields.io/github/v/release/topa-LE/ph803w2-mqtt-bridge?style=for-the-badge)](https://github.com/topa-LE/ph803w2-mqtt-bridge/releases)
[![License](https://img.shields.io/github/license/topa-LE/ph803w2-mqtt-bridge?style=for-the-badge)](https://github.com/topa-LE/ph803w2-mqtt-bridge/blob/main/LICENSE)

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
  -e PH803W2_HOST=192.168.178.163 \
  topale707/ph803w2-mqtt-bridge:latest
```
---

⚙️ Supported Architectures
- amd64
- arm64

---

🔖 Versioning

This project follows Semantic Versioning:

- v1.0
- v1.1
- v2.0

---

🔗 Links

- 🌐 Docker Hub: https://hub.docker.com/r/topale707/ph803w2-mqtt-bridge
- 🧊 GHCR: https://ghcr.io/topa-le/ph803w2-mqtt-bridge
- 📦 GitHub Repo: [https://github.com/topa-LE/ph803w2-mqtt-bridge](https://github.com/topa-LE/ph803w2-mqtt-bridge)


