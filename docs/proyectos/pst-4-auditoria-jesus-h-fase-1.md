# 📋 Auditoría y Guía de Tareas — Fase I: Modelo de Negocio y Diagramas
> **Asignación:** Jesús Hernández (con apoyo de Albany Reyes)  
> **Área:** Modelo del Negocio (Sección III), Diagramas del Negocio (CUN y Actividad) y Metodología RECLAMO  
> **Proyecto:** Proyecto Socio Tecnológico IV (PST IV) — PNFI / UPTEP "JJ Montilla"  
> **Última Revisión y Verificación:** 27 de Noviembre de 2026  

---

## 📌 Estado de Avance al 27 de Noviembre de 2026

Tras la auditoría integral (texto, tablas e inspección visual de imágenes) del documento en Google Docs, se verifican los siguientes avances y hallazgos:

1. **✅ Tablas de Casos de Uso del Negocio (Cuadros N° 11 al 14): VACIADAS.**  
   Las 4 tablas están completas con actores, precondiciones, postcondiciones, cursos normales, alternos y reglas del negocio (`RN-01` a `RN-04`):
   - `CU-01: Registrar caso`
   - `CU-02: Gestionar caso`
   - `CU-03: Generar reporte`
   - `CU-04: Recibir reportes`
2. **✅ Diagrama de Casos de Uso del Negocio (CUN): IMAGEN MONTADA** *(con inconsistencia menor en etiquetas `CU-03` y `CU-04` frente a las tablas).*
3. **⚠️ Diagrama de Actividad: IMAGEN MONTADA PERO CON CONTENIDO OBSOLETO (PST III).**  
   La inspección visual confirmó que la imagen insertada describe el proceso manual anterior (*ciclo mensual de facturación* y *hojas de cálculo*) en lugar del flujo operativo 2026.
4. **✅ Metodología de Calidad RECLAMO: INCORPORADA** en la Fase II del informe.

---

## ⏳ Tareas Pendientes por Corregir (Auditoría 27/11/2026)

---

### 1. 🚨 Reemplazar la Imagen del Diagrama de Actividad (Hallazgo Visual Crítico)
* **Problema detectado en la imagen actual:** El diagrama incrustado contiene literalmente los pasos *"3. ¿Llega el fin del ciclo mensual de facturación?"*, *"5. Transcripción manual de datos hacia hojas de cálculo"*, *"6. Administración calcula horas y consumo técnico de forma manual"* y *"Fin: Facturación emitida tras consolidación manual"*.
* **Acción requerida:** Sustituir esa imagen por el Diagrama de Actividad del flujo operativo 2026 (sin hojas de cálculo ni facturación):
  - Cliente reporta en Discord ➔ Bot Dory abre hilo y exige Tópico/Tipología (`RN-01`) ➔ Consultor atiende y ejecuta `/cerrar_hilo` registrando tiempo operativo consumido (`RN-02`) ➔ Supabase (esquema `dory`) persiste caso y tiempos (`RN-03`) ➔ NexoInt despliega indicadores y reportes auditables a gerencia (`RN-04`).

---

### 2. ⚠️ Alinear el Diagrama CUN con los Cuadros 13 y 14
* **Problema detectado en la imagen actual:** En el dibujo aparecen invertidos los códigos de los dos últimos casos de uso:
  - En la imagen: `CU-03: Consultar Historial y Horas` y `CU-04: Generar Reportes Gerenciales`.
  - En las tablas de abajo: `Cuadro 13` es `CU-03: Generar reporte` y `Cuadro 14` es `CU-04: Recibir reportes`.
* **Acción requerida:** Alinear los nombres y códigos del diagrama con las plantillas de abajo para mantener coherencia 1 a 1.

---

### 3. ⚠️ Rotulado Formal de Figuras del Modelo del Negocio
Actualmente ni los 4 flujogramas del Mapa de Procesos, ni el Diagrama CUN, ni el Diagrama de Actividad cuentan con número de imagen ni pie de fuente formal:
* **4 Flujogramas del Mapa de Procesos:** Agregar `Imagen N° 3` a `Imagen N° 6` con su título y fuente `2026` *(y sustituir la mención a `dory_backend` en los flujogramas 1 y 3 por `discord_bot / API de Dory` y `Supabase esquema dory`)*.
* **Diagrama CUN:** Agregar arriba `Imagen N° 7: Diagrama de Casos de Uso del Negocio (CUN)` y abajo `Fuente: Hernández H. Jesús A. (2026).`
* **Diagrama de Actividad:** Agregar arriba `Imagen N° 8: Diagrama de Actividad del Proceso de Atención y Cierre de Casos` y abajo `Fuente: Hernández H. Jesús A. (2026).`

---

### 4. ⚠️ Ajustes de Texto, Años y Numeración en Cuadros 3, 6 y 11 al 14
* **Cuadro N° 11:** Completar el título cortado (*"Plantilla de especificación de ."*) ➔ **`Plantilla de especificación: Registrar caso (CU-01).`**
* **Actualizar fuentes `(2025)` → `(2026)`:** En Cuadros N° 3, 6, 11, 12, 13 y 14.
* **Depurar términos prohibidos/desfasados:**
  - Eliminar menciones a **facturación / contrato de servicio** en Objetivos de la Unidad, Cuadro N° 3 (*"4. Analítica y Facturación"*), Necesidad Tecnológica, Cuadro N° 6 y Cuadro N° 13 (paso 5).
  - Eliminar menciones a `Next.js` y `dory_backend` en Especificación de Procesos, Cuadro N° 3, Necesidad Tecnológica y Cuadro N° 6.
* **Corregir saltos de numeración de cuadros:** Actualmente la secuencia salta de `Cuadro N° 3` a `Cuadro N° 6` y de ahí a `Cuadro N° 11` (producto de los cuadros de Activos Fijos eliminados).
