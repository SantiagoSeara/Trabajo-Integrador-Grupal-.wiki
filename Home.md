# Wiki — Banco de Mediciones Automatizado en Python

Documentación técnica y guía de arquitectura del **Trabajo Final Integrador (TFI)** de la materia **Programación** — *Tecnicatura Universitaria en Telecomunicaciones (UTN FRBA, Ciclo lectivo 2026)*.

## Equipo de Desarrollo
* **Jorge Santiago Tolaba**
* **Santiago Agustín Seara**
* **Arnaldo Paul Duran**
* **Luca Sardanelli**
* **Enrique Franco Dominguez**
---

## Navegación Rápida

* [[Arquitectura del Sistema]] — Diagrama de flujo entre módulos (`01` a `10`), protocolo SCPI y comunicación TCP.
* [[Referencia de Módulos]] — Contrato de funciones, parámetros de entrada/salida y manejo de errores de cada script.
* [[Validación y Estrategia de Pruebas]] — Diseño de tests unitarios (`assert`), uso de *mocks* y casos borde críticos.
* [[Guía de Defensa]] — Fundamentos técnicos y respuestas clave sobre el diseño del banco de mediciones.
* [[Preguntas del cuestionario]] - Existentes en el PDF otorgado por la cátedra
---

## Resumen Ejecutivo

El sistema automatiza la adquisición, validación y análisis estadístico de señales eléctricas mediante el estándar **SCPI** (*Standard Commands for Programmable Instruments*) sobre sockets TCP. Implementado íntegramente con la **biblioteca estándar de Python** (`socket`, `math`, `datetime`, `importlib`, `os`), opera sobre el simulador `instrumento_virtual.py` (osciloscopio **OWON ADS3202** y multímetro **OWON XDM1041**).