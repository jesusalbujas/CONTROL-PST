# 📋 Auditoría y Guía de Tareas — Fase I: Organigrama Empresarial, Contexto y Fundamentación Legal
> **Asignación:** Albany Reyes  
> **Área:** Estructura Organizacional 2026, Descripción del Contexto, Intencionalidad y Fundamentación Legal  
> **Proyecto:** Proyecto Socio Tecnológico IV (PST IV) — PNFI / UPTEP "JJ Montilla"  
> **Última Revisión y Verificación:** 27 de Noviembre de 2026  

---

## 📌 Diagnóstico Actualizado en Google Docs (27/11/2026)

Tras la jornada de depuración textual del **27 de noviembre de 2026**, **todos los textos de esta sección quedaron 100% limpios y aprobados**:
- [x] **Reseña Histórica, Misión y Visión:** Aprobadas.
- [x] **Descripción del Contexto e Intencionalidad (Objetivo General y Específicos):** Depurados sin `Next.js`, `dory_backend` ni facturación.
- [x] **Fundamentación Legal:** Título unificado, depurado de hojas de cálculo/facturación/`Next.js`, y **Ley de Infogobierno incorporada formalmente** como punto 5.

**Solo queda 1 tarea pendiente en Fase I (exclusivamente visual):** reemplazar la imagen del Organigrama Estructural.

---

## 🚨 Único Pendiente en Fase I: Reemplazar el Organigrama Estructural (`Imagen N° 2`)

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

## 🚀 Siguientes Asignaciones Activas (Fases III y V)
* **Fase III (Apoyo):** Limpieza de texto residual de Superset/2025 y renumeración de cuadros a partir del `Cuadro N° 38`.
* **Fase V:** Manual de Normas y Procedimientos Operativos.
