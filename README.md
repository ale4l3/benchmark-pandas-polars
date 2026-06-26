# Benchmarking Pandas vs Polars

Estudio de eficiencia computacional comparando **Pandas** y **Polars** sobre un dataset
sintético de varios millones de filas, midiendo tiempo de ejecución, pico de memoria y uso
de CPU en cuatro operaciones típicas de procesamiento de datos: lectura, filtro,
transformación y agregación.

Trabajo realizado para la materia *Fundamentos de Arquitectura de Computadoras, Sistemas
Operativos y Redes* (2026).

## Contenido del repositorio

| Archivo | Descripción |
|---|---|
| `benchmark_pandas_polars.ipynb` | Notebook principal: genera el dataset, corre el benchmark y produce tabla + gráficos comparativos |
| `requirements.txt` | Dependencias exactas necesarias para correr el notebook |

> El dataset (`dataset_sintetico.csv`) **no se versiona** en el repositorio — se genera
> automáticamente la primera vez que se corre el notebook (ver sección de ejecución más
> abajo).

## Requisitos

- Python 3.10 o superior
- ~1 GB de espacio en disco libre (para el dataset generado)
- Cualquier sistema operativo (Windows, Linux o macOS) — el notebook usa únicamente rutas
  relativas y librerías multiplataforma

## Cómo correrlo en cualquier computadora

### 1. Clonar el repositorio

```bash
git clone https://github.com/TU-USUARIO/TU-REPO.git
cd TU-REPO
```

### 2. Crear y activar un entorno virtual

**Linux / macOS**
```bash
python3 -m venv .venv
source .venv/bin/activate
```

**Windows (PowerShell)**
```powershell
python -m venv .venv
.venv\Scripts\Activate.ps1
```

**Windows (Git Bash)**
```bash
python -m venv .venv
source .venv/Scripts/activate
```

### 3. Instalar las dependencias

```bash
pip install --upgrade pip
pip install -r requirements.txt
```

### 4. Levantar Jupyter

```bash
jupyter notebook
```

Se abre en el navegador. Abrí `benchmark_pandas_polars.ipynb` y ejecutá las celdas en orden
(`Shift + Enter` en cada una, o *Run → Run All Cells*).

La primera celda de la sección de generación de datos crea `dataset_sintetico.csv`
automáticamente si no existe — no hace falta descargar ni preparar ningún archivo de datos
por separado.

## Notas sobre portabilidad

- Todas las rutas del notebook son **relativas** (`dataset_sintetico.csv`, no rutas
  absolutas tipo `/home/usuario/...` o `C:\Users\...`), por lo que funciona igual en
  cualquier máquina sin editar nada.
- El tamaño del dataset (`N_FILAS`) es ajustable en la primera celda de la sección 1, por si
  la computadora donde se ejecuta tiene poca RAM disponible (se puede bajar a
  `1_000_000` sin problema).
- Las métricas de CPU/memoria son **relativas al hardware** de cada máquina: dos personas
  corriendo el mismo notebook en computadoras distintas van a obtener tiempos diferentes,
  aunque la conclusión cualitativa (qué librería conviene para qué operación) debería
  mantenerse.

## Resumen de hallazgos

Ver la sección de discusión al final del notebook para el detalle, pero en líneas generales: Polars resultó más conveniente en operaciones que
involucran lectura de archivos, agregaciones y pipelines de varios pasos encadenados
(donde su paralelismo interno y su motor de evaluación *lazy* tienen más margen para
marcar diferencia). Pandas se mantuvo competitivo en operaciones puntuales y aisladas
sobre datos ya cargados en memoria.
