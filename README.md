# Message-Analisis

Analizador de conversaciones de WhatsApp escrito en Python. Lee una exportación de chat (`.txt`), la segmenta en ráfagas, turnos y sesiones y calcula métricas **descriptivas**: participación, latencias de respuesta, hábitos de escritura, saludos, correspondencia y léxico.

El proyecto está pensado para analizar tus propias conversaciones sin que ningún dato salga de tu computadora.

> Las métricas **describen** lo que ocurre en el chat (quién escribe más, cuánto tarda en responder, a qué hora). **No interpretan** interés, cercanía ni reciprocidad: eso queda a criterio de quien lee los números.

## Privacidad

El diseño parte de que los chats son privados:

- **Procesamiento 100% local**: no usa red (`allow_network: false` en `config.yaml`).
- **Participantes anonimizados** como `A` y `B` (`A` es quien escribe primero en el archivo, no quien exporta).
- **No se guarda el chat completo** en disco (`persist_raw_chat: false`).
- Las herramientas se **niegan a leer archivos dentro del repositorio**, para que una conversación privada no acabe en git. Guarda tus exportaciones en una carpeta externa (por ejemplo `../exportaciones_reales`).
- Las salidas imprimen solo números, índices y formas enmascaradas; nunca texto de mensajes ni nombres de archivo.
- El `.gitignore` excluye `exportaciones_reales/`, `private/`, `.env` y `*.local.txt`.

## Qué calcula

| Módulo | Qué mide |
| --- | --- |
| `parsers/` | Importa la exportación: detecta el formato (Android/iOS, 12 h/24 h, varios idiomas y órdenes de fecha), clasifica mensajes de persona y avisos del sistema, y reporta calidad |
| `segmentation/` | Divide el chat en **ráfagas** (mensajes seguidos del mismo autor), **turnos** y **sesiones** según los umbrales de `config.yaml` |
| `metrics/participation.py` | Participación de cada persona: mensajes, turnos y palabras |
| `metrics/latency.py` | Latencia hasta la siguiente intervención del interlocutor |
| `metrics/habits.py`, `rhythm.py`, `style.py` | Hábitos, ritmo y estilo de escritura |
| `metrics/greetings.py` | Quién saluda y se despide primero |
| `metrics/correspondence.py` | Correspondencia entre lo que cada uno da y recibe |
| `metrics/lexical.py`, `nlp/` | Léxico configurable por YAML (`lexicon/`) |
| `metrics/trends.py` | Cambios a lo largo del tiempo |

Los umbrales (hueco de sesión, duración de ráfagas, márgenes de robustez, etc.) viven en `config.yaml`; ninguno está fijo en el código. Varias métricas incluyen **análisis de sensibilidad** (por ejemplo, sesiones con huecos de 2, 6 y 12 horas) para no depender de un solo valor.

## Requisitos

- Python 3
- [PyYAML](https://pypi.org/project/PyYAML/)
- [pytest](https://pypi.org/project/pytest/) (solo para correr las pruebas)

```bash
pip install pyyaml pytest
```

## Cómo exportar un chat

En WhatsApp abre el chat, ve a **Más → Exportar chat** y elige **Sin multimedia**. Guarda el `.txt` fuera de este repositorio. Los formatos admitidos y su nivel de evidencia están en [`docs/formatos_exportacion_whatsapp.md`](docs/formatos_exportacion_whatsapp.md).

## Uso

Las herramientas están en `tools/` y se ejecutan sobre tus exportaciones locales. Las que analizan un chat exigen `--confirmo-individual`, con el que declaras que el chat es individual (no un grupo); sin esa bandera el análisis queda deshabilitado.

```bash
# 1. Comprobar que el parser reconoce tu exportación (solo imprime números y códigos)
python tools/validar_exportacion_local.py RUTA/AL/chat.txt

# 2. Métricas de un chat (participación y latencias), en resumen legible
python tools/metricas_local.py RUTA/AL/chat.txt --confirmo-individual --resumen

# 3. Comparar varios chats en una sola tabla
python tools/comparar_local.py RUTA/A/LA/CARPETA --confirmo-individual

# 4. Informe completo de todos los chats de una carpeta (Markdown + JSON, y HTML opcional)
python tools/informe_local.py RUTA/A/LA/CARPETA --confirmo-individual --html

# 5. Comparar dos informes (inicio vs. final)
python tools/informe_local.py --comparar ANTES.json DESPUES.json
```

Opciones útiles: `--date-order-hint dmy|mdy` cuando el orden de fecha es ambiguo y `--yo A|B` para indicar cuál etiqueta eres tú. Cada herramienta documenta sus opciones en su encabezado (`python tools/<herramienta>.py --help`).

Otras herramientas: `diagnostico_autores_local.py` (por qué se detectan más o menos autores de los esperados), `revisar_avisos_y_orden_local.py`, `revisar_eventos_local.py`, `sesiones_para_revisar_local.py`, `emojis_frecuentes_local.py` y `crear_lexico_local.py` (crea una plantilla de léxico propio, privada, fuera del repo).

## Datos de ejemplo y pruebas

`data/synthetic/` contiene chats **sintéticos** (ficticios) con sus resultados esperados, y `tests/fixtures/whatsapp/` tiene variantes de formato de exportación. Ninguno proviene de conversaciones reales.

```bash
pytest
```

> Las pruebas demuestran que el parser cumple el contrato sobre esos ejemplos; **no** prueban compatibilidad con todos los formatos reales de WhatsApp. Consulta [`docs/limitaciones_y_formatos_pendientes.md`](docs/limitaciones_y_formatos_pendientes.md).

## Documentación

Todo el diseño y las decisiones están en `docs/`:

| Documento | Contenido |
| --- | --- |
| [`contrato_parser.md`](docs/contrato_parser.md) | Qué debe producir el parser |
| [`formatos_exportacion_whatsapp.md`](docs/formatos_exportacion_whatsapp.md) | Formatos de exportación y nivel de evidencia de cada uno |
| [`limitaciones_y_formatos_pendientes.md`](docs/limitaciones_y_formatos_pendientes.md) | Qué no se puede saber de un TXT y qué falta validar |
| [`definiciones_operativas.md`](docs/definiciones_operativas.md) | Definición exacta de cada métrica |
| [`fase2_segmentacion.md`](docs/fase2_segmentacion.md) | Ráfagas, turnos y sesiones |
| [`propuesta_fase5_lexico.md`](docs/propuesta_fase5_lexico.md), [`propuesta_fase6_interes_romantico.md`](docs/propuesta_fase6_interes_romantico.md), [`propuesta_reciprocidad.md`](docs/propuesta_reciprocidad.md) | Propuestas de las fases de léxico y correspondencia |
| `reporte_pruebas_fase_*.md` | Reportes de pruebas de cada fase |

## Estructura

```
config.yaml        Umbrales y opciones de privacidad
parsers/           Importación y clasificación de la exportación
segmentation/      Ráfagas, turnos y sesiones
metrics/           Cálculo de métricas
nlp/, lexicon/     Léxico y reglas en YAML
tools/             Herramientas de línea de comandos (uso local)
tests/             Pruebas con pytest y fixtures
data/synthetic/    Chats sintéticos de ejemplo
docs/              Contrato, definiciones y reportes
```

---

Developed by [Hetor](https://hetor.dev)
