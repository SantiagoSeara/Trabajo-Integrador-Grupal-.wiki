# Preguntas del cuestionario

Guía de preparación y defensa técnica basada en los puntos clave de evaluación del **Trabajo Final Integrador**. Dado que la defensa es individual, ambos integrantes deben poder justificar la arquitectura y los casos de prueba de cualquiera de los diez módulos.

---

### 1. ¿Por qué en el ejercicio 7 no se puede usar `==` para comparar una medición?
Porque un instrumento real —al igual que `instrumento_virtual.py`, que introduce un ruido aleatorio de $\pm 0,5\%$ en cada lectura— nunca devuelve exactamente el mismo valor numérico dos veces. En lugar de igualdad exacta entre flotantes, se compara la medición contra el valor teórico mediante una banda de **tolerancia relativa del 2 %** (`0.02`):

$$\text{error} = \frac{\vert{}V_{\text{medido}} - V_{\text{teórico}}\vert{}}{\vert{}V_{\text{teórico}}\vert{}} \le 0.02$$

---

### 2. Mostrame una prueba tuya y explicame qué error estaría detectando.
* **Caso límite de redondeo en `02_magnitudes.py`:**
  ```python
  assert con_unidad(999.9999, "Hz") == "1 kHz"