# Inter-Company Loan Mechanics — Singapore HoldCo to Indian OpCos

**Last Updated:** May 2026  
**Jurisdiction:** Singapore → India  
**Regulatory framework:** FEMA ECB Regulations | India-Singapore DTAA | Income Tax Act Section 92

---

## Purpose

Singapore HoldCo lends capital to Indian OpCos at arm's-length rates. The Indian OpCo deducts interest expense (reducing Indian taxable income); Singapore HoldCo receives interest at Singapore's 17% rate (or lower with partial exemption). The differential in effective rates creates legitimate tax efficiency without treaty abuse.

This is the standard mechanism used by every multinational with an Indian subsidiary. It is not aggressive tax planning — it is conventional corporate treasury management.

---

## Legal Framework

### FEMA External Commercial Borrowing (ECB) Regulations
Loans from a Singapore entity (foreign lender) to an Indian company are ECB under FEMA 2000.

**ECB Track I (most relevant for Nimbus):**
- Minimum average maturity: 3 years for loans up to USD 50M
- All-in cost ceiling: benchmark rate + 300 bps (for Track I)
- Benchmark rate: 6-month SOFR (previously LIBOR)
- Eligible borrowers: Indian companies, Indian LLPs
- Eligible lenders: Entities in FATF-compliant jurisdictions — Singapore qualifies

**ECB Track III (Rupee Denominated Bonds — Masala Bonds):**
- Alternative structure: rupee-denominated loan, currency risk stays in India
- Avoids currency risk for Indian OpCo (no FOREX exposure on repayment)
- Less common for intra-group; typically used for public market instruments

### Arm's-Length Pricing (Transfer Pricing — Section 92 IT Act)
All inter-company transactions must be at arm's length. Loan interest rate must be within the arm's-length range.

**Arm's-length rate determination:**
1. Comparable uncontrolled price (CUP) method: find comparable third-party loans
2. For Indian real estate sector: current arm's-length range approximately 10–13% for INR loans, or SOFR + 250–350 bps for USD-denominated
3. Document the benchmarking study annually — mandatory for related-party transactions above INR 1 Cr

**Transfer pricing documentation (Section 92D):**
- Mandatory if aggregate related-party transactions > INR 1 Cr in financial year
- Country-by-Country reporting triggered at consolidated group revenue > INR 5,319 Cr (not relevant yet)
- Engage a Big 4 TP team or mid-tier specialist (S.R. Batliboi, Grant Thornton India)

---

## Mechanics of the Loan Structure

### Loan Agreement Requirements
```
Parties:
  Lender: NIMBUS CORP Pte. Ltd., Singapore (UEN: xxxxxxxxx)
  Borrower: [Nimbus Certification / Nimbus Realty / Nimbus Living] Pvt. Ltd.

Key terms:
  Principal: [Amount in USD or INR]
  Interest rate: SOFR (6M) + 300 bps p.a. [or fixed INR rate within TP range]
  Maturity: Minimum 3 years (Track I ECB requirement)
  Repayment: Bullet or amortising schedule
  Security: Unsecured (related party)
  Governing law: Singapore (for international enforceability)
```

### Withholding Tax on Interest
- India withholds tax on interest paid to Singapore entity: 15% under India-Singapore DTAA (vs. 40% standard rate for foreign companies)
- Net interest received by Singapore HoldCo: after 15% Indian WHT
- Singapore grants credit for Indian WHT against Singapore tax liability
- Effective Singapore tax on interest income: 17% − 15% credit = approximately 2% net additional Singapore tax

**Example calculation:**
```
Indian OpCo borrows USD 1M at 11% from Singapore HoldCo
Annual interest: USD 110,000
India WHT at 15%: USD 16,500
Net received in Singapore: USD 93,500
Singapore tax at 17%: USD 18,700
Less: India WHT credit: USD 16,500
Net Singapore tax payable: USD 2,200
Total tax on USD 110,000 interest: USD 18,700 (effective 17%)
vs. India corporate rate (25.17%) if lender were Indian: USD 27,687
Tax saving vs. domestic loan: USD 8,987 per year per USD 1M
```

---

## Implementation Sequence

### Year 1 (2026): Structure Setup
- [ ] Incorporate Singapore Pte. Ltd.
- [ ] Execute intra-group loan agreement once Indian OpCo has funding need
- [ ] File ECB Form (Form ECB) with RBI via AD bank within 7 days of drawdown
- [ ] Obtain Loan Registration Number (LRN) from RBI
- [ ] Engage TP documentation specialist before first interest payment

### Year 2+ (2027+): Ongoing Compliance
- [ ] File Form ECB-2 monthly with RBI (statement of ECB transactions)
- [ ] Update TP documentation annually (benchmarking study)
- [ ] File Form 15CA/15CB for every interest remittance
- [ ] Singapore HoldCo: recognise interest income in Singapore P&L

---

## Practical Sequencing for Nimbus

**Phase 1 (2026–2028):** Indian OpCos bootstrap on founder equity (minimal amounts — ₹5–10L each). No ECB needed yet. Singapore HoldCo holds IP and receives royalties once revenue starts.

**Phase 2 (2028–2030):** First Nimbus Realty project requires ₹5–15 Cr capital. Singapore HoldCo extends ECB of USD 600K–1.8M to Nimbus Realty. Rate: SOFR (currently ~5.3%) + 300 bps = ~8.3%.

**Phase 3 (2030+):** AIF Fund I raises institutional capital. ECB becomes less relevant — AIF provides equity capital directly. Singapore entity transitions to GP role.

---

## Risk Factors

| Risk | Probability | Impact | Mitigation |
|------|-------------|--------|------------|
| RBI changes ECB all-in cost ceiling | Medium | Medium — need to reprice | Build floating rate clause in loan agreement |
| Transfer pricing adjustment by Indian tax authority | Low-Medium | High — disallowance of interest deduction | Robust annual TP documentation; benchmark proactively |
| Singapore entity classified as PE in India | Low | High — Indian taxes apply on Singapore income | Ensure Singapore entity has independent substance (board meetings in Singapore, Singapore-based decisions) |
| FOREX risk (USD loan, INR revenues) | High | Medium | Consider INR-denominated ECB (masala bond structure) if INR loan rates are acceptable |

---

## Falsification Conditions

**IF:** RBI restricts ECB for real estate sector entities (it has done so historically — check current negative list)  
**THEN:** Use alternative: shareholder loans under compulsory convertible debentures (CCDs), which are treated as equity under FEMA. Indian entity issues CCDs to Singapore HoldCo. No ECB restrictions apply. Tax treatment changes: no interest deduction; but avoids 15% WHT.

**IF:** Transfer pricing audit results in disallowance of interest deduction in Indian OpCo  
**THEN:** Engage Big 4 TP practice for APA (Advance Pricing Agreement) with Indian tax authority. APA locks in the agreed TP rate for 5 years.
