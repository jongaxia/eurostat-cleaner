# Eurostat TSV Cleaner

Script de Python para limpiar archivos TSV descargados directamente desde Eurostat.
Separa las dimensiones en columnas individuales y elimina los flags de calidad,
dejando solo los valores numéricos en formato wide.

---

## ¿Qué hace?

- Detecta y separa automáticamente las columnas de dimensión (freq, geo, unit, etc.)
- Elimina los flags de calidad de Eurostat (e, p, b, m, @C…) conservando solo el número
- Convierte valores no disponibles (`:`) en NaN
- Exporta un CSV limpio por cada archivo procesado
- Acepta archivos `.tsv` y `.tsv.gz` (comprimidos)

---

## Uso
```bash
# Limpiar todos los .tsv del directorio actual
python eurostat_cleaner.py

# Limpiar un archivo específico
python eurostat_cleaner.py archivo.tsv

# Limpiar un archivo comprimido
python eurostat_cleaner.py archivo.tsv.gz

# Limpiar todos los archivos de una carpeta (recursivo)
python eurostat_cleaner.py carpeta/
```

---

## Requisitos
```bash
pip install pandas numpy
```

Python 3.8 o superior.

---

## Flags de Eurostat reconocidos

| Flag | Significado |
|------|-------------|
| b    | Ruptura en la serie |
| c    | Confidencial |
| d    | Definición diferente |
| e    | Estimado |
| f    | Previsión |
| m    | Ausente por definición |
| n    | No significativo |
| p    | Provisional |
| r    | Revisado |
| s    | Estimación Eurostat |
| u    | Baja fiabilidad |
| z    | No aplicable |
| @C   | Confidencial |

---

## Estructura de salida

El CSV resultante mantiene el formato wide original de Eurostat:

| freq | geo | unit | 2015 | 2016 | 2017 | ... |
|------|-----|------|------|------|------|-----|
| A    | ES  | PC   | 12.3 | 11.8 | 11.1 | ... |

---

## Fuente de datos

Los datos provienen del portal oficial de Eurostat:
https://ec.europa.eu/eurostat/data/database
