# 📋 Plan de Desbloqueo y Reasignación — Fase III: Implantación, Pruebas y Auditoría Informática
> **Responsable Principal:** Giovana Garrido  
> **Equipo Técnico de Apoyo:** Daniel Pérez (Pruebas Funcionales), José Zúñiga (Implantación y DevOps) y Albany Reyes (Limpieza de Formato)  
> **Área:** Detección y Corrección de Errores, Casos de Prueba 2026, Estrategias de Implantación y Auditoría Informática  
> **Proyecto:** Proyecto Socio Tecnológico IV (PST IV) — PNFI / UPTEP "JJ Montilla"  
> **Última Revisión y Verificación:** 27 de Noviembre de 2026  

---

## 🚨 Diagnóstico al 27/11/2026 y Plan de Choque para Desbloquear la Fase III

Al corte del **27 de noviembre de 2026**, la Fase III lleva **24 días sin ediciones en el Google Docs** y conserva íntegramente el texto heredado de PST III (diciembre 2025). En la auditoría detallada se confirmaron los siguientes bloqueantes críticos:

* ❌ **9 menciones a Apache Superset** distribuidas en Casos de Prueba (`RF-BOT-002`, `RF-ADM-003`), Resultados de Pruebas y Reflexión Crítica.
* ❌ **Fechas obsoletas de 2025:** `02/12/2025`, `03/12/2025` y fuente `Hernandez, J. (2025)` en Cuadro 17.
* ❌ **Códigos de requerimientos incoherentes con Fase II:** Usa `RF-BOT-001`, `RF-BOT-002` y `RF-ADM-003` en vez de `RF-01` al `RF-13`.
* ❌ **Menciones prohibidas a facturación, horas facturables y hojas de cálculo** a lo largo de pruebas, métricas y reflexión.
* ❌ **Restos de PST II ("activos"):** En Conversión de Datos (*"clientes, activos, horas de servicio"*) y en Métricas de Usabilidad (*"lista de activos o tickets"*), además de filas duplicadas por error en la tabla de métricas.
* ❌ **Numeración rota de cuadros:** Usa `Cuadro 17` y `Cuadro 18` en Fase III cuando la Fase II terminó en el `Cuadro N° 37` (deben continuar desde el `Cuadro N° 38`).
* ❌ **Ausencia total del Informe de Resultados de la Auditoría Informática** (entregable obligatorio de Trayecto IV según Esquema PNFI 2018).

Para resolver este cuello de botella de forma ágil, **la Fase III se divide entre 4 integrantes**:

```text
┌────────────────────────────────────────────────────────────────────────┐
│               DISTRIBUCIÓN DEL EQUIPO DE APOYO EN FASE III             │
├───────────────────────────────┬──────────────────────────┬─────────────┤
│ SECCIÓN TÉCNICA               │ RESPONSABLE ASIGNADO     │ ENTREGABLE  │
├───────────────────────────────┼──────────────────────────┼─────────────┤
│ 1. Casos de Prueba del        │ • Daniel Pérez           │ Cuadros de  │
│    Software (CP-01 al CP-04)  │   (Apoyo Técnico)        │ Pruebas     │
│ 2. Estrategias y Pruebas de   │ • José Zúñiga            │ Despliegue  │
│    Implantación (DevOps/Cloud)│   (Apoyo Técnico)        │ y Entorno   │
│ 3. Informe de Resultados de   │ • Giovana Garrido        │ Matriz SAST/│
│    Auditoría Informática      │   (Responsable)          │ DAST / RBAC │
│ 4. Purgado de Superset/2025 y │ • Giovana Garrido y      │ Cierre y    │
│    Renumeración de Cuadros    │   Albany Reyes           │ Reflexión   │
└───────────────────────────────┴──────────────────────────┴─────────────┘
```

---

## 👥 Tareas Detalladas por Integrante

### 👤 1. Daniel Pérez (Apoyo en Casos de Prueba del Software)
Al dominar los 13 Requerimientos Funcionales (`RF-01` a `RF-13`) y los Casos de Uso (`CUS-01` a `CUS-10`) de la Fase II, Daniel se encarga de actualizar la planificación y vaciar las fichas de casos de prueba 2026 en el Google Docs (eliminando `RF-BOT-*` y `RF-ADM-*`):
1. **CP-01 (Apertura de Caso en Discord ↔ Supabase — `RF-02`):** Ejecución de `/abrir_hilo`, validación compañía/canal y persistencia en `dory_thread`.
2. **CP-02 (Cierre y Registro de Tiempo Operativo — `RF-03`):** Comando `/cerrar_hilo` con tópico, tipología y horas/minutos consumidos, validando persistencia en `dory_thread` y `dory_changelog`.
3. **CP-03 (Consola Web NexoInt e Indicadores — `RF-01`, `RF-07`, `RF-08`):** Consulta del panel operativo de métricas, filtros y exportación en NexoInt Web (sustituyendo completamente a Superset).
4. **CP-04 (Releases con Jarvis AI y Supervisión Humana — `RF-05`, `RNF-14`):** Generación de borrador de notas de versión, revisión humana obligatoria y trazabilidad en `dory_jarvis_release_run`.

---

### 👤 2. José Zúñiga (Apoyo en Estrategias y Pruebas de Implantación)
Al haber documentado la arquitectura y los diagramas de componentes y despliegue en Fase II, José documenta la implantación técnica real de 2026 (eliminando fechas `03/12/2025`, menciones a *"activos"* y facturación):
1. **Entorno de Ejecución:** Servidor Cloud VPS con Linux, contenedores Docker con Nginx para el frontend `NexoInt` (React 19/Vite), servicio `discord_bot` en Node.js (Dory + API + Jarvis) y Supabase Cloud (PostgreSQL 16).
2. **Procedimiento de Despliegue y Datos:** Configuración de variables de entorno (`.env`), migraciones SQL del esquema `dory`, políticas RLS y capacitación de consultores/administradores.
3. **Pruebas de Implantación (UAT y Despliegue):** Verificación de conectividad HTTPS/WSS con Discord Gateway, PostgREST/Supabase Auth, API de Dory y GitHub API, además de validación de respaldos.

---

### 👤 3. Giovana Garrido (Métricas 2026, Informe de Auditoría Informática y Reflexión)
Giovana se concentra en las métricas ISO/IEC 25010 actualizadas y en el componente de auditoría exigido en Trayecto IV:
1. **Depuración de Métricas de Evaluación del Software:** Eliminar referencias a *facturación*, *hojas de cálculo*, *"activos"* y las filas duplicadas en la tabla de Usabilidad.
2. **Informe de Resultados de Auditoría Informática (Sección Obligatoria PNFI Trayecto IV):**
   - Auditoría de Autenticación y sesiones JWT (`Supabase Auth` y OAuth).
   - Control de Acceso Basado en Roles y ventanas (`RBAC` en `NexoInt`, `dory_role_permissions`) y aislamiento de datos (`RLS`).
   - Gestión de tokens personales e integración con alcances y revocación (`dory_api_token`).
   - Análisis de Vulnerabilidades (SAST contra inyecciones/secretos expuestos y DAST sobre endpoints).
   - Trazabilidad y auditoría inmutable en `dory_changelog`.
3. **Actualizar la Reflexión Crítica de Fase III:** Eliminar fechas `2025`, menciones a Apache Superset y facturación; concluir con los hallazgos reales de pruebas y auditoría informática.

---

### 👤 4. Albany Reyes (Apoyo en Limpieza y Renumeración)
1. Verificar que no quede ninguna referencia residual a **Apache Superset**, **facturación**, **hojas de cálculo** ni fechas **2025** en toda la Fase III.
2. Renumerar los cuadros de Fase III de forma consecutiva a partir del **`Cuadro N° 38`** (continuando después del `Cuadro N° 37` de la Fase II).
