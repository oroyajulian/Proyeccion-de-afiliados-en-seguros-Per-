# Caso 16: Proyección de afiliados por seguro de salud con mortalidad específica

Proyecto del curso **Programación para Análisis y Gestión de Datos 2026-20** (Caso 16, cruce **SUSALUD × SINADEF**).

(Nota: No es posible subir registro de sinadef debido a su tamaño, más de 300mb)

## Objetivo del proyecto
Proyectar cuántos afiliados tendrá cada seguro de salud en el Perú entre 2026 y 2035 y responder una pregunta de decisión: **¿qué aseguradora pública, SIS o EsSalud, necesitará más presupuesto?**

La proyección usa una ecuación matricial que, cada año, resta los fallecidos de cada seguro (con su propia mortalidad) y suma los traslados entre seguros y los ingresos de nuevos afiliados. Los afiliados se agrupan en cuatro grupos: **SIS**, **EsSalud**, **FF. AA./PNP** (Sanidad PNP, FAP, EP y Naval) y **Privados** (EPS, prepagas, empresas de seguros y autoseguros).

## Conceptos de álgebra lineal usados
| Concepto | Qué se hace en el proyecto |
|---|---|
| **1. Ecuación matricial** | `x(k+1) = A·x(k) + b`: los afiliados del próximo año salen de los de este año. `A` reparte a los afiliados entre grupos y descuenta fallecidos; `b` suma los ingresos nuevos. |
| **2. Diagonalización** | `A = P·D·P⁻¹`: se calculan los autovalores (en `D`) y los autovectores (en `P`). Los autovalores menores que 1 indican que el sistema es estable. |
| **3. Potencias de matrices** | `Mᵏ = P·Dᵏ·P⁻¹`: se calcula cualquier año futuro de una sola vez, elevando solo los autovalores. `M` es la matriz ampliada que incluye `b`. |

## Datos de entrada
Los dos archivos deben estar en la misma carpeta que el notebook (o en una carpeta `datos/`).

| Archivo | Contenido | Fuente |
|---|---|---|
| `fallecidos_sinadef.csv` | Registro de fallecidos (texto separado por `|`), con tipo de seguro, año, mes y fecha. | SINADEF (Ministerio de Salud, datos abiertos) |
| `Caso16_Afiliados_2021_2025.xlsx` | Afiliaciones 2021–2025 por tipo de IAFAS. | SUSALUD, Anuario Estadístico, Tabla 2.7 |

## Contenido del repositorio
| Archivo | Descripción |
|---|---|
| `Caso16_Modelo_Proyeccion_Afiliados.ipynb` | **Único notebook del proyecto.** Contiene todo el flujo: instalación, limpieza, análisis exploratorio, mortalidad, modelo matricial, proyección y resultados. |
| `README.md` | Este archivo. |
| `fallecidos_sinadef.csv`, `Caso16_Afiliados_2021_2025.xlsx` | Datos de entrada. |

Al ejecutar el notebook se generan:
- `figuras/`: gráficos en PNG.
- `Caso16_Resultados_Modelo.xlsx`: tablas del modelo (mortalidad, matriz `A`, autovalores, proyección, sensibilidad).

## Descripción del notebook
| Sección | Qué hace |
|---|---|
| **0. Instalación y archivos** | Instala las librerías (`numpy`, `pandas`, `matplotlib`, `scipy`, `openpyxl`) y ubica los dos archivos de entrada. En Google Colab, si faltan, pide subirlos. |
| **1. Configuración** | Importa librerías y define funciones de ayuda para gráficos. |
| **2. SINADEF: lectura y diagnóstico** | Muestra todas las columnas del archivo, cuáles se usan y para qué, y carga solo las necesarias. |
| **3. SINADEF: limpieza** | Normaliza textos, quita filas idénticas y filas sin año o fecha válidos, y agrupa el tipo de seguro en los cuatro grupos del modelo. |
| **4. Fallecidos por año y seguro** | Revisa qué años están completos, cuenta los fallecidos por grupo y mide el porcentaje de seguro "ignorado". |
| **5. Resumen de la limpieza** | Resume filas leídas, filas finales y años con posible subregistro. |
| **6. Modelo de 4 grupos** | Calcula la mortalidad de cada grupo (fallecidos ÷ afiliados), estima los traslados y los ingresos nuevos, arma `A`, diagonaliza (`A = P·D·P⁻¹`), proyecta 2026–2035 con potencias de matrices, valida el modelo y mide la sensibilidad a la mortalidad. Exporta todo a Excel. |
| **7. Conclusión** | Resume los resultados y la decisión. |

## Cómo ejecutarlo

### Opción A: Google Colab (sin instalar nada)
1. Abre el notebook en [Google Colab](https://colab.research.google.com) (*Archivo → Abrir cuaderno → GitHub*).
2. Menú *Entorno de ejecución → Ejecutar todo*.
3. Cuando aparezca el cuadro de carga, sube `fallecidos_sinadef.csv` y `Caso16_Afiliados_2021_2025.xlsx`.

### Opción B: en tu computadora
1. Instala **Python 3.9 o superior** desde [python.org](https://www.python.org/downloads/). En Windows, marca la casilla *Add Python to PATH* durante la instalación.
2. Descarga o clona este repositorio y abre una terminal en esa carpeta.
3. Crea un entorno e instala las librerías:

   **Windows**
   ```
   py -m venv .venv
   .venv\Scripts\activate
   pip install numpy pandas matplotlib scipy openpyxl jupyterlab
   jupyter lab
   ```
   **macOS / Linux**
   ```
   python3 -m venv .venv
   source .venv/bin/activate
   pip install numpy pandas matplotlib scipy openpyxl jupyterlab
   jupyter lab
   ```
4. Abre `Caso16_Modelo_Proyeccion_Afiliados.ipynb` y ejecuta *Run → Run All Cells*.

La ejecución completa tarda menos de un minuto. No hay que modificar rutas ni código.

## Resultados principales
Afiliaciones proyectadas (millones):

| Grupo | 2025 | 2035 | Variación |
|---|---|---|---|
| SIS | 26,16 | 30,29 | +15,8 % |
| EsSalud | 10,43 | 11,17 | +7,1 % |
| FF. AA./PNP | 0,71 | 0,87 | +22,3 % |
| Privados | 3,85 | 5,55 | +44,2 % |
| **Total** | **41,15** | **47,87** | **+16,3 %** |

**Decisión:** el SIS seguirá siendo la aseguradora pública con más afiliados (2,7 veces los de EsSalud en 2035) y concentra cerca de dos tercios del crecimiento total, por lo que necesitará más presupuesto que EsSalud.

## Limitaciones
- Los traslados entre seguros no se observan en los datos: son un **escenario calibrado**, no una medición (error medio de ajuste: 3,4 % por año). Conviene actualizarlos cada año con los afiliados reales.
- SINADEF 2024 es parcial (solo enero y febrero) y 2025 no existe, por lo que se usa la mortalidad de 2023.
- Una parte de los fallecidos figura con seguro "ignorado" y se reparte en proporción entre los cuatro grupos.
