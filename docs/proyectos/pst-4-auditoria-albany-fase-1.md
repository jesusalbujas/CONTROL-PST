# 📋 Auditoría y Guía de Tareas — Fase I: Organigrama Empresarial, Contexto y Fundamentación Legal
> **Asignación:** Albany Reyes  
> **Área:** Estructura Organizacional 2026, Descripción del Contexto, Intencionalidad, Fundamentación Legal y Limpieza de Preliminares  
> **Proyecto:** Proyecto Socio Tecnológico IV (PST IV) — PNFI / UPTEP "JJ Montilla"  
> **Última Revisión y Verificación:** 27 de Noviembre de 2026  

---

## 📌 Diagnóstico del Estado Actual en Google Docs (27/11/2026)

Tras la revisión actualizada del documento (`Proyecto Socio-tecnológico IV`), se verifica que la **Reseña Histórica, Misión, Visión y la base de Fundamentación Legal (CRBV, LOCTI, Plan 7T, Decreto 3.390)** están redactadas *(y las tablas CUN de la Sección III ya fueron completadas por Jesús Hernández)*. Sin embargo, persisten **4 pendientes críticos** que deben resolverse antes de enviar la Fase I a revisión docente:

1. **La `Imagen N° 2` (Organigrama Estructural)** sigue sin reemplazarse: mantiene la imagen de 2025 con jerarquía errónea.
2. **En Fundamentación Legal falta incorporar la Ley de Infogobierno** (no figura en el Google Doc actual).
3. **En Descripción del Contexto, Objetivos (Intencionalidad) y Fundamentación Legal** siguen presentes menciones desfasadas a `Next.js`, `dory_backend`, `facturación`, `hojas de cálculo` y el Portal de Clientes (`RF-12`) presentado como ya terminado.
4. **Apoyo en Limpieza de Preliminares y Fase III:** Purgar los restos de *Activos Fijos* en los índices y apoyar en el purgado de *Superset* en Fase III.

---

## 1. 🚨 Tarea Prioritaria 1: Corrección del Organigrama Estructural (`Imagen N° 2`)

### Problema Confirmado Visualmente (27/11/2026):
- La imagen actual en el Google Doc mantiene fecha **`Fuente: Albujas R. Jesús A (2025)`**.
- Agrupa a todo el equipo en un solo bloque denominado `"Analistas Funcionales"`, incluye allí a Jesús Albujas y subordina a Waditza Rivas debajo de Jesús Albujas y José Uzcátegui.

### Estructura Jerárquica Real de ERP Consultores y Asociados C.A. (2026):
La organización opera mediante **tres ramas departamentales independientes** que reportan a la Dirección:

1. **Nivel Directivo (Cabecera):**
   - **Carlos Parada** (Socio Director).
   - **José Botero** (Socio Director).
2. **Rama 1: Consultoría Funcional y Soporte:**
   - **Silviana** (Analista Funcional Senior).
   - De Silviana se ramifican: **Nahomy** (Analista Funcional) y **Daniel** (Analista Funcional).
3. **Rama 2: Ingeniería de Software, Arquitectura y Automatización:**
   - **Jesús Albujas** (Ingeniería de Software / Integraciones). Depende directamente de Carlos Parada. Es un área técnica independiente del área funcional.
4. **Rama 3: Gestión de Proyectos:**
   - **Waditza** (Líder de Proyectos). Depende directamente de la Dirección General.
   - De Waditza depende: **José Uzcátegui** (Analista de Proyectos).  
   *(El área de Proyectos es independiente: Waditza no depende de Jesús Albujas ni Jesús Albujas depende de Waditza).*

### Diagrama de Referencia para Graficar:

```mermaid
graph TD
    subgraph sub_Dir ["DIRECCIÓN GENERAL / SOCIOS DIRECTORES"]
        CP["Carlos Parada<br><b>Socio Director</b>"]
        JB["José Botero<br><b>Socio Director</b>"]
    end

    subgraph sub_Func ["ÁREA FUNCIONAL Y SOPORTE"]
        SIL["Silviana<br><b>Analista Funcional Senior</b>"]
        NAH["Nahomy<br><b>Analista Funcional</b>"]
        DAN["Daniel<br><b>Analista Funcional</b>"]
    end

    subgraph sub_Tec ["ÁREA DE INGENIERÍA Y ARQUITECTURA"]
        JA["Jesús Albujas<br><b>Ingeniería de Software / Integraciones</b>"]
    end

    subgraph sub_Proy ["ÁREA DE PROYECTOS"]
        WAD["Waditza<br><b>Líder de Proyectos</b>"]
        JUZ["José Uzcátegui<br><b>Analista de Proyectos</b>"]
    end

    CP --- JB
    CP --> SIL
    JB --> SIL
    SIL --> NAH
    SIL --> DAN

    CP --> JA

    CP --> WAD
    JB --> WAD
    WAD --> JUZ
```

### Formato en el Documento:
- **Título arriba de la imagen:** `Imagen N° 2: Organigrama Estructural de ERP Consultores y Asociados C.A.`
- **Fuente abajo:** `Fuente: Reyes S. Albany A. (2026).`

---

## 2. ⚠️ Tarea Prioritaria 2: Completar y Depurar la Fundamentación Legal

1. **Agregar el apartado de la Ley de Infogobierno:** En el Google Doc actual solo aparecen CRBV Art. 110, LOCTI, Plan 7T y Decreto N° 3.390. Incorporar la fundamentación bajo la **Ley de Infogobierno** (uso de estándares abiertos, soberanía tecnológica y seguridad de la información).
2. **Unificar el título del proyecto en la introducción legal:** Actualmente cita un título distinto al de la portada (*"SISTEMA WEB DE GESTIÓN DE INCIDENCIAS Y CONTROL DE HORAS DE SERVICIO..."*).
3. **Corregir menciones desfasadas dentro de Legal:**
   - En **CRBV / LOCTI / Decreto 3.390:** Reemplazar `Next.js` por `React 19 + Vite`, eliminar `dory_backend` y sustituir *"contabilidad de horas de servicio"* por *"trazabilidad y auditoría del tiempo operativo"*.
   - En **Plan 7T (T2 y T4):** Eliminar *"precisión financiera"* y *"transcripción hacia hojas de cálculo"*.

---

## 3. ⚠️ Tarea Prioritaria 3: Depurar Descripción del Contexto e Intencionalidad (Objetivos)

1. **Descripción del Contexto:** Eliminar menciones a `dory_backend` y `react-pst-iv`; actualizar la fuente de `Imagen N° 1` (Google Maps) de `(2025)` a `(2026)`.
2. **Objetivo General y Específicos (2, 5 y 6):**
   - Sustituir *"precisión en la facturación"* y *"cierres de facturación"* por *"auditoría operativa y registro formal del tiempo consumido"*.
   - Sustituir `Next.js` y `dory_backend` por la arquitectura real (`NexoInt Web` en React 19/Vite, `discord_bot` con Dory/Jarvis y `Supabase Cloud` esquema `dory`).
   - En el **Objetivo Específico 5**, aclarar que el acceso externo de compañías / Portal de Visibilidad (`RF-12`) está delimitado como módulo **en desarrollo**, en coherencia con la Fase II.
