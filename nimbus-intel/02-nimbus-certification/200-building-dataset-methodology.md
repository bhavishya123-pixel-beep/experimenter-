# 200-Building Dataset — CGHS Audit Programme Methodology

**Last Updated:** May 2026  
**Programme:** Dwarka CGHS Structural and Energy Audit Programme  
**Target:** 200 buildings over 36 months (2026–2029)  
**Output:** Proprietary redevelopment market intelligence dataset

---

## Why This Dataset Is the Most Important Asset Nimbus Builds

Every consulting firm can certify a building. No firm has a systematic, consistent, comparable dataset of 200 CGHS housing societies in Dwarka — their structural health, thermal performance, consent dynamics, and redevelopment readiness.

This dataset is the 200-building dataset is:
- **The deal pipeline:** Each audit surfaces 3–5 conversations that eventually become Nimbus Realty mandates
- **The intelligence moat:** No competitor starts building this without a 3-year head start
- **The research publication asset:** The annual "Structural Decay" report is built from this data
- **The credibility proof:** When Nimbus meets RWA presidents or institutional investors, the dataset is proof of ground-level knowledge

---

## Dwarka CGHS Context

### What Is a CGHS
Cooperative Group Housing Society (CGHS): housing cooperative that collectively owns land allotted by DDA, on which members own flats. The society manages common areas; individual members own their flats.

Dwarka (sectors 1–23, approximately) has approximately 300–400 CGHS societies ranging from 20 to 200 flats per society.

### Vintage and Decay Profile
- Dwarka development phases: Sector 1–13 (1990s), Sector 14–23 (2000s)
- Oldest buildings: 30–35 years old in 2026
- Typical construction: load-bearing brick masonry (pre-2000) or RCC frame (post-2000)
- Common defects in 30+ year buildings: carbonation of concrete, rebar corrosion, plumbing failures, waterproofing breakdown, inadequate thermal insulation (none, by modern standards)
- Energy intensity: pre-1990 construction averages 120–180 kWh/sqm/yr vs. Passive House standard of <15 kWh/sqm/yr

### The Redevelopment Window
DDA's CGHS redevelopment policy (under MPD 2041):
- Societies can apply for enhanced FAR up to 3.5 if: minimum 67% resident consent, structural audit showing building beyond economic repair
- Transit-adjacent bonus: societies within 500m of Delhi Metro receive additional FAR incentive
- Minimum plot size for redevelopment: 2,000 sqm (most Dwarka CGHS qualify)

---

## Audit Methodology

### Phase 1: Structural Assessment
**Protocol:** IS 13935 (Indian Standard for Seismic Evaluation and Strengthening), supplemented by NDMA guidelines

**Elements assessed:**
1. Visual inspection — crack mapping, spalling, settlement, waterproofing failures
2. Carbonation depth test (phenolphthalein indicator) — determines rebar exposure risk
3. Rebound hammer test (Schmidt Hammer) — non-destructive compressive strength estimate
4. Cover meter scan (electromagnetic) — rebar cover depth measurement
5. Roof and terrace waterproofing condition
6. Plumbing system age and material (GI vs. CPVC)
7. Electrical system vintage (earthing, wiring insulation)

**Output:** Structural health score (0–100), maintenance vs. redevelopment economic threshold recommendation

### Phase 2: Thermal Envelope Assessment
**Protocol:** ECBC (Energy Conservation Building Code) 2017, supplemented by Passive House principles

**Elements assessed:**
1. Wall U-value estimation (thermal transmittance from material and thickness data)
2. Roof U-value (most critical — Delhi has extreme summer solar gain)
3. Window area and glazing type (single vs. double pane)
4. Air infiltration assessment (blower door optional at this stage; estimate from construction type)
5. HVAC system vintage, EER/ISEER rating
6. Actual electricity consumption from last 24 months (obtained from RWA records)

**Output:** Energy use intensity (EUI) estimate in kWh/sqm/yr, gap to ECBC 2017 baseline, gap to Passive House standard

### Phase 3: Consent and Social Dynamics
This is the intelligence that no technical audit firm collects:

1. RWA composition — how many flat owners are elderly (>65), how many are landlords vs. owner-occupants, how many are NRIs (hard to reach for consent)
2. Key opinion leaders — who are the 2–3 residents whose approval drives collective decisions
3. Financial health of RWA — outstanding maintenance dues, sinking fund balance
4. Previous redevelopment conversations — has anyone approached this society before? Why did it fail?
5. Litigations — any pending disputes between members, or with DDA/builder

**Data collection method:** Structured interview with RWA president and secretary (30–45 minutes). Often done as part of "preliminary feasibility meeting" — framed as value-add, not intelligence gathering.

### Phase 4: FAR Economic Model (Quick Version)
Using DDA policy and plot dimensions:

```
Plot area (sqm) × Current FAR = Existing BUA (sqm)
Plot area (sqm) × Permissible FAR = Permissible BUA (sqm)
Delta BUA = Permissible − Existing
Construction cost estimate = Delta BUA × ₹3,500–5,000/sqm
Sellable surplus area = Delta BUA − Resident upgrade allocation
Sellable value = Sellable surplus × Prevailing market rate (₹/sqm)
Development surplus = Sellable value − Construction cost − Relocation cost
```

This 30-minute model gives the society a rough sense of whether redevelopment is worth pursuing.

---

## Dataset Fields (Per Building Record)

```
Building ID: [CGHS-DWK-SECTOR-XXX]
Society name:
Sector:
Plot area (sqm):
Number of floors:
Number of units:
Year of construction:
Construction type: [load-bearing / RCC frame]
Structural health score (0–100):
Key structural defects: [list]
EUI estimate (kWh/sqm/yr):
U-value (roof): [W/m²K]
U-value (walls): [W/m²K]
Glazing type:
Current FAR utilised:
Permissible FAR (MPD 2041):
Development surplus estimate (₹ Cr):
Consent readiness score (0–10):
Approximate consent timeline (months):
RWA contact: [president name, phone — internal only]
Key blockers: [elderly holdouts, litigation, NRI owners, etc.]
Last audit date:
Auditor:
Next follow-up date:
Nimbus Realty pipeline status: [lead / active / mandate / not viable]
```

---

## Programme Economics

**Cost to build the 200-building dataset:**
- Auditor time: 2 auditors × 3 days/building × 200 buildings = 1,200 auditor-days
- At ₹3,000/day loaded cost = ₹36L total auditor cost
- Travel, equipment, software: ₹10L
- Total dataset cost: ~₹46L over 36 months

**Revenue from audit fees (at ₹2–5L per building):**
- 200 buildings × ₹3L avg = ₹60L (recovering the cost)
- The dataset itself — proprietary, irreplaceable — is the real asset

**Revenue approach:** First 20 buildings offered at ₹1–2L (subsidised to establish relationship and methodology). Subsequent buildings at full ₹3–5L. By building 50, Nimbus Certification has case studies and credibility to charge ₹5L+ for priority sectors.

---

## Target Coverage Map (36-month)

| Period | Sectors | Buildings | Cumulative |
|--------|---------|-----------|------------|
| Q1–Q2 2026 | Sector 10, 11 (pilot) | 20 | 20 |
| Q3–Q4 2026 | Sector 9, 12, 13 | 30 | 50 |
| 2027 | Sector 6, 7, 8, 14, 15 | 60 | 110 |
| 2028 | Sector 1–5, 16–19 | 60 | 170 |
| 2029 | Sector 20–23, gap-filling | 30 | 200 |

**Why Sectors 10 and 11 first:** Metro Phase 2 (Dwarka Sector 10–12 corridor) makes these the most FAR-advantaged zones. Highest development surplus. Easiest first Nimbus Realty case study.

---

## Falsification Conditions

**IF:** Fewer than 50% of RWAs approached agree to a building audit within the first 12 months  
**THEN:** Current approach (direct RWA approach) is insufficient. Pivot to: partner with RWA federations (Delhi CGHS Federation) for bulk audit programmes; offer group pricing. If still insufficient: change the product — offer RWA annual maintenance survey (lower barrier) rather than a redevelopment-oriented audit.

**IF:** Dataset collection reveals that >60% of Dwarka CGHS societies are NOT viable for redevelopment (below economic surplus threshold)  
**THEN:** The Dwarka redevelopment thesis has a smaller TAM than projected. Nimbus Realty pipeline narrows significantly. Expand dataset geography to Greater Noida, Faridabad, and Gurgaon CGHS societies immediately. Do not wait 36 months to discover this — assess viability by building 50.
