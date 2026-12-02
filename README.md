# Predefensa · Prefill y decode de Qwen3 en una NVIDIA A100

Presentación de la **predefensa del trabajo de titulación** «Modelado experimental de las fases prefill y decode de Qwen3-8B y Qwen3-14B en NVIDIA A100-SXM4-40GB mediante vLLM».
José Andrés Ureta Granda · Tutor: Ing. Andrés Xavier Rubio Proaño · Ingeniería en Tecnologías de la Información, Universidad Indoamérica · 2026.

Son 11 diapositivas con el formato de la presentación del tutor.

## Uso

Abre `index.html` en Chrome o Edge. Es un solo archivo, funciona sin conexión y está pensado para 1280×800: fuentes, D3 y datos van dentro.

| Tecla | Acción |
|---|---|
| → · Espacio · Intro · AvPág | Siguiente paso (al terminar los pasos, siguiente diapositiva) |
| ← · RePág · Retroceso | Paso anterior |
| ↓ · ↑ | Diapositiva entera siguiente / anterior (llega completa) |
| Inicio · Fin | Primera / última diapositiva |
| N | Notas del orador en ventana aparte |
| O | Omitir o mostrar la diapositiva opcional (06) |
| R | Consola del presentador (reloj de 15 min) |
| M | Gestor de diapositivas (orden y ocultas, se guarda en el navegador) |
| L · F · P · H | Láser · pantalla completa · pausar movimiento · ocultar opciones |
| ? · Esc | Atajos · cerrar paneles |

Nada se mueve solo: cada bloque y cada gráfico aparece con una pulsación, y los rótulos de cada gráfico llegan en el paso siguiente.

## Datos

Todas las cifras se leen del bloque `DATOS` incrustado, una copia de `datos_graficas.json` del repositorio de la tesis. La única excepción son las constantes de la ficha técnica de la A100 y el tamaño de los parámetros de Qwen3-8B (`ROOF`). Con ellas se calcula el mínimo físico por token.
