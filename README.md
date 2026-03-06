# Microsoft Fabric — Dataflow Gen1 vs Gen2: Everything You Need to Know Before Migrating

> **Seeing the upgrade prompt in Fabric?** This guide answers the *why*, *how*, and *when* of moving from Dataflow Gen1 to Gen2 — and what happens if you don't.

---

## Table of Contents

- [Background: What Is the Upgrade Prompt About?](#background-what-is-the-upgrade-prompt-about)
- [What Is Dataflow Gen2?](#what-is-dataflow-gen2)
- [Gen1 vs Gen2 — Feature Comparison](#gen1-vs-gen2--feature-comparison)
- [Key Capabilities Exclusive to Gen2](#key-capabilities-exclusive-to-gen2)
- [What Gen1 Still Has That Gen2 Doesn't](#what-gen1-still-has-that-gen2-doesnt)
- [Licensing Differences](#licensing-differences)
- [How to Migrate: 3 Methods](#how-to-migrate-3-methods)
- [What Happens If You Don't Migrate?](#what-happens-if-you-dont-migrate)
- [Migration Checklist](#migration-checklist)
- [Official Resources](#official-resources)

---

## Background: What Is the Upgrade Prompt About?

If you've opened a Dataflow Gen1 in Microsoft Fabric recently, you've likely seen this banner:

> *"Upgrade available! Save your dataflow as a new Dataflow Gen2 item to unlock enhanced data ingestion and transformation capabilities. Upgrade now for a more powerful experience! Learn more"*

This message is Microsoft's way of signaling that **Dataflow Gen2 is the strategic direction** for all future data integration investments in the Fabric platform. You'll also see this dialog when creating a new dataflow:

<img width="838" height="511" alt="image" src="https://github.com/user-attachments/assets/1bbdd1af-0955-455a-a5b4-7042788e085c" />


While Gen1 (classic Power BI Dataflows) is **not being deprecated**, Gen2 is where all new features, performance improvements, and roadmap items are being built.

---

## What Is Dataflow Gen2?

Dataflow Gen2 is the next-generation, cloud-native data preparation and ingestion tool built inside **Microsoft Fabric's Data Factory**. It uses the same familiar **Power Query** experience that developers and analysts know from Excel, Power BI, and Power Platform — but with significantly enhanced capabilities tailored for enterprise-scale data engineering.

Think of it as your Power Query experience getting a full Fabric-powered upgrade:

- Connect to **hundreds of data sources**
- Transform data with **300+ Power Query transformations**
- Load results into **multiple output destinations**
- Run at **enterprise scale with terabytes of data**
- Integrate natively with **Fabric pipelines, Lakehouse, and Warehouse**

---

## Gen1 vs Gen2 — Feature Comparison

| Feature | Dataflow Gen1 | Dataflow Gen2 |
|---|:---:|:---:|
| Power Query authoring experience | ✅ | ✅ |
| AI-powered insights (Cognitive Services) | ✅ | ✅ |
| Incremental refresh | ✅ | ✅ |
| Scheduled refresh | ✅ | ✅ |
| Data lineage view | ✅ | ✅ |
| Deployment pipelines | ✅ | ✅ |
| On-premises data gateway | ✅ | ✅ |
| **DirectQuery via Dataflow connector** | ✅ | ❌ *(use data destinations instead)* |
| **AutoSave & background publishing** | ❌ | ✅ |
| **Multiple output destinations** | ❌ | ✅ |
| **Fast copy (large-scale ingestion)** | ❌ | ✅ |
| **Pipeline orchestration** | ❌ | ✅ |
| **Monitoring Hub integration** | ❌ | ✅ |
| **Enhanced refresh history** | ❌ | ✅ |
| **Copilot for Data Factory** | ❌ | ✅ |
| **VNet data gateway support** | ❌ | ✅ |
| **High-performance SQL Compute engine** | ❌ | ✅ |

---

## Key Capabilities Exclusive to Gen2

### 🚀 Fast Copy
Gen2 leverages the **Copy Activity** from Fabric pipelines to ingest large volumes of data — we're talking **terabytes** — using Fabric's distributed backend infrastructure. This is simply not available in Gen1.

### 📦 Multiple Output Destinations
While Gen1 stores data in its own internal storage (accessible via the Dataflow connector), Gen2 lets you send transformed data directly to:

- **Fabric Lakehouse Tables**
- **Fabric Lakehouse Files** *(preview)*
- **Fabric Warehouse**
- **Fabric KQL Database**
- **Fabric SQL Database**
- **Azure SQL Database**
- **Azure Data Explorer (Kusto)**
- **Azure Data Lake Gen2** *(preview)*
- **SharePoint Files**

This flexibility is a game-changer for modern data architectures.

### 🔗 Pipeline Orchestration
Dataflow Gen2 can be added as an **activity inside a Data Factory pipeline**, enabling:
- Conditional execution logic
- Chained workflows (e.g., copy data → run dataflow → execute stored procedure)
- Centralized scheduling and monitoring

### 🤖 Copilot Integration
Use **natural language prompts** to transform data without writing M code:
- *"Only keep European customers"*
- *"Count total employees by city"*
- *"Keep only orders above the median quantity"*

Each Copilot action creates a corresponding step in the Applied Steps list, keeping full transparency.

### 📊 Enhanced Monitoring
Gen2 integrates with the **Fabric Monitoring Hub** and provides detailed refresh history — showing exactly what queries ran, how long they took, and where failures occurred. This level of diagnostics is not available in Gen1.

### 🛡️ VNet Data Gateway
For enterprise customers requiring secure network isolation, Gen2 supports **Virtual Network (VNet) data gateway** connectivity — a feature not available in Gen1.

---

## What Gen1 Still Has That Gen2 Doesn't

### DirectQuery via Dataflow Connector
Gen1 supports **DirectQuery** connections to dataflows from Power BI reports — meaning reports query the dataflow's storage in real time without importing data.

Gen2 does **not** support DirectQuery through the connector. The Microsoft-recommended alternative is to configure a **data destination** (such as a Lakehouse or Warehouse) and connect your Power BI report directly to that destination using DirectQuery.

> ⚠️ **Before migrating**: Audit any Power BI reports that use DirectQuery against Gen1 dataflows, and ensure your target destination supports DirectQuery.

---

## Licensing Differences

| | Dataflow Gen1 | Dataflow Gen2 |
|---|---|---|
| Required License | Pro or Premium Per User (PPU) | Microsoft Fabric (Free) license in a Premium capacity workspace |
| Capacity | Power BI Premium / PPU | Fabric Capacity (F-SKU or Trial) |

Gen2 is actually **more accessible** from a licensing standpoint — a free Fabric license is sufficient if your workspace is on a Fabric capacity.

---

## How to Migrate: 3 Methods

### Method 1: Save As (Recommended — Easiest)
Use the built-in **"Save as Dataflow Gen2"** option directly from the workspace context menu. Right-click your Gen1 dataflow and select it — no need to even open the editor.

<img width="1050" height="850" alt="image" src="https://github.com/user-attachments/assets/480664fa-e055-42fd-97ab-42731136b64c" />


**Steps:**
1. In your Fabric workspace, locate your Gen1 dataflow
2. Right-click it and select **"Save as Dataflow Gen2"**
3. Review and configure your output destination
4. Publish

---

### Method 2: Export & Import (PQT Template)
Best for migrating multiple dataflows or keeping a portable backup of your queries. Use the **"Export template"** button in the Power Query editor's Share ribbon.

<img width="1794" height="631" alt="image" src="https://github.com/user-attachments/assets/098d6a8b-1738-45fb-96a6-0fb5dba8408f" />


**Steps:**
1. Open your Gen1 dataflow in the Power Query editor
2. In the **Home** ribbon, click **"Export template"** (under the Share section, top-right)
3. Save the downloaded `.pqt` file
4. Create a new Dataflow Gen2 in your Fabric workspace
5. Go to **File → Import from Power Query Template**
6. Select your `.pqt` file, configure credentials and destinations
7. Publish

---

### Method 3: Copy & Paste in Power Query Editor
Best for selective query migration or when working with Power BI Desktop / Power Apps dataflows.

**Steps:**
1. Open your Gen1 dataflow in Power Query editor
2. Select the queries you want to migrate (Ctrl+A for all)
3. Right-click → **Copy**
4. Open a new Gen2 dataflow in Fabric
5. In the Power Query editor, right-click → **Paste**
6. Set up credentials and destinations
7. Publish

---

## What Happens If You Don't Migrate?

The short answer: **Gen1 keeps working — for now.** Microsoft has explicitly stated there are no current plans to deprecate Power BI Dataflows (Gen1) or Power Platform Dataflows.

However, here's the practical reality over time:

| Area | Impact of Staying on Gen1 |
|---|---|
| **New Features** | You won't receive new capabilities — all innovation is going into Gen2 |
| **Scale** | No fast copy means you're limited on large-scale data ingestion |
| **AI** | No Copilot assistance for transformations |
| **Orchestration** | Can't integrate dataflows into Fabric pipelines |
| **Monitoring** | Limited diagnostics and no Monitoring Hub access |
| **Destinations** | Data only goes to internal Gen1 storage |
| **Security** | No VNet gateway support |
| **Roadmap Alignment** | Increasingly divergent from the Fabric product direction |

> The gap between Gen1 and Gen2 will only widen as Microsoft's investment continues to flow into Gen2.

---

## Migration Checklist

Before you migrate, use this checklist:

- [ ] Inventory all existing Gen1 dataflows in your workspace
- [ ] Identify which dataflows are used for DirectQuery in Power BI reports
- [ ] Plan your output destinations for each dataflow (Lakehouse, Warehouse, Azure SQL, etc.)
- [ ] Review licensing — ensure your workspace has Fabric capacity
- [ ] Test credentials and connectivity after migration
- [ ] Validate refresh schedules are re-configured in Gen2
- [ ] Update any downstream Power BI reports or pipelines pointing to the old Gen1 dataflow
- [ ] Keep Gen1 dataflows running in parallel during a validation period before decommissioning

---

## Official Resources

- 📄 [What is Dataflow Gen2? — Microsoft Learn](https://learn.microsoft.com/en-us/fabric/data-factory/dataflows-gen2-overview)
- 📄 [Migrate from Dataflow Gen1 to Gen2 — Microsoft Learn](https://learn.microsoft.com/en-us/fabric/data-factory/dataflow-gen2-migrate-from-dataflow-gen1)
- 📄 [Dataflow Gen2 Data Destinations](https://learn.microsoft.com/en-us/fabric/data-factory/dataflow-gen2-data-destinations-and-managed-settings)
- 📄 [Microsoft Fabric Release Plan](https://aka.ms/fabricreleaseplan)
- 💬 [Microsoft Fabric Community](https://community.fabric.microsoft.com/)

---

> 💡 **Have questions about your specific migration scenario?** Open an issue or start a discussion in this repo — happy to help!

---

*Last updated: March 2026 | Based on official Microsoft documentation*
