# He-Dogde — Esquiva la Silueta

Videojuego arcade de supervivencia controlado con los movimientos del cuerpo y las manos frente a una cámara web. El proyecto utiliza **Python**, **Pygame (pygame-ce)**, **OpenCV** y **MediaPipe** para detectar la silueta, seguir las manos y convertir los movimientos del jugador en controles dentro del juego.

El objetivo es esquivar meteoritos, fragmentos, láseres y rayos laterales durante una partida de **5 minutos**, recolectando orbes para conseguir puntos, recuperar vidas o activar un escudo.


Este juego se creo mediante mi grupo de Procesamiento de imagenes en la universidad y ahora pasara a modo desarrollo compartiendo el codigo con mi compañero para poder mejorarlo
---

## Características principales

### Detección corporal y de manos

- **Silueta en tiempo real:** MediaPipe Selfie Segmentation separa al jugador del fondo y genera la silueta visual del juego.
- **Resolución de segmentación:** análisis de la silueta a `640 × 360`.
- **Máscara ajustada:** umbral `0.48` y suavizado temporal `0.78` para equilibrar precisión y estabilidad.
- **Seguimiento de manos:** análisis a `720 × 405`, con suavizado de movimiento y memoria breve cuando una mano deja de detectarse.
- **Puño abierto/cerrado:** el juego reconoce el gesto de cerrar el puño y conserva la mecánica de interacción por gestos.
- **Movimientos rápidos:** el seguimiento prioriza la respuesta a desplazamientos bruscos sin eliminar el filtrado que ayuda a evitar vibraciones.
- **Núcleo Vital:** MediaPipe Pose ayuda a ubicar el punto de impacto en el pecho. Si la pose pierde referencias, el juego utiliza la máscara como respaldo y conserva temporalmente la última posición válida.

### Mecánicas de juego

- **Meteoritos normales:** atraviesan la pantalla y salen por la parte inferior.
- **Meteoritos explosivos:** aproximadamente el **45 %** de los meteoritos se genera con capacidad de explotar. Cada uno tiene una altura de detonación aleatoria, dentro de un rango aproximado del 28 % al 82 % de la altura de la pantalla.
- **Fragmentos de meteorito:** cada explosión libera entre **5 y 7 fragmentos** pequeños que salen disparados en distintas direcciones. Cada fragmento que impacta causa **0.5 vidas de daño**.
- **Láseres:** aparecen con una advertencia visual antes de activarse.
- **Rayos laterales:** proyectiles horizontales que entran desde la izquierda o la derecha. Muestran una advertencia antes de desplazarse y pueden aparecer desde la fase 2; en fases avanzadas pueden generarse ataques dobles.
- **Zonas seguras:** barreras que obligan a desplazarse o agacharse para atravesar el espacio indicado.
- **Vidas:** la partida comienza con 5 vidas. El HUD también representa las pérdidas de media vida.
- **Invulnerabilidad tras un impacto:** el jugador recibe un breve periodo de protección después de recibir daño.

### Orbes recolectables

| Orbe | Efecto |
| --- | --- |
| Dorada | Otorga `+250` puntos. |
| Verde | Recupera `+1` vida; si ya se alcanzó el máximo, otorga `+400` puntos. |
| Azul | Activa un escudo temporal durante **7 segundos**. El escudo protege contra los peligros mientras está activo. |
| Arcoíris | Orbe especial con una probabilidad de aparición del **3.5 %**. Recupera hasta **2 vidas**; si ya se tiene el máximo de vidas, otorga `+800` puntos. |

Las orbes pueden recolectarse al entrar en contacto con el Núcleo Vital o mediante la mecánica de atracción magnética activada con el puño cerrado.

### Interacción con las manos

- **Atracción magnética:** al cerrar el puño cerca de una orbe, esta puede engancharse a un haz de energía y ser llevada hacia el Núcleo Vital para recogerla.
- **Escudo elástico del Núcleo Vital:** cerrar el puño sobre el núcleo permite moverlo dentro de la silueta para esquivar; al abrir la mano, vuelve hacia su posición central.

---

## Fases de dificultad

La duración predeterminada es de **5 minutos**, dividida en cuatro fases:

1. **Fase 1 — Calentamiento (0:00–1:00):** meteoritos y aprendizaje del movimiento.
2. **Fase 2 — Láseres (1:00–2:30):** se incorporan láseres y rayos laterales con advertencias previas.
3. **Fase 3 — Zonas seguras (2:30–4:00):** aparecen barreras con espacios seguros que requieren desplazarse o agacharse.
4. **Fase 4 — Clímax final (4:00–5:00):** combinación más intensa de meteoritos, láseres, rayos laterales y zonas seguras.

---

## Requisitos

- Python **3.10 o superior**.
- Cámara web para jugar en modo normal.
- Windows, Linux o macOS.
- Los modelos de MediaPipe están incluidos en la carpeta `models/`; si falta alguno, el programa puede intentar obtenerlo según la configuración del proyecto.

## Instalación

Abre una terminal en la carpeta del proyecto y ejecuta:

### Windows (PowerShell)

```powershell
py -m venv .venv
.venv\Scripts\Activate.ps1
python -m pip install --upgrade pip
pip install -r requirements.txt
```

Si PowerShell no permite activar el entorno virtual, puedes instalar y ejecutar usando directamente el intérprete del entorno:

```powershell
.venv\Scripts\python.exe -m pip install -r requirements.txt
```

### Linux / macOS

```bash
python3 -m venv .venv
source .venv/bin/activate
python -m pip install --upgrade pip
pip install -r requirements.txt
```

---

## Cómo ejecutar

### Modo normal (con cámara web)

```bash
python main.py
```

Para seleccionar otra cámara:

```bash
python main.py --camera 1
```

### Modo demo (sin cámara web)

```bash
python main.py --demo
```

En el modo demo:

- Usa las **flechas** o **WASD** para mover el cuerpo.
- Usa `C` o **Flecha abajo** para agacharte.
- Mueve la mano virtual con el ratón.
- Mantén clic izquierdo o `F` para simular el puño cerrado.

### Opciones de ejecución

| Opción | Descripción |
| --- | --- |
| `--camera 1` | Selecciona el índice de cámara indicado. |
| `--demo` | Ejecuta el juego sin cámara física. |
| `--windowed` | Inicia en modo ventana en lugar de pantalla completa. |
| `--scale 1.0` | Ajusta la escala visual de la silueta. |
| `--duration 60` | Cambia la duración de la partida a 60 segundos. |
| `--width 1280 --height 720` | Ajusta la resolución virtual del juego. |

---

## Controles

| Tecla / acción | Función |
| --- | --- |
| `ESPACIO` / `ENTER` | Iniciar partida o reiniciar desde la pantalla final. |
| `F11` | Alternar entre pantalla completa y modo ventana. |
| `P` | Pausar o reanudar. |
| `R` | Reiniciar rápidamente desde pausa o fin de juego. |
| `V` | Volver al menú principal. |
| `B` | Alternar el estilo del fondo. |
| `N` | Activar o desactivar el fondo negro. |
| `M` | Silenciar o activar el audio. |
| `D` / `F3` | Mostrar u ocultar información de diagnóstico. |
| `ESC` | Pausar durante la partida o salir desde los menús. |

---

## Configuración

Los principales parámetros de detección, dificultad, colores y aparición de elementos se encuentran en `config.py`.

Algunos valores actuales relevantes:

| Parámetro | Valor | Uso |
| --- | ---: | --- |
| `SEG_WIDTH × SEG_HEIGHT` | `640 × 360` | Resolución de análisis de silueta. |
| `MASK_THRESHOLD` | `0.48` | Umbral de la máscara corporal. |
| `MASK_TEMPORAL_ALPHA` | `0.78` | Suavizado temporal de la máscara. |
| `HAND_INPUT_WIDTH × HAND_INPUT_HEIGHT` | `720 × 405` | Resolución de análisis de manos. |
| `METEOR_EXPLOSIVE_CHANCE` | `0.45` | Probabilidad de que un meteorito sea explosivo. |
| `RAINBOW_ORB_CHANCE` | `0.035` | Probabilidad de aparición de la orbe arcoíris. |
| `SHIELD_DURATION` | `7.0` segundos | Duración del escudo azul. |

La dificultad de los meteoritos también puede ajustarse mediante los multiplicadores y probabilidades definidos en `config.py`.

---

## Música y audio

El proyecto incluye efectos de sonido arcade y música de fondo. La tecla `M` permite silenciar o reactivar el audio. Si el equipo no dispone de un dispositivo de sonido utilizable, el juego puede continuar sin audio.

---

## Estructura del proyecto

```text
He-Dogde-main/
├── main.py             # Entrada del programa y argumentos de ejecución
├── config.py           # Constantes, colores, detección y dificultad
├── segmentation.py     # Cámara, silueta, pose y seguimiento de manos
├── obstacles.py        # Meteoritos, fragmentos, láseres, rayos, orbes y barreras
├── game.py             # Lógica principal, fases, colisiones y HUD
├── audio.py            # Música y efectos de sonido
├── requirements.txt    # Dependencias de Python
├── models/             # Modelos de MediaPipe
└── music/              # Música del juego
```

---

## Solución de problemas

- **La silueta pierde partes del cuerpo:** mejora la iluminación frontal, evita que el fondo tenga colores similares a tu ropa y procura mantener el cuerpo dentro del encuadre.
- **La mano desaparece por momentos:** comprueba que esté bien iluminada y que no quede fuera del campo de visión de la cámara.
- **La detección va lenta:** cierra aplicaciones que estén usando la cámara o consumiendo muchos recursos del equipo.
- **No hay cámara disponible:** utiliza `python main.py --demo` para probar las mecánicas sin webcam.
- **No se escucha el audio:** verifica el dispositivo de salida y que el juego no esté silenciado con `M`.

---

## Tecnologías utilizadas

- **Python** — lenguaje principal.
- **Pygame CE** — ventana, gráficos, eventos y lógica arcade.
- **OpenCV** — captura y procesamiento de imagen.
- **MediaPipe** — segmentación corporal, estimación de pose y detección de manos.
- **NumPy** — operaciones numéricas y generación de audio.
