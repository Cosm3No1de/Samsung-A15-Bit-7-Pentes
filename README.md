# Samsung-A15-Bit-7-Pentes
# 🛡️ Android Security Audit: Samsung Galaxy A15 (SM-A155M)  
### *Pruebas de penetración, análisis de cuentas y mitigación FRP*

![Android](https://img.shields.io/badge/Android-16-3DDC84?logo=android)
![Samsung](https://img.shields.io/badge/Samsung-A15-1428A0?logo=samsung)
![ADB](https://img.shields.io/badge/ADB-Enrutado-important)
![Status](https://img.shields.io/badge/Status-Audit%20Complete-brightgreen)

> **📌 Proyecto educativo** – Investigación de vulnerabilidades en Android 16 (One UI 6.1) con fines de aprendizaje en ciberseguridad ofensiva y defensiva.

---

## 🎯 Objetivo  
Auditar la seguridad del dispositivo, extraer información de cuentas vinculadas y evaluar la posibilidad de eliminar la cuenta Samsung vía ADB/shell sin privilegios root, simulando un escenario de bypass de FRP (Protección de Restablecimiento de Fábrica).

---

## 📱 Dispositivo de pruebas  
| Propiedad | Valor |
|-----------|-------|
| **Modelo** | Samsung Galaxy A15 (SM-A155M) |
| **Android** | 16 (API 36) |
| **Compilación** | `A155MUBU7DYK2` |
| **Parche seguridad** | `2025-10-01` |
| **One UI** | 6.1 |

---

## 🛠️ Metodología

### 1. Preparación del entorno  
- Instalación de **ADB** en Linux MX (`sudo apt install adb`).  
- Activación de **Opciones de desarrollador** y **Depuración USB** en el dispositivo.  
- Conexión por **WiFi** (`adb tcpip 5555` + `adb connect <IP>:5555`).

### 2. Extracción de información de cuentas  
```bash
adb shell dumpsys account > cuentas_audit.txt
