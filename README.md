<div align="center">

# 🌍 Revisión Sistemática de Literatura (RSL): Impacto Ambiental del *Fast Fashion*

**Síntesis basada en evidencia científica sobre residuos textiles, emisiones de GEI, huella hídrica y estrategias de mitigación en la industria de la moda global.**

![Estado](https://img.shields.io/badge/Estado-Completado-2ea44f?style=for-the-badge)
![Metodología](https://img.shields.io/badge/Metodología-RSL%20%7C%20PICOC-0969da?style=for-the-badge)
![Estudios Analizados](https://img.shields.io/badge/Cribado-529%20→%205%20Artículos-8250df?style=for-the-badge)
![Institución](https://img.shields.io/badge/UV-Ciencia%20de%20Datos-1f6feb?style=for-the-badge)
![Fecha](https://img.shields.io/badge/Fecha-Septiembre%202026-informational?style=for-the-badge)

</div>

---

## 📌 Descripción del Proyecto

El *fast fashion* opera bajo ciclos acelerados de producción y consumo a bajo costo que generan una fuerte presión ambiental. Este proyecto presenta una **Revisión Sistemática de Literatura (RSL)** diseñada bajo el marco metodológico **PICOC**, con el objetivo de recopilar, filtrar y sintetizar evidencia científica arbitrada (*peer-reviewed*) publicada entre **2015 y 2026** en **Scopus**, **SciELO** y **MDPI**.

### ❓ Pregunta de Investigación

> **¿Cuáles son los principales impactos ambientales derivados de la producción y consumo de prendas de *fast fashion*?**

---

## 🧪 Metodología

### Marco PICOC

| Elemento | Significado | Aplicación en esta investigación |
| :--- | :--- | :--- |
| **P** — Población | Sujetos o fenómeno de estudio | Industria del *fast fashion* y sus consumidores. |
| **I** — Intervención | Enfoque o técnica evaluada | Análisis estadístico descriptivo y comparativo de los datos ambientales reportados en la literatura. |
| **C** — Comparación | Variables de contraste | *Fast fashion* frente a moda sostenible y producción textil convencional. |
| **O** — Resultados (*Outcomes*) | Hallazgos de interés | Impactos ambientales identificados: residuos, contaminación, consumo de agua y emisiones. |
| **C** — Contexto | Delimitación del entorno | Industria de la moda y sector textil a nivel global. |

### Cadena de Búsqueda

Se aplicó una cadena estandarizada en **Scopus**, **SciELO** y **MDPI**:

```text
("systematic review" OR "literature review")
AND ("environmental impact" OR pollution OR waste OR "water consumption")
AND ("fast fashion")
AND ("textile industry" OR clothing OR fashion)
```

### Criterios de Selección

| ✅ Criterios de Inclusión | ❌ Criterios de Exclusión |
| :--- | :--- |
| Artículos científicos sobre *fast fashion* e impacto ambiental. | Estudios no relacionados directamente con *fast fashion*. |
| Publicaciones en español o inglés. | Artículos que no analicen impactos ambientales. |
| Estudios publicados entre **2015 y 2026**. | Documentos duplicados. |
| Artículos arbitrados (*peer-reviewed*) con texto completo disponible. | Estudios sin acceso a texto completo. |

---

## 🔍 Proceso de Cribado y Selección

### Resultados por Base de Datos

| Filtro aplicado | Scopus | SciELO | MDPI | Total restante | Excluidos |
| :--- | :---: | :---: | :---: | :---: | :---: |
| **1. Búsqueda inicial** | 457 | 36 | 36 | **529** | — |
| **2. Año de publicación (2015–2026)** | 436 | 29 | 36 | **501** | 28 |
| **3. Idioma (español / inglés)** | 329 | 25 | 15 | **369** | 132 |
| **4. Texto completo disponible** | 267 | 4 | 9 | **280** | 89 |
| **5. Pertinencia directa (título y resumen)** | **3** | **0** | **2** | **5** | 275 |

### Flujo de Selección

```mermaid
flowchart TD
    A["Registros identificados (n = 529)<br/>Scopus: 457 | SciELO: 36 | MDPI: 36"] --> B["Filtro de año: 2015–2026<br/>Restantes: n = 501"]
    A -.->|"Excluidos: n = 28"| X1["Fuera del rango temporal"]
    B --> C["Filtro de idioma: Español / Inglés<br/>Restantes: n = 369"]
    B -.->|"Excluidos: n = 132"| X2["Otro idioma"]
    C --> D["Texto completo disponible<br/>Restantes: n = 280"]
    C -.->|"Excluidos: n = 89"| X3["Solo resumen disponible"]
    D --> E["Revisión manual de pertinencia<br/>(Título y resumen)"]
    D -.->|"Excluidos: n = 275"| X4["Sin medición directa del tema"]
    E --> F["✅ Artículos incluidos en la síntesis final<br/>n = 5 (Scopus: 3 | MDPI: 2 | SciELO: 0)"]
```

---

## 📊 Síntesis de Estudios Incluidos

### Distribución por Tipo de Estudio

| Tipo de estudio | Cantidad | Porcentaje ($n=5$) |
| :--- | :---: | :---: |
| Análisis de Ciclo de Vida (ACV) cuantitativo | 2 | 40% |
| Revisión sistemática y bibliométrica | 1 | 20% |
| Estudio de caso industrial (Higg Index) | 1 | 20% |
| Revisión narrativa / descriptiva | 1 | 20% |
| **Total** | **5** | **100%** |

### Matriz de Evidencia

| Año | País | Autor(es) | Tipo de estudio | Muestra / Alcance | Métodos y herramientas | Refs. |
| :---: | :--- | :--- | :--- | :--- | :--- | :---: |
| **2026** | Canadá / China | Xu, Lyu, Chen y An | ACV cuantitativo y comparativo | Camisetas de poliéster vs. algodón (unidad: 1 prenda, 20 lavados) | SimaPro 9, ReCiPe 2016 (H), IPCC 2013 GWP100a, Monte Carlo (2,000 iteraciones), sensibilidad ±10%/±20% | 79 |
| **2026** | Sri Lanka | Dayapathirana et al. | Revisión sistemática y bibliométrica | 124 artículos en Scopus (2015–2025) de 268 iniciales | Protocolo PRISMA 2020, VOSviewer, Biblioshiny (R), co-citación y co-ocurrencia | 22 |
| **2025** | Lituania | Jučienė, Gurauskienė y Kruopienė | Estudio cuantitativo aplicado (algoritmo ACV) | 11 tipos de tejido; 251 prendas intercambiadas en plataforma digital (dic. 2024–ene. 2025) | SimaPro 9.1 / Ecoinvent v3.6–3.8, ReCiPe 2016, CED, IPCC 2013 GWP100a | 77 |
| **2025** | Bangladesh (coautoría UK y EE. UU.) | Islam et al. | Estudio de casos múltiples (mixto) | 3 fábricas textiles (LEED, no certificada y subcontratada; 46 encuestados) | Higg Index Product Environmental Module v2.0, triangulación cualitativa | 59 |
| **2022** | India | Grewal, Thennarasu y Guru | Revisión narrativa y descriptiva | Literatura secundaria global (58 millones de toneladas de ropa/año) | Análisis narrativo y cualitativo | 27 |

---

## 💡 Hallazgos Principales

### Frecuencia de Impactos Ambientales Reportados

| Categoría de impacto | Presencia en estudios | Cobertura |
| :--- | :---: | :---: |
| 🗑️ Residuos textiles | 5 / 5 | **100%** |
| 🌫️ Emisiones de Gases de Efecto Invernadero (GEI) | 5 / 5 | **100%** |
| 💧 Consumo de agua | 4 / 5 | **80%** |
| ⚡ Consumo de energía y microplásticos | 3 / 5 | **60%** |
| 🌱 Uso de suelo agrícola | 2 / 5 | **40%** *(solo estudios ACV)* |

### Interpretación y Evidencia Cuantitativa

* **Poliéster vs. Algodón:** El poliéster presenta mayores emisiones de carbono (**9.62 kg CO₂ eq**), mientras que el algodón demanda un volumen drásticamente superior de agua (**2.48 m³** frente a **0.15 m³**) *(Xu et al., 2026)*.
* **Economía circular y vida útil:** Prolongar el uso de una prenda o integrarla en esquemas de intercambio puede reducir su impacto ambiental **hasta en un 50%** *(Xu et al., 2026; Jučienė et al., 2025)*.
* **Optimización logística:** Sustituir el transporte aéreo por marítimo disminuye las emisiones entre un **30% y 60%** *(Xu et al., 2026)*.
* **Brecha en manufactura certificada:** Una fábrica con certificación ambiental **LEED** alcanza un puntaje de **73.9%** en el *Higg Index*, frente al **30.7%** registrado en una fábrica subcontratada *(Islam et al., 2025)*.
* **Tendencia y brecha científica:** Aunque las publicaciones sobre residuos del *fast fashion* crecieron aceleradamente desde **2022** *(Dayapathirana et al., 2026)*, solo **5 de 529** registros iniciales cumplieron todos los criterios, evidenciando escasez de investigación con medición ambiental directa y cuantificable.

---

## 📁 Estructura del Repositorio

```text
📦 rsl-impacto-ambiental-fast-fashion
 ┣ 📂 docs
 ┃ ┗ 📜 RSL_Fast_Fashion_Vanessa_Mendez_y_Vanessa_Rivera.pdf   # Documento completo de la RSL
 ┗ 📜 README.md                                                # Documentación principal del proyecto
```

---

## 📚 Referencias

1. **Dayapathirana, N., Siriwardhane, D., Galdolage, S., & Ranasinghe, A. (2026).** *Fast Fashion's Waste Crisis: A Systematic and Bibliometric Review of Global Evidence (2015–2025)*. Ianna Journal of Interdisciplinary Studies, 8(2), 162–176.
2. **Grewal, D., Thennarasu, P., & Guru, R. (2022).** *Explores the role of fast fashion in sustainability: stylish killer for the environment*. Journal of Textile Engineering & Fashion Technology, 8(3), 59–63.
3. **Islam, M., Shamsuzzaman, M., Hasan, H. M. R. U., & Atik, M. A. R. (2025).** *Environmental Sustainability of Fashion Product Made from Post-Consumer Waste: Impact Across the Life Cycle*. Sustainability, 17(5), 1917.
4. **Jučienė, A., Gurauskienė, I., & Kruopienė, J. (2025).** *Calculating the Environmental Impact Reduction Due to Extended Lifespan of Clothing Through Clothing Swaps*. Sustainability, 17(10), 4411.
5. **Xu, X., Lyu, L., Chen, Z., & An, C. (2026).** *From production to waste disposal: A life cycle assessment of fast fashion polyester and cotton T-shirts*. Cleaner Waste Systems, 15, 100541.

---

## 👥 Autoras y Créditos Académicos

* **Vanessa Guadalupe Méndez Lara** — *Autora*
* **Vanessa Lizeth Rivera Baez** — *Autora*
* **Asesoría académica:** Lorena López Lozada
* **Institución:** Universidad Veracruzana — Facultad de Estadística e Informática (Región Xalapa)
* **Programa:** Licenciatura en Ingeniería en Ciencia de Datos · *Metodología de la Investigación*
