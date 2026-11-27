# IA local: opciones para el equipo del usuario (investigación, nada instalado ni medido)

Fecha: 2026-11-27. Equipo: Intel i5-1135G7 (4 núcleos, 8 hilos), 32 GB DDR4, Iris Xe, poco espacio libre en SSD.

| Opción | Espacio | Observación |
|---|---|---|
| llama.cpp (zip para Windows, solo CPU) + Qwen3.5-2B Q4_K_M | modelo 1,28 GB, más el programa (tamaño no comprobado) | Recomendada para la primera prueba: portátil, sin instalador |
| Ollama + modelo pequeño | su documentación pide al menos 4 GB para el programa, más el modelo | Más cómodo, ocupa más |
| pysentimiento (RoBERTuito) | unos 435 MB por modelo, más PyTorch | Solo emoción, sentimiento o ironía; entrenado con tuits; sus datos tienen licencias propias, muchas no comerciales |

- La RAM no parece ser el límite para un modelo de 2B. La velocidad sí está sin medir.
- GPU: la documentación de Ollama indica soporte adicional vía Vulkan, pero hay reportes de Iris Xe no detectada. Planear con CPU.
- La calidad de un modelo de 2B para español informal no está probada en este proyecto.
- No enviar a la IA el chat completo: solo fragmentos preseleccionados más una muestra sin coincidencias.

## Prueba de velocidad (sin chats)
1. Comprobar espacio libre: `Get-PSDrive C`
2. Descargar el zip `llama-...-bin-win-cpu-x64.zip` de github.com/ggml-org/llama.cpp/releases y descomprimirlo fuera del repo.
3. Descargar `Qwen3.5-2B-Q4_K_M.gguf` de huggingface.co/unsloth/Qwen3.5-2B-GGUF en la misma carpeta.
4. En esa carpeta: `.\llama-bench.exe -m .\Qwen3.5-2B-Q4_K_M.gguf -t 4 -p 512 -n 128`
5. Anotar los tokens por segundo de lectura y de generación.

## Siguiente
Con la velocidad medida: fragmentos sintéticos, salida JSON con categorías fijas y "no se puede determinar", y comparación contra las reglas.
