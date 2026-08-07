# Métodos espectrales

Estimación de la Profundidad del Punto de Curie a partir del espectro de
potencia radial de las anomalías magnéticas. Corresponde al Trabajo Final de
Geología (UNC, 2026).

## Orden de ejecución

Los notebooks son independientes entre sí, pero el orden recomendado de lectura
es el numérico: cada método tiene primero un notebook de cálculo sobre una
ventana individual —donde se explica el fundamento y se controla la calidad del
ajuste— y luego uno de barrido regional.

| Notebook | Método | Alcance |
|---|---|---|
| `01_centroide_calculo` | Tanaka et al. (1999) | una ventana |
| `02_centroide_mapeo` | Tanaka et al. (1999) | barrido regional |
| `03_fractal_calculo` | Bouligand et al. (2009) | una ventana + sensibilidad a la escala |
| `04_fractal_mapeo` | Bouligand et al. (2009) | barrido regional |

## Antes de ejecutar

1. Descargar el archivo de datos siguiendo `../data/README.md`.
2. Crear el entorno: `conda env create -f ../environment.yml`.

Los notebooks conservan las salidas de la corrida original, de modo que pueden
consultarse sin ejecutarlos.

## Advertencias

**Costo de cómputo.** Los notebooks de barrido (`02` y `04`) recorren varios
cientos de posiciones de ventana. Su ejecución completa es prolongada.

**Corridas múltiples.** Algunas celdas de `02_centroide_mapeo` leen archivos
generados con parámetros distintos a los de la celda de barrido de ese mismo
notebook. Es intencional: forman parte del análisis multiventana, que compara
resultados obtenidos con ventanas de 900, 700 y 400 km. Para reproducirlas hay
que ejecutar previamente el barrido con cada configuración.

**Parámetro `power` en el espectro radial.** El método del centroide requiere
`power=0.5` (raíz del espectro) y el método fractal `power=2.0` (valor por
defecto de `pycurious`). Confundirlos invalida el resultado.
