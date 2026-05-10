# Software Stack Learning Path

**Last Updated:** May 2026  
**Sequence:** SketchUp → Revit → Rhino/Grasshopper  
**Supplementary:** Lumion (visualisation), Blender (rendering), PHPP (energy modelling)

---

## Tier 1 — SketchUp (Current Focus)

**Purpose:** Fast 3D conceptual modelling. Best for: early design exploration, client communication, site analysis, quick massing studies.

**Why SketchUp first:**
- Low barrier to entry — intuitive for architects without prior 3D experience
- Fast iteration — can model a building in hours, not days
- Interoperable: exports to Revit, Rhino, Lumion, LayOut

**Learning resource:** Balkan Architect's SketchUp tutorials (YouTube) — comprehensive, architecture-specific, free.

**Proficiency milestones:**
- [ ] Month 1: Basic solid modelling, component library, scenes and styles
- [ ] Month 2: Site modelling with topography, sun/shadow analysis
- [ ] Month 3: Full building model with internal spaces, sections, elevations
- [ ] Month 4: Presentation quality with LayOut (SketchUp's 2D documentation tool)

**Current Angaan project:** Model in SketchUp first — validate massing, test the atrium section, study sun angles at summer and winter solstice for each facade.

---

## Tier 2 — Revit (2026–2027)

**Purpose:** Building Information Modelling (BIM). Best for: construction documentation, coordination with structural/MEP engineers, regulatory submission drawings, quantity take-off.

**Why Revit second:**
- Nimbus Realty projects will require BIM coordination with contractors
- Nimbus Certification's PHPP integration: Revit's built-in energy analysis tools connect to IDA ICE (energy simulation) and to PHPP-compatible exports
- Industry standard: every large contractor and consultancy works in Revit

**Learning resource:** Balkan Architect's Revit Architecture learning series (mentioned in master prompt). Also: Autodesk's free student licence through GGSIPU institutional access.

**Proficiency milestones:**
- [ ] Month 1: Revit fundamentals — walls, floors, roofs, doors/windows families
- [ ] Month 2: Sections, elevations, schedules, sheets
- [ ] Month 3: Families creation (custom components for Passive House elements)
- [ ] Month 4: MEP coordination (linking structural and MEP models)
- [ ] Month 5: Energy analysis export and PHPP integration workflow

**The PHPP integration workflow:**
1. Model building in Revit with accurate wall, window, and roof assemblies
2. Export area schedules from Revit (floor areas, facade areas, window areas by orientation)
3. Input these areas into PHPP manual or using Grasshopper-PHPP connector plugin
4. Iterate: change Revit model → re-export → update PHPP → verify thresholds

---

## Tier 3 — Rhino + Grasshopper (2027–2028)

**Purpose:** Parametric and computational design. Best for: complex geometry, generative design, performance-driven optimisation, fabrication data for Manufacturing OpCo.

**Why Rhino/Grasshopper third:**
- After SketchUp (form) and Revit (documentation), Rhino/Grasshopper enables parametric optimisation
- VARUNA's Multi-Vimana skyline is a parametric design problem — the stacking of Vimana heights, setbacks, and profiles needs computational tools
- Manufacturing OpCo CNC production: Grasshopper can generate CNC toolpaths for complex components
- Passive House: Grasshopper + Ladybug/Honeybee (environmental analysis plugins) enable solar, wind, and thermal analysis integrated with building geometry

**Learning resources:**
- Rhino: McNeel's official tutorials
- Grasshopper: Paramarch (YouTube channel, architecture-specific)
- Ladybug Tools: ladybug.tools documentation + Discourse forum

**Proficiency milestones (over 12 months):**
- [ ] Month 1–2: Rhino fundamentals — NURBS surfaces, solid modelling, Boolean operations
- [ ] Month 3–4: Grasshopper basics — parameters, data trees, basic algorithms
- [ ] Month 5–6: Grasshopper + Ladybug: sun path analysis, wind rose, shadow analysis
- [ ] Month 7–9: Grasshopper + Honeybee: energy simulation (EnergyPlus integration)
- [ ] Month 10–12: CNC fabrication workflows — generate G-code from Grasshopper for Indefur CNC

---

## Tier 4 — Lumion (Visualisation)

**Purpose:** Architectural visualisation — photorealistic renders, walkthroughs, site context visualisation.

**Learning resource:** Lumion Instructor (mentioned in master prompt) — comprehensive official tutorials.

**Usage in Nimbus:**
- CGHS redevelopment proposals: Lumion walkthrough showing residents what the new building looks like
- VARUNA white paper: renders of the Godavari Promenade, the Multi-Vimana skyline, the Cultural Quarter
- Nimbus Living marketing: senior residents visualised in the VARUNA campus

**Note on render quality:** Lumion is fast (real-time rendering) but not photorealistic at the highest end. For the VARUNA white paper and senior living marketing, consider supplementing with Enscape (integrated with Revit, also real-time) or V-Ray (slower, more photorealistic).

---

## Tier 5 — Blender (with MCP Connector)

**Purpose:** High-quality rendering, animation, and fabrication visualisation. The MCP connector allows Claude/AI integration for automated scene generation.

**Usage:**
- Complex product visualisation for Manufacturing OpCo components
- Cinematic renders for VARUNA presentations
- Animation: walkthrough of the Angaan therapeutic garden sequence

**Learning path:**
- Blender Guru's "Blender for Beginners" (YouTube) — the best free introduction
- Architecture-specific: Arrimus 3D, Chris Prenninger (architectural visualisation in Blender)
- MCP connector: enables AI-driven scene modification — can automate material application, lighting setup, camera animation

**Note:** The MCP connector for Blender is mentioned in the master prompt as a specific tool of interest. This allows Claude Code to directly interact with Blender scenes — potentially enabling automated batch rendering of VARUNA visualisation assets. This is a Phase 2 capability (2028+) when the VARUNA white paper requires high-production visualisation.

---

## PHPP — Energy Modelling (Non-Negotiable for Nimbus Certification)

**See:** `passive-house-technical-standards.md` for detailed PHPP operational guidance.

**Summary learning path:**
1. PHI online training: "Passive House Designer/Consultant" course (€800 approximately)
2. Practice: model the Angaan project in PHPP
3. Practice: model a representative Dwarka CGHS building in PHPP
4. Certification: PHI Certified Passive House Consultant (CPHC) exam — after 2 years of PHPP practice

**Timeline:** Begin PHI training in 2026; achieve CPHC certification by 2028.

---

## Falsification Conditions

**IF:** The SketchUp → Revit → Rhino sequence proves too slow for the design workflow (too many software transitions for iterative design)  
**THEN:** Evaluate: ArchiCAD (single BIM tool replacing both SketchUp and Revit; better for small firms); or FormZ (conceptual to BIM in one tool). The sequence is a recommendation, not a prescription.

**IF:** Rhino/Grasshopper + Ladybug produces significantly different energy performance results from PHPP  
**THEN:** Use PHPP as the certification standard (PHI requires it); use Grasshopper/Ladybug for early-stage design guidance only. The two tools have different calculation methodologies — Ladybug uses EnergyPlus (detailed dynamic simulation); PHPP uses simplified quasi-static calculation. Both are valid; PHPP is the certification standard.
