import pandas as pd
import matplotlib.pyplot as plt

# Crear dataset
data = {"Temperatura": [20, 22, 25, 27, 30, 32, 35],
        "Ventas": [50, 60, 80, 90, 120, 130, 150]}
df = pd.DataFrame(data)

# Análisis simple
print("Promedio de ventas:", df["Ventas"].mean())
print("Máximo de ventas:", df["Ventas"].max())
print("Mínimo de ventas:", df["Ventas"].min())

# Gráfico
plt.plot(df["Temperatura"], df["Ventas"], marker='o')
plt.xlabel("Temperatura (°C)")
plt.ylabel("Ventas")
plt.title("Ventas vs Temperatura")
plt.show()
