# Monitor de nivel del tanque

Monitor IoT del nivel de un tanque de agua para fincas rurales. Un ESP32 con un sensor de distancia en la tapa del tanque envía la lectura a **ThingSpeak**, y esta página web (publicada en GitHub Pages) muestra el nivel, el volumen y el histórico, y permite calibrar el tanque desde el navegador.

Proyecto final de la asignatura **Conversión de Energía**, Ingeniería Electrónica, Universidad El Bosque (2026).

**Página publicada:** https://kurten-rep.github.io/monitor-tanque/ · **Demo con datos simulados:** https://kurten-rep.github.io/monitor-tanque/?demo=1

---

## Cómo funciona

```mermaid
flowchart LR
  S["Sensor de distancia<br/>en la tapa"] --> E["ESP32"]
  E -- "escribe la distancia cruda<br/>(cada 30 s)" --> D[("ThingSpeak<br/>Canal 1: Datos")]
  W["Página web<br/>index.html"] -- "lee" --> D
  W -- "escribe la calibración" --> C[("ThingSpeak<br/>Canal 2: Calibración")]
  C -- "lee en cada ciclo" --> E
  W -- "lee" --> C
  E -. "descarga parámetros" .-> J["config.json"]
  W -- "lee" --> J
```

- El ESP32 guarda la **distancia cruda**. Los cálculos de nivel y volumen se hacen en la página, así que al recalibrar se recalcula todo el histórico.
- La página tiene cuatro secciones: resumen (nivel, volumen, estado contra los umbrales y última lectura), gráfica del histórico (Chart.js), eventos recientes y el panel de calibración.

## Archivos

| Archivo | Contenido |
|---|---|
| `index.html` | La página completa (HTML + CSS + JS; usa Chart.js desde CDN). |
| `config.json` | Configuración compartida por la web y el ESP32. |

El firmware del ESP32 no está en este repositorio.

---

## Canales de ThingSpeak (2 de los 4 gratuitos)

**Canal 1, Datos** (lo escribe solo el ESP32)

| Campo | Contenido |
|---|---|
| Field 1 | Distancia medida por el sensor (cm), **cruda** |
| Field 2 | Modo (siempre 0; el 1 era el antiguo modo de calibración por botón) |
| Field 3 | Código de error (0 = OK, 1 = falla del sensor) |

**Canal 2, Calibración** (lo escribe la web; lo leen la web y el ESP32)

| Campo | Contenido |
|---|---|
| Field 1 | Distancia con el tanque vacío (cm) = altura total del tanque (sensor en la tapa) |
| Field 2 | Distancia con el tanque lleno (cm) = 25 cm (zona muerta del sensor) |
| Field 3 | Diámetro promedio del tanque (cm) |

Los **Channel ID** van en `config.json → thingspeak`. Si un canal es privado, su **Read API Key** va en `read_key`; si es público, se deja vacía.

## Cálculo del nivel (en la web)

| Magnitud | Fórmula |
|---|---|
| Altura de agua | `h = d_vacío − d` |
| Porcentaje | `% = h / (d_vacío − d_lleno) × 100` |
| Volumen (tanque cilíndrico) | `V [L] = π · (D/2)² · h / 1000` |

## Calibración

Es manual, desde la página (el equipo no tiene botón). Solo se ingresan dos datos:

1. **Diámetro promedio** del tanque.
2. **Altura total** del tanque, del piso (fondo) a la tapa, donde va el sensor.

El nivel se mide desde el piso. El **100 %** es el agua a **25 cm por debajo de la tapa**, porque el sensor no mide más cerca (zona muerta). La página guarda `vacío = altura total` y `lleno = 25 cm`, así que la altura útil es `altura total − 25 cm`.

**Guardar calibración** escribe los tres valores en una sola fila del canal de calibración, y el ESP32 los toma en su siguiente ciclo. La Write API Key del canal de calibración se escribe en el panel y, si se marca "Recordar", queda guardada solo en ese navegador.

> ⚠️ **Nunca** pongas Write API Keys en `config.json`: el repositorio es público. La clave de escritura del canal de datos vive solo en el firmware del ESP32.

## Modo demo

Si `canal_datos.id` está vacío, la página usa datos simulados de 30 días y muestra "Modo demo". También se puede forzar con `?demo=1` al final de la URL. En el modo demo, la calibración se aplica solo en pantalla.

## Qué configura `config.json`

| Clave | Uso |
|---|---|
| `nombre_tanque`, `ubicacion` | Título de la página |
| `umbrales.bajo_pct`, `umbrales.alto_pct` | Líneas de alerta y estado (hoy 20 % y 95 %) |
| `esp32.intervalo_s` | Ciclo normal del ESP32 en segundos (mínimo 20 s por el límite de ThingSpeak; hoy 30 s) |
| `esp32.lecturas_por_medicion` | Lecturas del sensor que se toman en cada medición |
| `esp32.timeout_wifi_s` | Tiempo máximo de espera para conectarse al Wi-Fi |

## Publicar en GitHub Pages

1. Subir `index.html` y `config.json` a la raíz de un repositorio **público**.
2. En el repositorio: **Settings → Pages → Source: Deploy from a branch**, rama `main`, carpeta `/ (root)`.
3. La página queda en `https://<usuario>.github.io/<repositorio>/`.

## Autor

**Camilo Herrera** ([@Kurten-rep](https://github.com/Kurten-rep)), Ingeniería Electrónica, Universidad El Bosque.
