# Accidentalidad vial en Medellín 2015-2019

## 1. Portada

**Informe analítico**

| | |
|---|---|
| **Aprendiz** | Juan David Salazar Torres |
| **Ficha** | 3169901 |
| **Evidencia** | GA1-220501094-01-AA1-EV09 – Proyecto final: informe analítico de la idea de proyecto de ciencia de datos |
| **Fecha** | 2 de diciembre de 2026 |
| **Repositorio** | https://github.com/sjuandasat05-sudo/proyecto-ciencia-datos |

---

## 2. Resumen ejecutivo

Este informe analiza la accidentalidad vial en Medellín entre 2015 y 2019 con datos abiertos de MEData, para responder la pregunta: **¿en qué meses del año se concentra el mayor número de accidentes de tránsito?**

**Respuesta.** En ese periodo se registraron 126.757 accidentes, en promedio unos 2.113 por mes. Los accidentes se concentran **entre julio y octubre**, con **agosto** como el mes más crítico: 2.335,6 accidentes en promedio, un 10,6 % por encima del promedio mensual. **Enero** es el mes con menos accidentes (−11,5 %).

**Hallazgos principales.**
- El patrón se repite todos los años: incluso el agosto con menos accidentes (2.023) superó al enero con más accidentes (1.961).
- Diciembre no es un mes crítico (−0,7 % frente al promedio).
- Los meses con más accidentes tienen más víctimas (r = 0,991), pero no necesariamente más muertes (r = 0,345).
- La reducción lograda entre 2016 y 2018 no se sostuvo: en 2019 los accidentes aumentaron un 9,0 %.

**Recomendaciones.** Reforzar los controles viales entre julio y octubre, especialmente en agosto; iniciar las campañas de prevención en junio; diseñar una estrategia permanente para reducir muertes, enfocada en los usuarios más vulnerables, y mantener las medidas cada año con seguimiento mensual.

---

## 3. Contexto y pregunta analítica

### Problema
Los accidentes de tránsito son una de las principales causas de lesiones y muertes en Medellín. Las autoridades cuentan con recursos limitados para controles viales, agentes de tránsito y campañas de prevención, por lo que necesitan saber **en qué momentos del año** es más necesario concentrarlos. Sin un análisis de los datos, esas decisiones pueden basarse en supuestos, como creer que diciembre es el mes más crítico.

### Propósito
Ayudar a la **Secretaría de Movilidad de Medellín** a planear los controles viales, las campañas de prevención y la presencia de agentes de tránsito en las épocas del año con mayor accidentalidad.

### Pregunta analítica
**¿En qué meses del año se concentra el mayor número de accidentes de tránsito en Medellín entre 2015 y 2019?**

### Subpreguntas
1. ¿Cómo se distribuyen los accidentes por mes y cuáles meses superan el promedio mensual?
2. ¿El patrón mensual de accidentes se repite cada año o cambia entre 2015 y 2019?
3. ¿Cómo evolucionó el número de accidentes en el tiempo durante el periodo analizado?
4. ¿Los meses con más accidentes también tienen más víctimas y más muertes?
5. ¿Cuál es el perfil de las víctimas según su edad, condición en la vía y gravedad?

### Tipo de análisis
**Descriptivo.** Resume qué ocurrió (cuántos accidentes hubo, en qué meses y con qué características) mediante medidas estadísticas, frecuencias, correlaciones y visualizaciones. No se construyen modelos predictivos; las recomendaciones se derivan directamente de los hallazgos.

---

## 4. Datos

### Fuentes y confiabilidad
Se usaron los conjuntos de datos abiertos de **víctimas** e **incidentes viales** publicados por la Alcaldía de Medellín en el portal **MEData**. Son fuentes oficiales, con registros administrativos de la Secretaría de Movilidad, por lo que se consideran confiables. Ambas fuentes se unieron en el dataset `accidentalidad_maestra.parquet` (actividad anterior), donde **cada fila es una víctima** y el campo `Radicado` identifica el accidente.

### Diccionario de datos
Variables principales usadas en el análisis (el diccionario completo, con 28 variables, está en el notebook):

| Variable | Descripción | Tipo en Pandas | Tipo estadístico | Unidad |
|---|---|---|---|---|
| Radicado | Identificador del incidente | str | Nominal (identificador) | — |
| Fecha_incidente | Fecha del incidente | str | Continua (temporal) | día |
| Año | Año del incidente | int64 | Discreta | año |
| Mes | Mes del incidente, abreviado | str | Ordinal | abreviatura (Ene-Dic) |
| Mes_num | Mes del incidente en número, derivado de Mes | int64 | Ordinal | mes (1-12) |
| Hora | Hora del día del incidente | float64 | Discreta | hora (0-23) |
| Clase_incidente | Tipo de incidente (choque, atropello, caída…) | str | Nominal | — |
| Gravedad_victima | Estado de la víctima (herido o muerto) | str | Ordinal | — |
| murio | Indica si la víctima murió | bool | Nominal (binaria) | — |
| Edad | Edad de la víctima | float64 | Discreta | años |
| Sexo | Sexo de la víctima | str | Nominal | — |
| Condicion | Rol de la víctima en la vía | str | Nominal | — |
| Comuna | Comuna de Medellín donde ocurrió | str | Nominal | — |

`Edad` y `Hora` aparecen como `float64` porque tienen valores nulos, pero sus valores son enteros.

### Preparación y limpieza
Sobre las acciones de limpieza de la EV05 y la actividad anterior, en esta actividad se corrigieron los problemas de calidad pendientes:

| Problema | Decisión | Registros |
|---|---|---|
| Registros de 2014, 2020 y 2021, fuera del periodo | Se filtraron | 76.697 eliminados |
| Registros sin `Radicado` | Se eliminaron | 5 eliminados |
| Edades entre 111 y 121 años (probables códigos de «sin información») | Se convirtieron en nulos | 350 en el dataset original |
| Coordenadas fuera de Medellín | Se convirtieron en nulos | 2.107 en el dataset original |
| Comuna nula | Se etiquetó como «Sin información» | — |
| `Mes` en texto («Jul») y `MES` en número (7.0) | Se creó `Mes_num` y se verificó que coincide con `MES` | Diferencia de formato |
| Radicado 13016 con `MES` = 11, aunque sus dos fechas indican 5 de abril de 2018 | Se corrigió `MES` a 4 | 1 registro |

**Resultado:** de 235.646 registros se pasó a **158.944 víctimas** del periodo 2015-2019 (76.702 eliminados). El dataset corregido se guardó como `data/processed/accidentalidad_analisis.parquet`; el original se conserva sin cambios.

---

## 5. Metodología

- **Herramientas:** Python 3, Pandas, Matplotlib, Seaborn y NumPy, en Jupyter Notebook (VS Code). Control de versiones con Git y GitHub.
- **Unidad de análisis:** las variables de la víctima (edad, hora, sexo, gravedad, condición) se analizaron sobre las 158.944 víctimas. Para hablar de **accidentes** se construyó una tabla con un registro por `Radicado` (`drop_duplicates`).
- **Análisis univariado:** media, mediana, desviación estándar, rango y cuartiles con `describe()` y métodos de Pandas; frecuencias absolutas y relativas con `value_counts()` y `value_counts(normalize=True)`.
- **Análisis bivariado:** agregación mensual (60 meses) con `groupby()` y `agg()`, tablas con `pivot_table()`, variación anual con `pct_change()` y correlación de Pearson con `corr()`.
- **Visualización:** cada variable se representó con la gráfica que corresponde a su tipo, según la tabla de relación de la EV08: barras para comparar categorías, circular para partes de un todo, histograma para la distribución de un número, dispersión para la relación entre dos números y boxplot para resumen y atípicos.
- **Uso de inteligencia artificial:** se usó Claude (Anthropic) como asistente en cada etapa: para generar código de Pandas y Matplotlib, revisar la calidad de los datos y apoyar la redacción. Se aplicaron técnicas como rol, contexto estructurado, formato de salida y refinamiento iterativo. Todo lo generado se verificó: se ejecutó el código, se contrastaron las cifras con las salidas del notebook y se revisó la documentación oficial. Los prompts y las verificaciones están registrados en `prompts.md`.

---

## 6. Resultados

### 6.1 Análisis univariado

#### Variables cuantitativas

![Figura 1](figures/quantitative_summary.png)

**Figura 1.** Medidas de tendencia central y dispersión de las variables cuantitativas, Medellín 2015-2019.

| Variable | n | Media | Mediana | Desv. estándar | Rango | Q1 | Q3 |
|---|---|---|---|---|---|---|---|
| Edad (años) | 157.871 | 32,16 | 28 | 14,63 | 110 (0 – 110) | 22 | 40 |
| Hora (0-23) | 158.937 | 13,14 | 14 | 5,72 | 23 (0 – 23) | 8 | 18 |
| Accidentes por mes | 60 | 2.112,62 | 2.101 | 207,90 | 842 (1.684 – 2.526) | 1.969,25 | 2.269 |

- **Edad:** la mitad de las víctimas tiene entre 22 y 40 años. La media (32,2) es mayor que la mediana (28) porque hay víctimas de edad avanzada que forman una cola de valores atípicos hacia la derecha. Las víctimas son principalmente adultos jóvenes.
- **Hora:** el 50 % central de las víctimas se concentra entre las 8:00 y las 18:00 horas, en el horario de mayor actividad.
- **Accidentes por mes:** en promedio hubo 2.112,6 accidentes por mes, con una diferencia de 842 accidentes entre el mes más bajo (1.684) y el más alto (2.526).

#### Variables cualitativas

![Figura 2](figures/categorical_frequencies.png)

**Figura 2.** Frecuencias absolutas y relativas de las variables cualitativas, Medellín 2015-2019.

- **Mes:** agosto concentra el 9,21 % de los accidentes (11.678), seguido de septiembre (8,99 %) y octubre (8,80 %). Enero es el mes más bajo (7,38 %; 9.353).
- **Clase de incidente:** el choque es el más frecuente (41,41 %), seguido de «otro» (19,44 %), atropello (16,75 %) y caída de ocupante (15,96 %).
- **Gravedad:** el 99,19 % de las víctimas resultó herida y el 0,81 % murió (1.284 víctimas fatales).
- **Condición:** los motociclistas son el 60,03 % de las víctimas y sus acompañantes el 15,61 %: **tres de cada cuatro víctimas iban en moto**. Los peatones son el 13,63 %.
- **Sexo:** el 68,30 % de las víctimas son hombres y el 31,22 % mujeres.
- **Comuna:** La Candelaria (centro) concentra el 15,75 % de los accidentes, seguida de Castilla (9,92 %). El 8,86 % no tiene comuna registrada.

#### Gráfica según el tipo de variable (EV08)

![Figura 3](figures/variables_by_type_ev08.png)

**Figura 3.** Representación de Sexo (circular), Comuna (barras), Gravedad (barras) y Edad (histograma) según la tabla de relación de la EV08, Medellín 2015-2019.

Cada variable se representó con la gráfica que corresponde a su tipo: la circular muestra que los hombres son más de dos tercios de las víctimas; las barras comparan las categorías de comuna y gravedad, y el histograma muestra la concentración de la edad entre los 20 y los 40 años.

### 6.2 Análisis bivariado y por segmentos

#### Accidentes por mes y por año

**Tabla 1.** Accidentes por mes, promedio 2015-2019 (ordenado de mayor a menor).

| Mes | Media | Mediana | Desv. estándar | Mínimo | Máximo | Diferencia vs. promedio |
|---|---|---|---|---|---|---|
| Agosto | 2.335,6 | 2.394 | 180,9 | 2.023 | 2.465 | +10,6 % |
| Septiembre | 2.278,8 | 2.265 | 201,9 | 1.981 | 2.526 | +7,9 % |
| Octubre | 2.230,8 | 2.211 | 222,0 | 1.959 | 2.518 | +5,6 % |
| Julio | 2.182,6 | 2.242 | 134,7 | 1.972 | 2.302 | +3,3 % |
| Marzo | 2.134,0 | 2.175 | 206,6 | 1.821 | 2.329 | +1,0 % |
| Mayo | 2.127,8 | 2.135 | 150,6 | 1.929 | 2.305 | +0,7 % |
| Diciembre | 2.096,8 | 2.001 | 206,5 | 1.903 | 2.423 | −0,7 % |
| Noviembre | 2.054,4 | 2.057 | 212,1 | 1.732 | 2.285 | −2,8 % |
| Abril | 2.020,6 | 2.025 | 189,7 | 1.762 | 2.269 | −4,4 % |
| Febrero | 2.013,0 | 2.062 | 201,6 | 1.796 | 2.242 | −4,7 % |
| Junio | 2.006,4 | 2.012 | 128,1 | 1.817 | 2.178 | −5,0 % |
| Enero | 1.870,6 | 1.948 | 121,1 | 1.684 | 1.961 | −11,5 % |

![Figura 4](figures/boxplots_by_category.png)

**Figura 4.** (A) Accidentes por mes, 2015-2019, con la temporada crítica de julio a octubre resaltada. (B) Edad de las víctimas según gravedad. Medellín 2015-2019.

**Panel A.** Los cuatro meses con mayor media de accidentes son consecutivos: agosto (+10,6 %), septiembre (+7,9 %), octubre (+5,6 %) y julio (+3,3 %). El patrón es consistente: el valor mínimo de agosto en los cinco años (2.023) supera el valor máximo de enero (1.961). La diferencia entre agosto y enero (≈465 accidentes) es mayor que la variación de cada mes entre años (desviación estándar de 121 a 222), por lo que no se explica por un año atípico. Diciembre se ubica en el promedio (−0,7 %), en contra de la creencia común de que es el mes más crítico.

**Panel B.** La caja de las víctimas fatales está por encima de la de los heridos: las víctimas que mueren tienden a ser de mayor edad. Entre los heridos hay muchos valores atípicos de edad avanzada.

**Tabla 2.** Accidentes por año, Medellín 2015-2019.

| Año | Total de accidentes | Promedio mensual | Variación anual |
|---|---|---|---|
| 2015 | 26.146 | 2.178,8 | — |
| 2016 | 26.860 | 2.238,3 | +2,7 % |
| 2017 | 25.266 | 2.105,5 | −5,9 % |
| 2018 | 23.202 | 1.933,5 | −8,2 % |
| 2019 | 25.283 | 2.106,9 | +9,0 % |

2016 fue el año con más accidentes y 2018 el de menos. Entre 2016 y 2018 los accidentes disminuyeron (−5,9 % y −8,2 %), pero en 2019 repuntaron un 9,0 %, la mayor variación del periodo. La variación neta entre 2015 y 2019 fue de solo −3,3 %.

#### Relación entre accidentes, víctimas, muertes y edad

**Tabla 3.** Matriz de correlación de Pearson entre variables mensuales (n = 60 meses).

| | Accidentes | Víctimas | Muertos | Edad media |
|---|---|---|---|---|
| Accidentes | 1,000 | 0,991 | 0,345 | −0,410 |
| Víctimas | 0,991 | 1,000 | 0,337 | −0,408 |
| Muertos | 0,345 | 0,337 | 1,000 | −0,268 |
| Edad media | −0,410 | −0,408 | −0,268 | 1,000 |

![Figura 5](figures/accidents_vs_victims_scatter.png)

**Figura 5.** Relación entre el número de accidentes y las víctimas, muertes y edad media por mes, Medellín 2015-2019. Cada punto es un mes (n = 60).

- **Accidentes y víctimas (r = 0,991):** relación casi perfecta. Los meses con más accidentes tienen, en la misma proporción, más víctimas.
- **Accidentes y muertes (r = 0,345):** relación débil. Un mes con muchos accidentes no es necesariamente un mes con muchas muertes; la letalidad depende más del tipo de accidente y de la condición de la víctima que del volumen total.
- **Accidentes y edad media (r = −0,410):** relación moderada y negativa. En los meses con más accidentes, la edad promedio de las víctimas es menor.

La correlación muestra asociación, no causalidad, y con 60 meses las correlaciones moderadas deben interpretarse con cautela.

---

## 7. Respuesta a la pregunta analítica y hallazgos clave

### Respuesta
Entre 2015 y 2019 se registraron en Medellín 126.757 accidentes de tránsito, en promedio unos 2.113 por mes, y su mayor concentración se presenta en el segundo semestre, entre **julio y octubre**. **Agosto** es el mes más crítico, con un promedio de 2.335,6 accidentes (10,6 % por encima del promedio mensual), seguido de septiembre (2.278,8; +7,9 %), octubre (2.230,8; +5,6 %) y julio (2.182,6; +3,3 %). En el extremo opuesto, **enero** es el mes con menos accidentes (1.870,6; −11,5 %), de modo que agosto registra en promedio unos 465 accidentes más que enero. Este patrón es consistente: incluso el agosto con menos accidentes del periodo (2.023) superó al enero con más accidentes (1.961), y la concentración entre julio y octubre se repite en los cinco años, tanto en 2016, el año con más accidentes (26.860), como en 2018, el de menos (23.202). Diciembre no resultó ser un mes crítico (−0,7 %). Los meses con más accidentes también concentran más víctimas (r = 0,991), aunque no necesariamente más muertes (r = 0,345).

### Hallazgos clave

1. **Los accidentes se concentran entre julio y octubre, con agosto como el mes más crítico.** *Evidencia:* agosto +10,6 %, septiembre +7,9 %, octubre +5,6 % y julio +3,3 % sobre el promedio mensual; enero −11,5 %. *Implica* que existe una temporada crítica definida en la que concentrar controles y campañas.
2. **El patrón mensual es estable y se repite todos los años.** *Evidencia:* el agosto más bajo (2.023) supera al enero más alto (1.961); la diferencia agosto-enero (≈465) supera la desviación estándar de cada mes (121 a 222). *Implica* que las acciones se pueden planear con anticipación.
3. **Diciembre no es un mes crítico.** *Evidencia:* 2.096,8 accidentes en promedio (−0,7 %), séptimo lugar entre los doce meses. *Implica* que concentrar la prevención en fin de año no responde a los datos.
4. **Más accidentes no significa necesariamente más muertes.** *Evidencia:* r = 0,991 entre accidentes y víctimas, pero r = 0,345 con las víctimas fatales; el 75,6 % de las víctimas iba en moto. *Implica* que reducir muertes requiere acciones dirigidas a los usuarios más vulnerables, no solo al volumen de accidentes.
5. **La reducción de accidentes entre 2016 y 2018 no se sostuvo.** *Evidencia:* −5,9 % en 2017 y −8,2 % en 2018, pero +9,0 % en 2019; variación neta 2015-2019 de −3,3 %. *Implica* que las medidas deben mantenerse de forma permanente.

---

## 8. Recomendaciones

1. **Reforzar los controles viales y la presencia de agentes de tránsito entre julio y octubre, con mayor intensidad en agosto** (hallazgo 1). Aumentar los operativos de velocidad, alcoholemia y uso de casco y cinturón en esos meses, y redistribuir recursos de los meses de menor accidentalidad, como enero.
2. **Programar las campañas de prevención antes de la temporada crítica, desde junio** (hallazgos 2 y 3). Como el pico es predecible, las campañas de educación vial deben lanzarse antes de julio y no concentrarse solo en diciembre.
3. **Diseñar una estrategia permanente para reducir las muertes, enfocada en motociclistas y peatones** (hallazgo 4). Control de velocidad en vías críticas, pasos peatonales seguros y campañas para usuarios de motocicleta durante todo el año.
4. **Mantener las medidas cada año y hacerles seguimiento mensual** (hallazgo 5). Convertirlas en un plan anual fijo y comparar cada mes con el mismo mes del año anterior para detectar repuntes a tiempo.

---

## 9. Limitaciones y próximos pasos

### Limitaciones
- **Periodo:** solo 2015-2019; no incluye el efecto de la pandemia (2020) ni años recientes.
- **Unidad de análisis:** el dataset original es de víctimas; los accidentes se reconstruyeron a partir de `Radicado`. Al contar accidentes únicos en todo el periodo se obtienen 126.749, y al sumarlos mes a mes 126.757: 8 radicados aparecen en dos meses distintos, una diferencia sin efecto en los resultados.
- **Calidad de los datos:** cerca del 20 % de las víctimas no tiene coincidencia con la tabla de incidentes, y el 8,86 % de los accidentes no tiene comuna registrada.
- **Variables faltantes:** no hay datos de clima, flujo vehicular ni calendario (vacaciones, festivos) que podrían explicar el pico de agosto.
- **Correlación no implica causalidad.**

### Próximos pasos
- Cruzar los datos con calendario escolar, festivos y clima para explicar el pico de julio a octubre.
- Analizar la letalidad por clase de incidente y condición de la víctima.
- Ampliar el análisis a los años posteriores a 2019.

---

## 10. Referencias

Alcaldía de Medellín. (s. f.). *MEData: Portal de datos abiertos de Medellín* [Conjuntos de datos de víctimas e incidentes viales]. https://medata.gov.co

Anthropic. (2026). *Claude* (versión Claude Opus 5.5) [Modelo de lenguaje de gran tamaño]. https://claude.ai

Hunter, J. D. (2007). Matplotlib: A 2D graphics environment. *Computing in Science & Engineering, 9*(3), 90–95. https://doi.org/10.1109/MCSE.2007.55

The pandas development team. (2024). *pandas-dev/pandas: Pandas* [Software]. Zenodo. https://doi.org/10.5281/zenodo.3509134

Waskom, M. L. (2021). seaborn: Statistical data visualization. *Journal of Open Source Software, 6*(60), 3021. https://doi.org/10.21105/joss.03021