# Variable Capital Company (VCC) — Structure Analysis

**Last Updated:** May 2026  
**Jurisdiction:** Singapore (MAS regulated)  
**Trigger for conversion:** AUM > SGD 50M (~₹315 Cr at current rates)

---

## What Is a VCC

The Variable Capital Company (VCC) is a Singapore corporate structure introduced by the Variable Capital Companies Act 2018, operational from January 2020. It is specifically designed for collective investment schemes and fund vehicles.

**Key difference from Pte. Ltd.:**
- Pte. Ltd.: share capital cannot reduce below issued capital; dividends limited to profits
- VCC: capital is variable — shares can be redeemed/issued at NAV; dividends payable from capital; sub-fund structures possible

**The critical advantage for Nimbus:** A single VCC can house multiple sub-funds, each ring-fenced from the other. One VCC = Nimbus Realty Fund I, Nimbus Realty Fund II, Nimbus Living Fund — all under one MAS-registered umbrella with separate NAV calculation and investor registers.

---

## VCC Requirements

### Must Have a Licensed Fund Manager
- VCC must be managed by a MAS-licensed fund manager (Capital Markets Services licence holder)
- OR managed by a Singapore-registered exempt fund manager (AUM < SGD 250M, < 30 qualified investors)
- **Practical path for Nimbus:** Operate as exempt fund manager initially; obtain full CMS licence as AUM approaches SGD 250M

### Eligible Fund Structures Under VCC
- Open-ended (variable NAV, redemption on demand) — typical for liquid strategies
- Closed-ended (fixed capital commitment period, no redemption) — appropriate for real estate
- **Nimbus structure:** Closed-ended sub-funds (10-year life with 2-year extensions, standard for real estate PE)

### VCC Regulatory Requirements
- Annual audit mandatory
- Register of beneficial owners (not public — filed with MAS)
- Minimum one Singapore-resident director
- Must appoint qualified Singapore company secretary
- Annual filing with ACRA
- AML/CFT compliance programme mandatory

### Approved Fund Structures Under VCC
- Exemption from dividend restrictions applicable to normal companies
- Tax transparency option: VCC can elect to be treated as transparent for Singapore tax purposes (look-through to investors)
- Currently: MAS has approved both open and closed VCC structures for real estate funds

---

## VCC vs. Alternative Structures

| Structure | Jurisdiction | Best For | Nimbus Fit |
|-----------|-------------|----------|------------|
| Singapore VCC | Singapore | Multi-strategy fund platform | Target structure at scale |
| Cayman LP | Cayman Islands | International institutional LPs | Parallel structure for offshore LPs |
| GIFT City AIF Cat II | India / IFSC | Indian institutional LPs | Domestic capital window |
| Singapore Pte. Ltd. | Singapore | Operating company, simple holding | Current structure (2026) |
| Mauritius GBC | Mauritius | Legacy India treaty flows | Suboptimal post-2016 DTAA amendment |

**Conclusion:** Singapore Pte. Ltd. now → Singapore VCC when fund economics justify the administrative overhead (~SGD 15,000/yr in additional compliance cost).

---

## Sub-Fund Architecture (Target State)

```
NIMBUS CORP VCC (Singapore)
├── Sub-Fund A: Nimbus Realty Fund I (₹500 Cr target, closed-ended, 10yr)
│   └── Assets: Delhi NCR CGHS redevelopment projects
├── Sub-Fund B: Nimbus Realty Fund II (₹1,000 Cr target, closed-ended, 10yr)
│   └── Assets: Delhi NCR + Andhra Pradesh projects
├── Sub-Fund C: Nimbus Living Fund (₹300 Cr target, closed-ended, 12yr)
│   └── Assets: Senior living development assets
└── Sub-Fund D: VARUNA Development Fund (₹2,000 Cr target, closed-ended, 15yr)
    └── Assets: VARUNA City infrastructure and development
```

**Ring-fencing:** Each sub-fund's assets and liabilities are legally segregated. If Sub-Fund A has a bad project, Sub-Fund C investors are protected. This is the LP protection mechanism that institutional investors require.

---

## Tax Treatment

### Singapore-Level
- VCC elected as transparent: no Singapore-level tax; investors taxed in home jurisdiction
- VCC not elected as transparent: 17% Singapore corporate rate on fund income; but dividend exemptions and partial tax exemptions reduce effective rate

### India-Level
- Capital gains from Indian real estate held through Singapore VCC: subject to India-Singapore DTAA capital gains provisions
- Post-2017 DTAA amendment: capital gains from India-sited immovable property taxable in India regardless of Singapore residence of fund
- **Practical implication:** Structure Indian assets within Indian AIF (GIFT City or domestic SEBI-registered) with Singapore VCC as GP/anchor investor, not as direct asset holder

### Optimal Tax Architecture
```
Singapore VCC (LP interests, GP economics, carry)
    ↓ (GP stake, co-investment)
Indian AIF Category II (SEBI / IFSCA registered)
    ↓ (fund investments)
Indian SPVs (Special Purpose Vehicles, Pvt. Ltd.)
    ↓ (direct asset holding)
Delhi NCR / Andhra Pradesh real estate assets
```

This structure means:
- Singapore VCC holds GP interest + carry entitlement
- Indian AIF holds LP interests + makes investments
- Indian tax applies at SPV level on asset income
- Carry flows Singapore → VCC → Bhavishya (personal) at Singapore rates

---

## Conversion Timeline and Trigger

| Trigger | Action |
|---------|--------|
| AUM > SGD 10M (₹63 Cr) | Begin VCC legal analysis; engage MAS-licensed manager |
| AUM > SGD 25M (₹158 Cr) | File VCC registration; maintain Pte. Ltd. in parallel |
| AUM > SGD 50M (₹315 Cr) | Complete migration to VCC; retire Pte. Ltd. structure |
| AUM > SGD 250M (₹1,575 Cr) | Apply for full CMS licence; exit exempt fund manager status |

---

## Falsification Conditions

**IF:** MAS changes VCC regulations to require full CMS licence from inception (currently exempt below SGD 250M)  
**THEN:** Estimated additional compliance cost SGD 200,000+/yr. Evaluate Cayman LP as primary fund vehicle with Singapore entity as GP only.

**IF:** India-Singapore DTAA capital gains provisions are amended to eliminate carry flow benefits  
**THEN:** Restructure carry entitlement to accrue at Indian level (within AIF structure). Singapore entity retains management fee income only.
