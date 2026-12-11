# Audio Art Monitor

Monitorización de redes de audio y sistemas inalámbricos para directo y broadcast.
Hecho por **[Audio Art](https://www.audio-art.es)**.

Una app para **Mac** y **Windows** que lo incluye todo, sin Docker ni Terminal: se abre, monitoriza y al cerrarla se para todo.

| Monitor | Qué vigila |
|---|---|
| **Dante** | Equipos Dante, reloj PTPv1 y estado de los dispositivos |
| **RAVENNA / AES67** | Grandmaster PTPv2, equipos y sesiones RAVENNA, streams SAP, coherencia de reloj |
| **Wireless** | Receptores e IEM Shure, Sennheiser y Wisycom: RF, calidad, audio, batería y alarmas |

## Descargar

👉 **[Última versión](https://github.com/audio-art/public/releases/latest)**

| Sistema | Archivo |
|---|---|
| Mac con Apple Silicon (M1, M2, M3, M4…) | `Audio-Art-Monitor-X.Y.Z-mac-apple-silicon.dmg` |
| Mac con Intel | `Audio-Art-Monitor-X.Y.Z-mac-intel.dmg` |
| Windows 10 / 11 (64 bits) | `Audio-Art-Monitor-X.Y.Z-windows-setup.exe` |

## Instalar

**Mac:** abre el `.dmg` y arrastra *Audio Art Monitor* a *Aplicaciones*. La primera vez, si macOS avisa de que la app es de un
desarrollador no identificado, haz clic derecho sobre ella → **Abrir**.

**Windows:** ejecuta el `setup.exe`. Si aparece SmartScreen, pulsa **Más información → Ejecutar de todas formas**.

## Uso

- Icono en la barra de menús (Mac) o junto al reloj (Windows).
- Dashboards: <http://localhost:3300>
- Panel de estado: <http://localhost:9399>

La app escucha en todos los adaptadores de red cableados (USB-Ethernet incluidos), detecta los equipos sola y se adapta
cuando cambias de adaptador o de subred.

## Aviso

Software en pruebas. Este repositorio solo contiene los instaladores; el código fuente no es público.
Incluye Grafana (AGPL-3.0) y Prometheus (Apache-2.0), proyectos de Grafana Labs y de la CNCF con sus propias licencias.

© Audio Art. Todos los derechos reservados.
