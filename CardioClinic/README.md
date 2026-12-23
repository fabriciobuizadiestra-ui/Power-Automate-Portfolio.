# CardioClinic — Piloto de automatización de resultados ocupacionales

**Tipo:** Proyecto académico de Arquitectura Empresarial, UPC, noviembre de 2026.  
**Estado:** Piloto probado con documentos ficticios; sin despliegue productivo.

## Problema y objetivo

Modelar y probar un proceso interno que reciba documentos, identifique expedientes incompletos, solicite revisión humana, convierta documentos aprobados a PDF, archive el resultado y envíe una notificación de cierre, preservando trazabilidad.

## Herramientas

Microsoft Power Automate (flujo en la nube), SharePoint, Outlook, OneDrive y Teams.

## Funcionamiento del piloto

1. Se ingresa un documento Word ficticio en la carpeta de entrada de SharePoint.
2. Se identifica la marca de completitud de la prueba.
3. Si está incompleto, se envía un aviso por Outlook y se omite la aprobación.
4. Si está completo, el revisor decide aprobar o devolver mediante el circuito de aprobación en Outlook/Power Automate.
5. Si se devuelve, se comunica la observación; no se genera el PDF.
6. Si se aprueba, se usa OneDrive para convertir el Word a PDF, se archiva el resultado en SharePoint y se notifica el cierre por Teams.

La validación de completitud fue simulada con nombres de archivo y documentos ficticios. El proceso **no** realiza diagnósticos ni decisiones clínicas; la revisión profesional permanece a cargo de una persona.

## Pruebas documentadas

| Caso | Escenario | Resultado observado |
| --- | --- | --- |
| CC-P01 | Expediente incompleto | Aviso de faltantes en Outlook; aprobación y PDF omitidos. |
| CC-P02 | Expediente completo, aprobado | Aprobación recibida; Word convertido a PDF, archivado y notificado por Teams. |
| CC-P03 | Expediente completo, devuelto | Aviso de devolución; conversión y cierre omitidos. |

Las tres rutas aparecen verificadas en un documento académico de evidencias del **29 de noviembre de 2026**. Los tiempos registrados para esa prueba no deben extrapolarse a un sistema real.

## Arquitectura de referencia

Ver [DIAGRAMA.md](DIAGRAMA.md).

## Limitaciones

- Piloto con datos sintéticos; sin datos médicos reales.
- No se ha exportado aquí un paquete ejecutable de Power Automate.
- La integración efectiva con sistemas clínicos, las notificaciones externas y la operación productiva requerirían permisos, protocolos y pruebas adicionales.
- Este portafolio sintetiza la experiencia académica sin incluir archivos internos o capturas que puedan revelar información privada.
