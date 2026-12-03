# MOMENTO 1: RECONOCIMIENTO DEL PROYECTO Y DE LOS DATASETS

# Accidentalidad vial en Medellín 2019-2023

AUTOR:Juan David 

# PROPOSITO

Ayudar a la Secretaría de Movilidad a planear controles viales, campañas de prevención y presencia de agentes de tránsito en las épocas más críticas.

## PREGUNTA ANALITICA

¿En qué meses del año se concentra el mayor número de accidentes de tránsito en Medellín entre 2015 y 2019?


# PAGINAS DE EXTRACCION DE INFORMACION

FUENTE: Alcaldia de Medellin ,Secretaria de Movilidad ,Portal MEData



Conjunto: (Identificador 1-023-25-000360) Licencia CC BY 4.0

Descargado el 2/11/2026

# Datasets

Incidentes viales | `incidentes_viales.csv` | Accidentes de tránsito registrados por la Secretaría de Movilidad de Medellín. Cada fila es un accidente, con fecha, mes, clase, gravedad, diseño de la vía, comuna, barrio y coordenadas. | Es la fuente principal: permite contar accidentes por mes entre 2015 y 2019. 

Victimas en incidentes viales | `Mede_Victimas_inci.csv` | Víctimas de accidentes de tránsito registradas por la Secretaría de Movilidad. Cada fila es una víctima, con gravedad, sexo, edad, condición, fecha, comuna y barrio. | Complementa el análisis con el número y el perfil de las víctimas en los meses críticos. 

# GA1-220501094-01-AA1-EV07 – Preparación, limpieza y estructuración de datos del proyecto
# individual con Pandas




**Limpieza y estandarización:** detectar y corregir los problemas de los datos crudos, como duplicados, valores nulos, tipos de dato incorrectos y textos mal escritos o inconsistentes. Una idea importante era investigar por qué falta un dato antes de decidir si se borra, se rellena o se deja como está.
**Filtrado, ordenamiento y agrupación:** usar Pandas para consultar los datos limpios: seleccionar los registros que cumplen ciertas condiciones, ordenarlos y resumirlos por grupos para responder la pregunta analítica del proyecto.
**Estructuración:** unir varias tablas relacionadas en una sola (por ejemplo, cada víctima con los datos de su accidente), validar que la unión sea correcta y guardar los resultados en formatos adecuados para seguir trabajando.
Documentación y control de versiones: registrar cada etapa en Git con commits claros y explicar en el README qué se hizo, por qué se hizo y qué se encontró.






















# Accidentalidad vial en Medellín 2015-2019

**Autor:** Juan David Salazar Torres · **Ficha:** 3169901
**Evidencia:** GA1-220501094-01-AA1-EV09 – Proyecto final: informe analítico de la idea de proyecto de ciencia de datos

## Descripción

Proyecto individual de ciencia de datos que analiza los accidentes de tránsito registrados en Medellín entre 2015 y 2019, con datos abiertos del portal MEData de la Alcaldía de Medellín.

**Propósito:** ayudar a la Secretaría de Movilidad a planear controles viales, campañas de prevención y presencia de agentes de tránsito en las épocas del año con mayor accidentalidad.

### Pregunta analítica

> **¿En qué meses del año se concentra el mayor número de accidentes de tránsito en Medellín entre 2015 y 2019?**

## Resultados

Entre 2015 y 2019 se registraron **126.757 accidentes**, en promedio unos 2.113 por mes.

- **Los accidentes se concentran entre julio y octubre.** Agosto es el mes más crítico: 2.335,6 accidentes en promedio, **+10,6 %** sobre el promedio mensual. Enero es el más bajo (**−11,5 %**).
- **El patrón se repite todos los años:** el agosto con menos accidentes (2.023) superó al enero con más accidentes (1.961).
- **Diciembre no es un mes crítico:** está en el promedio (−0,7 %).
- **Más accidentes no significa más muertes:** la correlación entre accidentes y víctimas por mes es r = 0,991, pero con las muertes es r = 0,345. El 75,6 % de las víctimas iba en motocicleta.
- **La reducción de 2016-2018 no se sostuvo:** en 2019 los accidentes aumentaron un 9,0 %.

![Accidentes por mes 2015-2019 y edad según gravedad](reports/figures/boxplots_by_category.png)

*Accidentes por mes (2015-2019): la temporada crítica de julio a octubre aparece en rojo.*

![Relación entre accidentes, víctimas, muertes y edad por mes](reports/figures/accidents_vs_victims_scatter.png)

*Relación entre el número de accidentes y las víctimas, muertes y edad media por mes (n = 60).*

### Recomendaciones

1. Reforzar los controles viales y la presencia de agentes de tránsito entre julio y octubre, especialmente en agosto.
2. Iniciar las campañas de prevención en junio, antes de la temporada crítica.
3. Diseñar una estrategia permanente para reducir muertes, enfocada en motociclistas y peatones.
4. Mantener las medidas cada año y hacerles seguimiento mensual.

El análisis completo está en el [informe analítico](reports/analytical_report.md) ([PDF](reports/analytical_report.pdf)).

## Estructura del repositorio

```
proyecto-ciencia-datos/
├── data/
│   ├── raw/                     # Datos crudos de MEData (no se suben a GitHub)
│   └── processed/               # Datos limpios y unidos (no se suben a GitHub)
├── notebooks/
│   ├── data_quality.ipynb       # Diagnóstico de calidad (EV05)
│   ├── data_preparation.ipynb   # Limpieza, filtrado y unión de datos (EV07)
│   └── analytical_report.ipynb  # Análisis univariado, bivariado, hallazgos y recomendaciones (EV09)
├── reports/
│   ├── figures/                 # Figuras del análisis
│   ├── analytical_report.md     # Informe analítico final
│   ├── analytical_report.pdf    # Informe analítico en PDF
│   ├── data_quality.md          # Informe de calidad de datos
│   └── informe_diagnostico.md   # Informe del diagnóstico inicial
├── imagenes/                    # Imágenes de entregas anteriores
├── prompts.md                   # Bitácora de prompts (uso de IA)
├── requirements.txt             # Dependencias del proyecto
└── README.md
```

## Datos

| Conjunto | Archivo | Descripción |
|---|---|---|
| Incidentes viales | `incidentes_viales.csv` | Un registro por accidente: fecha, mes, clase, gravedad, diseño de la vía, comuna y coordenadas. |
| Víctimas en incidentes viales | `Mede_Victimas_inci.csv` | Un registro por víctima: gravedad, sexo, edad, condición, fecha, comuna y barrio. |

**Fuente:** Alcaldía de Medellín, Secretaría de Movilidad, portal MEData. Licencia CC BY 4.0.

Los archivos de datos (`.csv` y `.parquet`) no se suben al repositorio; están excluidos en el `.gitignore`.

## Cómo reproducir el análisis

1. **Clonar el repositorio**
   ```bash
   git clone https://github.com/sjuandasat05-sudo/proyecto-ciencia-datos.git
   cd proyecto-ciencia-datos
   ```

2. **Crear y activar el entorno virtual**
   ```bash
   python -m venv .venv
   source .venv/Scripts/activate      # Windows (Git Bash)
   # source .venv/bin/activate        # Linux o macOS
   ```

3. **Instalar las dependencias**
   ```bash
   pip install -r requirements.txt
   ```

4. **Descargar los datos** de MEData y guardarlos en `data/raw/` con los nombres `incidentes_viales.csv` y `Mede_Victimas_inci.csv`.

5. **Ejecutar los notebooks en orden**, con *Restart → Run All*:
   1. `notebooks/data_preparation.ipynb`: genera los archivos de `data/processed/`, incluido `accidentalidad_maestra.parquet`.
   2. `notebooks/analytical_report.ipynb`: corrige los problemas de calidad pendientes, hace el análisis y guarda las figuras en `reports/figures/`.

**Herramientas:** Python 3, Pandas, Matplotlib, Seaborn, NumPy, PyArrow y Jupyter (VS Code).

## Uso de inteligencia artificial

En el proyecto se usó Claude (Anthropic) como asistente para el código, la revisión de calidad de los datos y la redacción. Todos los prompts, las técnicas aplicadas y la verificación de cada resultado están registrados en la bitácora:

**[Bitácora de prompts (prompts.md)](prompts.md)**