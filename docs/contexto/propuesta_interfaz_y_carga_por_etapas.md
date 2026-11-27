# Interfaz de estadísticas y carga por etapas (v0.1, diseño sin aprobar)

Fecha: 2026-11-26.

## Ideas
| Idea | Decisión propuesta | Condición |
|---|---|---|
| Índice de secciones | Integrar | Muestra estado: listo, calculando, datos insuficientes |
| Titulares por sección | Integrar adaptado | Plantillas sobre conteos; sin causas ni emociones |
| Qué cambió y cuándo | Integrar | Usa los cambios sostenidos de Fase 4 |
| Situación reciente | Integrar adaptado | Último periodo completo frente a línea base; sin pronóstico |
| Comparar dos rangos de fechas | Definir antes | Tasas por duración, mínimo de datos |
| Explicar por qué alguien cambió o qué sintió | No | No es observable |
| Predicciones, puntuaciones, personaje que juzga | No | Contradicen los principios del proyecto |

## Carga por etapas
- El HTML lo genera Python con todo calculado. Diferir el dibujo no acelera el cálculo.
- Primero medir el tiempo por etapa (parser, segmentación, métricas, tendencias, léxico, HTML, dibujo).
- El parser y sus controles de calidad terminan antes de mostrar cifras.
- Web futura: Pyodide en un Web Worker, cálculo por prioridad; sin duplicar el parser en JavaScript.
- Pruebas: los resultados por etapas deben ser iguales a los del cálculo completo.
- Web privada: sustituir el CDN de Tailwind por CSS compilado y servido con la página.

## Pruebas con chats reales
Se ejecutan en el equipo del usuario; los chats no se comparten. Un chat usado para ajustar reglas es de desarrollo y no sirve para la validación a ciegas.
