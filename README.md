<a id="top"></a>

# 📊 RappiPlus: From Data to Business Decisions | De Datos a Decisiones de Negocio

![Python](https://img.shields.io/badge/Python-3.10%2B-3776AB?style=for-the-badge&logo=python&logoColor=white)
![Pandas](https://img.shields.io/badge/Pandas-Data_Cleaning-150458?style=for-the-badge&logo=pandas&logoColor=white)
![SciPy](https://img.shields.io/badge/SciPy_%26_Statsmodels-A%2FB_Testing-8CAAE6?style=for-the-badge&logo=scipy&logoColor=white)
![PostgreSQL](https://img.shields.io/badge/PostgreSQL-Funnel_%26_Cohorts-4169E1?style=for-the-badge&logo=postgresql&logoColor=white)
![Power BI](https://img.shields.io/badge/Power_BI-Constellation_Schema_%26_DAX-F2C811?style=for-the-badge&logo=powerbi&logoColor=black)
![Jupyter](https://img.shields.io/badge/Jupyter-Notebook-F37626?style=for-the-badge&logo=jupyter&logoColor=white)

**🌐 Languages / Idiomas:** [🇺🇸 English](#-english) | [🇪🇸 Español](#-español)

---

<a id="-english"></a>
## 🇺🇸 English

> **End-to-End Data Analytics & BI Capstone Project** | Data quality auditing, P&L financial modeling, SQL conversion funnel and cohort retention analysis, A/B experimentation, and executive visualization in Power BI Desktop.

### 🧭 Executive Summary (SCQA Framework)

* **Situation:** **RappiPlus** operates as a subscription service designed to increase purchase frequency and customer lifetime value across Argentina, Colombia, and Mexico, recording **24,590 valid orders**, **37,013 units sold**, and **USD 9,491,675.14 in total revenue** during H1 2025 (`2025-01-01` to `2025-06-30`).
* **Complication:** Business stakeholders lacked consolidated visibility into net profitability after direct product costs and marketing spend, faced severe raw data anomalies (`10` extreme outlier orders of `10,000`–`20,000` units that inflated average order value by over `440 %`), experienced concentrated checkout abandonment, and deployed a checkout UI redesign without conclusive statistical validation.
* **Key Question:** Is RappiPlus financially profitable, where in the user journey does the sharpest drop-off occur, and should the new checkout UI variant be rolled out to production?
* **Answer / Action:** **Yes, the business is highly profitable**, generating **USD 5,708,196.34 in gross profit** (`60.14 %` gross margin) and **USD 2,836,352.81 in net profit** (`29.88 %` net margin) after deducting **USD 2,871,843.53** in marketing spend. To maximize margins and conversion, leadership should: **(1)** immediately restructure pricing/discounts on `Laptop-Gaming-16GB` (the sole unprofitable SKU, posting **-USD 91,602.07** in gross loss), **(2)** redesign the `begin_checkout` → `add_payment_info` step (which accounts for **61.57 %** of total funnel drop-off, prioritizing `mobile`), and **(3)** **hold off on deploying** the current A/B test UI variant (`p-value = 0.4161 > 0.05`).

---

### 🎯 Objectives & Business Questions

1. **Data Reliability (`Python`):** Audit, clean, and standardize order, catalog, and marketing spend sources to establish a reliable Single Source of Truth.
2. **Profitability & Unit Economics (`Python`):** Quantify revenue, direct COGS, gross profit, marketing spend by channel, net profit, average order value (AOV), and SKU-level margins.
3. **Conversion Diagnostics (`PostgreSQL`):** Build the full user conversion funnel (`first_visit` → `purchase`) and pinpoint the critical drop-off bottleneck.
4. **Longitudinal Retention (`PostgreSQL`):** Measure weekly active retention (`W1` to `W3`) across monthly registration cohorts.
5. **Causal Impact Validation (`Python` / Inferential Statistics):** Evaluate via hypothesis testing whether the checkout UI modification drives a statistically significant lift in conversion rate.
6. **Executive Communication (`Power BI`):** Deliver an interactive two-page BI report (*Overview Ejecutivo* and *Detalle por Producto* with drill-through capabilities) integrating full P&L metrics.

---

### 🗂️ Data Architecture & Inventory

| Source / Table | Origin | Raw Rows | Clean Rows | Description & Granularity |
| :--- | :---: | :---: | :---: | :--- |
| `orders_clean.csv` | CSV (`rappiplus_orders_raw.csv`) | `25,100` | **`24,590`** | Valid transactions from `2025-01-01` to `2025-06-30` (`12` columns). |
| `catalog_clean.csv` | CSV (`rappiplus_catalog.csv`) | `7` | **`7`** | Product master table (`7` SKUs across `3` categories), unit cost, and supplier. |
| `marketing_clean.csv` | CSV (`rappiplus_marketing_spend.csv`) | `1,620` | **`1,620`** | Daily campaign spend by country and channel (`organic`, `paid_search`, `social`). |
| `events` | PostgreSQL | `120,000` | `120,000` | Browsing and checkout behavioral events across `7,796` unique users (`6` stages). |
| `users` & `user_activity` | PostgreSQL | `8,000` users | `8,000` users | Monthly registration cohorts (`2025-01` to `2025-05`) tracked at days `7`, `14`, `21`, and `28`. |
| `experiment_checkout_ui.csv` | CSV (A/B Test) | `10,000` | `10,000` | Randomized split (`4,965` control vs. `5,035` treatment) and binary conversion outcome. |

---

### ⚙️ Methodology & Technical Workflow

1. **ETL Auditing & Cleaning (`Python` · `Pandas`):**
   * Removed `100` exact duplicate order IDs, `30` records missing `nombre_producto`, `50` rows lacking numeric order details, `4` negative-quantity/refund anomalies (`order_266` to `order_269`), and `10` extreme outliers in `Laptop-Gaming-16GB` (`10,000` and `20,000` units per order vs. the normal `1`–`2` unit range).
   * Standardized string casing, date formats (`datetime`), and Spanish accents (`'Electrónica'`), and excluded `316` rows (`1.27 %`, totaling `USD 118,343.80`) with missing `pais` (`296`) or `dispositivo` (`20`) to prevent residual `'Unknown'` segments.
   * Reconstructed `100 %` of the `101` missing `canal` values in `marketing_clean.csv` by parsing `id_campaña` prefixes.
2. **Profitability & P&L Modeling (`Python`):**
   * Merged `orders_clean` with `catalog_clean` to compute `costo_total = cantidad * costo_unitario` and `profit = monto_total - costo_total`, consolidating `marketing_clean` spend to derive net profit.
3. **Funnel & Cohort Retention (`PostgreSQL` · Window Functions & CTEs):**
   * Applied `COUNT(DISTINCT id_usuario)`, `LAG()`, and `FIRST_VALUE()` on `events` for step-by-step and cumulative funnel conversion rates.
   * Built monthly cohorts via `DATE_TRUNC('month', CAST(fecha_registro AS DATE))` joined to `user_activity` for weekly retention windows (`days 1–7`, `8–14`, and `15–21`).
4. **A/B Experimentation (`SciPy` & `Statsmodels`):**
   * Executed a two-sided **two-proportion Z-test** (`proportions_ztest`) cross-checked with a **Chi-square test of independence** (`chi2_contingency`) at `alpha = 0.05`, segmented by device (`desktop` vs. `mobile`).
5. **Constellation Schema & BI Reporting (`Power BI Desktop` · `DAX`):**
   * Designed a **Constellation (Galaxy) Schema** linking both fact tables (`orders_clean` and `marketing_clean`) through shared conformed dimensions (`Dim_Fecha`, `Dim_Pais`, and `Dim_Canal`), alongside `catalog_clean` and a dedicated `_Medidas` table.
   * Implemented DAX time-intelligence and P&L measures (`Gasto Marketing`, `Profit Neto`, `Margen Neto %`, `Revenue Mes Anterior`, MoM deltas) and dynamic conditional formatting for negative-margin alerts.

---

### 📈 Key Findings & Business Insights

#### 💰 1. Financial Profitability (Consolidated P&L · H1 2025)
| Key Performance Indicator (KPI) | Value | Executive Takeaway |
| :--- | :---: | :--- |
| **Total Revenue** | **USD 9,491,675.14** | Balanced across *Hogar* (`USD 3.19 M`), *Electrónica* (`USD 3.17 M`), and *Moda* (`USD 3.13 M`). |
| **Direct Product Cost (COGS)** | **USD 3,783,478.80** | Represents `39.86 %` of net sales revenue. |
| **Gross Profit (`Gross Margin %`)** | **USD 5,708,196.34 (`60.14 %`)** | Consistent monthly margin stability, peaking in May (**USD 992.28 K**). |
| **Total Marketing Spend** | **USD 2,871,843.53** | Evenly allocated: `social` (`34.01 %`), `organic` (`33.87 %`), and `paid_search` (`32.12 %`). |
| **Net Profit (`Net Margin %`)** | **USD 2,836,352.81 (`29.88 %`)** | Led by **`paid_search`** (`USD 1.02 M` net · `32.27 %` margin) and **Colombia** (`USD 961.35 K` net · `30.36 %`). |
| **Average Ticket / Basket Size** | **USD 386.00 / `1.51` units** | Uniform unit economics across *Mexico*, *Colombia*, and *Argentina*. |

* **SKU Margin Leak (`Laptop-Gaming-16GB`):** The only unprofitable product in the catalog, posting a **gross loss of -USD 91,602.07** (`-USD 22.02/unit` across `4,160` units sold). Post-discount net realized price (`USD 258.66/unit`) falls below unit cost (`USD 280.68/unit`). Conversely, **`Vacuum-Pro-Black`** leads both unit volume (`6,203` units) and gross profit (**USD 1,499,985.06**).
* **Seasonality:** Expected February revenue contraction (**-12.65 %** MoM vs. January) followed by an immediate rebound in March (**+14.93 %** MoM).

#### 🛒 2. Conversion Funnel (`events`)
* Out of **`7,796` unique users** at `first_visit`, **`6,240` complete a purchase (`purchase`)**, yielding an **overall conversion rate of `80.04 %`** (`1,556` total drop-offs).
* **Critical Bottleneck:** Transitioning from **`begin_checkout` (`7,208` users)** to **`add_payment_info` (`6,250` users)** loses **`958` users** (`-13.29 %` step drop), representing **`61.57 %` of all funnel attrition**. Once payment info is entered, purchase completion reaches **`99.84 %`**.

#### 🔁 3. Cohort Retention (`users` & `user_activity`)
* Weighted active retention across `8,000` registered users stands at **`42.00 %` in Week 1** (`3,360` users), **`41.94 %` in Week 2** (`3,355`), and **`41.88 %` in Week 3** (`3,350`).
* Churn occurs predominantly within the first 7 days (`approx. 58 %` inactive), highlighting an early onboarding opportunity.

#### 🧪 4. Checkout UI A/B Experiment (`experiment_checkout_ui.csv`)
* **Control (`n = 4,965`):** `15.69 %` conversion (`779` purchases).
* **Treatment (`n = 5,035`):** `16.29 %` conversion (`820` purchases) → `+0.60` pp observed lift (`+3.80 %` relative).
* **Statistical Verdict:** **`z = 0.8133`**, **`p-value = 0.4161`** (`chi2 = 0.6178`, `p-value = 0.4319`). Since `p > 0.05`, we **fail to reject `H₀`**—the observed lift is not statistically significant. Moreover, **`mobile` conversion (`12.94 %`)** lags significantly behind **`desktop` (`18.38 %`)**.

---

### 🚀 Actionable Strategic Recommendations

1. **Reprice & Restructure `Laptop-Gaming-16GB` (Finance / Pricing):** Enforce a net price floor of **USD 310.00** (capping promotional discounts on this SKU) or renegotiate supplier unit cost (*Fuller, Pena and Myers*) below **USD 235.00** to restore a `>10 %` gross margin.
2. **Eliminate Payment-Step Friction (Product / UX):** Focus checkout engineering on the `begin_checkout` → `add_payment_info` transition (card autofill, one-click digital wallets, real-time field validation), prioritizing **mobile UX** where conversion trails desktop by `-5.44` pp.
3. **Iterate Before Rolling Out Checkout UI Changes (Experimentation):** **Do not deploy** the current treatment UI globally. Run a targeted follow-up A/B test focused specifically on simplifying the mobile payment form (`80 %` power, `alpha = 0.05`).
4. **Launch a First-7-Day Activation Sequence (Growth / CRM):** Trigger automated onboarding nudges and second-order incentives between days `1` and `6` post-signup to lift the `42.00 %` Week 1 retention floor.

---

### ⚠️ Limitations & Next Steps

* **Limitations:** `marketing_clean.csv` is aggregated daily by country and channel without campaign- or user-level attribution keys, preventing direct order-level CAC/ROAS joins without multi-touch attribution modeling.
* **Next Steps:** Incorporate multi-touch CAC attribution at the order level, track 90-day cohort LTV, and publish the report to **Power BI Service** with scheduled data refresh.

---

### 📁 Repository Structure & Reproducibility

```text
├── data/
│   ├── raw/
│   │   ├── rappiplus_orders_raw.csv          # Raw orders dataset (25,100 rows)
│   │   ├── rappiplus_catalog.csv             # Product catalog master (7 SKUs)
│   │   ├── rappiplus_marketing_spend.csv     # Marketing spend dataset (1,620 rows)
│   │   └── experiment_checkout_ui.csv        # A/B test experiment log (10,000 users)
│   └── clean/
│       ├── orders_clean.csv                  # Cleaned orders (24,590 rows, 0 nulls)
│       ├── catalog_clean.csv                 # Validated catalog (7 SKUs, 0 nulls)
│       └── marketing_clean.csv               # Reconstructed marketing spend (1,620 rows, 0 nulls)
├── notebooks/
│   └── S12 Estudiante_Proyecto_Final.ipynb   # Full analysis: Python (ETL, P&L, A/B) + SQL
├── powerbi/
│   └── Proyecto_final_alexander_ortiz.pbix   # 2-page interactive dashboard + Drill-through
└── README.md                                 # Bilingual executive & technical documentation
```

1. **Notebook (`Python` & `SQL`):** Clone the repository, configure environment variables (`DB_USER`, `DB_PWD`, `DB_HOST`, `DB_PORT`, `DB_NAME`) if connecting to a live PostgreSQL instance, install dependencies (`pandas`, `numpy`, `scipy`, `statsmodels`, `sqlalchemy`, `psycopg2-binary`, `seaborn`, `matplotlib`), and review `S12 Estudiante_Proyecto_Final.ipynb`.
2. **Interactive Dashboard (`Power BI`):** Open `Proyecto_final_alexander_ortiz.pbix` in **Power BI Desktop** or access the deliverables and clean datasets on [Google Drive](https://drive.google.com/drive/folders/11IkG3pWF1LYpc9_hJrFq9wa0lQCzb_YT?usp=sharing).

[⬆️ Back to top](#top)

---

<a id="-español"></a>
## 🇪🇸 Español

> **Proyecto Integrador Final de Analítica de Datos y BI** | Auditoría de calidad de datos, modelado financiero (P&L), análisis de embudo y retención en SQL, experimentación A/B y visualización ejecutiva en Power BI Desktop.

### 🧭 Resumen Ejecutivo (Marco SCQA)

* **Situación (Situation):** **RappiPlus** opera como un servicio de suscripción orientado a incrementar la frecuencia de compra y el valor generado por usuario en Argentina, Colombia y México, registrando durante el primer semestre de 2025 (`S1 2025`: `2025-01-01` al `2025-06-30`) **24.590 órdenes válidas**, **37.013 unidades vendidas** y un **ingreso total (Revenue) de USD 9.491.675,14**.
* **Complicación (Complication):** La dirección comercial carece de visibilidad consolidada sobre la rentabilidad neta real tras descontar costos directos e inversión en marketing, enfrenta registros crudos con anomalías severas (`10` pedidos atípicos con `10.000`–`20.000` unidades que distorsionaban el ticket promedio en más de `440 %`), sufre una fuga concentrada en el cierre de pago y lanzó un rediseño en la interfaz de *checkout* sin validación estadística concluyente.
* **Pregunta Clave (Question):** ¿Es financieramente rentable la operación de RappiPlus, en qué etapa exacta del recorrido se pierden los usuarios y debe desplegarse a producción la nueva interfaz de *checkout*?
* **Respuesta / Acción (Answer):** **Sí, el negocio es altamente rentable**, alcanzando una **utilidad bruta de USD 5.708.196,34** (`60,14 %` de margen bruto) y un **profit neto de USD 2.836.352,81** (`29,88 %` de margen neto) tras descontar **USD 2.871.843,53** en marketing. No obstante, se recomienda: **(1)** corregir de inmediato la política de descuentos/costos de `Laptop-Gaming-16GB` (único SKU con pérdida bruta de **-USD 91.602,07**), **(2)** rediseñar el paso `begin_checkout` → `add_payment_info` (donde se concentra el **61,57 %** de todo el abandono del funnel, con especial foco en `mobile`), y **(3)** **no desplegar** la variante actual del experimento A/B (`p-value = 0,4161 > 0,05`).

---

### 🎯 Objetivos y Preguntas de Negocio

1. **Confiabilidad del dato (`Python`):** Auditar, limpiar y estandarizar las fuentes transaccionales, de catálogo y de inversión publicitaria para construir una única fuente de verdad (*Single Source of Truth*).
2. **Rentabilidad y unidad económica (`Python`):** Evaluar ingresos, costos directos, utilidad bruta, inversión por canal de adquisición, margen neto, ticket promedio y desempeño por SKU.
3. **Diagnóstico de conversión (`PostgreSQL`):** Construir el embudo completo de compra (`first_visit` → `purchase`) y cuantificar el punto crítico de abandono (*drop-off*).
4. **Retención longitudinal (`PostgreSQL`):** Medir la permanencia semanal (`S1` a `S3`) por cohortes mensuales de registro.
5. **Validación causal (`Python` / Estadística Inferencial):** Evaluar mediante contraste de hipótesis si la nueva UI del *checkout* genera un incremento estadísticamente significativo en la tasa de conversión.
6. **Comunicación ejecutiva (`Power BI`):** Sintetizar el desempeño comercial y financiero en un tablero interactivo de dos niveles (*Overview Ejecutivo* y *Detalle por Producto* con *drill-through*) integrando las métricas completas de P&L.

---

### 🗂️ Arquitectura e Inventario de Datos

| Fuente / Tabla | Origen | Registros Crudos | Registros Limpios | Descripción y Granularidad |
| :--- | :---: | :---: | :---: | :--- |
| `orders_clean.csv` | CSV (`rappiplus_orders_raw.csv`) | `25.100` | **`24.590`** | Transacciones válidas del `2025-01-01` al `2025-06-30` (`12` variables). |
| `catalog_clean.csv` | CSV (`rappiplus_catalog.csv`) | `7` | **`7`** | Maestro de productos (`7` SKUs en `3` categorías), costo unitario y proveedor. |
| `marketing_clean.csv` | CSV (`rappiplus_marketing_spend.csv`) | `1.620` | **`1.620`** | Inversión diaria en campañas por país y canal (`organic`, `paid_search`, `social`). |
| `events` | PostgreSQL | `120.000` | `120.000` | Eventos de navegación y compra de `7.796` usuarios únicos (`6` etapas). |
| `users` & `user_activity` | PostgreSQL | `8.000` usuarios | `8.000` usuarios | Cohortes mensuales (`2025-01` a `2025-05`) y seguimiento activo días `7`, `14`, `21` y `28`. |
| `experiment_checkout_ui.csv` | CSV (A/B Test) | `10.000` | `10.000` | Asignación aleatoria (`4.965` control vs. `5.035` tratamiento) y conversión binaria. |

---

### ⚙️ Metodología y Flujo Técnico

1. **Auditoría y Depuración ETL (`Python` · `Pandas`):**
   * Se depuraron `100` órdenes duplicadas (`id_pedido`), `30` registros sin producto, `50` filas sin detalle numérico, `4` devoluciones/montos negativos (`order_266` a `order_269`) y `10` valores atípicos extremos en `Laptop-Gaming-16GB` (`10.000` y `20.000` unidades por pedido frente al rango operativo de `1`–`2` unidades).
   * Se normalizaron textos y fechas (`datetime`), se unificó `'Electrónica'` y se excluyeron `316` registros (`1,27 %`, equivalentes a `USD 118.343,80`) con nulos en `pais` (`296`) o `dispositivo` (`20`) para evitar categorías residuales sin valor analítico.
   * Se imputaron al `100 %` los `101` valores faltantes de `canal` en `marketing_clean.csv` extrayendo el prefijo estructural de `id_campaña`.
2. **Modelado de Rentabilidad y P&L (`Python`):**
   * Cruce relacional `orders_clean` × `catalog_clean` para derivar `costo_total = cantidad * costo_unitario` y `profit = monto_total - costo_total`, consolidando posteriormente el gasto de `marketing_clean` para obtener la utilidad y el margen neto.
3. **Análisis de Funnel y Cohortes (`PostgreSQL` · Window Functions & CTEs):**
   * Uso de `COUNT(DISTINCT id_usuario)`, `LAG()` y `FIRST_VALUE()` sobre `events` para calcular tasas de conversión paso a paso y acumuladas.
   * Truncamiento mensual (`DATE_TRUNC('month', CAST(fecha_registro AS DATE))`) y cruce `LEFT JOIN` contra `user_activity` para evaluar retención en ventanas semanales (`días 1–7`, `8–14` y `15–21`).
4. **Experimentación A/B (`SciPy` & `Statsmodels`):**
   * Contraste bilateral con **Prueba Z de dos proporciones** (`proportions_ztest`) y validación cruzada con **Chi-cuadrado de independencia** (`chi2_contingency`) a un nivel de significancia `alpha = 0,05`, complementado con desagregación por dispositivo (`desktop` vs. `mobile`).
5. **Modelado Constelación y Visualización (`Power BI Desktop` · `DAX`):**
   * Implementación de **esquema constelación (Galaxy Schema)** conectando ambas tablas de hechos (`orders_clean` y `marketing_clean`) mediante dimensiones conformadas compartidas (`Dim_Fecha`, `Dim_Pais` y `Dim_Canal`), junto con `catalog_clean` y la tabla dedicada `_Medidas`.
   * Desarrollo de medidas DAX de P&L e inteligencia de tiempo (`Gasto Marketing`, `Profit Neto`, `Margen Neto %`, `Revenue Mes Anterior`, variaciones MoM) y formato condicional dinámico para alertas de margen negativo.

---

### 📈 Hallazgos Clave e Insights de Negocio

#### 💰 1. Rentabilidad Financiera (P&L Consolidado · S1 2025)
| Indicador Clave (KPI) | Valor | Observación Ejecutiva |
| :--- | :---: | :--- |
| **Ingreso Total (`Total Revenue`)** | **USD 9.491.675,14** | Distribución equilibrada entre *Hogar* (`USD 3,19 M`), *Electrónica* (`USD 3,17 M`) y *Moda* (`USD 3,13 M`). |
| **Costo Total de Productos** | **USD 3.783.478,80** | Representa el `39,86 %` de los ingresos netos de venta. |
| **Utilidad Bruta (`Margen Bruto %`)** | **USD 5.708.196,34 (`60,14 %`)** | Estabilidad operativa mensual con pico de utilidad en mayo (**USD 992,28 mil**). |
| **Inversión Total en Marketing** | **USD 2.871.843,53** | Asignación balanceada: `social` (`34,01 %`), `organic` (`33,87 %`) y `paid_search` (`32,12 %`). |
| **Profit Neto (`Margen Neto %`)** | **USD 2.836.352,81 (`29,88 %`)** | Liderado por **`paid_search`** (`USD 1,02 M` netos · `32,27 %`) y **Colombia** (`USD 961,35 mil` · `30,36 %`). |
| **Ticket Promedio / Canasta** | **USD 386,00 / `1,51` uds.** | Promedio estable a lo largo de los tres mercados (*México*, *Colombia* y *Argentina*). |

* **Alerta de margen por SKU (`Laptop-Gaming-16GB`):** Es el único producto no rentable del portafolio, con una **pérdida bruta de -USD 91.602,07** (`-USD 22,02` por unidad en `4.160` unidades vendidas). Su precio neto efectivo tras descuentos (`USD 258,66/ud.`) queda por debajo de su costo unitario (`USD 280,68/ud.`). En contraste, **`Vacuum-Pro-Black`** lidera tanto el volumen (`6.203` unidades) como la utilidad bruta (**USD 1.499.985,06**).
* **Estacionalidad:** Contracción intermensual esperada en febrero (**-12,65 %** MoM en ingresos) seguida de una recuperación inmediata en marzo (**+14,93 %** MoM).

#### 🛒 2. Embudo de Conversión (`events`)
* De **`7.796` usuarios únicos** que inician sesión (`first_visit`), **`6.240` completan una compra (`purchase`)**, logrando una **conversión global del `80,04 %`** (`1.556` abandonos).
* **Cuello de botella crítico:** La transición entre **`begin_checkout` (`7.208` usuarios)** y **`add_payment_info` (`6.250` usuarios)** pierde **`958` usuarios** (`-13,29 %` en el paso), concentrando el **`61,57 %` de toda la fuga del embudo**. Una vez ingresado el medio de pago, el cierre hacia `purchase` alcanza el **`99,84 %`**.

#### 🔁 3. Retención por Cohortes (`users` & `user_activity`)
* La retención activa ponderada sobre `8.000` usuarios registrados es de **`42,00 %` en Semana 1** (`3.360` usuarios), **`41,94 %` en Semana 2** (`3.355`) y **`41,88 %` en Semana 3** (`3.350`).
* El abandono se concentra durante los primeros 7 días (`aprox. 58 %` sin actividad), evidenciando una oportunidad clave de activación temprana.

#### 🧪 4. Experimento A/B en Checkout UI (`experiment_checkout_ui.csv`)
* **Control (`n = 4.965`):** `15,69 %` de conversión (`779` compras).
* **Tratamiento (`n = 5.035`):** `16,29 %` de conversión (`820` compras) → lift aparente de `+0,60` pp (`+3,80 %` relativo).
* **Resultado estadístico:** **`z = 0,8133`**, **`p-value = 0,4161`** (`chi2 = 0,6178`, `p-value = 0,4319`). Al ser `p > 0,05`, **no se rechaza `H₀`**: la diferencia observada responde al azar muestral. Adicionalmente, la conversión en **`mobile` (`12,94 %`)** es considerablemente inferior a **`desktop` (`18,38 %`)**.

---

### 🚀 Recomendaciones Estratégicas Accionables

1. **Reestructuración comercial de `Laptop-Gaming-16GB` (Finanzas / Pricing):** Establecer un piso mínimo de precio neto de **USD 310,00** (restringiendo cupones de descuento sobre este SKU) o renegociar el costo con el proveedor (*Fuller, Pena and Myers*) por debajo de **USD 235,00** para recuperar un margen bruto positivo superior al `10 %`.
2. **Optimización de fricción en el paso de pago (Producto / UX):** Priorizar mejoras en la transición `begin_checkout` → `add_payment_info` (autocompletado de tarjetas, billeteras digitales de un clic y validación en tiempo real), enfocando el rediseño en **dispositivos móviles (`mobile`)**, donde existe una brecha de `-5,44` pp frente a escritorio.
3. **Iteración controlada antes del despliegue A/B (Experimentación):** **Descartar el lanzamiento global** de la variante actual de UI. Diseñar una segunda iteración centrada específicamente en reducir campos del formulario de pago en `mobile` y evaluar nuevamente bajo potencia estadística (`80 %`, `alpha = 0,05`).
4. **Programa de activación temprana en los primeros 7 días (Growth / CRM):** Implementar flujos automatizados de *onboarding* y beneficios de primera recompra entre los días `1` y `6` posteriores al registro para elevar el piso de retención de la Semana 1 (`42,00 %`).

---

### ⚠️ Limitaciones y Próximos Pasos

* **Limitaciones actuales:** La tabla `marketing_clean.csv` se encuentra agregada a nivel diario por país y canal (sin identificador de usuario o campaña individual), por lo que el cálculo de CAC y ROI a nivel de orden requiere modelos de atribución *multi-touch* en futuras fases.
* **Próximos pasos:** Incorporar atribución *multi-touch* de CAC a nivel de orden, integrar métricas de LTV a 90 días por cohorte y publicar el reporte en **Power BI Service** con actualización programada.

---

### 📁 Estructura del Repositorio y Reproducibilidad

```text
├── data/
│   ├── raw/
│   │   ├── rappiplus_orders_raw.csv          # Dataset crudo de pedidos (25.100 registros)
│   │   ├── rappiplus_catalog.csv             # Catálogo maestro de productos (7 SKUs)
│   │   ├── rappiplus_marketing_spend.csv     # Inversión en marketing (1.620 registros)
│   │   └── experiment_checkout_ui.csv        # Datos del experimento A/B (10.000 usuarios)
│   └── clean/
│       ├── orders_clean.csv                  # Pedidos depurados (24.590 registros, 0 nulos)
│       ├── catalog_clean.csv                 # Catálogo validado (7 SKUs, 0 nulos)
│       └── marketing_clean.csv               # Marketing reconstruido (1.620 registros, 0 nulos)
├── notebooks/
│   └── S12 Estudiante_Proyecto_Final.ipynb   # Análisis completo: Python (ETL, P&L, A/B) + SQL
├── powerbi/
│   └── Proyecto_final_alexander_ortiz.pbix   # Dashboard ejecutivo de 2 páginas + Drill-through
└── README.md                                 # Documentación ejecutiva y técnica del proyecto
```

1. **Notebook (`Python` & `SQL`):** Clona el repositorio, configura las variables de entorno (`DB_USER`, `DB_PWD`, `DB_HOST`, `DB_PORT`, `DB_NAME`) si deseas conectar a una instancia PostgreSQL activa, instala las dependencias (`pandas`, `numpy`, `scipy`, `statsmodels`, `sqlalchemy`, `psycopg2-binary`, `seaborn`, `matplotlib`) y revisa `S12 Estudiante_Proyecto_Final.ipynb`.
2. **Dashboard Interactivo (`Power BI`):** Abre `Proyecto_final_alexander_ortiz.pbix` en **Power BI Desktop** o accede directamente a los entregables y archivos limpios en [Google Drive](https://drive.google.com/drive/folders/11IkG3pWF1LYpc9_hJrFq9wa0lQCzb_YT?usp=sharing).

[⬆️ Volver arriba](#top)

---

## 👤 Author / Autor

**Rafael Alexander Ortiz Montañez, PhD**  
*Data Analytics Educator & Mentor | Python, SQL, Power BI & Excel*  
GitHub: [@PhDAlexanderOrtiz](https://github.com/PhDAlexanderOrtiz)
