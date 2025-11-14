# **Ejercicio**: Configurar entorno completo de análisis de datos
Ejercicio práctico para aplicar los conceptos aprendidos.

| Autor            | Fecha        | Día |
|------------------|--------------|----------|
| **Carlos Vásquez** |14 Noviembre 2025 | 1|
## Instalar Python y crear entorno virtual:

```bash
# Verificar instalación existente
python --version

# Crear entorno virtual
python -m venv analisis_datos_env

# Activar entorno
analisis_datos_env\Scripts\activate

```

## Instalar bibliotecas esenciales:
```bash
# Instalar NumPy primero (base de todo)
pip install numpy

# Instalar Pandas
pip install pandas

# Instalar Matplotlib para visualización
pip install matplotlib

# Instalar Jupyter para notebooks
pip install jupyter

```
## Respaldar en requeriments.txt

```sh
pip freeze > requeriments.txt 
```

## Verificar instalación:

```sh
# Verificar versiones en Cmd
python -c "import numpy as np, pandas as pd, matplotlib as mpl; print(\"NumPy:\", np.__version__); print(\"Pandas:\", pd.__version__); print(\"Matplotlib:\", mpl.__version__)"

# Probar Jupyter
jupyter --version
```

## Primer script de prueba:

```sh
# Crear archivo test_analisis.py
import numpy as np
import pandas as pd
import matplotlib.pyplot as plt

# Crear datos de ejemplo
datos = {'x': np.random.randn(100), 'y': np.random.randn(100)}
df = pd.DataFrame(datos)

# Análisis básico
print("Estadísticas básicas:")
print(df.describe())

# Gráfico simple
plt.scatter(df['x'], df['y'])
plt.title('Primer gráfico con Python')
plt.savefig('primer_grafico.png')
print("Gráfico guardado como primer_grafico.png")
```
## Ejecutar y verificar:

```sh
python test_analisis.py
```

## Verificación: Confirma que todas las bibliotecas se instalaron correctamente, el script se ejecutó sin errores, y se generó el archivo de imagen.

![Primer Gráfico](primer_grafico.png)

## Si lo vas a utilizar y vez que no tienes el entorno analisis_datos_env, puedes instalar las dependencias desde el respaldo   

```sh
pip install -r requirements.txt
```

## Evidencia de Quiz
![Evidencia Quiz](img/evidencia.png)


