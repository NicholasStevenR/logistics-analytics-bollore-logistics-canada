# Project 2: Cargo Insurance Claim Rate & Loss Ratio by Transport Mode
**Bolloré Logistics Canada | Freight Forwarding Analytics Portfolio**
*Nicholas Steven | nicholassteven@dal.ca | (782) 882-4111*

---

## Overview

This project analyses cargo insurance claim performance across Bolloré Logistics Canada's West African, European, and North American import portfolio, tracking monthly consolidated claim rates and mode-specific loss ratios over a 24-month observation window. Bolloré Logistics Canada's diversified cargo base — spanning project cargo for Canadian mining and infrastructure clients, West African processed food and agricultural goods, French luxury consumer goods, and general merchandise — creates a seasonally variable claim rate profile where April and May rainy season operations in West African origin ports represent a concentrated annual risk window. The analysis identifies April as the highest-frequency claim month in both observation years and Air as the highest-loss-ratio mode, while Ocean FCL continues to demonstrate the most favourable loss ratio performance.

## Chart 1: Monthly Cargo Claim Rate vs. 2.0% ICC Target

The line chart tracks the monthly consolidated cargo claim rate against the 2.0% ICC target and 4.5% high-risk threshold.

For the majority of the 24-month observation period, Bolloré Logistics Canada's cargo claim rate held below the 4.5% high-risk threshold. However, three rainy season events produced the most significant claim rate elevations in the dataset:

**April Year 1** recorded a claim rate of **5.1%** — above the 4.5% high-risk threshold and the highest single-month reading in the observation period. April represents the highest-risk month for cargo claims across Bolloré Logistics Canada's West African origin portfolio for three compounding reasons: first, the onset of the West African rainy season in April creates warehouse and port storage conditions at Abidjan, Dakar, and Lagos where ambient humidity and water ingress damage goods awaiting vessel loading, generating pre-shipment moisture and mould damage claims that reach Canadian consignees weeks after the origin event; second, vessel loading operations during rainy season conditions at West African ports are more likely to involve rain exposure damage when hatch covers are open during container loading under intermittent precipitation; and third, road transport from inland West African origins to coastal ports is more susceptible to road condition delays and vehicle handling incidents during the rainy season, increasing the transit damage rate for agricultural and food product shipments.

**May Year 1** (4.4%) showed partial recovery as the most intense early rainy season events moderated, but remained elevated as residual claims from April West African origin events continued to be processed through Bolloré Canada's insurance notification cycle.

**April Year 2** (4.8%) confirms the recurring annual nature of the rainy season claim spike — slightly below Year 1, suggesting that enhanced pre-rainy-season packaging and covered storage protocols implemented following the Year 1 event had a partial mitigating effect on moisture damage claims.

## Chart 2: Loss Ratio by Transport Mode vs. Target

The combined bar and line chart presents actual loss ratios against targets for each transport mode in Bolloré Logistics Canada's cargo insurance portfolio.

**Air** at **0.66** against a target of **0.62** is the highest-loss mode in the portfolio — a 0.04 gap above target that reflects the air-specific claim drivers in Bolloré Canada's portfolio: physical shock during aircraft loading and unloading of project cargo components and high-value industrial parts, pressure and humidity cycling during flight that affects sensitive electronic components and laboratory instruments, and the elevated theft risk associated with high-value air cargo moving through multiple intermediary handling points at Paris CDG, Amsterdam Schiphol, and Toronto Pearson.

**LCL (Less-than-Container-Load)** at **0.61** against a target of **0.56** is the second-highest loss ratio — a 0.05 exceedance reflecting the co-loading damage risk inherent in LCL operations where Bolloré Canada's West African and French-origin cargo shares container space with goods from other forwarders. Each consolidation and deconsolidation operation at the LCL station represents an additional physical handling touchpoint where cargo damage — particularly moisture-sensitive African agricultural products stored adjacent to incompatible cargo — can occur.

**Road** at **0.53** against a target of **0.54** is marginally below target, reflecting controlled last-mile inland distribution performance for Bolloré Canada's Canadian delivery network.

**Ocean FCL** at **0.42** against a target of **0.47** is the portfolio's best-performing mode — performing meaningfully below (better than) its target. Ocean FCL's below-target loss ratio reflects the sealed container environment that isolates Bolloré Canada's cargo from co-loading exposure and the rigorous FCL container inspection programme that Bolloré Canada's West African origin offices apply before container seal.

## Analytical Insights

The April and May rainy season claim rate elevations of 5.1% (Year 1) and 4.8% (Year 2) call for a structured pre-rainy-season cargo protection protocol covering Bolloré Logistics Canada's West African origin port operations for March through May. The protocol should include: mandatory covered warehouse storage for all cargo destined for Canadian consignees at Abidjan, Dakar, and Lagos for the April–May rainy season window; moisture-barrier inner packaging requirements (polyethylene liner bags or silica gel desiccant) for all West African agricultural and food product consignments regardless of outer carton specification; and pre-shipment moisture content verification for cocoa, coffee, and cashew product shipments where the West African rainy season origin humidity creates latent moisture damage claims that manifest during ocean transit.

The Air loss ratio exceedance of 0.66 vs. 0.62 target warrants a packaging specification review for Bolloré Canada's air-routed project cargo and high-value industrial parts shipments, applying ISTA 2A or equivalent vibration and shock testing certification as a minimum standard for any air-routed consignment with a declared value above CAD 15,000 per piece.

Ocean FCL's below-target performance (0.42 vs. 0.47) provides the strongest operational argument for consolidating high-value LCL shipments — particularly West African food and agricultural products — into FCL where volume justifies it. The 0.19 loss ratio gap between LCL (0.61) and FCL (0.42) represents a direct insurance cost saving and claim administration reduction for Bolloré Canada's clients who can achieve minimum FCL loading thresholds.

## Skills Demonstrated

This project demonstrates knowledge of West African rainy season cargo claim risk management, seasonal cargo insurance claim pattern analysis, and mode-specific loss ratio monitoring for diversified international freight portfolios. Technical execution used Python with NumPy (seeded simulation, controlled rainy season claim event injection) and Matplotlib (annotated claim rate line chart, combined bar/line chart for mode loss ratio comparison).

---
*CIFFA International Freight Forwarding Program — Coursework In Progress*
