### Página 5: `Guía de Defensa`

```markdown
# Guía de Defensa Oral

Resumen de conceptos arquitectónicos evaluados en la instancia de defensa individual[cite: 26, 36]:

1. **Tolerancia en mediciones reales (`07_verificacion.py`):** Nunca se utiliza igualdad exacta (`==`) entre flotantes medidos porque el hardware introduce ruido aleatorio ($\pm 0.5\%$ en `instrumento_virtual.py`). Se evalúa el error relativo $\frac{|V_{\text{med}} - V_{\text{teo}}|}{|V_{\text{teo}}|} \le 0.02$.
2. **Separación de espacios en blanco (`08_log.py`):** `linea.split()` agrupa cualquier secuencia de caracteres en blanco (espacios y tabulaciones `\t`), mientras que `linea.split(" ")` falla ante columnas tabuladas.
3. **Inyección de dependencias (`06_barrido.py`):** Pasar el objeto `instrumento` como argumento desacopla la lógica de adquisición del transporte TCP, habilitando pruebas deterministas con objetos *mock*.
4. **Desvío estándar muestral (`09_estadistica.py`):** Se utiliza denominador $n - 1$ (corrección de Bessel) y se contempla explícitamente el caso $n = 1$ retornando `0.0` para evitar `ZeroDivisionError`.