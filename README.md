# Cold-Air Leak Rehearsal and Dense-Gas Drain Slot for Low-Charge Propane Room Heat Pumps

> **Note:** This README is an ultra-condensed summary of the research reports published by Unpatentable.org. To view the full innovation documentation and explore the complete research, use the links at the bottom of this document.

**Domain:** [Construction & Infrastructure](https://unpatentable.org/innovation/?domain=construction-infrastructure)
**Subdomain:** [Green Building Technologies](https://unpatentable.org/innovation/?domain=construction-infrastructure&subdomain=green-building-technologies)

---

### Why We Invented This Technology
The low-GWP refrigerants now required in new air conditioners and heat pumps depend on HFO-1234yf and its blends such as R-454B, a chemistry supplied mainly by Honeywell and Chemours; trade press reports Chemours holds the R-454B patent. In 2025, US contractors faced a 42% Honeywell surcharge on top of earlier 15% and 8% increases, and 20-lb cylinders cost $650-$700 against about $350 for R-32. Those who suffer are the households replacing roughly 8-10 million US residential systems a year (my estimate), who face a reported $500-$1,500 extra per install and waits of weeks, which is dangerous in heat for elderly and low-income people, plus the billions in hot countries who will buy first air conditioners during the HFC phase-down. Honest sizing: the 2025 shortage was driven partly by cylinder supply, tariffs and overbuying, not patents alone, so the patent share of the burden is plausibly billions of dollars a year worldwide (my estimate, not a measured figure) and slower heat-pump adoption, not a large direct death toll.

### The Innovation
## Abstract
A self-contained R-290 room heat pump (window, through-wall or PTHP) is disclosed whose indoor coil compartment is re-zoned to the outdoor side whenever its fan stops. A spring-return changeover shutter seals the room openings and opens a floor-level port through the bulkhead, so leaked propane, kept stratified as a dense boundary layer, drains outdoors under its own weight. The unit then proves this path throughout its life by rehearsing its own worst-case leak with chilled air. About 102 J of sensible cooling carries the same buoyancy as 1 g of propane, and two added thermistors read temperature as the tracer. Results feed a deficit-accumulation frailty index borrowed from geriatrics.

## Background & Prior Work
Propane (R-290) is unpatented and efficient, but it is flammable and 1.5 times denser than air, so leaks pool at low level. IEC 60335-2-40:2022 permits up to 988 g in direct-expansion systems with added measures. Per the sources found, US listings cover only self-contained room units, and UL 60335-2-40 4th edition gives a practical ceiling near 114 g. EPA's SNAP Rule 27 proposal (90 FR 50766) would make that edition the governing reference.

Known mitigations are:
- charge limits, and gas sensors with fan mixing (US 10,393,413);
- mechanically ventilated enclosures (IEC 60335-2-40);
- a receiver collecting sinking refrigerant for detection (EP3040654A1).

Dispersion is characterised by one-time release tests (Colbourne & Suen 2003; Int. J. Refrigeration indoor leakage tests). These approaches mix the leak into the room, depend on sensors and fans that age, and verify safety once in a laboratory. In the three searches run, none withdrew stratified gas passively through the bulkhead or used the appliance's own cold air as a buoyancy-matched leak surrogate.

## Competitive Landscape & Strategic Edge
Honeywell and Chemours control the A2L blends. Daikin, Mitsubishi Electric, Midea, Gree and Carrier hold dense patent positions on sensor-and-fan leak responses. European monobloc makers (Vaillant, Viessmann) keep propane outdoors behind water loops, which fits poorly with US room-unit and PTAC stock. Gradient and Midea window heat pumps use R-32.

The shared blind spot is treating leak safety as a detection problem solved at certification. Nobody treats it as a functional capacity that must be re-demonstrated as the product ages. A second blind spot is the doctrine "always mix". Inside the appliance, preserving stratification lets gravity remove rich gas with a spring and two thermistors. An open design here denies incumbents a second captive layer on top of refrigerant patents.

## Core Concept
**Architecture and two states.** The unit is a straight-through packaged heat pump with a bulkhead between indoor and outdoor sections. The indoor coil sits over a sealed trough, which is a deepened condensate pan.

- **RUN state (fan on).** Room intake and discharge shutters are open and the bulkhead ports are closed. Any leak is diluted inherently. For a 114 g circuit released in 240 s (0.475 g/s) into at least 250 m³/h of airflow, the discharge concentration is about 6.8 g/m³, roughly 18% of the 38 g/m³ lower flammable limit (LFL).
- **REST state (fan off or unpowered).** One spring-return actuator closes both room shutters and opens two bulkhead ports to the outdoor section. The drain port is flush with the trough floor, 300–500 mm wide and 60–80 mm high. The make-up vent is about 50 cm², near the compartment top.

All room-side seams lie at least 200 mm above the trough floor. Topologically, the "indoor" coil is outdoors whenever dilution airflow is absent. Loss of power or fan tachometer signal stops the compressor, and the spring forces REST.

**Boundary-layer control of the leak.** The conventional aim is to maximise mixing. Here mixing is suppressed inside the compartment so that the leak becomes a floor-attached density current that can be withdrawn selectively.

- Brazed joints and return bends sit inside downward-open end boxes that kill jet momentum and shed gas into the trough.
- The fin pack does the same for tube leaks.
- The trough floor slopes 1–2% toward the drain port. The condensate outlet sits about 5 mm below the port invert, so water or ice cannot block the gas path.

Outflow through the port follows two-layer weir hydraulics at critical flow: Q = 0.544·W·√g′·h^1.5. The layer's buoyancy head therefore depends only on the source buoyancy flux B: g′h = (B/(0.544·W))^(2/3), where B = g·ṁ·(1/ρ_air − 1/ρ_propane).

For 114 g in 240 s, B ≈ 1.3×10⁻³ m⁴/s³. With W = 0.4 m, g′h ≈ 0.034 m²/s², so concentration times depth is about 6.5 mm. A 20% vol layer is only about 33 mm deep. By estimate, layers richer than about 5% vol stay below the 200 mm seam line.

Draught-driven counterflow above the layer must satisfy a bulk Richardson number Ri = g′h/U² ≥ 3. This sets the closed-shutter leakage area at or below about 3 cm² for 10 Pa of envelope pressure (estimate; Ri ≈ 4).

**Cold-air rehearsal.** A parcel of gas and a parcel of chilled air behave identically as density currents when their buoyancy fluxes match (Boussinesq similarity). Equating excess mass gives the dose equivalence:

E/m = c_p·T·(1 − M_air/M_propane) ≈ 1005 × 297 × 0.343 ≈ 102 kJ per kg of propane.

- A full 114 g release equals 11.7 kJ of sensible cooling, or 49 W over four minutes.
- An indoor coil of 1.2–2.0 kJ/K effective heat capacity, 10–15 K below the reference air, stores 12–30 kJ. The coil left cold after any cooling call or reverse-cycle defrost is therefore a ready-made, full-scale surrogate leak.
- Local concentration maps to temperature depression by ΔT = 0.523·c·T. The LFL (2.1% vol) corresponds to about 3.3 K, and 25% of LFL to about 0.8 K. Matched NTC thermistors resolve this.
- The surrogate layer obeys ΔT·h ≈ 1.0 K·m at matched flux, for example 10 K at about 0.10 m depth. This reproduces g′h and Ri, the quantities that govern drainage and interface stability.

**Rehearsal procedure.**
1. Trigger at the end of each cooling call or defrost, or by a forced weekly 60–120 s cooling burst. The test is valid when the coil is at least 6 K below outdoor temperature T_o, which is the reference because make-up air enters by the high vent.
2. Enter REST. Cold air falls from the coil by natural convection, fills the trough and exits the drain port.
3. Compute the delivered dose E(t) = C_coil·[T_coil(t) − T_coil(0)] and the surrogate flux B_s = g·C_coil·(dT_coil/dt)/(ρ·c_p·T_o) from the existing coil thermistor.
4. Drain criterion. Thermistor T_slot, in the port throat, must fall by at least 0.4·(T_o − T_coil) within 30 s. The transit time τ_d is logged.
5. Containment criterion. Thermistor T_lip, room-side at the lowest shutter seam, must not fall more than 0.5 K (about 15% of LFL-equivalent).
6. If B_s differs from the leak-matched flux, scale layer head by (B_leak/B_s)^(2/3).

All thresholds are design estimates, to be fixed by calibration against real R-290 release tests.

**Frailty index.** In geriatrics, simple functional tests and counts of accumulated deficits predict outcomes better than calendar age. The controller applies the same logic to the safety function. It keeps a commissioning baseline and scores deficits: τ_d above 2× baseline, shutter travel time or motor current out of band, T_lip excursions, fan coast-down drift, and a missed-test count.

- Frailty index F = deficits / indicators.
- F ≥ 0.25 raises a service alert.
- Any failed drain or containment test forces "sentinel" operation, with the fan continuously at minimum speed whenever powered.
- A simultaneous fan fault locks out the compressor.

**Low-charge circuit.** Each hermetic circuit holds at most 114 g of R-290, with a design target of 35–45 g/kW (estimate). It uses a microchannel outdoor coil, a 5 mm-tube indoor coil, no receiver, an electronic expansion valve and a low-oil rotary compressor. Outdoor-section components follow the standard's ignition-source rules.

*Optional embodiment:* circuits of 300–500 g for IEC markets or future UL editions. The same equations apply (B scales with charge). The risk is that lean layers approach the seam line, which requires a wider port and validation.

## Physics & Logical Feasibility
Mass and energy balances close. Propane displaced through the port equals leak inflow (0.26 L/s for 114 g in 240 s). The surrogate dose is bounded by measured coil heat capacity. Flow is driven only by hydrostatic head: about 0.04 Pa at critical flow, and up to about 0.6 Pa for a rich full-depth layer. For this reason the design never asks gravity to work across the building pressure boundary. REST moves that boundary to the shutters.

The similarity holds only for flux-governed quantities. Chilled air cannot reproduce rich-layer density (g′ up to 5 m/s²), and it exchanges heat with walls, so it under-reads. The mitigations are short sensor paths (under 30 s transit) and a calibration factor from real-gas tests. Rehearsal is unavailable when the coil cannot be driven 6 K below outdoor temperature. Shutter end-switch checks cover those periods.

## Implementation Readiness & Key Constraints
All parts are commodity items: spring-return damper actuator, moulded shutter, NTC thermistors and firmware.

- **Months 0–9:** transparent mock-up, schlieren and thermistor mapping, and R-290 release tests in a certified chamber to calibrate the surrogate transfer function.
- **Months 9–20:** a 2.6–3.5 kW prototype at 114 g or less, with icing, insect, dust and salt-fog ageing of shutter and port.
- **Months 20–36:** listing at a recognised laboratory to UL 60335-2-40, field pilots in apartments and senior housing, and open publication of CAD, firmware and test data.

Estimated cost is $8–15 million, well under the $50 million ceiling. Key dependencies are the final SNAP Rule 27 text (not confirmed by my search), per-circuit charge treatment for dual-circuit units, and achieving the charge-per-kW target with air coils.

## Utility & Purpose
The design gives manufacturers a royalty-free route to room heat pumps that need no HFO blend. A 114 g propane charge costs well under a dollar at commodity prices, so the refrigerant price spikes described in the problem do not apply. Beneficiaries include renters, public-housing authorities, manufactured-home owners and hotels. Assisted-living facilities, where PTACs dominate and heat vulnerability is highest, benefit too. Safety no longer rests on a gas sensor's ten-year drift or on a fan running during an outage. The off-state is passively safe and is re-proven routinely with a harmless medium.

## Potential Applications & Impact
Immediate products are window and through-wall heat pumps, PTHP sleeve replacements, and dual-circuit units for larger rooms.

The rehearsal method stands alone as an enabling tool. Any A2L or A3 appliance that makes cold air can emulate its own leak. Installers gain an in-situ commissioning test and standards committees gain a low-cost field evidence stream. Insurers get a logged functional record. With floor-level probes, the method could verify fan-mixing mitigation in the real, furnished room.

The longer-term effects are more general. Density-similar thermal surrogates could be used for hydrogen-ready boilers (inverted, with warm air), battery-room venting and CO₂ plant rooms. The frailty-index approach could become a general pattern for life-long proof testing of passive safety functions in building equipment.

## Market/Adoption Feasibility (If Applicable)
Added bill of materials is estimated at $10–20 per unit: actuator, shutter linkage and two thermistors. This is offset by eliminating the refrigerant sensor where the standard does not require one, and by the low refrigerant cost. The design fits existing 42×16 inch sleeves and window openings and uses existing production lines for hydrocarbon room units. US capacity per circuit is constrained by the 114 g ceiling, so near-term products are 2.5–3.5 kW units. Enablers are SNAP Rule 27, advocacy for a higher-charge UL 5th edition, and state incentive programmes for window heat pumps. Technician training for A3 handling is the main non-technical barrier.

## Risk & Counterarguments
- **Fouling.** The port or shutter may ice, clog or jam. This is the failure the rehearsal is designed to detect, but detection is periodic and not continuous.
- **Calibration.** Surrogate error from wall heat exchange could be larger than assumed.
- **Fidelity.** A cold-air test cannot emulate high-momentum jets or rich-layer heads.
- **Standards credit.** Standards currently give no credit for this mechanism. Compliance rests on existing charge limits, and the mechanism is defence in depth until committees act.
- **Off-state side effects.** Outdoor air entering the coil compartment at rest adds dust and a small thermal loss.
- **Liability.** Regulators may resist "sensorless" arguments. Open designs spread liability questions across builders.

## Open Questions & Future Research Directions
- How large and how repeatable is the heat-loss correction across climates and trough materials?
- What is the minimum port geometry that keeps critical-flow withdrawal for 500 g circuits?
- Can a warm-air inverse test bound winter performance when cold rehearsal is unavailable?
- Which frailty indicators actually predict shutter or port failure in accelerated ageing?
- Can floor-level thermistor pucks extend the rehearsal to room-scale dispersion and justify room-specific charge limits?
- Could the same re-zoning shutter serve ducted packaged units for manufactured homes?
- Should rehearsal logs be standardised as an open data format for certification bodies?

## Novelty Threshold Justification
**Medium Novelty.** This is a cross-domain synthesis of stratified-flow hydraulics, appliance design and geriatric functional assessment.

The closest art found is:
- EP3040654A1, which collects sinking refrigerant in a receiver, but for detection;
- US 10,393,413, which uses fan-driven vertical mixing;
- the IEC ventilated enclosure, which uses mechanical airflow to outdoors;
- laboratory release tests and CO₂ surrogates for CFD validation.

Three elements are new relative to these: off-state re-zoning of the coil compartment with passive selective withdrawal of a preserved dense layer; self-generated cold-air rehearsal matched by the 102 J/g equivalence, with coil heat capacity as the dose meter; and frailty-index supervision. The searches were limited to three queries. Japanese and Chinese patent literature was not exhaustively covered.

## References & Prior Art Checks
From recall:
- IEC 60335-2-40:2022; UL 60335-2-40, 4th edition.
- Colbourne & Suen, Int. J. Refrigeration 26 (2003).
- Linden, Lane-Serff & Smeed, J. Fluid Mech. 212 (1990).
- Morton, Taylor & Turner, Proc. R. Soc. A 234 (1956).
- Rockwood & Mitnitski, J. Gerontol. A 62 (2007).
- Fraunhofer ISE LC150 project (about 124 g propane for about 12.8 kW, as recalled).

**Prior art searched:**
1. "air conditioner flammable refrigerant leak emulation using cold air surrogate self-test dense gas buoyancy R290 indoor unit thermistor". No direct hit. Used:
   - [Indoor leakage test, Int. J. Refrigeration](https://www.sciencedirect.com/science/article/abs/pii/S0140700713003642)
   - [US 10,393,413](https://image-ppubs.uspto.gov/dirsearch-public/print/downloadPdf/10393413)
   - [R-290 split leakage CFD with CO₂ surrogate](https://www.researchgate.net/publication/363149890_Numerical_Simulation_of_Gas-Liquid_Two-Phase_Leakage_of_R-290_Refrigerant_in_Split_Air_Conditioner)
2. "patent indoor unit leaked flammable refrigerant heavier than air discharged outdoors through drain pan drain hose passive R290". No direct hit. Used:
   - [EP3040654A1](https://patents.google.com/patent/EP3040654)
   - [US 2016/0245566](https://patents.justia.com/patent/20160245566)
   - [HPT Magazine preprint on IEC 60335-2-40](https://varmtochkallt.se/wp-content/uploads/2023/03/What-can-the-new-safety-standard-do-for-R290-in-heat-pumps.pdf)
3. "EPA SNAP R-290 self-contained room air conditioner PTAC window heat pump charge limit UL 60335-2-40 2025 2026". Used:
   - [Federal Register 90 FR 50766](https://www.govinfo.gov/content/pkg/FR-2025-11-10/pdf/2025-19812.pdf)
   - [CEC report CEC-500-2024-043](https://www.energy.ca.gov/sites/default/files/2024-05/CEC-500-2024-043.pdf)
   - [EIA standards paper](https://eia.org/wp-content/uploads/2025/09/Enabling-Ultralow-GWP-Heating-and-Cooling-Updating-U.S.-Safety-Standards-and-Codes-update-1.7.26.pdf)

---

### About the Reports
Each innovation on Unpatentable.org is published as a three-part open documentation set:
- **Innovation Report** – the master blueprint describing the first principals concept, mechanism, and rationale behind the invention.
- **Implementation Guide** – a step-by-step, practical manual detailing how to build or prototype the innovation. Includes estimated cost breakdown.
- **Industry Impact Report** – an analytical overview exploring the potential economic, industrial, and societal effects of the innovation.

Together, these documents form a complete public disclosure package — enabling researchers, developers, and policymakers to understand, replicate, and build upon each invention.

---

### Explore this Innovation
- [Innovation Report](https://unpatentable.org/innovation/cold-air-leak-rehearsal-and-dense-gas-drain-slot-for-low-charge-propane-room-heat-pumps)
- [Implementation Guide](https://unpatentable.org/innovation/implementation-guide-cold-air-leak-rehearsal-and-dense-gas-drain-slot-for-low-charge-propane-room-heat-pumps)
- [Industry Impact Report](https://unpatentable.org/innovation/industry-impact-report-cold-air-leak-rehearsal-and-dense-gas-drain-slot-for-low-charge-propane-room-heat-pumps)

### Download PDFs
- [Innovation Report (PDF)](https://unpatentable.org/wp-content/uploads/2026/12/Cold-Air-Leak-Rehearsal-and-Dense-Gas-Drain-Slot-for-Low-Charge-Propane-Room-Heat-Pumps.pdf)
- [Implementation Guide (PDF)](https://unpatentable.org/wp-content/uploads/2026/12/Implementation-Guide-Cold-Air-Leak-Rehearsal-and-Dense-Gas-Drain-Slot-for-Low-Charge-Propan.pdf)
- [Industry Impact Report (PDF)](https://unpatentable.org/wp-content/uploads/2026/12/Industry-Impact-Report-Cold-Air-Leak-Rehearsal-and-Dense-Gas-Drain-Slot-for-Low-Charge-Prop.pdf)

---

**Timestamps:**
- [View Main Innovation Report on Arweave](https://arweave.net/bU3ianhN7-j0bXgrZQd0XMc_9trnL0oQVBvVWYHSeus)
- [View Implementation Guide on Arweave](https://arweave.net/sXbJdKY9qA0PrhMHtELtsZM0vscgbiG232UgmsndSss)

**Suggested Citation:**
> Unpatentable.org (2026). *Cold-Air Leak Rehearsal and Dense-Gas Drain Slot for Low-Charge Propane Room Heat Pumps.* Defensive Publication Series.
> https://unpatentable.org/innovation/cold-air-leak-rehearsal-and-dense-gas-drain-slot-for-low-charge-propane-room-heat-pumps

---

```json
{
  "domain": "Construction & Infrastructure",
  "subdomain": "Green Building Technologies",
  "published": "2026-12-01",
  "arweave_main_tx": "bU3ianhN7-j0bXgrZQd0XMc_9trnL0oQVBvVWYHSeus",
  "license": "CC BY 4.0",
  "arweave_implementation_tx": "sXbJdKY9qA0PrhMHtELtsZM0vscgbiG232UgmsndSss",
  "value_unlocked": "$39B"
}
```

Unpatentable.org is a public library of timestamped defensive publications —
open innovations released into the commons to prevent monopolization, democratize knowledge, and accelerate human progress.

License: CC BY 4.0
