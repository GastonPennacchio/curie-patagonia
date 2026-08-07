# curie-patagonia

**Estimación de la Profundidad del Punto de Curie (PPC) en Patagonia y la plataforma continental atlántica, a partir del análisis espectral de anomalías magnéticas.**

[![DOI](https://zenodo.org/badge/DOI/10.5281/zenodo.21843253.svg)](https://doi.org/10.5281/zenodo.21843253)
[![License: MIT](https://img.shields.io/badge/License-MIT-blue.svg)](LICENSE)

---

## Qué es esto

Código y documentación del cálculo de la Profundidad del Punto de Curie al sur de los 38°S, sobre Patagonia continental y la plataforma atlántica adyacente.

La PPC corresponde a la profundidad a la que los minerales ferromagnéticos pierden su magnetización (~580 °C para la magnetita) y se usa como **proxy de la estructura térmica cortical**. A diferencia del flujo calórico superficial, que solo integra los primeros kilómetros, la PPC informa sobre el campo térmico a decenas de kilómetros de profundidad.

El trabajo aplica **dos métodos espectrales de manera complementaria** —el método del centroide y el método fractal— sobre la misma base de datos, con el objetivo de evaluar la estabilidad de las estimaciones y su dependencia con la escala de análisis.

## Resultado principal

Las estimaciones son **consistentes entre métodos y escalas** en la mayor parte del área: el arco andino, el antepaís distal y la plataforma marina arrojan un patrón regional coherente, con valores entre ~15 y 40 km.

**En contraste, dentro del dominio de la ventana astenosférica neógena** las estimaciones dan profundidades relativamente mayores (~30 a 45 km), muestran marcada sensibilidad al método y al tamaño de ventana, y presentan escasa correspondencia con información térmica independiente (temperaturas de fondo de pozo, profundidades de la base litosférica).

La interpretación es que esas anomalías **no responden exclusivamente a variaciones térmicas**, sino que reflejan además factores composicionales y mineralógicos —posible presencia de portadores magnéticos con temperaturas de Curie elevadas, o distribuciones heterogéneas de mineralogía magnética.

En conjunto, los resultados sostienen que la PPC debe interpretarse como un **proxy térmico efectivo pero condicionado**, cuya validez depende tanto de los supuestos térmicos adoptados como de la naturaleza de las fuentes magnéticas.

## Estructura del repositorio

```
curie-patagonia/
├── data/            instrucciones para obtener la anomalía magnética
├── spectral/        métodos espectrales (centroide y fractal)
├── esm/             método de la fuente equivalente — en desarrollo
├── figures/         figuras generadas
└── results/         CSV de salida de los barridos
```

### Notebooks

| Notebook | Contenido |
|---|---|
| [`01_centroide_calculo`](spectral/01_centroide_calculo.ipynb) | Método del centroide (Tanaka et al., 1999) sobre una ventana. Fundamento y control de calidad del ajuste espectral. |
| [`02_centroide_mapeo`](spectral/02_centroide_mapeo.ipynb) | Barrido regional por el método del centroide, con estimación de error (Okubo & Matsunaga, 1994). |
| [`03_fractal_calculo`](spectral/03_fractal_calculo.ipynb) | Método fractal (Bouligand et al., 2009) sobre una ventana, e **análisis de sensibilidad al tamaño de ventana**. |
| [`04_fractal_mapeo`](spectral/04_fractal_mapeo.ipynb) | Barrido regional por el método fractal. |

Los notebooks conservan sus salidas, de modo que pueden leerse en el navegador sin necesidad de ejecutarlos.

## Datos

La anomalía magnética proviene de la base global **WDMAM**, recortada al área de estudio y reproyectada. **No está incluida en el repositorio** por su tamaño (56 MB). Ver [`data/README.md`](data/README.md) para las instrucciones de descarga y la descripción del archivo.

## Instalación

La dependencia central es [`pycurious`](https://github.com/brmather/pycurious), que se instala mejor por conda:

```bash
conda env create -f environment.yml
conda activate curie-patagonia
```

## Notas metodológicas

Estos métodos tienen limitaciones conocidas y documentadas, que condicionan la interpretación de los resultados. Están explicadas en detalle dentro de cada notebook, pero conviene enunciarlas:

**Método del centroide.** Asume magnetización aleatoria y no correlacionada de la corteza (ruido blanco). La estimación depende de qué rango de números de onda se elija para cada ajuste lineal, y esa elección es subjetiva: moverla cambia el resultado sin que exista un criterio objetivo para fijarla.

**Método fractal.** Elimina esa subjetividad al ajustar la expresión analítica completa, pero introduce un problema distinto: en el espectro logarítmico, el decaimiento producido por una fuente profunda y el producido por una magnetización fractalmente rugosa tienen geometrías casi idénticas. El exponente fractal, la profundidad al tope y el espesor resultan fuertemente colineales, y separarlos exige imponer información a priori —que a su vez sesga el resultado.

**Tamaño de ventana.** Afecta a ambos métodos y no tiene solución dentro de este marco. Las ventanas pequeñas truncan las longitudes de onda largas, que son las que portan la información de las fuentes profundas. Las ventanas suficientemente grandes las recuperan, pero violan el supuesto de estacionariedad al promediar dominios geológicos heterogéneos.

Este último punto es el que motiva el enfoque multiventana adoptado en el trabajo: al comparar sistemáticamente distintas escalas de análisis, es posible discriminar los dominios donde las estimaciones son robustas de aquellos donde predominan efectos de resolución espectral.

## Trabajo en curso

El directorio [`esm/`](esm/) está reservado para la implementación del **método de la fuente equivalente**, que plantea el cálculo de la PPC como una inversión en el dominio espacial e incorpora información a priori de manera explícita. En desarrollo.

## Cómo citar

Si usás este código o los resultados, citá el trabajo original:

> Pennacchio, G. (2026). *Determinación de la profundidad de Curie mediante el uso de anomalías magnéticas en la Patagonia y la plataforma continental atlántica*. Trabajo Final de Geología, Universidad Nacional de Córdoba. https://doi.org/10.5281/zenodo.21843253

Ver [`CITATION.cff`](CITATION.cff) para el formato estructurado.

## Referencias

- Bouligand, C., Glen, J.M.G., Blakely, R.J. (2009). Mapping Curie temperature depth in the western United States with a fractal model for crustal magnetization. *Journal of Geophysical Research*, 114, B11104.
- Mather, B., Delhaye, R., Müller, R.D. (2019). PyCurious: A Python module for computing the Curie depth from the magnetic anomaly. *Journal of Open Source Software*, 4(39), 1544.
- Okubo, Y., Matsunaga, T. (1994). Curie point depth in northeast Japan and its correlation with regional thermal structure and seismicity. *Journal of Geophysical Research*, 99, 22363–22371.
- Spector, A., Grant, F.S. (1970). Statistical models for interpreting aeromagnetic data. *Geophysics*, 35, 293–302.
- Tanaka, A., Okubo, Y., Matsubayashi, O. (1999). Curie point depth based on spectrum analysis of the magnetic anomaly data in East and Southeast Asia. *Tectonophysics*, 306, 461–470.

## Autor

**Gastón Pennacchio** — [![ORCID](https://img.shields.io/badge/ORCID-0009--0007--0315--3538-green)](https://orcid.org/0009-0007-0315-3538)

Trabajo Final dirigido por el Dr. Federico M. Dávila y la Dra. Pilar Ávila.
Escuela de Geología, FCEFyN, Universidad Nacional de Córdoba.

## Licencia

Código bajo [licencia MIT](LICENSE). La tesis y sus figuras se distribuyen bajo CC-BY 4.0 en el registro de Zenodo enlazado arriba.
