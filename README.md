# 📊 Procurement Risk & Cost Performance Dashboard

<img width="2398" height="1598" alt="PROCUREMENT RISK   COST PERFORMANCE DASHBOARD" src="https://github.com/user-attachments/assets/9779f238-2565-4f3a-982c-2230dfa76ed6" />

## 📌 Executive Summary
This project delivers an end-to-end data analytics and Business Intelligence (BI) solution tailored for procurement leaders and executives. By consolidating transactional procurement data, this dashboard monitors **supplier performance**, **cost optimization opportunities**, **defect rates**, and **delivery timelines** across multiple categories. It enables data-driven purchasing decisions, vendor risk management, and strategic contract negotiations.

---

## 🔑 Key Performance Indicators (KPIs)
* **Total Spend:** **$45.4M** overall procurement expenditure.
* **Total Savings:** **$3.9M** achieved through price negotiation and cost management.
* **Savings Rate:** **7.97%** cost reduction efficiency relative to baseline pricing.
* **Avg. Delivery Time:** **10.89 Days** average lead time from order placement to delivery.
* **Defect Rate:** Weighted defect percentage monitoring quality risk per supplier.

---

## 💡 Key Insights & Business Value

1. **Supplier Risk & Performance Segmentation:**
   * **High Risk / High Spend:** `Delta_Logistics` (**10.64%** defect rate) and `Beta_Supplies` (**7.42%** defect rate) represent significant financial allocations while exhibiting high defect rates. These suppliers demand immediate quality audits and re-negotiation.
   * **Top Strategic Partner:** `Epsilon_Group` manages high volume while maintaining a low defect rate (**2.58%**), making it an ideal long-term partner.

2. **Quarterly Spend Distribution:**
   * Procurement expenditure remains well-balanced across quarters (~$11.2M - $12.5M/quarter), with Q2 recording the lowest spend (**$9.29M**).

3. **Time-Series Quality & Cost Monitoring:**
   * The dual-axis trend analysis tracks monthly spend alongside defect rates, allowing procurement teams to intervene proactively before quality issues escalate during peak ordering cycles.

---

## 💻 SQL Query & Transformation

The underlying data transformation and aggregation was performed using PostgreSQL to compute vendor-level spend, negotiated savings, lead times, and weighted defect rates:

```sql
SELECT
    supplier,
    SUM(quantity * negotiated_price) AS toplam_harcama,
    SUM(quantity * (unit_price - negotiated_price)) AS toplam_tasarruf,
    ROUND(
        (SUM(quantity * (unit_price - negotiated_price))) * 100.0 /
        NULLIF(SUM(quantity * unit_price), 0),
    2) AS tasarruf_orani,
    ROUND(AVG(delivery_date - order_date), 2) AS ortalama_teslim_suresi,
    SUM(quantity) AS teslim_edilen_adet,
    SUM(defective_units) AS hatali_urun,
    ROUND(
        SUM(COALESCE(defective_units, 0)) * 100.0 / NULLIF(SUM(quantity), 0),
    2) AS hatali_urun_orani
FROM procurement_data
WHERE order_status = 'Delivered'
GROUP BY 1;
