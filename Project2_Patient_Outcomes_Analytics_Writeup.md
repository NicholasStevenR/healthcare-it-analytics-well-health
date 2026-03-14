# Project 2: Patient Portal Engagement and Chronic Disease Management Analytics

**Employer:** WELL Health Technologies | **Role:** Data Analyst, Digital Health Analytics
**Methods:** XmR Control Chart (Patient Portal Engagement Rate) + p-Chart (CDM Target Achievement Rate)
**Tools:** Python (numpy, matplotlib), SPC, OntarioMD Patient Engagement Standards, Diabetes Canada CDM Guidelines

---

## Business Context

WELL Health's patient portal (integrated with WELL's EMR platforms) provides appointment booking, prescription refill requests, lab result access, and secure messaging across WELL's clinic network. Patient portal active engagement rate and chronic disease management (CDM) monitoring target achievement rate are primary digital health and quality KPIs aligned to OntarioMD patient engagement standards and Diabetes Canada CDM guidelines. This project applied SPC to 24 months of portal and CDM programme data spanning appointment booking (38.4%), prescription refills (24.4%), lab results (22.4%), and secure messaging (14.8%) to identify engagement drivers and CDM quality variation.

---

## XmR Analysis: Patient Portal Engagement Rate (X-bar = 42.4%)

The Individual (X) chart tracked the proportion of registered patients using the portal actively in the past 90 days. Control limits: X-bar ± 3σ (σ = MR-bar / 1.128).

**Out-of-Control Events:**

1. **Month 5 — COVID-19: Digital Health Adoption Surge (above UCL, 62.4%):** COVID lockdowns and mandatory telehealth transition drove a step-change in patient portal adoption. Patients who had never engaged with the portal began booking virtual appointments and accessing COVID test results digitally. Engagement rose 20.0pp above UCL. WELL activated a digital onboarding support team and online tutorial library to sustain new users through the initial adoption period.

2. **Month 14 — WELL Portal v3.0 and MyHealth Records Integration (above UCL, 58.4%):** Launch of WELL Portal v3.0 — featuring MyHealth Records integration (provincial health record access), improved mobile UX, biometric login, and real-time prescription status tracking — drove a second engagement surge 16.0pp above X-bar. The MyHealth Records integration was the single highest-rated new feature at 3-month post-launch patient survey (4.6/5.0 satisfaction score). Signal sustained for 5 consecutive months.

3. **Month 22 — Post-Pandemic Digital Fatigue and Engagement Normalisation (below LCL, 32.8%):** As COVID restrictions fully lifted and in-person care normalised, patients who had adopted the portal solely for pandemic-era virtual care began disengaging. Engagement fell 9.6pp below LCL. Analysis confirmed this as a structural demand normalisation rather than a platform issue — active appointment booking engagement remained elevated (+8pp above pre-COVID baseline) while lab result viewing (the lowest-value use case) drove the disengagement.

---

## p-Chart Analysis: Chronic Disease Management Target Achievement Rate (p-bar = 62.4%, n = 700/month)

The p-chart tracked the proportion of chronic disease patients (diabetes, hypertension, COPD) meeting annual monitoring targets (HbA1c testing, BP monitoring, spirometry, specialist referral completion). UCL/LCL: p-bar ± 3√(p-bar(1−p-bar)/n).

**Out-of-Control Events:**

1. **Month 6 — COVID-19: CDM Recall Appointments Cancelled (below LCL, 54.4%):** COVID restrictions caused the cancellation of routine CDM recall appointments across WELL's clinic network, as primary care capacity was diverted to COVID management. CDM target achievement fell 8.0pp below LCL as annual HbA1c, A1C, and BP monitoring lapsed for a large patient cohort. Corrective action: WELL activated virtual CDM recall — automated portal outreach with self-serve lab requisition and phone-based BP coaching for patients without home monitoring.

2. **Month 15 — WELL CDM Programme and Proactive Recall Automation (above UCL, 70.8%):** Launch of WELL's structured CDM programme — combining automated portal-based recall reminders, self-serve lab requisition, integrated CDM dashboard for physicians, and proactive pharmacist outreach for high-risk patients — drove CDM achievement 8.4pp above UCL. Signal sustained for 6 consecutive months; estimated 59 additional patients meeting annual monitoring targets per month at the study cohort volume.

3. **Month 23 — New Clinic Market: Unmanaged Chronic Disease Backlog (below LCL, 54.2%):** Rapid clinic acquisitions in new markets brought patient populations with lower baseline CDM engagement — including patients with 2-4 year gaps in chronic disease monitoring due to prior provider gaps. CDM achievement fell 8.2pp below LCL as newly acquired clinic patients were onboarded into WELL's CDM programme with significant monitoring backlogs. Response: dedicated CDM catch-up programme activated for new clinic markets, with enhanced recall frequency for patients with monitoring gaps.

---

## Key Findings & Impact

- WELL CDM programme drove the largest target achievement gain (+8.4pp, sustained 6 months), with an estimated 59 additional patients meeting annual targets per month — each representing prevention of an estimated 0.4 downstream ED visits annually (CIHI chronic disease ED visit estimate).
- Post-pandemic engagement normalisation SPC analysis disaggregated the below-LCL signal into declining low-value use cases (lab viewing) vs. stable high-value engagement (appointments), enabling WELL's product team to prioritise appointment booking feature investment over general engagement recovery strategies.
- COVID recall cancellation detection (Month 6 below-LCL) enabled virtual CDM recall programme deployment within 6 weeks — a capability subsequently retained as WELL's standard CDM outreach model, contributing to above-baseline CDM achievement in all post-pandemic periods.
- New clinic market CDM backlog analysis quantified the clinical integration challenge of WELL's acquisition strategy — informing a standardised 90-day CDM onboarding protocol adopted across all subsequent clinic acquisitions.
