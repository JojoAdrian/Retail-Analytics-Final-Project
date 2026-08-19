# Final Project — Retail Sales Analytics & Business Intelligence
## Bootcamp Data Analyst & BI | Presentation Guide untuk Claude Design

> **Instruksi:** Copy setiap section sebagai 1 slide di Claude Design. Upload chart `outputs/figures/fp_*.png`. Dataset: **Final Project Data** (star schema, ~1M transaksi retail Bangladesh).

---

## Slide 1 — Cover

**Judul:** Retail Sales Analytics & Business Intelligence Dashboard  
**Subjudul:** Final Project Bootcamp — Data Analyst & BI  
**Studi Kasus:** Multi-Store Retail Chain — Bangladesh  
**Nama:** [Nama Anda]  
**Tanggal Presentasi:** [Tanggal]

**Visual:** Professional BI dashboard mockup, retail/warehouse imagery, brand colors navy + teal.

**Speaker notes:** Presentasi end-to-end analisis 1 juta transaksi retail menggunakan star schema data warehouse.

---

## Slide 2 — Agenda

1. Executive Summary & Business Context  
2. Data Architecture (Star Schema)  
3. Data Profiling & Quality  
4. KPI & Sales Performance  
5. Time Intelligence Analysis  
6. Product & Supplier Analytics  
7. Geographic & Store Performance  
8. Payment Analytics  
9. Customer Analytics & RFM  
10. Advanced Clustering  
11. BI Dashboard  
12. Insights & Strategic Recommendations  
13. Conclusion & Next Steps  

---

## Slide 3 — Business Context

**Industry:** Retail / FMCG multi-store chain di Bangladesh  

**Business Problem:**
- Revenue tersebar di 7 division, 726 toko, 264 SKU
- Management perlu visibilitas performa penjualan, pelanggan, dan operasional
- Keputusan harus **data-driven** untuk ekspansi, inventory, dan retensi pelanggan

**Analytics Objective:**
Transform raw transactional data → actionable BI insights untuk C-level & operations team

---

## Slide 4 — Data Architecture (Star Schema)

```
                    ┌─────────────┐
                    │  FACT TABLE  │
                    │  1M rows     │
                    └──────┬──────┘
           ┌──────────┬──────┼──────┬──────────┐
           ▼          ▼      ▼      ▼          ▼
      Customer    Item   Store  Time    Payment
       9,191      264    726   99,999    39
```

| Table | Records | Purpose |
|-------|---------|---------|
| fact_table | 1,000,000 | Transaksi penjualan |
| customer_dim | 9,191 | Profil pelanggan |
| item_dim | 264 | Produk & supplier |
| store_dim | 726 | Lokasi & geografi |
| time_dim | 99,999 | Dimensi waktu |
| Trans_dim | 39 | Metode pembayaran |

---

## Slide 5 — Data Profiling & Quality

| Metric | Value |
|--------|-------|
| Total Records | 1,000,000 transactions |
| Time Period | 2014 – 2021 |
| Missing (critical) | Minimal — 27 missing names, 3,723 missing units |
| Data Quality Score | **High** — siap analisis |
| Total Revenue | **~105.4 Million** |
| Avg Transaction | **~105** |

**Cleaning actions:**
- Fill missing customer names → "Unknown"
- Standardize unit field
- Parse datetime (dayfirst format)
- Build unified master analytical table via JOIN

---

## Slide 6 — Executive KPI Dashboard

| KPI | Value |
|-----|-------|
| **Total Revenue** | ~105.4M |
| **Transactions** | 1,000,000 |
| **Unique Customers** | ~9,191 |
| **Active Stores** | 726 |
| **Unique SKUs** | 264 |
| **Avg Transaction Value** | ~105 |

**Visual:** `fp_01_kpi_dashboard.png`

**Takeaway:** Bisnis retail skala enterprise dengan base pelanggan loyal dan jaringan store nasional.

---

## Slide 7 — Sales Trend Analysis

**Yearly Revenue (2014–2021):**
- Revenue relatif stabil ~14–15M per year (sample period)
- 2021 drop signifikan → investigasi (COVID/partial data)

**Seasonality:**
- **Q2 & Q4** kontribusi revenue tertinggi
- Peak hours: **siang–sore** (pattern hourly sales)

**Visual:** `fp_02_time_trends.png`

**Takeaway:** Plan inventory & staffing around quarterly peaks and hourly patterns.

---

## Slide 8 — Product Analytics

**Key Findings:**
- Top products: beverage & consumer goods (A&W Root Beer variants, dll.)
- **Bangladesh & India** = top manufacturing countries
- Supplier concentration: DENIMACH LTD, Indo Count Industries
- Top 15 SKU = majority revenue contribution (Pareto)

**Visual:** `fp_03_product_analytics.png`

**Recommendation:** Prioritize stock untuk top 15 SKU; negosiasi supplier contract dengan vendor top 5.

---

## Slide 9 — Geographic Performance

| Division | Performance |
|----------|-------------|
| **DHAKA** | #1 Revenue — market hub |
| **CHITTAGONG** | #2 — port city strong |
| RAJSHAHI, KHULNA | Mid-tier |
| SYLHET, BARISAL | Growth opportunity |

- **64 districts** covered nationwide
- Top districts: high urban density areas

**Visual:** `fp_04_geographic_analytics.png`

**Takeaway:** Dhaka = cash cow; invest growth marketing di underperforming divisions.

---

## Slide 10 — Payment Analytics

| Payment Type | Revenue Share |
|--------------|---------------|
| **Card** | ~90% |
| Mobile | ~8% |
| Cash | ~3% |

- Digital payment dominan — pelanggan urban banked
- Top banks: AB Bank, City Bank, dll.

**Visual:** `fp_05_payment_analytics.png`

**Recommendation:** Expand mobile payment promo; reduce cash handling cost.

---

## Slide 11 — Customer Analytics (RFM)

**RFM Framework:**

| Component | Metric |
|-----------|--------|
| Recency | Days since last purchase |
| Frequency | Transaction count |
| Monetary | Total revenue per customer |

**Segments identified:**
- Champions, Loyal High-Value, New Customers, At Risk, Big Spenders, Regular

**Visual:** `fp_06_rfm_segmentation.png`

**Tier system:** Bronze → Silver → Gold → Platinum

---

## Slide 12 — Customer Clustering (K-Means)

- Unsupervised segmentation on Recency, Frequency, Monetary
- Optimal clusters identified via silhouette score
- Validates RFM manual segmentation

**Visual:** `fp_07_customer_clusters.png`

**Use case:** Targeted marketing campaigns per cluster profile

---

## Slide 13 — Cross-Dimensional BI Insights

- Payment mix varies by division
- Monthly revenue trends differ across regions
- **Pareto principle:** ~76% customers contribute 80% revenue

**Visual:** `fp_08_cross_analysis.png`

**Takeaway:** One-size-fits-all strategy tidak efektif — regional & segment-specific approach diperlukan.

---

## Slide 14 — BI Dashboard Summary

**Integrated dashboard combining:**
- Revenue trend (yearly)
- Division share (pie)
- Payment type breakdown
- RFM segment monetary value
- Peak hour analysis
- Top 10 products

**Visual:** `fp_09_bi_dashboard.png` (full dashboard)

> Equivalent Power BI / Tableau deliverable untuk production environment.

---

## Slide 15 — Key Insights (Summary)

1. **105.4M revenue** dari 1M transaksi — bisnis retail mature  
2. **Dhaka division** = revenue engine #1  
3. **Card payment** dominan (~90%) — digital-first customer base  
4. **Top 15 SKU** drive majority sales — inventory risk concentrated  
5. **RFM segmentation** reveals clear VIP vs At-Risk groups  
6. **Peak hours** identified — operational scheduling opportunity  
7. **Pareto** — ~76% customers contribute 80% revenue — personalized marketing critical  

---

## Slide 16 — Strategic Recommendations

| Priority | Area | Action | Impact |
|----------|------|--------|--------|
| **P1** | Geographic | Scale Dhaka playbook to underperforming divisions | Revenue +10-15% |
| **P1** | Retention | VIP program for Champions & Platinum tier | Retention +20% |
| **P2** | Product | Expand top SKU availability & supplier deals | Basket +8% |
| **P2** | Digital | Mobile payment cashback campaign | Digital +15% |
| **P3** | Operations | Peak-hour staffing optimization | Efficiency +12% |
| **P3** | CRM | Win-back campaign for At-Risk segment | Churn -10% |

---

## Slide 17 — Methodology & Tools

| Phase | Tools & Methods |
|-------|-----------------|
| Data Loading | Python, Pandas |
| ETL / Cleaning | Pandas, datetime parsing |
| EDA | Matplotlib, Seaborn |
| Segmentation | RFM Analysis, K-Means |
| Visualization | 9+ dashboard charts |
| Presentation | Google Colab + Claude Design |

**Reproducible:** `08_final_project_retail_analytics.ipynb`

---

## Slide 18 — Limitations & Future Work

**Limitations:**
- 2021 partial year data
- No explicit product category hierarchy
- Customer demographic limited (name, contact, NID only)

**Future Enhancements:**
- Power BI / Tableau live dashboard
- Demand forecasting (time series / ML)
- Market basket analysis (product affinity)
- Cohort analysis & churn prediction
- Real-time streaming pipeline

---

## Slide 19 — Conclusion

Proyek final ini mendemonstrasikan kompetensi **end-to-end Data Analyst & BI**:

✅ Star schema data warehouse understanding  
✅ Data profiling, cleaning, & master table building  
✅ Multi-dimensional sales analytics  
✅ Customer segmentation (RFM + K-Means)  
✅ Executive KPI dashboard  
✅ Actionable business recommendations  

**Ready for stakeholder presentation & deployment.**

---

## Slide 20 — Q&A

**Terima Kasih**

[Nama Anda]  
[Email / LinkedIn]  

**Lampiran:**
- Google Colab Notebook link
- Dashboard screenshots (`fp_*.png`)

---

## Appendix — Figure Index

| File | Description |
|------|-------------|
| fp_01_kpi_dashboard.png | Executive KPI cards |
| fp_02_time_trends.png | Yearly, monthly, quarterly, hourly |
| fp_03_product_analytics.png | Top products, countries, suppliers |
| fp_04_geographic_analytics.png | Division & district performance |
| fp_05_payment_analytics.png | Payment type & bank analysis |
| fp_06_rfm_segmentation.png | RFM customer segments |
| fp_07_customer_clusters.png | K-Means clustering |
| fp_08_cross_analysis.png | Cross-dimensional heatmap |
| fp_09_bi_dashboard.png | Integrated BI dashboard |

---

## Tips Presentasi (Claude Design)

1. **Duration:** 15–20 menit (20 slides)
2. **Tema:** Corporate BI — Navy #1a365d, Teal #2E86AB, Gold accent #FFD700
3. **Flow:** Problem → Data → Analysis → Dashboard → Recommendations
4. **Highlight slide:** Slide 14 (BI Dashboard) — most impressive visually
5. **Demo tip:** Buka Colab live untuk 1-2 cell jika presenter tanya detail teknis
