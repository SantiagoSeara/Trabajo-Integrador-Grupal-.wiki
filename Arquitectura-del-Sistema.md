# Arquitectura del Sistema

El proyecto está estructurado en **10 módulos desacoplados** (`01_identificacion.py` a `10_informe.py`) donde cada etapa resuelve una responsabilidad única y alimenta a la siguiente[cite: 22, 26, 28].

## Flujo de Ejecución (`10_informe.py`)

```text
+-----------------------+       TCP 127.0.0.1:5555       +-------------------------+
| instrumento_virtual.py| <============================> | 05_cliente.py           |
| (ADS3202 SCPI Server) |   Comandos / Respuestas (\n)   | (Clase Instrumento)     |
+-----------------------+                                +------------+------------+
                                                                      |
                        +---------------------------------------------+
                        |
                        v
        +-------------------------------+        +-------------------------------+
        | 01_identificacion.py          |        | 06_barrido.py                 |
        | Parseo de *IDN? (4/5 campos)  |        | Lectura CH1/CH2 (6 métricas)  |
        +---------------+---------------+        +---------------+---------------+
                        |                                        |
                        |                        +---------------+---------------+
                        |                        |                               |
                        |                        v                               v
                        |        +-------------------------------+   +-----------------------+
                        |        | 07_verificacion.py            |   | 08_log.py             |
                        |        | Vrms medido vs teórico (2%)   |   | Auditoría mediciones  |
                        |        +---------------+---------------+   +-----------+-----------+
                        |                        |                               |
                        |                        |                               v
                        |                        |                   +-----------------------+
                        |                        |                   | 09_estadistica.py     |
                        |                        |                   | Media, mín, máx, s    |
                        |                        |                   +-----------+-----------+
                        |                        |                               |
                        +------------------------+-------------------------------+
                                                 |
                                                 v
                                 +-------------------------------+
                                 | 10_informe.py                 |
                                 | armar_informe() [Función Pura]|
                                 +---------------+---------------+
                                                 |
                          +----------------------+----------------------+
                          |                                             |
                          v                                             v
             +-------------------------+                   +-------------------------+
             | Salida por Consola      |                   | mediciones_nuevas.log   |
             | (Incluye 8 rechazos)    |                   | (Historial limpio UTF-8)|
             +-------------------------+                   +-------------------------+