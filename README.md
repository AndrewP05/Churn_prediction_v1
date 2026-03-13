# Analisis de abandono de vendedores - Churn

[**➔ Ver en Google Colab**](https://colab.research.google.com/github/AndrewP05/Churn_prediction_v1/blob/main/Churn_Prediction_v2_0.ipynb)

### Introducción  

El Churn es tambien conocido como tasa de cancelación y hace referencia a la cantidad o porcentaje de clientes que dejan de utilizar los servicios de una compañia en un periodo de tiempo determinado.

El analisis Churn permite predecir cual sera la perdida de clientes para este caso la perdida de vendedores, la cual es una herramienta esencial para cualquier organizacion.  
  
### Objetivo  
  
Construir un modelo que a partir de los datos existentes permita predecir cuales vendedores tienen mayor probabilidad de abandonar la organización. Información que sera insumo fundamental para que el equipo de retención y fidelización de personal pueda ejecutar sus estrategias.  

### Definición de variable objetivo del churn
>* (0) INACTIVO = churn
>* (1) ACTIVO = no churn

### Conclusión

Al revisar los cruces de TipoManager con RangoPermanencia y con TieneComplementarios, se observa que el efecto de esta variable no es homogéneo y que su aporte al modelo parece ser consistente. En particular, la categoría TipoManager = 4.0 concentra proporciones considerablemente más altas de vendedores inactivos en prácticamente todos los rangos de permanencia y tanto en vendedores con productos complementarios como en aquellos que no los tienen. En contraste, las demás categorías de TipoManager presentan, en general, una mayor proporción de vendedores activos. Esto sugiere que la relevancia de TipoManager en el modelo no se explica únicamente por variables comerciales como la permanencia o la venta de complementarios, sino que podría estar capturando diferencias estructurales, organizacionales o de gestión asociadas al churn. No obstante, esta interpretación debe complementarse con la revisión de frecuencias absolutas, con el fin de descartar que algunos porcentajes extremos estén influenciados por tamaños de muestra reducidos.
