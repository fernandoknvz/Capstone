# Evidencias de documentación — índice

## Presentación del proyecto

[Presentación proyecto.pptx](Presentaci%C3%B3n%20proyecto.pptx)

## Documentos vigentes

| Código | Documento |
|---|---|
| D01 | [Arquitectura de la solución (v1.2)](Consolidado%20Final/Entregables/D01_Arquitectura_de_la_Solucion_v1.2_Fase3.docx) |
| D02 | [Plan de respuesta a riesgos (v1.2)](Consolidado%20Final/Entregables/D02_Plan_de_Respuesta_a_Riesgos_v1.2_Fase3.docx) |
| D03 | [Levantamiento de requerimientos (v1.2)](Consolidado%20Final/Entregables/D03_Levantamiento_de_Requerimientos_v1.2_Fase3.docx) |
| D04 | [Estado de avance del proyecto (v1.2)](Consolidado%20Final/Entregables/D04_Estado_de_Avance_del_Proyecto_v1.2_Fase3.docx) |
| D05 | [Plan de pruebas y resultados (v1.3)](Consolidado%20Final/Entregables/D05_Plan_de_Pruebas_y_Resultados_v1.3_Fase3.docx) |
| D06 | [Guía de despliegue y operación (v1.2)](Consolidado%20Final/Entregables/D06_Guia_de_Despliegue_y_Operacion_v1.2_Fase3.docx) |
| — | [Informe académico consolidado (v1.2)](Consolidado%20Final/Entregables/Informe_Academico_Consolidado_v1.2_Fase3.docx) |

El sufijo `Fase3` de los nombres de archivo corresponde a la etapa en que se actualizaron los documentos. Documentan el desarrollo del sistema, propio de la Fase 2.

Las guías oficiales de la fase (2.4 y 2.6, esta última el informe final) están en [Evidencias Grupales](../../Evidencias%20Grupales/).

## Documentación por tema

| Tema | Dónde está |
|---|---|
| Requerimientos funcionales y no funcionales | D03 |
| Arquitectura, integraciones y orquestación | D01. Implementación en [pipeline.py](../Evidencias%20de%20sistema/Aplicacion/alloxentric-real-time-agent/src/alloxentric_real_time_agent/pipeline.py) |
| Diagramas técnicos | [03_Diseno/diagramas](Consolidado%20Final/03_Diseno/diagramas/) |
| Instalación y ejecución | [README de la aplicación](../Evidencias%20de%20sistema/Aplicacion/alloxentric-real-time-agent/README.md) y [README de la web](../Evidencias%20de%20sistema/Aplicacion/alloxentric-real-time-agent/web-demo/README.md) |
| Despliegue y operación | D06 |
| Documentación de desarrollo | [Flujo Git](../Evidencias%20de%20sistema/Aplicacion/alloxentric-real-time-agent/docs/GIT_WORKFLOW.md), [demo VOXENTRA](../Evidencias%20de%20sistema/Aplicacion/alloxentric-real-time-agent/docs/VOXENTRA_DEMO.md), [incidente de despliegue](../Evidencias%20de%20sistema/Aplicacion/alloxentric-real-time-agent/docs/incidents/DART-14-4.2-netlify-functions-packaging.md), [validaciones](../Evidencias%20de%20sistema/Aplicacion/alloxentric-real-time-agent/docs/validation/) |
| Persistencia y manejo de datos | [Base de datos y persistencia](../Evidencias%20de%20sistema/Base%20de%20datos%20y%20persistencia/PERSISTENCIA.md) y D01, sección 10.5 |

## Pruebas, latencia y evidencias de ejecución

| Evidencia | Ubicación |
|---|---|
| Registro consolidado de evidencias | [REGISTRO_CONSOLIDADO_EVIDENCIAS.md](Consolidado%20Final/07_Evidencias/REGISTRO_CONSOLIDADO_EVIDENCIAS.md) |
| Alcance y faltantes declarados | [07_Evidencias/README.md](Consolidado%20Final/07_Evidencias/README.md) |
| Certificación de pruebas (17-nov) | [CERTIFICACION_PRUEBAS_2026-11-17.md](Consolidado%20Final/07_Evidencias/CERTIFICACION_PRUEBAS_2026-11-17.md) |
| E01: métricas de latencia (30-oct) | [E01_Evidencia_Metricas_Latencia_2026-10-30.txt](E01_Evidencia_Metricas_Latencia_2026-10-30.txt) |
| Validaciones de extremo a extremo | [19-oct](Consolidado%20Final/07_Evidencias/DART-14-2.5_E2E-2026-10-19/), [31-oct](Consolidado%20Final/07_Evidencias/E2E-2026-10-31-clinica-dental/), [17-nov](Consolidado%20Final/07_Evidencias/E2E-2026-11-17-clinica-dental-deepseek/) |
| Capturas de la demostración | [Demo E2E](Consolidado%20Final/07_Evidencias/Demo_E2E_2026-11-17/) y [web](Consolidado%20Final/07_Evidencias/capturas-web-demo-2026-11-17/) |
| Reuniones con el cliente | [Reuniones_Cliente](Consolidado%20Final/07_Evidencias/Reuniones_Cliente/README.md) (ver en su README el alcance y origen de cada registro) |
| Reporte de gestión CoreStream | [CoreStream](Consolidado%20Final/07_Evidencias/CoreStream/README.md) |

## Alcance y limitaciones

- **Versión del código:** D01 a D06 y el informe consolidado describen el corte `77ff85c`. La aplicación entregada en Evidencias de sistema es la versión posterior `5e59a1d`, que agrega 8 commits (identidad VOXENTRA, siete escenarios conversacionales y ajustes visuales). Por eso las cifras de pruebas difieren: 214 de Python y 91 de la web en `77ff85c`; 231 y 94 en la integración continua de `5e59a1d`.
- **Manual de usuario:** no existe como documento independiente. El uso de la demo web se describe en la sección «Flujo de uso» de su README.
- **Comparativa de proveedores STT, TTS y LLM:** no existe como documento independiente. Hay mediciones parciales y orientativas en el README de la aplicación y en D05. No hay una comparación formal de costos ni de precisión.
- **Rutas antiguas:** algunos documentos citan `Fase 2/Evidencias Grupales/Documentacion Tecnica/Consolidado Final/`. Ese contenido está hoy en `Fase 2/Evidencias Proyecto/Evidencias de documentación/Consolidado Final/`. Los documentos de evidencia no se editaron.
- Los demás pendientes del proyecto están declarados en el informe consolidado y en el README de evidencias.
