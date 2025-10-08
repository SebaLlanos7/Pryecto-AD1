# 🏦 Data-Driven Banking Strategy  
**Análisis de rentabilidad y comportamiento de clientes bancarios mediante SQL, Python y Google Sheets**

---

## 📘 Descripción general
Este proyecto forma parte de un portafolio orientado a **consultoría estratégica y analítica de datos**, con foco en la toma de decisiones basadas en evidencia.

Utiliza un dataset bancario simulado con transacciones, clientes y sucursales para:
- Analizar patrones de comportamiento financiero.  
- Evaluar rentabilidad y eficiencia operativa.  
- Desarrollar dashboards ejecutivos con KPIs.  
- Aplicar técnicas de segmentación, pronóstico y control de calidad de datos.

---

## 🧩 Tecnologías y herramientas
- **SQL (PostgreSQL):** modelado de datos, consultas analíticas y generación de KPIs.  
- **Python:** ETL, EDA, segmentación y forecasting.  
- **Google Sheets:** visualización ejecutiva y dashboards.  
- **Git & GitHub:** control de versiones y portafolio.  
- **Docker & Makefile (Fase avanzada):** reproducibilidad completa.

---

## ⚙️ Estructura del repositorio
banking-portfolio/
├─ data/
│ ├─ raw/ # datos originales
│ ├─ interim/ # transformaciones intermedias
│ └─ curated/ # datasets finales listos para análisis
├─ sql/ # scripts SQL (DDL, KPIs, RFM)
├─ scripts/ # ETL, DQ, forecasting
├─ sheets/ # dashboards y guías
├─ docs/ # diagramas, PDFs, memos
├─ docker/ # reproducibilidad y contenedores
├─ requirements.txt # librerías Python necesarias
└─ README.md


---

## 🎯 Objetivos del proyecto
1. Construir un flujo analítico completo (SQL + Python + Sheets).  
2. Crear un dashboard de rentabilidad y eficiencia bancaria.  
3. Desarrollar módulos avanzados:
   - RFM + segmentación de clientes.  
   - Forecasting (ARIMA/Prophet).  
   - Data Quality & Alerts.  
   - Migración a BigQuery o Postgres.  

---

## 🧠 Fases de desarrollo
| Fase | Descripción | Estado |
|------|--------------|--------|
| Fase 0 | Setup del entorno, repo y dependencias | ✅ Completado |
| Fase 1 | Ingesta y modelado de datos | 🟡 En progreso |
| Fase 2 | Desafíos core (SQL, Python, Sheets) | ⏳ Próxima |
| Fase 3 | Rutas de mejora | ⏳ Próxima |
| Fase 4 | Storyline ejecutivo y dashboard final | ⏳ Próxima |

---

## 🚀 Cómo ejecutar el proyecto
1. Clonar el repositorio:
   ```bash
   git clone https://github.com/[tu_usuario]/banking-portfolio.git
   cd banking-portfolio
   
2. Crear el entorno virtual
python -m venv venv
venv\Scripts\activate   # en Windows

3. Instalar dependencias
pip install -r requirements.txt

4. Configurar variables de entorno (.env), si se utilizan.

5. Ejecutar los scripts en orden o usar make all (cuando esté disponible).

## 📊 Resultados esperados

KPIs de rentabilidad y eficiencia por sucursal.

Segmentación RFM de clientes.

Pronóstico de depósitos y balances.

Dashboard interactivo en Google Sheets.

## 🧾 Autor

Sebastian Llanos

Consultoría Estratégica & Data Analytics — Bain & Company (área minería y procesos)

📧 [sellanos@uc.cl]

🌐 [www.linkedin.com/in/sebastian-llanos-gonzalez-a7620627a]

🪄 Estado del proyecto

Este proyecto está en desarrollo y se actualiza progresivamente con nuevas fases, módulos y visualizaciones.

🧱 Licencia

Este proyecto se distribuye bajo la licencia MIT — puedes usarlo, adaptarlo y compartirlo libremente dando crédito al autor.
