# 🛡️ Android Security Audit: Samsung Galaxy A15 (SM-A155M)
## *Pruebas de penetración, análisis de cuentas y mitigación FRP*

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

## 🛠️ Metodología paso a paso

### 1. Preparación del entorno

**Objetivo:** Establecer una conexión ADB estable para ejecutar comandos en el dispositivo.
- **Instalación de ADB en Linux MX:**
  ```bash
  sudo apt update
  sudo apt install adb
  
      Configuración del Samsung Galaxy A15:

        Activar Opciones de desarrollador (pulsar 7 veces sobre "Número de compilación" en Ajustes > Acerca del teléfono).

        Activar Depuración USB y Depuración inalámbrica dentro de Opciones de desarrollador.

        Conectar el dispositivo por primera vez vía USB y autorizar la depuración (marcar "siempre permitir").

    Conexión por WiFi:
    bash

    adb tcpip 5555
    adb connect 192.168.1.109:5555   # IP del dispositivo

    Verificar conexión:
    bash

    adb devices

    Salida esperada:
    text

    List of devices attached
    192.168.1.109:5555    device

2. Extracción de información de cuentas (reconocimiento)

Objetivo: Listar todas las cuentas vinculadas al dispositivo, especialmente la cuenta Samsung.
bash

adb shell dumpsys account > cuentas_audit.txt

Análisis del volcado (resultados anonimizados):

    Usuario principal (User 0): 10 cuentas activas.

        Account {name=usuario@example.com, type=com.osp.app.signin} → Cuenta Samsung principal.

        Account {name=usuario@example.com, type=com.samsung.android.mobileservice}

        Account {name=usuario@example.com, type=com.samsung.android.coreapps}

        Cuentas de Google, Facebook, Instagram, Telegram, WhatsApp Business.

    Usuario secundario (User 150 – Secure Folder): 2 cuentas (Google, WhatsApp Business).

Hallazgo crítico: La cuenta Samsung está activa y es del tipo com.osp.app.signin, responsable del bloqueo FRP.
3. Intentos de eliminación de cuenta Samsung vía ADB shell

Se probaron múltiples comandos estándar y avanzados sin obtener acceso root. Todos fueron bloqueados por las protecciones de Android 16 y One UI 6.1.
Comando	Resultado	Explicación
pm uninstall -k --user 0 com.osp.app.signin	Failure [DELETE_FAILED_INTERNAL_ERROR]	El Package Manager impide desinstalar apps del sistema firmadas por Samsung.
pm clear com.osp.app.signin	Error: package cmd restricted	El comando clear está restringido para paquetes protegidos.
pm disable-user --user 0 com.osp.app.signin	Failed to change state of package	No se puede deshabilitar la app de cuenta Samsung.
cmd account remove com.osp.app.signin usuario@example.com	Código de salida 255 (fallo silencioso)	El administrador de cuentas no permite eliminar la cuenta desde shell.
am force-stop com.osp.app.signin	Aceptado, pero sin efecto duradero	Solo detiene el proceso, no elimina la cuenta.
appops set com.osp.app.signin GET_ACCOUNTS deny	SecurityException: Permission denial	No se pueden modificar los ops de una app del sistema.
content delete --uri content://settings/secure --where "name='samsung_account'"	No content provider	No existe un provider expuesto para modificar la cuenta.
sqlite3 /data/system/users/0/accounts.db	Permission denied	Sin root no se puede acceder a la base de datos de cuentas.

Conclusión: Android 16 bloquea completamente cualquier modificación del paquete com.osp.app.signin desde el usuario shell.
4. Escalada de privilegios: Explotación de CVE-2026-0073

Descripción de la vulnerabilidad:
CVE-2026-0073 es un error lógico en adbd_tls_verify_cert() que permite a un atacante en la misma red obtener una shell remota sin autenticación, usando un certificado TLS con clave EC o Ed25519. Afecta a Android 11-16 sin el parche de mayo de 2026.

Configuración del exploit:
bash

git clone https://github.com/unnaim/adbHijacker.git
cd adbHijacker
python3 -m venv adb_exploit_env
source adb_exploit_env/bin/activate
pip install cryptography

Ejecución contra el Samsung A15 (IP 192.168.1.109, puerto 5555):
bash

python adb_tls_auth_bypass.py 192.168.1.109 5555

Salida obtenida:
text

[*] attempting bypass with EC / TLS 1.3...
[-] EC / TLS 1.3 failed: unexpected command 0x48545541
[*] attempting bypass with ED25519 / TLS 1.3...
[-] ED25519 / TLS 1.3 failed: unexpected command 0x48545541
[*] attempting bypass with EC / TLS 1.2...
[-] EC / TLS 1.2 failed: unexpected command 0x48545541
[-] all attempts exhausted. last error: unexpected command 0x48545541
[!] device may have the CVE-2026-0073 patch applied.

Análisis del error:
El comando 0x48545541 corresponde a la cadena "AUTH" (en orden inverso). Esto significa que el demonio ADB exige autenticación normal, ignorando el certificado TLS malicioso. A pesar de que el parche de seguridad visible es 2025-10-01 (anterior a la corrección oficial de mayo de 2026), Samsung ha aplicado un backport de la mitigación en su firmware One UI 6.1, haciendo que el dispositivo no sea vulnerable.
5. Verificación posterior a los intentos

Se comprobó que la cuenta Samsung seguía presente después de todos los intentos:
bash

adb shell dumpsys account | grep "type=com.osp.app.signin"

Salida:
text

Account {name=usuario@example.com, type=com.osp.app.signin}
ServiceInfo: AuthenticatorDescription {type=com.osp.app.signin}, ...

Confirmación: La cuenta no fue eliminada ni deshabilitada. El FRP permanecería activo tras un restablecimiento de fábrica.
🧠 Lecciones aprendidas

    Android 16 (One UI 6.1) es altamente resistente a la manipulación de cuentas del sistema desde ADB shell.

    Los fabricantes pueden aplicar parches de seguridad anticipadamente (backports) sin modificar la fecha del boletín de Android.

    El verdadero camino para el control total del dispositivo es el desbloqueo del bootloader + root (Magisk), no la explotación de vulnerabilidades en ADB.

    Herramientas como SamFW FRP Tool o firmware de combinación son las únicas vías prácticas para bypass de FRP en equipos recientes.

    El usuario shell tiene privilegios muy limitados; la escalada a root requiere un exploit de kernel o el desbloqueo del bootloader.

🚀 Próximos pasos (futuras investigaciones)

    Desbloquear bootloader y rootear con Magisk para eliminar la cuenta Samsung a bajo nivel.

    Flashear firmware de combinación y ejecutar comandos de servicio.

    Desarrollar un script de hardening post‑root para proteger el dispositivo contra ataques similares.

    Analizar el tráfico de red con Wireshark durante la negociación ADB TLS para identificar diferencias con un dispositivo vulnerable.

📂 Archivos generados

    cuentas_audit.txt – Volcado completo de cuentas del sistema.

    cuentas_persistencia.txt – Verificación de que la cuenta no se eliminó.

    logs_exploit_cve2026-0073.txt – Salida del PoC fallido.

    comandos_ejecutados.log – Historial de comandos ADB shell.

🧑‍💻 Autor

cosmenoide dev – Estudiante de Ciberseguridad / Investigador independiente
GitHub • LinkedIn
📜 Licencia

Este proyecto es solo para fines educativos. No me hago responsable del mal uso de la información aquí contenida.
text
