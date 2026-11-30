# DeepForest — detección individual de pinos en Chocal

Materiales del proyecto Seminario 3 de Elvin Geovany Matías Ambrocio, con asesoría de Nestor Erick Anibal Caal Suc, Universidad de San Carlos de Guatemala, Escuela de Estudios de Postgrado, Maestría en Geomática.

**Artículo:** *Influencia de parámetros fotogramétricos e hiperparámetros de DeepForest en la detección individual de árboles de pino en bosques densos mediante ortomosaicos RGB-UAV*. El PDF compartido se identifica como **borrador**.

## Diseño y escenario seleccionado

Bosque de Chocal, Malacatancito, Huehuetenango, Guatemala: 21.23 ha y 12 unidades de muestreo de 50 × 50 m.

- Entrenamiento: UM1, UM2, UM3, UM4, UM5, UM6, UM8, UM9 y UM12.
- Validación externa: UM7, UM10 y UM11.
- Pesos ajustados con el producto 90/90 nativo; evaluación a distintas resoluciones y transferencia a 75/75 sin reentrenamiento.
- Modelo seleccionado: `T10_ps1800_ep10_bs1`; 90/90 remuestreado a 10 cm; validación `V02_L9_ov20_s30_nms50`.
- Parche de 1800 px, 10 épocas, lote 1; inferencia con overlap 0.20, score 0.30 y NMS 0.50; evaluación con IoU ≥ 0.40.

| UM | TP | FP | FN | Precisión | Recall | F1 | IoU medio |
|---|---:|---:|---:|---:|---:|---:|---:|
| 7 | 34 | 6 | 23 | 0.850 | 0.596 | 0.701 | 0.671 |
| 10 | 38 | 6 | 41 | 0.864 | 0.481 | 0.618 | 0.599 |
| 11 | 39 | 15 | 12 | 0.722 | 0.765 | 0.743 | 0.707 |
| Global | 111 | 27 | 76 | 0.804 | 0.594 | 0.683 | 0.659 |

El IoU medio describe únicamente las detecciones correctamente emparejadas. Se evaluaron 187 referencias métricas y se mantuvieron 66 referencias ignoradas. TP/FP/FN significan aciertos, falsas detecciones y omisiones.

## Contenido

| Carpeta | Contenido |
|---|---|
| `articulo/` | Artículo en PDF, identificado como borrador |
| `notebooks/` | Notebook definitivo de entrenamiento y evaluación |
| `figuras/entrenamiento/` | Curvas originales de pérdida de entrenamiento y validación |
| `metricas/` | Historial consolidado, métricas globales y por UM, resúmenes de IoU y registro de modelos |
| `modelos/` | Pesos T10 y T08 en partes verificables, configuraciones y script de reconstrucción |
| `datos/ortomosaicos/90_90_10cm/` | GeoTIFF originales disponibles para UM7, UM10 y UM11 |
| `datos/predicciones/` | GeoPackage de predicciones con identificadores de modelo y escenario |

El GeoPackage contiene **varios modelos y escenarios**. Para seleccionar el escenario del artículo, filtrar `model_id = T10_ps1800_ep10_bs1`, `ortho_product = 90_90`, `gsd_label = 10cm` y `validation_id = V02_L9_ov20_s30_nms50`. Las predicciones almacenadas pueden incluir cajas ignoradas durante la evaluación; no equivalen automáticamente a los conteos de la tabla.

## Uso y reproducción

1. Abrir el notebook en Google Colab o en un entorno compatible.
2. Revisar las rutas de configuración: el notebook original utiliza `/content/drive/MyDrive/DeepForest`.
3. Reconstruir los dos modelos con `python modelos/reconstruir_modelos.py`. Consultar `modelos/README.md`, `modelos/configuracion_T10.json` y los CSV para conservar separados entrenamiento y validación externa.
4. Para entrenar de nuevo se necesitan las imágenes y anotaciones de las nueve UM de entrenamiento; esta selección incluye únicamente los tres ortomosaicos de validación.

Los GeoTIFF de validación conservan sus cuatro bandas originales de 16 bits, resolución de 0.1 m y referencia GTM/WGS 84. Algunas bibliotecas de imágenes comunes no abren esta combinación; usar un lector geoespacial compatible. UM7 y UM10 tienen 660 × 660 px; UM11, 660 × 1161 px. Estos son encuadres de archivo, no el tamaño nominal de la parcela.

No se dispone todavía de un registro completo de versiones del entorno; el notebook se conserva como fuente original y no se garantiza reproducción bit a bit.

## Alcance y atribución

Los resultados corresponden a un único bosque y a copas visibles desde el dosel. Las cajas delimitadoras no reproducen la geometría exacta de las copas ni sustituyen el inventario terrestre. La comparación entre 90/90 y 75/75 integra también transferencia entre productos. El mejor F1 preentrenado global es 0.138 a 20 cm; a igual producto 90/90 y GSD de 10 cm, la comparación es 0.136 frente a 0.683.

Fuentes de datos: artículo aprobado e informe corregido del proyecto (tablas 6 y 11–19), CSV finales y notebook definitivo. DeepForest es software de terceros; este repositorio de investigación no es el repositorio oficial del paquete. Referencias principales: Weinstein et al. (2019), https://doi.org/10.3390/rs11111309; Weinstein et al. (2020), https://doi.org/10.1111/2041-210X.13472.

No se ha asignado una licencia de redistribución a los materiales originales de este proyecto. La visibilidad pública no sustituye una licencia. Contacto del autor: ematfor@gmail.com.
