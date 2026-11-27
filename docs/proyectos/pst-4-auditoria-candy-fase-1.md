# 📋 Auditoría y Guía de Correcciones — Fase I: Diagnóstico Situacional y Viabilidad
> **Asignación:** Candy Gutiérrez  
> **Área:** Diagnóstico Situacional, Estudio de Factibilidad, Matriz FODA, Tabla de Jerarquización y Árbol del Problema  
> **Proyecto:** Proyecto Socio Tecnológico IV (PST IV) — PNFI / UPTEP "JJ Montilla"  
> **Última Revisión y Verificación:** 27 de Noviembre de 2026  

---

## 📌 Estado de Avance al 27 de Noviembre de 2026

Tras la auditoría integral (texto, tablas e inspección visual de imágenes) del documento en Google Docs, se confirman **4 logros clave ya completados y aprobados**:

1. **✅ Matriz FODA (`Cuadro N° 15`): APROBADA (10/10).** Alineada al 100% a PST IV (Discord ↔ NexoInt ↔ Supabase, supervisión humana de IA en Jarvis, delimitación honesta de componentes en desarrollo).
2. **✅ Problema N° 2 (`Cuadro N° 16`): APROBADO.** Corregido a *"Dificultad para auditar y consolidar los tiempos operativos invertidos por el personal técnico en la atención de casos"*.
3. **✅ Imagen del Árbol del Problema: ACTUALIZADA A 2026 (Verificada Visualmente).** Ya refleja el problema central de *"Fragmentación en el seguimiento administrativo y carencia de una consola web centralizada"*, sin menciones a Excel ni procesos "sin tecnología".
4. **✅ Reflexión Crítica de la Fase I: APROBADA.** Redacción formal de Trayecto IV diferenciando correctamente Dory, Jarvis y NexoInt.

---

## ⏳ Pendientes Menores de Limpieza (Auditoría 27/11/2026)

Solo restan **3 ajustes puntuales** en texto y numeración para cerrar esta sección al 100% sin contradicciones con la Fase II:

---

### 1. ⚠️ Estudio de Factibilidad (Económica y Técnica)
* **En Factibilidad Económica:** Todavía persiste la frase *"contabilidad automatizada de las horas de servicio. Esto asegura una auditoría financiera impecable y elimina por completo las pérdidas de ingresos ocasionadas por horas de soporte técnico prestado que anteriormente quedaban sin registrar o facturar, impactando de manera directa y favorable en la liquidez y el control financiero de la empresa"*.
  - 👉 **Ajuste:** Reemplazar por enfoque de **trazabilidad y auditoría operativa del tiempo técnico consumido**, eliminando *auditoría financiera*, *facturar*, *pérdidas de ingresos* y *liquidez*.
  - También reemplazar `Next.js` por `React 19 + Vite`.
* **En Factibilidad Técnica (e introducción de Factibilidad):**
  - Eliminar referencias a `Next.js`, `dory_backend` y `react-pst-iv`.
  - Eliminar la afirmación de conexión directa con el núcleo de `ADempiere` (el esquema `dory` en Supabase da soporte a clientes ERP, pero no se acopla directamente al núcleo de ADempiere).
  - Aclarar que el Portal de Visibilidad del Cliente (`RF-12`) se encuentra **en desarrollo**, coherente con la Fase II.

---

### 2. ⚠️ Párrafos Narrativos del Problema y Cuadro N° 16
* **En Párrafos Narrativos de Formulación del Problema:**
  - Eliminar la frase heredada de PST III sobre *"proceso manual de transcripción hacia hojas de cálculo... para proceder con la facturación formal"* y *"ausencia de una trazabilidad operativa y financiera"*.
  - Corregir el anglicismo colado: *"tiempo crucial y **highly** costoso"* ➔ *"altamente costoso"*.
  - Sustituir `Next.js` y `dory_backend` por la arquitectura real (`NexoInt Web` en React 19/Vite, `discord_bot` y `Supabase Cloud`).
* **En Tabla de Jerarquización (`Cuadro N° 16`):**
  - En el párrafo introductorio, cambiar *"derivados de la gestión de servicios **manual**"* por *"derivados de la fragmentación operativa del seguimiento"*.
  - En el **Problema N° 5**, eliminar la frase *"falta de sincronización entre las solicitudes de los clientes y el núcleo del ERP (ADempiere)"* y enfocarla en la dispersión entre canales de Discord, trazabilidad técnica y consola administrativa.

---

### 3. ⚠️ Renumeración de la Imagen del Árbol del Problema
* Actualmente figura rotulada como **`Imagen N° 20: Árbol del Problema`** dentro de la Fase I, lo que colisiona con la **`Imagen N° 20: Diagrama de Componentes`** de la Fase II.
* 👉 **Ajuste:** Cambiar al correlativo que le corresponda en Fase I (`Imagen N° 9`, inmediatamente después del Diagrama de Actividad y antes de la `Imagen N° 10` de Daniel Pérez en Fase II).
