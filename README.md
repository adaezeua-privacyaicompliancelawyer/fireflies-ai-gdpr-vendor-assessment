# AI Vendor Due Diligence and Contract Negotiation Schedule: Fireflies.ai
**Author:** Adaeze Udebuana, CIPP/E, AIGP | Common-Law Qualified Lawyer (BL & LLB)  
**Frameworks Applied:** EU GDPR, EU AI Act (Art. 4, 5 & 50), Schrems II / EU-US DPF, ISO/IEC 42001, EDPB WP 248

Happy to go through the report clause by clause with anyone weighing up an AI meeting assistant. [LinkedIn](https://www.linkedin.com/in/adaeze-udebuana-cipp-e-aigp-b4099316a)

## Executive Verdict

**Status: Not Deployable Under Standard Terms (Conditional Go on Business/Enterprise Plans Only)**

Fireflies.ai's standard Terms of Service grant the vendor a perpetual, irrevocable, sublicensable licence over all meeting content. A controller cannot accept that clause and still meet its GDPR obligations. Conditional deployment is viable strictly on Business or Enterprise plans, subject to executing the proposed DPA and ToS amendments, completing a Transfer Impact Assessment (TIA) for each sub-processor relying on SCCs, and conducting a Data Protection Impact Assessment (DPIA) prior to production rollout. Free and Pro tiers carry unacceptable regulatory exposure for EU/EEA personal data.

---

## Regulatory and Contractual Scope

This assessment evaluates **Fireflies.ai Corp.** (a US-based AI meeting assistant routing data through 16 US sub-processors, including 6 third-party LLM and audio providers) across six vendor governance documents:
* Data Processing Addendum (March 6, 2026)
* Terms of Service and Privacy Policy (September 28, 2026)
* Business User Supplemental Terms, Sub-Processor List, and Security Documentation (SOC 2 Type II and ISO/IEC 42001)

---

## Risk Matrix Summary

| Risk Area | Legal / Contractual Basis | Severity | Core Finding and Required Remediation |
| :--- | :--- | :--- | :--- |
| **Broad Licence Grant** | ToS s.5(b) | **CRITICAL** | Perpetual, irrevocable, sublicensable licence and moral rights waiver surviving account deletion. **Fix:** Scope strictly to service delivery and remove the moral rights waiver. |
| **Voice and Biometric Data** | GDPR Art. 9 / BIPA | **HIGH** | Sub-processor AssemblyAI extracts voice characteristics for speaker diarisation. **Fix:** Obtain written confirmation of ephemeral processing (no persistent voiceprints) or prohibit diarisation for EU data subjects. |
| **US Sub-Processor Concentration** | Schrems II / GDPR Ch. V | **HIGH** | All 16 sub-processors are US-based (OpenAI, Anthropic, Groq, Baseten, Perplexity, ElevenLabs). **Fix:** Confirm DPF status, complete TIAs (FISA 702 / EO 12333) for those relying on SCCs and mandate EU hosting via Anthropic EU and Enterprise Private Storage. |
| **Derived and De-Identified Data** | ToS s.5(c) / DPA s.2.6 | **HIGH** | Permits internal analytics and product improvement without meeting GDPR Recital 26 anonymisation thresholds. **Fix:** Carve out all meeting audio, transcripts, and summaries. |
| **Open-Ended Service Data** | DPA s.2.7 | **HIGH** | Excludes operational and metadata from DPA safeguards under an open-ended definition. **Fix:** Enforce a closed-list definition classifying meeting titles, timestamps, and participant lists as Customer Personal Data. |
| **Mandatory DPIA Triggers** | GDPR Art. 35 / WP 248 | **HIGH** | Triggers 4 of 9 EDPB criteria (systematic monitoring, large scale, LLM technology, potential biometrics). **Fix:** Complete DPIA prior to production deployment. |
| **Unilateral DPA Amendments** | DPA s.10 | **HIGH** | Permits vendor to amend DPA terms upon notice with continued use deemed acceptance. **Fix:** Require mutual written consent or a 60-day objection and penalty-free termination right. |
| **Liability Cap** | ToS s.18(b) | **HIGH** | Default cap of USD 100 or 6 months' fees. **Fix:** Raise to a minimum of 12 months' fees for data protection and security claims, and carve out GDPR regulatory fines. |
| **Breach SLA and Deletion** | DPA s.4 & s.8 | **MEDIUM** | Lacks a fixed breach notification window and post-termination proof of erasure. **Fix:** Mandate a 24-hour breach notification SLA (to meet Art. 33's 72-hour window) and a 30-day Certificate of Destruction. |
| **ISO 27001 Absence** | Security Posture | **MEDIUM** | Certified under SOC 2 Type II and ISO/IEC 42001, but lacks ISO 27001. **Fix:** Log on the vendor risk register and verify certification status at renewal. |

---

## Repository Contents

* [`Vendor-Due-Diligence-Report-Fireflies.ai.docx.pdf`](./Vendor-Due-Diligence-Report-Fireflies.ai.docx.pdf): Complete 9-page due diligence report containing vendor data flow mapping, clause-by-clause GDPR and EU AI Act gap analysis, prioritised amendments to the ToS, DPA and Supplemental Terms, and three-phase Implementation Requirements (Pre-Contract, Pre-Deployment, and Ongoing DPO Monitoring).

---

## Note

This is a portfolio piece based on Fireflies.ai's published documents as at the dates above. It is not legal advice.

## Contact

If you have negotiated with an AI vendor on terms like these, I'd like to hear how it went. [LinkedIn](https://www.linkedin.com/in/adaeze-udebuana-cipp-e-aigp-b4099316a)
