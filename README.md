<a id="top"></a>

<div align="center">

<img src="assets/hero.svg" width="100%" alt="María González — Bioinformática, Data Analytics y Aviación"/>

<p align="center">
<a href="mailto:mgonzalezbenm@gmail.com"><img src="https://img.shields.io/badge/Email-mgonzalezbenm%40gmail.com-0D9488?style=for-the-badge&logo=gmail&logoColor=white" alt="Email"/></a>
<a href="https://www.linkedin.com/in/mar%C3%ADa-gonz%C3%A1lez-ben/"><img src="https://img.shields.io/badge/LinkedIn-Conectar-0A66C2?style=for-the-badge&logo=linkedin&logoColor=white" alt="LinkedIn"/></a>
<a href="#proyecto-estrella"><img src="https://img.shields.io/badge/Proyecto%20estrella-✈️%20Vuelos%20%26%20Clima-F59E0B?style=for-the-badge" alt="Proyecto estrella"/></a>
</p>

<p align="center">
<a href="#sobre-mi"><img src="https://img.shields.io/badge/01-Sobre%20m%C3%AD-0D9488?style=flat-square&labelColor=0B2535" alt="Sobre mí"/></a>
<a href="#proyecto-estrella"><img src="https://img.shields.io/badge/02-Proyecto%20estrella-0D9488?style=flat-square&labelColor=0B2535" alt="Proyecto estrella"/></a>
<a href="#mas-proyectos"><img src="https://img.shields.io/badge/03-M%C3%A1s%20proyectos-0D9488?style=flat-square&labelColor=0B2535" alt="Más proyectos"/></a>
<a href="#toolkit"><img src="https://img.shields.io/badge/04-Toolkit-0D9488?style=flat-square&labelColor=0B2535" alt="Toolkit"/></a>
<a href="#trayectoria"><img src="https://img.shields.io/badge/05-Trayectoria-0D9488?style=flat-square&labelColor=0B2535" alt="Trayectoria"/></a>
<a href="#contacto"><img src="https://img.shields.io/badge/06-Contacto-0D9488?style=flat-square&labelColor=0B2535" alt="Contacto"/></a>
</p>

</div>

<a id="sobre-mi"></a>

## 🧬 Sobre mí

Soy **bioquímica y bioinformática** y trabajo como **analista de datos**. Vengo del laboratorio, así que trato los datos como una muestra: **se audita, se documenta cada decisión y no se afirma nada que la estadística no sostenga.**

<img src="assets/stats.svg" width="100%" alt="Cifras clave: 1.138.858 registros, 49 variables, 35 aeropuertos, ~50 expedientes de I+D+i, 64 consultas SQL y 41 katas"/>

### Así trabajo

<img src="assets/method.svg" width="100%" alt="Audito, documento, contrasto"/>

### En qué ando

- 🔬 Investigación biomédica y **molecular docking** (Universidad de Navarra)
- 📊 Limpieza, EDA, inferencia estadística y dashboards en **Power BI**
- 💼 Análisis técnico y económico de proyectos de **I+D+i** (Mecides)
- 🤖 Máster en Data Analytics con **especialización en desarrollo de IA**
- ✈️ Me interesa especialmente la **aviación y la gestión del tráfico aéreo**: datos operativos, meteorología y puntualidad

---

<a id="proyecto-estrella"></a>

## ✈️ Proyecto estrella: ¿cuánto pesa el clima en un retraso?

**[`vuelos-clima-eda`](https://github.com/mgonzalezbenm/vuelos-clima-eda)** — Un trimestre completo (ene–mar 2025) de vuelos domésticos de EE. UU. (BTS) cruzado con el clima diario en cada aeropuerto de origen (`meteostat`), para responder una pregunta que le importa a cualquier aerolínea o aeropuerto.

<div align="center">
<img src="assets/results.svg" width="100%" alt="Puntualidad por franja horaria, clima adverso y nieve"/>
</div>

**Lectura conjunta:** el clima, y sobre todo la nieve, es real y medible, pero **la franja horaria pesa más que el clima** y ningún factor aislado explica gran parte del problema. Es lo esperable en un sistema interconectado donde un retraso se propaga entre vuelos, aeronaves y tripulaciones.

**Panorama general:** puntualidad global del **79,8 %**, mediana de retraso de **−7 min** (los vuelos suelen llegar algo antes de lo previsto), **1,74 %** cancelados y **0,25 %** desviados. Por aerolínea va de **69,8 % (OH)** a **83,7 % (HA)**.

`Python` `pandas` `NumPy` `SciPy` `statsmodels` `meteostat` `Power BI`

<a href="https://github.com/mgonzalezbenm/vuelos-clima-eda"><img src="https://img.shields.io/badge/Ver%20repositorio-vuelos--clima--eda-161B22?style=for-the-badge&logo=github" alt="Ver repositorio"/></a>
<a href="https://github.com/mgonzalezbenm/vuelos-clima-eda/blob/main/reports/Informe_final_vuelos_clima.pdf"><img src="https://img.shields.io/badge/Informe%20completo-PDF-F59E0B?style=for-the-badge" alt="Informe completo en PDF"/></a>

<details>
<summary><b>📊 Dashboard en Power BI</b></summary>

<br/>

- KPIs generales: % puntualidad, % cancelados, % desviados, total de vuelos y retraso medio.
- Mapa de los 35 aeropuertos de origen, con el volumen de tráfico como tamaño de burbuja.
- Evolución trimestral con *drill-down* de mes a día: volumen y puntualidad caen juntos en febrero (el mes con más nieve) y se recuperan en marzo.
- Puntualidad por franja horaria y segmentadores por aerolínea y clima adverso que filtran todos los visuales a la vez.

</details>

<details>
<summary><b>🔬 Rigor metodológico: decisiones que no se toman “por defecto”</b></summary>

<br/>

| Decisión | Qué hice y por qué |
|---|---|
| **Nulos con significado** | `TaxiOut`, `AirTime`, `ArrTime`… solo faltan en vuelos cancelados o desviados: el dato **no existe**, así que no se imputa. |
| **Umbral de retraso** | El BTS solo informa de las causas cuando `ArrDelay ≥ 15`: lo comprobé empíricamente antes de fijar ese umbral. |
| **Outliers reales** | Retrasos de hasta ~3.400 min no son errores: se mantienen, y se usan **medianas, percentiles y tests no paramétricos** + análisis de sensibilidad. |
| **Variable de nieve** | `snow_orig` tiene nulos **no aleatorios** (HNL, LAX, SFO…). Rellenar con 0 sería inventar: construí una proxy `nieve_aprox`. |
| **Integridad del cruce** | `merge` m:1 validado con `_merge`, sin pérdida ni duplicación de filas. |
| **Tamaño de efecto** | Con >1 M de filas todo sale significativo: reporto **r y ε²** y corrijo con FDR. |

</details>

<details>
<summary><b>📈 Conclusiones operativas (lo que haría una aerolínea o un aeropuerto)</b></summary>

<br/>

- ❄️ **La nieve es el factor climático que de verdad importa**; lluvia y viento, mucho menos. Conviene concentrar los recursos de contingencia (deshielo, personal, reprogramación preventiva) en aeropuertos y meses con nieve.
- 🕐 **La franja horaria pesa más que el clima**: la planificación de horarios es una palanca mayor que la meteorológica (madrugada 91,2 % de puntualidad vs. noche 74,8 %).
- 🚫 **Las cancelaciones son mucho más sensibles al clima** que el retraso (se multiplican por cuatro), lo que apunta a criterios de cancelación más conservadores con mal tiempo.
- 🧩 Un modelo predictivo debería **combinar clima + franja + aerolínea**, no mirarlos por separado.

</details>

<details>
<summary><b>🌍 ¿Y en Europa? Portabilidad a Eurocontrol / Aena</b></summary>

<br/>

El pipeline (auditoría → limpieza documentada → cruce por aeropuerto y fecha → estadística con tamaño de efecto → dashboard) **no depende del BTS**. Habría que cambiar la fuente de vuelos y adaptar el código de aeropuerto (IATA/ICAO); `meteostat` cubre también estaciones europeas, así que la parte de clima se reutilizaría casi tal cual.

**Límites que declaro:** es un análisis de **asociación, no causal**; cubre 35 aeropuertos (69,2 % del tráfico) y un solo trimestre, sin estacionalidad interanual.

</details>

---

<a id="mas-proyectos"></a>

## 🧪 Más proyectos

<table>
<tr>
<td width="33%" valign="top">

### 🚧 Próximo proyecto
Modelo predictivo de retrasos que **combine clima + franja horaria + aerolínea**, siguiendo las conclusiones de mi TFM.

`Python` `scikit-learn`

**En preparación**

</td>
<td width="33%" valign="top">

### 🎓 Predicción de rendimiento académico
Regresión lineal y logística, preprocesamiento completo y **evaluación crítica del desequilibrio de clases**.

`Python` `scikit-learn`

**[↗ prediccion-rendimiento-academico-ml](https://github.com/mgonzalezbenm/prediccion-rendimiento-academico-ml)**

</td>
<td width="33%" valign="top">

### 🏦 Marketing bancario
EDA de una campaña: limpieza, transformación, análisis descriptivo y visualización para entender el comportamiento del cliente.

`pandas` `Matplotlib` `Seaborn`

**[↗ eda-marketing-bancario](https://github.com/mgonzalezbenm/eda-marketing-bancario)**

</td>
</tr>
<tr>
<td width="33%" valign="top">

### 🗄️ Sakila · SQL
**64 consultas** sobre PostgreSQL: joins, agregaciones, subconsultas, vistas y tablas temporales, con buenas prácticas de SQL.

`SQL` `PostgreSQL`

**[↗ Sakila-SQL-Analysis](https://github.com/mgonzalezbenm/Sakila-SQL-Analysis)**

</td>
<td width="33%" valign="top">

### 🛒 Superstore
EDA de ventas minoristas: limpieza, rentabilidad, impacto del descuento y **dashboard interactivo** en Google Sheets.

`Google Sheets` `EDA`

**[↗ Superstore-analysis](https://github.com/mgonzalezbenm/Superstore-analysis)**

</td>
<td width="33%" valign="top">

### 🐍 Katas de Python
**41 katas** documentadas: tipos de datos, POO, funciones, excepciones y programación funcional, con docstrings y pruebas por ejercicio.

`Python`

**[↗ katas-python-](https://github.com/mgonzalezbenm/katas-python-)**

</td>
</tr>
</table>

---

<a id="toolkit"></a>

## 🛠️ Toolkit

<div align="center">

<img src="https://skillicons.dev/icons?i=python,r,postgres,mysql,sklearn,git,github,vscode&theme=dark" alt="Python, R, PostgreSQL, MySQL, scikit-learn, Git, GitHub, VS Code"/>

<br/><br/>

<img src="https://img.shields.io/badge/pandas-150458?style=for-the-badge&logo=pandas&logoColor=white" alt="pandas"/>
<img src="https://img.shields.io/badge/NumPy-013243?style=for-the-badge&logo=numpy&logoColor=white" alt="NumPy"/>
<img src="https://img.shields.io/badge/SciPy-8CAAE6?style=for-the-badge&logo=scipy&logoColor=white" alt="SciPy"/>
<img src="https://img.shields.io/badge/Power%20BI-F2C811?style=for-the-badge&logo=powerbi&logoColor=black" alt="Power BI"/>
<img src="https://img.shields.io/badge/Excel-217346?style=for-the-badge&logo=microsoftexcel&logoColor=white" alt="Excel"/>
<img src="https://img.shields.io/badge/RStudio-75AADB?style=for-the-badge&logo=rstudio&logoColor=white" alt="RStudio"/>
<img src="https://img.shields.io/badge/SPSS-052FAD?style=for-the-badge&logo=ibm&logoColor=white" alt="SPSS"/>

</div>

<details>
<summary><b>Métodos que aplico</b></summary>

<br/>

`Auditoría y limpieza de datos` `EDA` `Contraste de hipótesis` `Tests no paramétricos (Mann-Whitney, Kruskal-Wallis)` `Correlación de Spearman` `χ²` `Corrección FDR` `Tamaño de efecto` `Regresión lineal y logística` `Clases desbalanceadas` `Visualización` `Molecular docking`

</details>

---

<a id="trayectoria"></a>

## 🧭 Trayectoria

<div align="center">
<img src="assets/journey.svg" width="100%" alt="Trayectoria: Bioquímica, Bioinformática, Data Analytics, I+D+i y siguiente paso en IA"/>
</div>

<details>
<summary><b>Ver detalle cronológico</b></summary>

<br/>

| Periodo | Rol |
|---|---|
| 2025–2026 | **Máster en Data Analytics** · thePower Tech School (especialización en desarrollo de IA) |
| 06/2024–hoy | **Analista y consultora de proyectos de I+D+i** · Mecides |
| 04/2024–06/2024 | **Analista de datos (Trainee Program)** · Kreativstorm |
| 2022–2024 | **Interna** · Tecnología y Química Farmacéutica, Universidad de Navarra (ciclopéptidos antitumorales y molecular docking) |
| 2022–2024 | **Alumna colaboradora** · Bioquímica y Genética, Universidad de Navarra (diabetes y expresión génica) |
| 2020–2024 | **Grado en Bioquímica (Biomédica) + Diploma en Bioinformática** · Universidad de Navarra |
| 2022–2023 | **Business Fundamentals** · Harvard Business School |

</details>

**Reconocimientos:** 🏆 Premio Idea Empresarial **Agrojoven 2025** (Cabildo Insular de Tenerife) · ⭐ **Talentum Program**, entre los 100 estudiantes con más talento de la Universidad de Navarra · 🔬 Club Women for Science

---

<a id="contacto"></a>

<div align="center">

## 📬 Hablemos

### Busco un equipo donde aportar rigor científico y análisis de datos.

**Me interesa:** Data Analytics · Business Intelligence · Data Science · IA &nbsp;|&nbsp; **Sectores:** Aviación · Salud y biotecnología · Investigación

<a href="mailto:mgonzalezbenm@gmail.com"><img src="https://img.shields.io/badge/Escr%C3%ADbeme-mgonzalezbenm%40gmail.com-0D9488?style=for-the-badge&logo=gmail&logoColor=white" alt="Email"/></a>
<a href="https://www.linkedin.com/in/mar%C3%ADa-gonz%C3%A1lez-ben/"><img src="https://img.shields.io/badge/LinkedIn-Conectar-0A66C2?style=for-the-badge&logo=linkedin&logoColor=white" alt="LinkedIn"/></a>

<br/><br/>

<sub>Español · nativo &nbsp;|&nbsp; Inglés · B2 &nbsp;|&nbsp; Francés · A1</sub>

<br/><br/>

<details>
<summary><b>🇬🇧 English summary</b></summary>

<br/>

Biochemist and bioinformatician turned data analyst. I audit, document and test before I claim anything. My flagship project analyses **1.14 M US domestic flights** joined with daily weather at 35 airports: snow drops on-time performance from 80.8 % to 56.4 %, yet effect sizes stay small and time of day matters more than weather. The pipeline is portable to European data (Eurocontrol, Aena). Open to Data Analytics, BI, Data Science and AI roles — especially in aviation and healthcare.

</details>

<em>«La ciencia me da las preguntas. Los datos me ayudan a encontrar las respuestas.»</em>

<br/><br/>

<a href="#top">↑ Volver arriba</a>

</div>
