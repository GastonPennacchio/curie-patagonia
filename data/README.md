# Datos

El archivo de anomalías magnéticas **no está versionado en este repositorio** por su tamaño (56 MB). Un archivo de ese peso quedaría en el historial de Git de forma permanente y se descargaría con cada clonación del repositorio.

## Cómo obtenerlo

Descargar `wdmam_patagonia_32719.xyz` desde el registro de Zenodo del trabajo:

**https://doi.org/10.5281/zenodo.21843253**

y colocarlo en este directorio:

```
data/wdmam_patagonia_32719.xyz
```

Los notebooks lo buscan en esa ruta.

## Descripción del archivo

Texto plano, tres columnas separadas por espacios, **sin encabezado**:

| Columna | Contenido | Unidad |
|---|---|---|
| 1 | Coordenada X (este) | metros |
| 2 | Coordenada Y (norte) | metros |
| 3 | Anomalía magnética | nT |

| Propiedad | Valor |
|---|---|
| Nodos | 858.690 (846 filas × 1015 columnas) |
| Paso de grilla | 4.728,1 m |
| Extensión X | −1.197.163,1 a 3.597.163,1 m |
| Extensión Y | 3.002.364,1 a 6.997.635,9 m |
| Rango de anomalía | −1081,64 a 1224,46 nT |
| Tamaño | ~56 MB |

## Sistema de coordenadas

Proyección **UTM zona 19 Sur (EPSG:32719)**.

⚠️ **Nota importante.** La grilla abarca unos 4.795 × 3.995 km, muy por encima del ancho nominal de una faja UTM. Como consecuencia, las coordenadas X toman valores negativos en el extremo occidental y valores muy superiores a los habituales en el oriental.

Esto es intencional: `pycurious` requiere una grilla cartesiana regular y única, de modo que toda el área debe proyectarse a un sistema común. La contrapartida es que la distorsión de escala crece hacia los bordes del dominio, y ese efecto debe tenerse presente al interpretar resultados en los extremos este y oeste del área.

## Origen y procesamiento

Los datos provienen de la base global **WDMAM** (*World Digital Magnetic Anomaly Map*), disponible en:

- https://wdmam.org/

El archivo de este repositorio corresponde al recorte del área de estudio (al sur de los 38°S) y su reproyección a EPSG:32719. Se redistribuye para facilitar la reproducción del trabajo, evitando repetir el recorte y la reproyección.

## Resultados

El directorio `results/` recibe los CSV que generan los notebooks de barrido. Los nombres codifican los parámetros de cada corrida:

```
UTM19S_Zb_50e3_900e3_02_2_3_5_error.csv
        │    │     │     └─ rangos espectrales
        │    │     └─────── tamaño de ventana (900 km)
        │    └───────────── espaciado entre centros (50 km)
        └────────────────── variable estimada

curie_depth_centroids_50_700_p1d05_p15d10.csv
                      │   │   │      └─ prior sobre Δz: N(15; 10)
                      │   │   └──────── prior sobre z_t: N(1; 0,5)
                      │   └──────────── tamaño de ventana (700 km)
                      └──────────────── espaciado entre centros (50 km)
```
