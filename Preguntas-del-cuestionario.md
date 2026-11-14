# Preguntas del cuestionario

Guía de preparación y defensa técnica basada en los puntos clave de evaluación del **Trabajo Final Integrador**. Justificando la arquitectura y los casos de prueba de cualquiera de los diez módulos.

---

### 1. ¿Por qué en el ejercicio 7 no se puede usar `==` para comparar una medición?
Porque un instrumento real —al igual que `instrumento_virtual.py`, que introduce un ruido aleatorio de ±0,5 % en cada lectura— nunca devuelve exactamente el mismo valor numérico dos veces. En lugar de igualdad exacta entre flotantes, se compara la medición contra el valor teórico mediante una banda de **tolerancia relativa del 2 %** (`0.02`):

$$\text{error} = \frac{|V_{\text{medido}} - V_{\text{teórico}}|}{|V_{\text{teórico}}|} \le 0.02$$

---

### 2. Mostrame una prueba tuya y explicame qué error estaría detectando.
* **Caso límite de redondeo en `02_magnitudes.py`:** `assert con_unidad(999.9999, "Hz") == "1 kHz"`. Detecta si el algoritmo eligió el prefijo métrico *antes* de redondear a tres decimales. Sin ese orden, devolvería `"1000 Hz"`, violando la regla de mantener el número escalado en el rango `[1, 999]`.
* **Prueba negativa de forma de onda en `07_verificacion.py`:** `assert coincide(1.0, vrms_teorico(2.0)) is False`. Detecta una función de verificación defectuosa que devuelva siempre `True`. Una señal cuadrada de $2\text{ V}_{pp}$ tiene $V_{\text{RMS}} = 1\text{ V}$ , distinto de los $707,1\text{ mV}$ correspondientes a una senoidal; por lo tanto, el comparador debe rechazarla.

---

### 3. Si borro esta línea de tu código, ¿qué prueba tuya se pone en rojo?
* **En `09_estadistica.py`:** Si se elimina la guarda `if n == 1: desvio = 0.0`, falla `assert res_unico["desvio"] == 0.0` lanzando `ZeroDivisionError` al intentar dividir por `n - 1` con una muestra unitaria.
* **En `01_identificacion.py`:** Si se elimina `if len(campos) < 4: return None`, falla `assert parsear_idn("OWON, ADS3202,254") is None` lanzando `IndexError` al intentar acceder al cuarto elemento (`campos[3]`).

---

### 4. ¿Qué hace `split()` sin argumentos que no hace `split(" ")`?
* `linea.split()` sin argumentos separa la cadena por **cualquier secuencia de caracteres en blanco** (espacios simples, múltiples espacios consecutivos y tabulaciones `\t`). Esto permite rescatar la medición válida separada por tabulaciones en `mediciones.log` (línea 106).
* `linea.split(" ")` corta exclusivamente por el carácter espacio literal, por lo que dejaría toda la línea tabulada como un único elemento (`len(campos) == 1`) y la descartaría erróneamente como malformada.

---

### 5. ¿Por qué `barrer` recibe el instrumento por parámetro en vez de crearlo adentro?
Por **inyección de dependencias**. Al recibir el objeto `instrumento` como parámetro, la función `barrer(instrumento, canales)` queda desacoplada del transporte de red:
* En **ejecución real** (`10_informe.py`), recibe una instancia de `Instrumento` conectada por TCP al osciloscopio virtual.
* En **pruebas unitarias** (`06_barrido.py`), recibe un objeto simulado (*mock*, `InstrumentoDeMentira`) que implementa `.preguntar()` en memoria, permitiendo verificar las 6 mediciones y el manejo de errores sin abrir sockets ni depender de lecturas con ruido.

---

### 6. Esta parte la escribió un modelo. ¿Cómo comprobaste que estaba bien?
Mediante el proceso documentado en la cuarta columna (*"Cómo lo verificaste"*) de `bitacora-ia.md`, diseñando casos de prueba específicos que obligan al código a fallar si la lógica es incorrecta:
* Se comprobó el filtrado de valores no finitos (`NaN`) frente a la línea 65 de `mediciones.log` para evitar promedios corruptos.
* Se verificó el caso límite `n = 1` en `09_estadistica.py` para prevenir divisiones por cero.
* Se implementó una prueba de integración cruzada en `04_configurar.py` pasando las cuatro órdenes generadas directamente por la función `validar()` de `03_comandos.py`.