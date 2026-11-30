# 🎓 Wiki del Proyecto: ISO2-2026-GrupoC2.05-Testing-P2

Bienvenido a la wiki del repositorio correspondiente al **Problema 2: Determinación de Tipología de Becas Universitarias** de la asignatura **Ingeniería del Software II** (Curso 2026/2027) — Grupo C2.05.

---

## 🔗 Enlaces Generales
* **Repositorio Central del Grupo:** [ISO26-ISO2-3C2.05](https://github.com/oscaracena-alu/ISO26-ISO2-3C2.05)
* **Hub Central en la Wiki Principal:** [Parte Testing en Wiki Principal](https://github.com/oscaracena-alu/ISO26-ISO2-3C2.05/wiki/Parte-Testing)
* **Código Fuente (GitHub):** [ISO2-2026-GrupoC2.05-Testing-P2](https://github.com/oscaracena-alu/ISO2-2026-GrupoC2.05-Testing-P2)

---

## 👥 Responsables y Distribución de Roles

Conforme al modelo de rotación colaborativa entre problemas:

| Paso | Descripción | Rama Git / Fichero | Responsables |
| :--- | :--- | :--- | :--- |
| **Paso 1** | ✅ Implementación del programa en Maven (lógica de dominio y CLI) | Rama `develop` | **Sub-equipo 2:** Gabriel Martín García-Aranda y Miguel Ángel León Mata |
| **Paso 2** | ✅ Diseño formal de casos de prueba teóricos | `documents/ISO2-2026-GrupoC2.05-Testing-P2.pdf` | **Sub-equipo 3:** Pedro Molero Arenas, Rubén León Castellanos y Javier Prieto Jaime |
| **Paso 3** | ⏳ Implementación de tests unitarios (JUnit) y cobertura | Rama `hotfix` | **Sub-equipo 1:** Óscar Aceña Herrera y Rodrigo Juanes Díaz-Carralero |

> **Leyenda de estado:** ✅ Completado | 🟡 En progreso | ⏳ Pendiente

---

## 📄 Paso 2: Memoria Técnica de Casos de Prueba (Ejercicio Teórico)

* **Documento PDF oficial de entrega:** [`ISO2-2026-GrupoC2.05-Testing-P2.pdf`](https://github.com/oscaracena-alu/ISO2-2026-GrupoC2.05-Testing-P2/blob/develop/documents/ISO2-2026-GrupoC2.05-Testing-P2.pdf)
* **Fuentes LaTeX:** Disponibles en la carpeta [`documents/`](https://github.com/oscaracena-alu/ISO2-2026-GrupoC2.05-Testing-P2/tree/develop/documents).
* **Resumen de técnicas aplicadas:**
  * Particiones de equivalencia y análisis de valores límite (AVL).
  * Conjetura de errores (CE).
  * Análisis combinatorio y cobertura *Each-Use*.
  * Cobertura *Pairwise* (verificada mediante PICT).
  * Cobertura de decisiones y cobertura MC/DC.

---

## 🧪 Paso 3: Informe de Pruebas Unitarias y Cobertura (Prácticas de Laboratorio)

* **Rama de trabajo:** `hotfix`
* **Herramientas de testing:** JUnit 5 (Jupiter), Maven Surefire, JaCoCo.
* **Umbral exigido:** Cobertura $\ge 80\%$ en métodos críticos de negocio.

### Resumen de Ejecución de Pruebas (Surefire)
* **Total de pruebas ejecutadas:** *[Pendiente]*
* **Pruebas superadas:** *[Pendiente]*
* **Fallos / Errores:** 0

### Resultados de Cobertura de Código (JaCoCo)

| Paquete / Clase | % Instrucciones | % Ramas | % Líneas | % Métodos | Estado |
| :--- | :---: | :---: | :---: | :---: | :---: |
| *[Paquetes / Clases bajo prueba]* | *—* | *—* | *—* | *—* | ⏳ Pendiente de ejecución |
| **Total Proyecto** | **—** | **—** | **—** | **—** | ⏳ Pendiente de ejecución |

> *(Una vez finalizado el Paso 3, se adjuntará aquí captura o tabla definitiva del reporte generado en `target/site/jacoco/index.html`).*
