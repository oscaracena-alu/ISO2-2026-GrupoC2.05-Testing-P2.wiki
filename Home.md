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
| **Paso 1** | ✅ Implementación del programa en Maven (lógica de dominio y CLI) | Rama `develop` | **Sub-equipo 2:** Gabriel Martín García-Aranda (`@GabrielM67`) y Miguel Ángel León Mata (`@Miguel-Angel-14`) |
| **Paso 2** | ✅ Diseño formal de casos de prueba teóricos | `documents/ISO2-2026-GrupoC2.05-Testing-P2.pdf` | **Sub-equipo 3:** Pedro Molero Arenas (`@pedro-molero`), Rubén León Castellanos (`@Ruben179`) y Javier Prieto Jaime (`@JaviP19`) |
| **Paso 3** | ✅ Implementación de tests unitarios (JUnit) y cobertura | Rama `hotfix` | **Sub-equipo 1:** Óscar Aceña Herrera (`@oscaracena-alu`) y Rodrigo Juanes Díaz-Carralero (`@Rodrigo-Juanes`) |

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
* **Total de pruebas ejecutadas:** 223 (221 en `TipologiaBecaTest` desde `casos_p2.csv` + 2 en `EstudianteTest`)
* **Pruebas superadas:** 223
* **Fallos / Errores:** 0

### Resultados de Cobertura de Código (JaCoCo)

| Paquete / Clase | % Instrucciones | % Ramas | % Líneas | % Métodos | Estado |
| :--- | :---: | :---: | :---: | :---: | :---: |
| `domain.TipologiaBeca` | 100 % (128/128) | 100 % (40/40) | 100 % (27/27) | 100 % (2/2) | ✅ |
| `domain.Estudiante` | 100 % (56/56) | — | 100 % (24/24) | 100 % (12/12) | ✅ |
| `domain.Beca` | 100 % (33/33) | — | 100 % (6/6) | 100 % (1/1) | ✅ |
| `exceptions.*` (5 clases) | 100 % (20/20) | — | 100 % (10/10) | 100 % (5/5) | ✅ |
| **Total Proyecto** | **100 % (237/237)** | **100 % (40/40)** | **100 % (67/67)** | **100 % (20/20)** | **✅ Superado ($\ge 80\%$)** |

![Informe de cobertura JaCoCo](test-coverage.png)

---

## 🤖 Uso de Inteligencia Artificial

* **Herramientas y modelos:** **Antigravity (Gemini 4 Hydrogen)** (Sub-equipo 1), **Claude** y **ChatGPT** (Sub-equipos 2 y 3). Servicios en la nube, sin cuantización local.
* **Forma de trabajo (*Man-in-the-Loop*):** Validación previa de cada tarea antes de escribir código o casos de prueba, ajuste frente a las suposiciones S1–S6, generación asistida y validación final de los 223 tests y cobertura.
* **Aplicación por fase:**
  * **Paso 1 (Implementación Maven):** Asistencia en clases de dominio y validaciones (Claude / ChatGPT).
  * **Paso 2 (Diseño teórico y LaTeX):** Apoyo en particiones, AVL, `casos_p2.csv`, verificación *pairwise*/MC/DC y memoria (Claude / ChatGPT).
  * **Paso 3 (JUnit y JaCoCo):** Asistencia en pruebas parametrizadas JUnit 5 sobre `casos_p2.csv` y análisis de cobertura JaCoCo al 100 % (Antigravity / Gemini 4 Hydrogen).
