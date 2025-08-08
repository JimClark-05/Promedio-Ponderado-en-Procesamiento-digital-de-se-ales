# Promedio-Ponderado-en-Procesamiento-digital-de-señales
Cada muestra de salida es un promedio ponderado de la muestra actual y algunas muestras pasadas, usando una lista de coeficientes (los pesos del filtro).


import numpy as np
import matplotlib.pyplot as plt

# Función promedio ponderado
def weighted_average(values, weights):
    if len(values) != len(weights):
        raise ValueError("La longitud de las listas de valores y pesos debe ser la misma.")
    if any(w < 0 for w in weights):
        raise ValueError("Los pesos no pueden ser negativos.")

    weighted_sum = sum(v * w for v, w in zip(values, weights))
    sum_of_weights = sum(weights)

    if sum_of_weights == 0:
        return 0

    return weighted_sum / sum_of_weights

# Señal de ejemplo: onda senoidal + ruido
t = np.linspace(0, 1, 100)
signal = np.sin(2 * np.pi * 5 * t) + 0.5 * np.random.randn(100)

# Coeficientes del FIR (ventana de 5 muestras, todos iguales -> promedio simple)
fir_weights = [1, 1, 1, 1, 1]

# Salida filtrada
filtered_signal = []

for i in range(len(signal)):
    # Tomar las últimas 5 muestras (o las que haya si es el inicio)
    start = max(0, i - len(fir_weights) + 1)
    window = signal[start:i+1]

    # Ajustar pesos si la ventana es más pequeña al inicio
    w = fir_weights[-len(window):]

    filtered_signal.append(weighted_average(window.tolist(), w))

filtered_signal = np.array(filtered_signal)

# Graficar
plt.figure(figsize=(10,5))
plt.plot(t, signal, label='Señal original', alpha=0.6)
plt.plot(t, filtered_signal, label='Señal filtrada (FIR)', linewidth=2)
plt.legend()
plt.title('Filtro FIR suavizador')
plt.xlabel('Tiempo (s)')
plt.ylabel('Amplitud')
plt.grid(True)
plt.show()
