# Validación y Estrategia de Pruebas

Cada módulo incluye un bloque `if __name__ == '__main__':` autocontenido con aserciones (`assert`) diseñadas para detectar fallos reales de borde, finalizando con `pruebas OK`.

## Casos Borde y Trampas Resueltas

* **Redondeo en cambio de escala (`02_magnitudes.py`):** Se aplicó `round(v_escalado, 3)` *antes* de verificar el límite superior `< 1000.0`, asegurando que `con_unidad(999.9999, "Hz")` devuelva `"1 kHz"` en lugar de `"1000 Hz"`.
* **Aislamiento de red mediante Mocking (`06_barrido.py`):** `barrer()` recibe el cliente por parámetro (inyección de dependencias). Esto permite testear el barrido completo y el manejo de errores (`CH3`) con la clase simulada `InstrumentoDeMentira` sin abrir sockets TCP.
* **Prueba negativa de forma de onda (`07_verificacion.py`):** Para comprobar que `coincide()` no aprueba cualquier señal, se inyecta una onda cuadrada de $V_{pp} = 2\text{ V}$ y $V_{\text{RMS}} = 1\text{ V}$ contra el modelo senoidal ($707.1\text{ mV}$), exigiendo resultado `False`.
* **Sanitización de `mediciones.log` (`08_log.py`):**
  * Se emplea `linea.split()` sin argumentos para conservar mediciones válidas separadas por tabulaciones (`\t`).
  * Se filtran explicitamente valores `NaN` e infinitos mediante `math.isnan()` / `math.isinf()`, evitando que contaminen los promedios en `09_estadistica.py`.

## Ejecución de la Suite Completa

```bash
# 1. Módulos independientes (sin red)
python3 01_identificacion.py
python3 02_magnitudes.py
python3 03_comandos.py
python3 04_configurar.py
python3 06_barrido.py
python3 07_verificacion.py
python3 08_log.py
python3 09_estadistica.py

# 2. Módulos conectados (requieren instrumento_virtual.py activo en otra terminal)
python3 05_cliente.py
python3 10_informe.py

# 3. Comprobación de funcionamiento (Guarda las mediciones arrojadas por python3 10_informe.py)
Mediciones_nuevas.log