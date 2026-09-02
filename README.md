\# Clinical Monitoring Visit Report: Auditoría y Plan CAPA



\*\*Verificación de Datos Fuente (SDV) y Gestión de Desviaciones Críticas en Oncología (Fase III)\*\*



\---



\## Resumen del Proyecto

Este repositorio presenta un reporte ejecutivo simulado de una visita de monitorización clínica (rol CRA). El documento detalla el proceso de auditoría realizado el 20 de septiembre de 2026 en el Centro Investigador 101 (Hospital Central) para el ensayo clínico ONCO-2026-NSCLC-III (Oncolumab, inmunoterapia intravenosa de Fase III). El objetivo del reporte es documentar la identificación de una desviación crítica que comprometía la seguridad del paciente y desplegar un plan de mitigación riguroso.



\## Hallazgo de la Auditoría y Brecha ALCOA+

Durante el ejercicio de Verificación de Datos Fuente (SDV), se detectó una vulneración directa de los criterios de seguridad del protocolo y una brecha en la integridad de los datos clínicos del Paciente 101-004:

\* \*\*Discrepancia eCRF vs. Fuente:\*\* El documento fuente (15/08/2026) reportaba una Neutropenia Grado 3 (850 cel/mm³), pero en el eCRF se transcribió erróneamente un valor de 1.850 cel/mm³.

\* \*\*Impacto Clínico:\*\* Esta omisión provocó la administración de la infusión intravenosa de Oncolumab, vulnerando la prohibición expresa del protocolo de dosificar con neutrófilos <1.000 cel/mm³ y exponiendo al paciente a riesgo de sepsis neutropénica. El evento fue documentado incorrectamente por el centro como "Sin EA" (Sin Eventos Adversos).



\## 🛠️ Plan de Acciones Correctivas y Preventivas (CAPA)

Para garantizar la seguridad del paciente y el cumplimiento normativo, se diseñó e implementó el siguiente Plan CAPA:



\### 1. Acciones Correctivas (Contención Inmediata)

\* Evaluación médica urgente del paciente afectado y monitorización de su control hemático.

\* Emisión de una \*Data Query\* para forzar la corrección del valor en la base de datos electrónica (eCRF) al dato real (850 cel/mm³).

\* Reporte oficial del Evento Adverso de Neutropenia en el módulo de seguridad farmacológica.



\### 2. Acciones Preventivas (Corrección Sistémica)

\* \*\*Rediseño de circuitos:\*\* Bloqueo de dispensación de Farmacia, requiriendo validación previa de la hoja de laboratorio firmada por el Investigador Principal.

\* \*\*Training Regulatorio:\*\* Re-formación obligatoria del equipo del centro en normas ICH-GCP (Buenas Prácticas Clínicas) y estándares ALCOA+ de integridad de datos.

\* \*\*Follow-up:\*\* Seguimiento de la eficacia del plan CAPA programado para la siguiente visita de monitorización (IMV) a los 30 días.



\---



> 📥 \*\*Documento Completo:\*\* Para revisar la documentación oficial del reporte, la clasificación de la desviación y las directrices de auditoría, abre el archivo \*\*`Proyecto CLINICAL MONITORING VISIT REPORT.pdf`\*\* incluido en este repositorio.

