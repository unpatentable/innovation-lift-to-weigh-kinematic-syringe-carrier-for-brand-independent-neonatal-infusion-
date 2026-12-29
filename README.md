# Lift-to-Weigh Kinematic Syringe Carrier for Brand-Independent Neonatal Infusion Pumps

> **Note:** This README is an ultra-condensed summary of the research reports published by Unpatentable.org. To view the full innovation documentation and explore the complete research, use the links at the bottom of this document.

**Domain:** [Life Sciences & Biotechnology](https://unpatentable.org/innovation/?domain=life-sciences-biotechnology)
**Subdomain:** [Medical Devices](https://unpatentable.org/innovation/?domain=life-sciences-biotechnology&subdomain=medical-devices)

---

### Why We Invented This Technology
Docket: open problem #12361 from the problem list (no invention yet). Multi sibling 1/3.

### The Innovation
## Abstract
Syringe pumps convert plunger travel into volume using a stored bore, so they trust only listed syringes. This design inverts that: the pump knows no syringe, and each fill calibrates its own. The syringe hangs in a carrier with three steel balls. Lowered, the balls seat in three V-grooves, where plunger thrust tightens the coupling. Raised 2 mm, all six contacts break and the carrier hangs on a pocket-scale load cell beside a captive 50 g check mass. Two weighings bracket the fill and give grams per encoder count. Screw lead, encoder pitch, load-cell gain, tilt and syringe brand cancel. Calculated error is below ±1% for 5-60 mL syringes, at a target price under US$300.

## Background & Prior Work
Commercial pumps read barrel diameter and look up a bore ([US8911403B2](https://patents.google.com/patent/US8911403)). [US12048830](https://image-ppubs.uspto.gov/dirsearch-public/print/downloadPdf/12048830) fits plunger travel to measured output volume in a calibration mode. [US5219099A](https://patents.google.com/patent/US5219099) mounts barrel and plunger kinematically. [AutoSyP](https://www.ncbi.nlm.nih.gov/pmc/articles/PMC5062807/) and a [neonatal screw pump](https://pmc.ncbi.nlm.nih.gov/articles/PMC12449876/) cut cost. In the excerpts I read, none weighs the clinical dose inside the pump.

**Incumbent and margin:** where pumps are missing, the incumbent is the gravity drip or burette, and this design is expected to cut dose-rate error about tenfold.

**Basis:** ISO 8536-4 lets 20 drops equal 1 ± 0.1 mL (recalled), so perfectly counted drops still carry ±10%; this design calculates ≤±1%; 10 ÷ 1 = 10. Against commercial pumps' declared ±2-3% (project brief), the margin is 2-3 times.

## Competitive Landscape & Strategic Edge
Established makers such as BD, B. Braun and Fresenius Kabi compete on drug libraries, connectivity and validated syringe lists. Those lists tie hospitals to particular consumables. Low-cost academic pumps remove expensive drives but still need a bore value. The blind spot is that the syringe, not the screw, dominates error. Nominal 50/60 mL bores run from roughly 26.7 to 29 mm between brands (recalled), an 18% area difference. A better motor cannot correct that. Nurses already fill the syringe by hand, so the calibration fluid, stroke and handling step are already present. This design uses that step and consumes no extra drug.

## Core Concept
**Architecture.** The syringe hangs nozzle-down in an 80 g clamp-ring carrier. A V-notch and spring jaw accept barrels of 12-33 mm, and the flange rests on the ring. Three 8 mm hardened bearing-steel balls sit at 120° on a 35 mm radius. The base carries three V-grooves, each made from two 4 mm hardened dowel pins at a 90° included angle. The groove plane is perpendicular to the plunger axis, so weight and thrust both seat the coupling. A 60 N thrust plus 15 N hold-down gives 25 N per ball and 17.7 N per contact.

**Two exclusive load paths.** A lift frame carries a 300 g strain-gauge load cell with a weighing pan, plus two sprung hold-down hooks. The main screw's nut raises the frame through a pull-rod, but only in the last 8 mm of upward travel, when the pusher is clear of the plunger. Weighing therefore cannot occur during infusion, and no second motor is needed.

| Frame height | State | Reading |
|---|---|---|
| 0 mm | Balls seated, hooks pressing, pan empty | c0 (zero) |
| 2 mm | Hooks clear, all six contacts open, carrier on pan | c1 |
| 5 mm | Pan also lifts the captive 50 g check mass | c2 |

With the frame raised, the carrier slides in from the front beneath the open-fronted hooks. Each weighing repeats the cycle four times. Re-reading zero each time removes drift.

**Drive and position.** A NEMA 14 stepper turns a self-locking screw of 1 mm lead (5 µm per full step). A magnetic encoder (AS5311 class, 2 mm pole pitch, about 0.5 µm resolution) reads the pusher directly. A small force cell behind the pusher detects plunger contact at 2 N and monitors occlusion.

**Procedure.**
1. The nurse clamps the ring to any syringe, draws about 10% of the fill, expels air and fits a sterile cap.
2. With the carrier seated, the pusher touches the plunger and records position xa. It retracts, and the frame weighs (a0, a1, a2).
3. The nurse removes the carrier, draws the full dose, expels air and refits the same cap. The ring stays clamped.
4. The pump records xb and weighs again (b0, b1, b2).
5. The nurse confirms the fluid and drawn volume, connects and primes the line, and closes the plunger clip. A switch blocks starting without the clip.

Both states have a liquid-filled nozzle, so dead space cancels. Both follow an expelling stroke, so stopper play is taken up in the same direction.

**Calibration equations.** With check mass Mc = 50.000 g:

Δm = 2·Mc·(1+β)·[(b1−b0) − (a1−a0)] / [(a2−a1) + (b2−b1)]

K = Δm / (ρ·|xb−xa|) mL per encoder count

Count rate = Q / K

Here β = 0.00105 corrects air buoyancy and Q is the prescribed flow. Averaging the two check-mass spans cancels first-order load-cell curvature. Density ρ comes from a short fluid menu, corrected for temperature: approximately 1.005 g/mL for saline, 1.034 for 10% dextrose and 1.03 for milk. Only the check mass (OIML class M1, ±3 mg) and the fluid density remain as accuracy references.

**Calculated error budget (estimates, root-sum-square).**

| Term | 60 mL | 10 mL | 5 mL |
|---|---|---|---|
| Calibrated mass | 50 g | 9 g | 4 g |
| Weighing repeatability | 0.03% | 0.16% | 0.35% |
| Residual gain | 0.1% | 0.1% | 0.1% |
| Density | 0.3% | 0.3% | 0.3% |
| Temperature | 0.1% | 0.1% | 0.1% |
| Barrel taper | 0.3% | 0.3% | 0.3% |
| Unexpelled air | 0.2% | 0.33% | 0.5% |
| Position | 0.05% | 0.05% | 0.05% |
| **Combined** | **0.49%** | **0.58%** | **0.76%** |

This assumes 0.02 g single-lift repeatability.

**Low-flow control.** At 0.1 mL/h, a 5 mL syringe (about 1.2 cm²) moves 0.83 mm/h, or one 0.6 µL step every 22 s. The controller closes position on encoder counts. A factory map of encoder error against screw angle targets ±6 µm residual. Over two hours that adds 0.36%, giving 0.84% combined. A 60 mL syringe at 60 mL/h moves about 107 mm/h.

**Safety checks from the same data.** Mass divided by confirmed volume gives apparent density. Since syringe graduations may err by about ±4%, a mismatch above 7% stops the start. Undiluted 50% dextrose (about 1.17 g/mL) loaded as 10% dextrose differs by 13% and is caught. After five fills of a labelled syringe type, K values more than 1.5% from the median trigger re-weighing, which exposes trapped air or a missing cap. Because area is known, occlusion pressure is (F−F0)/A for any brand. In emergencies, a nominal-bore mode displays "UNCALIBRATED".

## Physics & Logical Feasibility
Three balls in three V-grooves make six contacts, exactly removing six degrees of freedom. Hertz calculation gives about 2 GPa peak contact pressure, below the roughly 3 GPa yield onset of 58 HRC steel. Expected reseating error of about 10 µm is negligible against a 50-100 mm stroke. Tilt scales the syringe and check mass equally, provided the pump stays still between weighings; an accelerometer confirms this.

At maximum flow, 21,400 steps/h at 0.06 J each average 0.36 W. Adding 0.35 W of electronics gives about 0.7 W. A 21 Wh pack at 85% usable capacity therefore lasts about 25 hours. Estimated weight is 1.2 kg.

Soft-robotic actuators were rejected because their compliance stores volume and delays flow. The ±1% claim covers mean flow, not instantaneous flow.

## Implementation Readiness & Key Constraints
All components are commercially available; their integration is unbuilt.

- **Months 0-8:** bench rig, repeated-lift tests, and gravimetric trials on at least eight syringe brands.
- **Months 9-16:** design freeze, moulded parts, and dual-processor alarm and software safety work (IEC 62304).
- **Months 17-24:** IEC 60601-1 and 60601-2-24 testing, and nurse usability studies (IEC 62366-1).
- **Months 25-30:** supervised hospital evaluation and pilot production.

Estimated cost is $3.6M: prototyping $0.5M, engineering $0.9M, tooling $0.4M, quality and regulatory $0.9M, usability and clinical work $0.6M, and pilot build $0.3M.

The first go/no-go test is 0.02 g repeatability with ward vibration and airflow. A draught shroud and settling check are required. The second is ±1% delivery at 0.1 mL/h against an evaporation-controlled balance.

## Utility & Purpose
Small and preterm babies may need only a few millilitres per hour. At 0.1 mL/h, a 60-drop/mL microdrip set would release six drops an hour, which nobody can regulate reliably by hand. This pump covers 0.1-60 mL/h for maintenance fluids, dextrose, antibiotics and slow milk feeds, using whichever 5-60 mL syringes the hospital can buy. Milk needs dedicated enteral syringes, lines and a coloured carrier to prevent misconnection. The first beneficiaries are district hospitals and newborn units with interrupted power, irregular syringe supply and no biomedical engineer. Continuous controlled delivery also frees nurses from repeated drop counting and long manual pushes.

## Potential Applications & Impact
The same carrier could serve paediatric wards, obstetric magnesium or oxytocin infusions, palliative care, veterinary care and laboratory dispensing. Hospitals could use the built-in weighing to audit doses: returning the disconnected syringe after infusion gives the delivered mass, independently of motor counts.

The enabling contribution is a load-path switch that turns a force-loaded fixture into a balance without losing position. It could transfer to compounding devices, autoinjector testing and reagent pumps. If accuracy rests on one replaceable mass, local workshops could service pumps without a flow analyser for routine checks. In the longer term, brand-independent calibration could weaken consumable lock-in and let procurement agencies buy pumps and syringes separately.

## Market/Adoption Feasibility (If Applicable)
Estimated volume build cost is $155: sensors, encoder and reference mass $28; motor, screw and coupling $28; electronics and display $32; battery and adapter $22; enclosure $20; assembly and testing $25. At a 1.8 multiplier, the selling price is about $280. This assumes several thousand units per year; early batches will cost more. Adoption depends on regulatory clearance, inclusion in procurement catalogues, and nurses accepting two weighings of roughly 40 seconds each. Standard screws, bearings and cells support local repair. Open publication lets several manufacturers compete, although each must still hold its own quality certification and approvals.

## Risk & Counterarguments
The strongest objection is workflow: a rushed nurse may skip weighing, change the cap or leave air inside. Outlier checks and a visible uncalibrated status reduce this risk but do not eliminate it. Selecting the wrong fluid shifts dose by up to about 3% within the menu, and the density check cannot detect small concentration errors. Syringes of 1-3 mL can be driven but are not claimed at ±1%. Stopper stick-slip may spoil short-term flow at 0.1 mL/h. Siphoning is controlled by the plunger clip and hold-down hooks. An optional mid-infusion weighing mode is possible, but tubing forces and flow interruption make it unsafe as the default.

## Open Questions & Future Research Directions
- How much does bore vary along the stroke across inexpensive brands, and would a third weighing correct it?
- Can ward staff consistently expel air to below 0.02 mL in 5 mL syringes?
- Does bore vary little enough within a manufacturing lot to permit one calibration per box?
- What start-up delay and trumpet-curve performance occur at 0.1 mL/h, and does stopper lubricant dominate?
- How do repeated disinfectant exposure and corrosion affect ball seating? Stainless 440C balls or ceramic balls are candidate alternatives.
- Could the post-infusion audit reveal leakage or programming errors early enough to change care?

## Novelty Threshold Justification
**Medium Novelty.** Travel-to-volume calibration is known from [US12048830](https://image-ppubs.uspto.gov/dirsearch-public/print/downloadPdf/12048830), the closest art. Kinematic syringe mounting is known from [US5219099A](https://patents.google.com/patent/US5219099), and built-in balance weights from [EP1752746B1](https://patents.google.com/patent/EP1752746B1/de). The new element is their functional union: a thrust-seated carrier whose complete kinematic release switches the syringe from drive to balance, with one screw also engaging the check mass. Two liquid-filled weighings of the actual dose then yield a drive ratio independent of screw, encoder and load-cell scale. The searches did not find this combination. Only excerpts were reviewed, so full-text legal novelty remains unconfirmed.

## References & Prior Art Checks
- Patents: US12048830, US8911403B2, US5219099A, EP1752746B1 (linked above); [US5242408A](https://patents.google.com/patent/US5242408A/en), occlusion pressure without an area value.
- Low-cost pumps: AutoSyP; neonatal screw pump (linked above).
- [NEST360/UNICEF target product profiles](https://nest360.org/wp-content/uploads/2026/03/TPP-Final-Report_v1.2-1.pdf).
- Recalled standards: ISO 7886-1, ISO 8536-4, IEC 60601-1, IEC 60601-2-24, IEC 62304, IEC 62366-1, OIML R 111.

**Prior art searched:**
1. "syringe pump patent determine syringe barrel cross-sectional area by weighing syringe with load cell before and after filling and plunger displacement, calibrate unknown syringe brand gravimetric". Used: US12048830, US8911403B2, US5242408A.
2. "low-cost syringe pump neonatal low-resource any syringe brand accuracy price US$ gravity drip flow error NEST360 target product profile". Used: AutoSyP, neonatal screw pump, NEST360 report.
3. "infusion syringe pump weighs syringe on load cell with internal reference calibration weight, kinematic coupling ball V-groove syringe carrier lifted off drive seat, plunger position and mass ratio flow calibration patent". Used: US5219099A, EP1752746B1.

---

### About the Reports
Each innovation on Unpatentable.org is published as a three-part open documentation set:
- **Innovation Report** – the master blueprint describing the first principals concept, mechanism, and rationale behind the invention.
- **Implementation Guide** – a step-by-step, practical manual detailing how to build or prototype the innovation. Includes estimated cost breakdown.
- **Industry Impact Report** – an analytical overview exploring the potential economic, industrial, and societal effects of the innovation.

Together, these documents form a complete public disclosure package — enabling researchers, developers, and policymakers to understand, replicate, and build upon each invention.

---

### Explore this Innovation
- [Innovation Report](https://unpatentable.org/innovation/lift-to-weigh-kinematic-syringe-carrier-for-brand-independent-neonatal-infusion-pumps)
- [Implementation Guide](https://unpatentable.org/innovation/implementation-guide-lift-to-weigh-kinematic-syringe-carrier-for-brand-independent-neonatal-infusion-pumps)
- [Industry Impact Report](https://unpatentable.org/innovation/industry-impact-report-lift-to-weigh-kinematic-syringe-carrier-for-brand-independent-neonatal-infusion-pumps)

### Download PDFs
- [Innovation Report (PDF)](https://unpatentable.org/wp-content/uploads/2026/12/Lift-to-Weigh-Kinematic-Syringe-Carrier-for-Brand-Independent-Neonatal-Infusion-Pumps.pdf)
- [Implementation Guide (PDF)](https://unpatentable.org/wp-content/uploads/2026/12/Implementation-Guide-Lift-to-Weigh-Kinematic-Syringe-Carrier-for-Brand-Independent-Neonatal.pdf)
- [Industry Impact Report (PDF)](https://unpatentable.org/wp-content/uploads/2026/12/Industry-Impact-Report-Lift-to-Weigh-Kinematic-Syringe-Carrier-for-Brand-Independent-Neonat.pdf)

---

**Timestamps:**
- [View Main Innovation Report on Arweave](https://arweave.net/W4_zUXW7DpdrSghcpT_IW-QYPHJ7E2pU1eiPE5UoUZA)
- [View Implementation Guide on Arweave](https://arweave.net/e5A0FY1_TQG8Qlj-53YTocGVnGecjh_xZ87LvtXK5eI)

**Suggested Citation:**
> Unpatentable.org (2026). *Lift-to-Weigh Kinematic Syringe Carrier for Brand-Independent Neonatal Infusion Pumps.* Defensive Publication Series.
> https://unpatentable.org/innovation/lift-to-weigh-kinematic-syringe-carrier-for-brand-independent-neonatal-infusion-pumps

---

```json
{
  "domain": "Life Sciences & Biotechnology",
  "subdomain": "Medical Devices",
  "published": "2026-12-29",
  "arweave_main_tx": "W4_zUXW7DpdrSghcpT_IW-QYPHJ7E2pU1eiPE5UoUZA",
  "license": "CC BY 4.0",
  "arweave_implementation_tx": "e5A0FY1_TQG8Qlj-53YTocGVnGecjh_xZ87LvtXK5eI",
  "value_unlocked": "$0.37B"
}
```

Unpatentable.org is a public library of timestamped defensive publications —
open innovations released into the commons to prevent monopolization, democratize knowledge, and accelerate human progress.

License: CC BY 4.0
