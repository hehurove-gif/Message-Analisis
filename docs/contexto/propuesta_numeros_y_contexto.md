# Números y Contexto (v0.2)

Fecha: 2026-11-27.

## Aprobado por el usuario (2026-11-27)
- Separar la vista en **Números** y **Contexto**.
- Orden: (1) corregir los errores del informe, (2) separar la vista sin IA, (3) experimento de IA con datos sintéticos y después validación.
- Las expresiones y coincidencias se conservan, presentadas como etiquetas "posible …", no como afirmaciones.

## Criterios
- **Números**: se reproduce con una regla visible. No significa libre de decisiones (corte de sesión 6 h, día desde las 05:00, turno desarrollado desde 15 palabras) ni libre de errores.
- **Contexto / información extra** (reglas): léxico, emojis por categoría, saludos. La etiqueta describe lo que el texto podría expresar; no demuestra qué sintió o quiso decir la persona.
- **Contexto / lectura con IA** (futura, experimental): marcada como interpretación.

## Nota sobre "no mostrar texto"
Antes se decidió no mostrar texto. Conservar las listas de expresiones muestra palabras o frases cortas que coincidieron con las reglas (no mensajes completos). Quedan plegadas dentro de Contexto.

## IA (sin implementar ni probar)
- Solo modelo local; ningún mensaje sale del equipo.
- La salida serían categorías fijas y números de línea, sin citas ni paráfrasis, con la opción "no se puede determinar".
- No reemplaza las reglas de la Fase 6; los modelos siguen siendo experimentales hasta compararlos con un conjunto etiquetado a ciegas.
- Si las reglas preseleccionan fragmentos, incluir también una muestra sin coincidencias.
