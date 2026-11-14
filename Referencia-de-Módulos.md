---

### Página 3: `Referencia de Módulos`

```markdown
# Referencia de Módulos

| Módulo | Funciones / Clases | Responsabilidad Principal |
| :--- | :--- | :--- |
| `01_identificacion.py` | `parsear_idn(respuesta)`[cite: 6] | Extrae `fabricante`, `modelo`, `serie` y `version` desde `*IDN?`[cite: 6, 28]. Soporta 4 campos (osciloscopio) y 5 campos (multímetro)[cite: 6, 28]. |
| `02_magnitudes.py` | `a_numero(texto)`<br>`con_unidad(valor, unidad)`[cite: 7] | Convierte notación científica (`1.000000E+03`) a `float` y formatea valores con prefijos SI (`p`, `n`, `u`, `m`, `k`, `M`, `G`) en rango `[1, 1000)`[cite: 7, 28, 29]. |
| `03_comandos.py` | `es_consulta(comando)`<br>`validar(comando)`[cite: 8] | Clasifica órdenes/consultas y valida prefijos (`:`/`*`), ausencia de espacios dobles, posición única del `?` y cantidad de argumentos[cite: 8, 29]. |
| `04_configurar.py` | `comandos_de_canal(...)`[cite: 9] | Genera las 4 órdenes SCPI de configuración (`DISPlay`, `COUPling`, `PROBe`, `SCALe`) para `CH1` o `CH2`[cite: 9, 29, 30]. |
| `05_cliente.py` | `class Instrumento` (`enviar`, `preguntar`, `cerrar`)[cite: 10] | Gestiona el socket TCP (`127.0.0.1:5555`) asegurando el delimitador `\n` en cada transmisión[cite: 10, 30]. |
| `06_barrido.py` | `barrer(instrumento, canales)`[cite: 15] | Ejecuta el barrido de `FREQuency`, `PKPK` y `CYCRms` por canal, preservando el texto crudo ante errores del equipo[cite: 15, 30, 31]. |
| `07_verificacion.py` | `vrms_teorico(vpp)`<br>`coincide(medido, teorico, tol=0.02)`<br>`verificar_canal(filas, canal)`[cite: 11] | Calcula $V_{\text{RMS}} = \frac{V_{pp}}{2\sqrt{2}}$ y evalúa el error relativo dentro de una tolerancia del 2 %[cite: 11, 25, 31]. |
| `08_log.py` | `analizar_linea(linea)`<br>`leer_log(ruta)`[cite: 12] | Parsea `mediciones.log` ignorando comentarios/blancos y auditando líneas malformadas, horas imposibles o valores `NaN`[cite: 4, 32]. |
| `09_estadistica.py` | `resumen(valores)`<br>`fuera_de_rango(valores, min, max)`[cite: 13] | Calcula `n`, `minimo`, `maximo`, `promedio` y desvío estándar muestral ($\div (n-1)$, con `0.0` para $n=1$)[cite: 13, 33]. |
| `10_informe.py` | `armar_informe(...)`[cite: 1] | Integra identificación, barrido actual, series históricas limpias y verificación teórica, persistiendo el resultado en `mediciones_nuevas.log`[cite: 1, 33, 34]. |