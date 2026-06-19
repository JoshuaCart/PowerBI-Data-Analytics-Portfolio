# Portfolio de Business Intelligence - Power BI

Este repositorio contiene una colección de dashboards profesionales desarrollados en Power BI, orientados al análisis financiero, de ventas y de mercado, aplicando buenas prácticas de modelado de datos, DAX y storytelling visual.

---

## 📊 Proyectos Incluidos

### 1. Dashboard de Ventas Corporativas
* **Descripción:** Análisis de tendencias y volumen de ventas anuales.
* **Características Clave:** Clasificación por líneas de producto, análisis de participación porcentual mediante gráficos de dona y visualización de tendencias anuales con justificación analítica de periodos parciales.
* **Captura del Proyecto:**
  ![Ventas Corporativas](01_Ventas_Clasicas/Dash_Ventas_Clasicas.PNG)

### 2. Dashboard de Rendimiento Criptomonedas
* **Descripción:** Monitoreo y análisis del mercado de criptoactivos en tiempo real.
* **Origen de los Datos:** Conexión y extracción de datos en tiempo real desde una API externa (documentada localmente en un archivo `.txt`).
* **Características Clave:** KPIs de control macro (Precios máximos, volumen), visualización de dispersión para correlacionar capitalización de mercado frente a precios individuales, y tablas de variación porcentual de 24 horas con formato condicional.
* **Captura del Proyecto:**
  ![Rendimiento Criptomonedas](02_Crypto_Analytics/Dash_Crypto_Analytics.PNG)

### 3. Dashboard de Facturación Internacional y Clientes
* **Descripción:** Análisis financiero de los ingresos globales de la empresa, enfocado en el rendimiento mensual de ventas y el valor por cliente en distintos mercados internacionales.
* **Origen de los Datos:** Extracción, transformación y modelado de datos a partir de un archivo de base de datos relacional nativo (`.db`).
* **Características Clave:** Cálculo y control del Ticket Promedio global, análisis de la evolución temporal de ingresos mensuales, y evaluación del crecimiento porcentual comparado contra el mes anterior mediante medidas avanzadas.
* **Captura del Proyecto:**
  ![Facturación Internacional](03_Facturación_Internacional/Dash_Facturación_Internacional.PNG)

---

## 🛠️ Tecnologías y Entorno de Desarrollo
* **Herramienta BI:** Power BI Desktop
* **Lenguajes:** DAX (Data Analysis Expressions) para medidas calculadas y Power Query (M) para ETL.
* **Modelado:** Esquemas de estrella y relacionales (limpieza de tipos de datos de API, parseo de texto a decimal y manejo de nulos).
* **Entorno del Sistema:** Se realizó una configuración y optimización del entorno local en PC para asegurar el correcto procesamiento de consultas pesadas en memoria y el renderizado fluido de los componentes visuales avanzados de Power BI.