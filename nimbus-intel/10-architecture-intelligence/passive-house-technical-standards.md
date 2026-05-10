# Passive House Technical Standards — India Application

**Last Updated:** May 2026  
**Standard:** PHI (Passive House Institute), Darmstadt, Germany  
**India context:** Hot Dry climate (Delhi) + Warm Humid (Kakinada/VARUNA)

---

## The Core Performance Parameters

### Energy Demand

| Parameter | PHI Classic | PHI Plus | PHI Premium | VARUNA Target |
|-----------|-------------|----------|-------------|--------------|
| Heating demand | ≤15 kWh/m²yr | ≤15 | ≤15 | ~8 kWh/m²yr |
| Cooling demand | ≤15 kWh/m²yr | ≤15 | ≤15 | ≤12 kWh/m²yr |
| Primary energy (non-renewable) | ≤60 | ≤45 | ≤30 | ≤35 kWh/m²yr |
| Renewable energy generation | — | ≥60 | ≥120 | ≥70 kWh/m²yr |
| Air tightness (n50) | ≤0.6 ACH | ≤0.6 | ≤0.6 | ≤0.6 ACH |

### Thermal Comfort
- No surface temperature < 17°C in winter (prevents condensation)
- Operative temperature <26°C in summer (without mechanical cooling — aspirational; requires MVHR with summer cooling capability in Delhi)

---

## Delhi Application (Hot Dry Climate)

**The primary challenge:** Delhi summer temperatures reach 42–47°C. The Passive House goal of ≤15 kWh/m²yr cooling demand requires:
- Super-insulated roof (U-value ≤0.10 W/m²K): 200mm+ polyisocyanurate insulation
- Super-insulated walls (U-value ≤0.15 W/m²K): 150mm+ EPS or mineral wool in the wall assembly
- High-performance glazing: triple-pane with low-e coating; g-value ≤0.30 (blocks solar radiation)
- Mechanical ventilation with heat recovery (MVHR): filters Delhi's particulate matter (AQI often >200) while recovering 80%+ of the energy in exhaust air
- External shading: automated solar blinds on south and west facades, deployed during peak summer hours

**The Delhi MVHR premium:**
In Europe, MVHR is primarily about heat recovery in winter. In Delhi, MVHR provides:
1. Heat recovery in winter (same as Europe)
2. **Air quality (all year):** Filters PM2.5, PM10, NO2 — Delhi air quality is a public health emergency. A Passive House building with MVHR provides genuine clean air, not just filtered air.
3. Summer cooling: MVHR can be combined with a ground heat exchanger (buried pipes) that pre-cools incoming air using the stable ground temperature (~25°C in Delhi) before it enters the building

**The marketing insight:** In Delhi, the MVHR's air quality benefit is more compelling than the energy savings. "Your children breathe filtered air at all times, independent of Delhi's AQI" is a more powerful pitch than "you save ₹2,500/month on electricity."

---

## VARUNA Application (Warm Humid, Kakinada)

**The primary challenge:** Kakinada is warm-humid (not hot-dry like Delhi). The challenge is latent heat — the moisture in the air, not just the sensible temperature.

**Passive House in warm-humid climate:**
- Cooling demand: ≤15 kWh/m²yr is achievable with careful design
- Dehumidification is the critical energy load — controlling humidity is harder than controlling temperature
- MVHR in humid climates: use enthalpy heat exchanger (recovers heat AND moisture simultaneously) — critical for humid climates
- Natural ventilation strategy: different from Delhi. In Kakinada, night purge ventilation is possible year-round. Cross-ventilation with deep overhangs is more viable.
- Solar panels: Kakinada has excellent solar irradiation — Passive House Premium is achievable

**The Godavari MVHR integration:**
The Godavari river provides a natural thermal sink. Ground source heat exchange from the Godavari-adjacent water table allows:
- Summer: pre-cool incoming air to 28°C before entering building (reducing cooling load)
- Winter: pre-heat incoming air (minimal need in Kakinada)
This is the VARUNA-specific climate innovation that no other Indian location can replicate.

---

## PHPP Operation Guide (Key Skills)

**PHPP (Passive House Planning Package)** is the calculation tool for Passive House design. Every Nimbus Certification staff member must be proficient.

**Key PHPP modules to master:**

1. **Climate data:** Input the correct climate file for the project location. PHI provides climate files for global locations; Indian locations may require custom files using IMD data.

2. **Building envelope:** Input wall, roof, floor constructions with U-value calculations. PHPP calculates thermal bridges automatically if the construction details are input correctly.

3. **Windows:** Input window frame width, centre-of-glass U-value, edge-of-glass U-value, g-value (solar heat gain). Window specification is the most impactful single design decision.

4. **Ventilation:** Input MVHR efficiency (manufacturers provide ISO 9241 test data). PHPP calculates heat recovery based on flow rates and efficiency.

5. **Shading:** Input overhangs, adjacent buildings, and vegetation shading for each facade. Critical for hot climates — cooling demand is strongly influenced by shading.

6. **Primary energy:** Input the primary energy factors for grid electricity, natural gas, biomass (these vary by country and year — use current Indian grid factor, approximately 0.82 kgCO2/kWh in 2026).

7. **Verification:** Run the cooling and heating demand calculations. Iterate design until thresholds are met.

**Learning resource:** PHI offers PHPP training courses online (English). Complete the "PHPP 10 for Warm Climates" training before beginning any project.

---

## Building Physics — Key Concepts

### Thermal Bridge
A thermal bridge is a part of the building envelope where heat flows more rapidly than through the surrounding envelope. Examples:
- Balcony slab connection through the insulated wall
- Window frame at the edge of an insulation layer
- Steel column through the thermal envelope

**Thermal bridge correction:** Every thermal bridge adds to the heating/cooling load. PHPP accounts for thermal bridges using Ψ (psi) values (linear thermal transmittance) and χ (chi) values (point thermal transmittance).

In India: Most conventional construction has severe thermal bridges (exposed concrete columns, metal window frames without thermal break). Passive House construction requires thermal bridge-free detailing — an entirely different construction philosophy.

### Air Tightness
The 0.6 ACH target (air changes per hour at 50 Pa pressure) means the building loses less than 0.6 volumes of air per hour when tested at 50 pascals differential pressure.

**Why this matters in Delhi:** Conventional Indian construction is extremely leaky — old windows, unsealed penetrations, air gaps around services. This leakage brings in:
- Unfiltered polluted Delhi air (bypassing the MVHR)
- Humidity (adding to cooling/dehumidification load)
- Dust (significant in Delhi)

Achieving 0.6 ACH in Indian construction requires:
- Airtight membrane behind the internal plaster
- Fully sealed window frames
- Sealed penetrations for all services (plumbing, electrical)
- Blower door test to verify — this is the non-negotiable final quality control step

---

## Falsification Conditions

**IF:** The 0.6 ACH air tightness target cannot be achieved with Indian construction practice (contractors are unable to execute the required detailing)  
**THEN:** EnerPHit standard (for retrofit): 1.0 ACH. This is more achievable with less skilled construction. Accept EnerPHit as an intermediate standard for the first 10 projects; train contractors toward the full Passive House standard. The market sees EnerPHit as a meaningful premium over conventional — sufficient for pricing power.

**IF:** PHPP climate files for Delhi and Kakinada produce unrealistic results (overestimating or underestimating loads significantly)  
**THEN:** Commission custom climate files using IMD (Indian Meteorological Department) historical data. PHI provides guidance on custom climate file creation. This is a one-time investment that improves all future project modelling.
