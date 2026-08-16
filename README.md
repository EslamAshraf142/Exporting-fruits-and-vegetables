# Exporting Fruits and Vegetables (EXIM Management) for ERPNext

<div align="center">

**A Complete Export-Import, Agricultural Produce Processing, and Shipping Management Solution for ERPNext v15+**

[![License: GPL-3.0](https://img.shields.io/badge/License-GPL%203.0-blue.svg)](license.txt)
[![Frappe Version](https://img.shields.io/badge/Frappe-v15+-orange.svg)](https://github.com/frappe/frappe)
[![ERPNext Version](https://img.shields.io/badge/ERPNext-v15+-green.svg)](https://github.com/frappe/erpnext)

</div>

---

## 🌟 Overview

The **Exporting Fruits and Vegetables (EXIM)** application for ERPNext provides an end-to-end management lifecycle for agricultural exporters, packhouses, canning plants, and global food traders. 

It equips ERPNext with full traceability from the farm gate to the export container, automating complex weight calculations, shrinkage loss, yield percentage, international shipping documentation, container stuffing plans, and compliance certifications.

---

## 🚜 Complete Agricultural Export Lifecycle (Farm to Container)

```mermaid
graph TD
    A[1. Farm Gate Weighing<br/>Raw Material Purchase] --> B[2. Factory Receiving Scale<br/>Auto Transport Shrinkage %]
    B --> C[3. Sorting, Peeling & Canning<br/>Production Run]
    C --> D[4. Drained Weight & Yield Calculation<br/>Net vs Drained Wt]
    D --> E[5. Export Commercial Invoice<br/>FOB/CIF, Incoterms, Currency]
    E --> F[6. Container Stuffing Plan<br/>Pallet Distribution & Max Payload]
    F --> G[7. Phytosanitary & Health Certificates<br/>NFSA / Lab Quality Inspection]
    G --> H[8. Bill of Lading & Customs 46<br/>BRC & Export Rebates Tracking]
```

---

## 📋 Step-by-Step Business Cycle

### 1️⃣ Raw Material Receiving & Transport Shrinkage (استلام الخامات وفحص الجودة)
- **First Weighing Scale (Farm Gate Wt):** Records the departure weight from the agricultural field.
- **Second Weighing Scale (Factory Receiving Wt):** Records the gross weight upon arriving at the packhouse.
- **Automated Transport Shrinkage:** System automatically subtracts weights and logs transport loss percentage (فاقد النقل والتجفيف).
- **Quality & Sugar Brix Inspection:** Records Brix % (درجة السكر), defects percentage, and quality approval before entering lines.

### 2️⃣ Production, Canning & Yield Ratio (الإنتاج، التعليب والتصافي)
- **Batch Processing:** Converts raw agricultural produce into finished canned or IQF frozen items (e.g. Mango Chunks in Syrup / Frozen Strawberry).
- **Net Weight vs. Drained Weight:** Distinguishes between gross packaging weight (e.g. 400g) and solid drained weight (250g).
- **Automated Yield Calculation (نسبة التصافي / العائد):** Divides final drained output weight by raw material input to compute production efficiency automatically.

### 3️⃣ Export Sales Invoice & Incoterms (فاتورة التصدير والبنود الدولية)
- **Multi-Currency Pricing:** Supports EUR, USD, GBP, SAR, AED with real-time conversion rates.
- **Automated FOB / Freight / Insurance Deduction:** Seamless calculations for FOB, CIF, CFR, CNF, and CPT terms.
- **Shipment Classification:** Classify shipments as Premium Grade, Grade A, or Standard for high-level sales analysis.

### 4️⃣ Container Stuffing Plan (خطة تستيف ورص الحاوية)
- **Container Types & Sizes:** Configured for 20ft, 40ft, and 40ft High-Cube Reefer Containers (حاويات التبريد).
- **Pallet Breakdown:** Allocates total cartons evenly across pallets (e.g. 400 cartons on 4 wooden pallets).
- **Max Payload Validation:** Verifies gross weight against container safety thresholds (e.g. 28,000 kg max payload) to prevent maritime overweight violations.

### 5️⃣ Agricultural & Health Certifications (الشهادات الزراعية والصحية)
- **National Food Safety & Phytosanitary Checks:** Links health certificates (NFSA / سلامة الغذاء) directly to the export invoice.
- **Lab Sampling:** Tracks inspection dates, lab test status (`Passed` / `Failed`), certificate serial numbers, and validity dates.

### 6️⃣ Export Rebates, Duty Drawback & BRC Management
- **Duty Drawback & Export Support:** Automatically tracks government export subsidies and creates journal entries upon claim approval.
- **Bank Realisation Certificate (BRC):** Automates BRC generation and reconciliation against shipping bills.
- **Forward Contract & Foreign Exchange Hedging:** Mitigates foreign exchange currency volatility.

---

## 📦 Included ERPNext Fixtures (Built-in Configurations)

This repository includes pre-configured fixtures that automatically customize standard ERPNext DocTypes upon installation:

- **240+ Custom Fields** across:
  - `Company` & `Bank Account` (Export licenses, Swift codes, Port details)
  - `Sales Invoice` & `Sales Invoice Item` (Shipping terms, FOB, Pallets, Container info)
  - `Delivery Note` & `Delivery Note Item` (Packing details, Tare weight, Gross weight)
  - `Sales Order` & `Sales Order Item` (Incoterms, Pre-carriage, Port of Loading/Discharge)
  - `Purchase Invoice` & `Purchase Receipt`
- **Property Setters:** Customized layouts and standard field adjustments for international trade.
- **Workspaces:** Dedicated `Exim` workspace with quick-access navigation.
- **Arabic Localization:** Complete Arabic translation file (`exim/translations/ar.csv`) covering agricultural export terminology.

---

## 🚀 Installation

### 1. Download and Install App

```bash
# Navigate to your bench directory
cd ~/frappe-bench

# Fetch the repository
bench get-app https://github.com/EslamAshraf142/Exporting-fruits-and-vegetables.git

# Install on your target site
bench --site [your-site-name] install-app exim

# Run migrations (automatically applies all fixtures to ERPNext)
bench --site [your-site-name] migrate

# Restart bench
bench restart
```

---

## 📄 License

This software is licensed under the **GNU General Public License v3.0 (GPL-3.0)** - see the [license.txt](license.txt) file for details.