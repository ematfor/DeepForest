# DeepForest — detección individual de pinos en Chocal

Selección esencial del proyecto **Seminario 3**, de Elvin Geovany Matías Ambrocio, Maestría en Geomática, Universidad de San Carlos de Guatemala.

**Artículo:** *Influencia de parámetros fotogramétricos e hiperparámetros de DeepForest en la detección individual de árboles de pino en bosques densos mediante ortomosaicos RGB-UAV*. El PDF se comparte como **borrador**.

## Materiales

- [Artículo (borrador)](articulo/Articulo_EGMA%20%28borrador%29.pdf).
- [Curva original de pérdida de entrenamiento por época](figuras/curva_train_loss_epoch.png): comparación de las doce configuraciones, incluida T10.
- [Notebook definitivo](notebooks/DeepForest_Chocal_notebook_definitivo_90_75_GSD_IoU.ipynb).
- [Tres ortomosaicos de validación, en un ZIP](datos/Ortomosaicos_validacion_UM7_10_11.zip): UM7, UM10 y UM11; producto 90/90, GSD de 10 cm. Son GeoTIFF originales, sin cajas superpuestas.
- [Dos modelos seleccionados](modelos/): T10 y T08, conservados completos mediante Git LFS.

## Modelos y resultados

| Modelo | Mejor escenario evaluado | Precisión | Recall | F1 |
|---|---|---:|---:|---:|
| **T10_ps1800_ep10_bs1** | 90/90 · 10 cm · V02_L9_ov20_s30_nms50 | 0.804 | 0.594 | **0.683** |
| T08_ps1500_ep15_bs2 | 90/90 · nativo · V05_L9_ov35_s30_nms70 | 0.750 | 0.594 | 0.663 |

La selección considera el mejor F1 de cada modelo entre los escenarios finales; las dos filas utilizan distinta resolución. T10 es el modelo principal: parche de 1800 px, 10 épocas y lote 1. En su escenario seleccionado obtuvo **111 TP, 27 FP y 76 FN**, con IoU medio de **0.659** sobre los aciertos e IoU mínimo de emparejamiento de 0.40.

El estudio comprende 12 unidades: nueve para entrenamiento (UM1–6, UM8, UM9 y UM12) y tres para validación externa (UM7, UM10 y UM11). Los resultados proceden de las tablas finales de evaluación del proyecto, el artículo y el informe corregido.

## Uso

Descargar los modelos desde sus archivos en GitHub o clonar el repositorio con **Git LFS** instalado. Cada archivo `.pl` completo pesa **129,137,985 bytes**. Una descarga que contenga solo unas líneas de texto es un puntero de Git LFS y requiere descargar los pesos completos.

Abrir el notebook en un entorno compatible y adaptar sus rutas originales de Google Drive. El notebook conserva el procedimiento original; no se incluye el conjunto completo de entrenamiento ni un registro exhaustivo de versiones del entorno.

Los GeoTIFF mantienen sus cuatro bandas de 16 bits y su referencia GTM/WGS 84. UM7 y UM10 tienen 660 × 660 px; UM11, 660 × 1161 px. Estos encuadres no representan el tamaño nominal de las parcelas.

Los modelos conservan los siguientes SHA-256 para verificar su integridad:

```text
T10_ps1800_ep10_bs1.pl  37ade4b47c45ed6e9a9dc8a2177c65c71c60b416055da6c6d89cf134e63add18
T08_ps1500_ep15_bs2.pl  e4bd7b0166f74e75b7b6b017eaf040b7a7c24295753159caa1b84b5a9798874b
```

## Alcance

Resultados de un único bosque, limitados a copas visibles desde el dosel; las detecciones complementan la verificación de campo. DeepForest es software de terceros y este repositorio reúne materiales de investigación del proyecto. Los materiales originales no tienen una licencia de redistribución asignada.
