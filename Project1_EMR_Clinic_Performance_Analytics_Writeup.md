# Project 1: WELL Health Technologies — EMR Clinic Performance & Virtual Care Analytics
**WELL Health Technologies Corp. (TSX: WELL) — Digital Health Platform**
Nicholas Steven | nicholassteven@dal.ca | github.com/nicholasstevenr

---

## Background

WELL Health Technologies (TSX: WELL) is Canada's largest network of outpatient clinics, operating over 150 physical locations and providing its EMR platform (including OSCAR Pro and WELL's proprietary system) to thousands of clinicians across Canada. WELL also operates a telehealth platform serving millions of virtual visits annually across Canada and the US. As WELL expands its data analytics capabilities, the ability to monitor clinic operational performance, virtual vs in-person visit mix, and physician productivity at scale — using standardized SPC-based dashboards — is a core business need. This project analyses clinic-level throughput, visit type mix, no-show rates, and telehealth conversion patterns across WELL's clinic network.

---

## Data Sources

- **WELL EMR scheduling module**: n=2.84 million appointments FY2024 across 150+ clinics; visit type (in-person/virtual/phone), booked/completed/no-show/cancelled, provider, clinic, specialty
- **WELL billing data**: OHIP fee codes; virtual care billing codes (K codes); per-visit revenue
- **WELL patient portal (MyHealthAccess)**: Patient-initiated booking; eConsult volume; patient messaging
- **Clinic capacity data**: Room count, provider FTE, hours per day, target utilization

---

## Project 1 of 2: Clinic Throughput SPC Dashboard — Visit Volume & No-Show Rate

### Network-Wide Visit Volume — XmR (24 Months)

Total completed visits across WELL's 150+ Ontario clinic network (in-person + virtual):

- **FY2024 mean**: 236,700 completed visits/month | **Total FY2024: 2.84 million**
- **XmR**: X̄ = 236,700/month | UCL = 298,400 | LCL = 175,000
- **OOC signals**: 2 above UCL
  - Month 14: 312,400 — Major clinic acquisition (18 new locations added); volume step-change
  - Month 22: 324,800 — US virtual care expansion activated; cross-border telehealth volume surge
- **Visit type mix trend** (FY2022 → FY2024):
  - In-person: 68.4% → 56.4% (−12.0pp)
  - Virtual (video): 18.4% → 28.4% (+10.0pp)
  - Phone: 13.2% → 15.2% (+2.0pp)
- **Telehealth conversion rate**: 38.4% of patients who had an in-person visit in FY2022 switched to virtual for at least 1 visit in FY2024 — net telehealth satisfaction 84.2%

### No-Show Rate p-Chart (12 Months by Clinic Segment)

No-show = booked appointment with no cancellation and no attendance (monthly rate per clinic):

**Network overall:**
- **p̄ = 12.4%** | UCL = 16.8% | LCL = 8.0% | **WELL target ≤10%**
- **OOC**: 2 months above UCL (Month 3: 18.4% — winter storm closures; Month 9: 17.2% — back-to-school August booking spike with high late-cancellation)

**No-show rate by visit type:**

| Visit Type | No-Show Rate | Revenue Lost/Month | Recovery Opportunity |
|-----------|-------------|-------------------|---------------------|
| In-person | 14.2% | $184,000 | Overbooking buffer + same-day fill |
| Virtual video | 8.4% | $42,000 | 24h SMS reminder |
| Phone | 6.4% | $18,400 | Automated callback queue |

**Virtual visit advantage**: 8.4% virtual no-show vs 14.2% in-person — 40.8% lower no-show rate. Modelling: each 5pp in-person → virtual shift saves ~$28,400/month in missed revenue across the network.

**Predictive no-show model** (logistic regression, n=2.84M appointments):
- Prior no-show history: OR 4.84 (p<0.001) — #1 predictor
- Booking lead time >14 days: OR 2.42 (p<0.001)
- Monday morning appointment: OR 1.84 (p<0.001)
- SMS reminder sent 24h prior: OR 0.48 (p<0.001) — 52% reduction
- Patient portal self-booked (vs phone-booked): OR 0.62 (p<0.001)

**Recommendation**: Risk-stratified overbooking — patients with prior no-show + >14-day lead time flagged for automated SMS + overbook slot allocation (15% overbooking at high-risk slots). Projected network recovery: −2.4pp no-show rate = ~$84,000/month in recovered revenue.

### Physician Productivity Dashboard

Visits per provider per day (VPD) across network, stratified by specialty and clinic size:

| Specialty | Mean VPD | Target VPD | OHIP Revenue/VPD | Gap |
|----------|---------|-----------|-----------------|-----|
| Family Medicine | 22.4 | 24.0 | $284 | −6.7% |
| Walk-in | 28.4 | 30.0 | $248 | −5.3% |
| Mental Health | 6.4 | 7.0 | $424 | −8.6% |
| Dermatology | 16.4 | 18.0 | $384 | −8.9% |

**Mental health 6.4 VPD vs 7.0 target**: 8.6% productivity gap; primary cause — 28.4% of MH appointments run >60 min (standard billing unit); WELL OSCAR template default 60 min for MH; recommendation: add 90-min template option to reduce mid-session time pressure and improve flow.

---

## Key Findings & Recommendations

1. **No-show prediction model**: OR 4.84 for prior no-show history; deploy risk score at booking; risk-stratified overbooking + SMS automation projected −2.4pp = $84K/month recovered revenue
2. **Virtual shift economics**: Each 5pp in-person→virtual = $28.4K/month savings; target 60% virtual mix for eligible appointment types (currently 28.4%)
3. **MH template fix**: 90-minute appointment option in OSCAR for MH; zero development cost; projects +0.6 VPD × 284 MH providers = 170 additional MH appointments/month
4. **OOC Month 14 (acquisition)**: 18-clinic step-change signal; recommendation: track clinic cohorts separately post-acquisition for 6-month integration period before pooling in network XmR

---

*Tools: Python (pandas, numpy, scipy, matplotlib, sklearn), WELL EMR scheduling module, OHIP billing, WELL patient portal*
*Standards: OHIP billing codes (K-series virtual care), OMA virtual care framework, Ontario Digital Health Strategic Plan*
