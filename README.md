# Agente OMM – Hotel El Almendro | EP3

## Descripción del proyecto

Evaluación Parcial 3 de la asignatura **Ingeniería de Soluciones con Inteligencia Artificial**, enfocada en la implementación de **observabilidad, trazabilidad, seguridad y optimización** del agente inteligente OMM para **Hotel El Almendro**.

El proyecto incorpora métricas de desempeño, análisis de registros, dashboard de monitoreo y propuestas de mejora orientadas a la calidad, escalabilidad y sostenibilidad de la solución.

---

## Arquitectura del agente

La siguiente imagen resume el flujo funcional del agente OMM, incluyendo validación de entrada, planificación, ejecución de herramientas, evaluación de evidencia, respuesta, memoria y observabilidad transversal.

![Arquitectura del Agente OMM EP3](./Diagrama%20Arquitectura%20Agente.png)

---

## Funcionalidades implementadas

- Métricas de precisión, latencia, consistencia y uso de recursos.
- Trazabilidad de ejecución mediante logs estructurados y OpenTelemetry.
- Dashboard interactivo para monitoreo del agente.
- Comparación de rendimiento entre EP2 y EP3.
- Validaciones de seguridad y privacidad.
- Gestión de caché, límites y control de llamadas a la API.
- Generación de reportes sujetos a revisión humana.

---

## Tecnologías utilizadas

- Python
- Google Colab
- Gemini API
- LangGraph
- OpenTelemetry
- SQLite
- Pandas
- Plotly

---

## Instrucciones de ejecución

1. Descargar el archivo `Evaluacion_Parcial_3_Hotel_El_Almendro_.ipynb`.
2. Abrir el notebook en **Google Colab**.
3. Obtener una API Key desde **Google AI Studio**.
4. Agregar la clave en los **Secrets de Colab** con el nombre `GOOGLE_API_KEY`.
5. Ejecutar las celdas en orden, comenzando por la instalación de dependencias.
6. Revisar los resultados generados en las secciones de métricas, trazabilidad, dashboard y exportación.
7. Exportar las evidencias desde la **sección 24** del notebook.

> Las pruebas comparativas del experimento utilizan **datos ficticios** generados en el notebook.

---

## Resultados obtenidos

- **Precisión global:** 100 %
- **Precisión documental:** 100 %
- **Errores técnicos:** 0 %
- **Consistencia operacional:** 100 %
- **Reducción de llamadas API:** de 64 a 54
- **Relevancia de fuentes:** 58,57 %

---

## Evidencia gráfica

### Gráfico 1 – Calidad, consistencia y errores

![Gráfico 1](./Grafico%201.png)

### Gráfico 2 – Métricas / dashboard de observabilidad

![Gráfico 2](./Grafico%202.png)

---

## Archivos incluidos en este repositorio

- `Evaluacion_Parcial_3_Hotel_El_Almendro_.ipynb` → notebook principal del proyecto.
- `Info Hotel El Almendro Ev3.pdf` → informe técnico de la evaluación.
- `Diagrama Arquitectura Agente.png` → diagrama de arquitectura funcional.
- `Grafico 1.png` → evidencia gráfica de resultados.
- `Grafico 2.png` → evidencia gráfica de monitoreo / dashboard.

---

## Integrantes

- **Matías Ignacio Loyola Cornejo**
- **Matías Manuel Cisternas Stuardo**

**Docente:** Michael Palomino  
**Institución:** Duoc UC  
**Sección:** 009D  
**Año:** 2026

---

## Observaciones

- El agente utiliza observabilidad para medir el comportamiento del sistema en escenarios de prueba.
- Los reportes generados por el agente deben ser considerados como **borradores sujetos a revisión humana**.
- No se deben publicar credenciales, secretos ni información sensible en el repositorio.
