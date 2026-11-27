# 📋 Auditoría y Guía de Tareas — Fase I: Modelo de Negocio y Diagramas
> **Asignación:** Jesús Hernández  
> **Área:** Modelo del Negocio (Sección III), Diagramas del Negocio (CUN y Actividad) y Metodología RECLAMO  
> **Proyecto:** Proyecto Socio Tecnológico IV (PST IV) — PNFI / UPTEP "JJ Montilla"  
> **Última Revisión y Verificación:** 27 de Noviembre de 2026  

---

## 📌 Estado de Avance al 27 de Noviembre de 2026 (Post-depuración Textual)

Tras la jornada de depuración textual del **27 de noviembre de 2026**, **todos los textos y tablas del Modelo del Negocio quedaron 100% limpios y aprobados**:

1. **✅ Objetivos de la Unidad, Especificación de Procesos (`Cuadro N° 3`), Necesidad Tecnológica y Modelo de Análisis (`Cuadro N° 6`):** Depurados sin `Next.js`, `dory_backend`, facturación ni contratos; fuentes actualizadas a `(2026)`.
2. **✅ Tablas de Casos de Uso del Negocio (`Cuadros N° 11 al 14`):** Título del Cuadro 11 completado (*Registrar caso*), paso 5 del Cuadro 13 depurado de facturación y las 4 fuentes actualizadas a `(2026)`.
3. **✅ Metodología de Calidad RECLAMO:** Incorporada en la Fase II del informe.

**Solo quedan pendientes los 3 ajustes visuales/gráficos detallados abajo:**

---

## ⏳ Pendientes Exclusivamente Visuales (Imágenes y Rótulos)

### 1. 🚨 Reemplazar la Imagen del Diagrama de Actividad (Hallazgo Visual Crítico)
* **Problema detectado en la imagen actual:** El diagrama incrustado describe el flujo manual heredado de PST III (*"3. ¿Llega el fin del ciclo mensual de facturación?"*, *"5. Transcripción manual de datos hacia hojas de cálculo"*, *"6. Administración calcula horas y consumo técnico de forma manual"* y *"Fin: Facturación emitida tras consolidación manual"*).
* **Acción requerida:** Sustituir esa imagen por el Diagrama de Actividad del flujo operativo 2026 (sin hojas de cálculo ni facturación):
  - Cliente reporta en Discord ➔ Bot Dory abre hilo y exige Tópico/Tipología (`RN-01`) ➔ Consultor atiende y ejecuta `/cerrar_hilo` registrando tiempo operativo consumido (`RN-02`) ➔ Supabase (esquema `dory`) persiste caso y tiempos (`RN-03`) ➔ NexoInt despliega indicadores y reportes auditables a gerencia (`RN-04`).

---

### 2. ⚠️ Alinear el Diagrama CUN con los Cuadros 13 y 14
* **Problema detectado en la imagen actual:** En el dibujo aparecen invertidos los códigos de los dos últimos casos de uso:
  - En la imagen: `CU-03: Consultar Historial y Horas` y `CU-04: Generar Reportes Gerenciales`.
  - En las tablas de abajo: `Cuadro 13` es `CU-03: Generar reporte` y `Cuadro 14` es `CU-04: Recibir reportes`.
* **Acción requerida:** Alinear los nombres y códigos dentro de la imagen con las plantillas de abajo.

---

### 3. ⚠️ Rotulado Formal de Figuras del Modelo del Negocio
Actualmente ni los 4 flujogramas del Mapa de Procesos, ni el Diagrama CUN, ni el Diagrama de Actividad tienen número de imagen ni pie de fuente formal:
* **4 Flujogramas del Mapa de Procesos:** Agregar `Imagen N° 3` a `Imagen N° 6` con título y fuente `2026` *(y sustituir la mención a `dory_backend` dentro de los flujogramas 1 y 3 por `discord_bot` / `Supabase esquema dory`)*.
* **Diagrama CUN:** Agregar arriba `Imagen N° 7: Diagrama de Casos de Uso del Negocio (CUN)` y abajo `Fuente: Hernández H. Jesús A. (2026).`
* **Diagrama de Actividad:** Agregar arriba `Imagen N° 8: Diagrama de Actividad del Proceso de Atención y Cierre de Casos` y abajo `Fuente: Hernández H. Jesús A. (2026).`

---

## 🚀 Siguientes Asignaciones Activas (Fases IV y V)
* **Fase IV:** Reflexión Crítica de la Fase IV.
* **Fase V:** Manual Operativo de `Dory en Discord` (parte del Manual de Usuario).
