# Audio Art · Descargas

Instaladores de las aplicaciones de **[Audio Art](https://www.audio-art.es)** · Sistemas de Audio Pro para Broadcast.

👉 **[Todas las versiones (Releases)](https://github.com/audio-art/public/releases)**

| App | Qué hace | Sistemas |
|---|---|---|
| **[WING Remote](#wing-remote)** | Una Behringer WING grande como superficie remota de una WING Rack, por red o por internet | Mac · Windows |
| **[Net-Monitor-audio-art](#net-monitor-audio-art)** | Monitorización de redes Dante, RAVENNA / AES67 y sistemas inalámbricos | Mac · Windows |
| **[Wireless-Monitor-audio-art](#wireless-monitor-audio-art)** | Solo el monitor de micrófonos inalámbricos e IEM | Mac · Windows |

Las releases van etiquetadas con el nombre de la app: `wing-remote-vX.Y.Z`, `monitor-vX.Y.Z` y `wireless-monitor-vX.Y.Z`.

---

## WING Remote

Lo que se toca en cualquiera de las dos consolas aparece en la otra. Viajan el control, los vúmetros y, si se quiere,
el audio de monitor de la Rack (comprimido en Opus). Dante no cruza internet.

| Sistema | Archivo | Instalar |
|---|---|---|
| **Windows** | `WingRemote-X.Y.Z-Windows-Setup.exe` | Doble clic y siguiente. Si Windows avisa: *Más información → Ejecutar de todas formas*. |
| **Mac** | `WingRemote-X.Y.Z-Mac.dmg` | Arrastra *WING Remote* a Aplicaciones. La primera vez: clic derecho → *Abrir* → *Abrir*. |

Al abrir, la app pregunta qué es el equipo: **Puesto remoto** (ordenador con la WING grande) o **Junto a la Rack** (ordenador puente).

---

## Net-Monitor-audio-art

Una app que lo incluye todo (Prometheus, Grafana y los monitores), sin Docker ni Terminal: se abre, monitoriza y al cerrarla se para todo.

| Monitor | Qué vigila |
|---|---|
| **Dante** | Equipos Dante, reloj PTPv1 y estado de los dispositivos |
| **RAVENNA / AES67** | Grandmaster PTPv2, equipos y sesiones RAVENNA, streams SAP, coherencia de reloj |
| **Wireless** | Receptores e IEM Shure, Sennheiser y Wisycom: RF, calidad, audio, batería y alarmas |

| Sistema | Archivo |
|---|---|
| Mac con Apple Silicon (M1, M2, M3, M4…) | `Audio-Art-Monitor-X.Y.Z-mac-apple-silicon.dmg` |
| Mac con Intel | `Audio-Art-Monitor-X.Y.Z-mac-intel.dmg` |
| Windows 10 / 11 (64 bits) | `Audio-Art-Monitor-X.Y.Z-windows-setup.exe` |

- Icono en la barra de menús (Mac) o junto al reloj (Windows).
- Dashboards en <http://localhost:3300> · panel de estado en <http://localhost:9399>.
- Escucha en todos los adaptadores de red cableados (USB-Ethernet incluidos) y detecta los equipos sola.

Incluye Grafana (AGPL-3.0) y Prometheus (Apache-2.0), proyectos de Grafana Labs y de la CNCF con sus propias licencias.

---

## Wireless-Monitor-audio-art

La parte Wireless de Net-Monitor-audio-art como app independiente (**Audio Art Wireless Monitor**): receptores e IEM
Shure, Sennheiser y Wisycom con RF, calidad, audio, batería y alarmas. Encuentra los equipos sola y solo lee de ellos.

| Sistema | Archivo |
|---|---|
| Mac con Apple Silicon (M1, M2, M3, M4…) | `Audio-Art-Wireless-Monitor-X.Y.Z-mac-apple-silicon.dmg` |
| Mac con Intel | `Audio-Art-Wireless-Monitor-X.Y.Z-mac-intel.dmg` |
| Windows 10 / 11 (64 bits) | `Audio-Art-Wireless-Monitor-X.Y.Z-windows-setup.exe` |

- Dashboard en <http://localhost:3310> · panel de estado en <http://localhost:9398>.
- Puede instalarse junto a Net-Monitor-audio-art y abrirse a la vez.

---

Software en pruebas. Este repositorio solo contiene los instaladores.
