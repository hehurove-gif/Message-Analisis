# Revisión del informe HTML (código b17f04d, 2026-11-26)

Primera medición: chat índice 0, 1997 KB, unos 28 mil mensajes: 24.16 s, código de salida 0. Incluye ejecutar y generar md/json/html; no incluye abrir el HTML. Sin desglose por etapas. Una sola ejecución.

## Errores confirmados al contrastar HTML y JSON
1. Barra de tiempo de respuesta: la distribución es acumulada y el HTML dibujaba cada valor dividido entre la suma de los cinco. Porcentajes erróneos y ">60 min" en 0%.
2. Formato de miles: se perdían ceros finales (3,540 se veía "3,54"; 10 se veía "1").
3. Periodos con muy pocos mensajes (proporción nula) se dibujaban y rotulaban como 0 mensajes.
4. "Quién deja el último turno de una sesión sin respuesta" en realidad son los cierres de sesión.

## Inconsistencias, con la causa comprobada en el código (2c45fbd)
5. Un participante puede tener más "días con mensajes" que el total de días activos: `metrics/participation.py` cuenta días de calendario; `metrics/rhythm.py` cuenta días lógicos (desde las 05:00).
6. "Pausa más larga" y la máxima de "pausas largas" miden cosas distintas: la primera es el mayor tramo sin ningún mensaje; la segunda, la mayor espera entre el turno de una persona y la siguiente intervención de la otra.

## Presentación (pendiente de decidir)
- Gráfica de mediana de espera: puede quedar toda en 0 (resolución de minuto) con marcas de eje repetidas.
- Barras de estilo escaladas al mayor de cada fila.
- Un periodo con pocos días activos puede mostrar 100% en "abre el día" sin aviso.
- "Robusto ante indicadores" en verde con muy pocos eventos puede leerse como dato suficiente.
