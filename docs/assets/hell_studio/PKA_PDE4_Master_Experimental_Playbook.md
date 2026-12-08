# Master Running Experimental Catalog & Protocol Playbook: Postsynaptic `PKA–PDE4` Bidirectional Firewall, Subtype Sorting & `1:1` Channeling (`Sim_P2` + `Sim_P3` + `Sim_P5`)

> [!IMPORTANT]
> **Purpose of This Living Reference Document**
> This running playbook consolidates **every computational, structural, biochemical, biophysical, peptide-pharmacology, and cellular/synaptic experiment** across our unified **`Sim_P2` (`AKAP5–CaV1.2` Donnan Firewall) + `Sim_P3` (`60/60` `PSD-95 × 22 PDE` Subtype Atlas) + `Sim_P5` (`80 nm` Spine `1:1` `PKA-RIIβ ↔ pSer126-PDE4D5` Channeling)** program so no testable hypothesis, isoform contrast, control mutant, or mechanistic edge case is lost as work moves from `RIG3` GPU simulations to bench validation.
> * **Workspace Mirror on `Z:\`:** [00_Master_Experimental_Playbook_and_Roadmap.md](file:///Z:/Matt/Sim_P5_PDE4D5_PKA_80nm_Spine/00_Master_Experimental_Playbook_and_Roadmap.md)

---

## Quick Prioritization Matrix (What Answers What First)

| ID | Experiment Title | Primary Hypothesis Tested | Modality | Priority / Effort |
| :---: | :--- | :--- | :---: | :---: |
| **`E-01`** | **`Sim_P5` (`16 × 50 ns = 800 ns` Explicit-Water PME)** | All-atom lifetime of `Site 1` (`aa 64–83`) + `Site 2` (`pSer126`), `Stab25` vs. `Site 1` masking, `AKAP5 + PSD-95` hybrid stability | GPU MD (`OpenMM 8.6.1`) | **Staged Ready (`16/16` Queued)** |
| **`E-02`** | **`Sp-cAMPS (50 µM) + Mg-ATP` Active-State Pull-Down** | Eliminates lysis-induced `cAMP` hydrolysis & `PKA-Cα` re-masking of `CNB-A` (`3TNP → 1CX4`) | Co-IP / GST Pull-Down | **Tier 1 (Immediate Bench)** |
| **`E-03`** | **`BS³` (`11.4 Å`) Covalent Cross-Linking (`~138 kDa` Trap)** | Traps transient active `PKA-RIIβ (K265) ↔ pSer126-PDE4D5 (K140)` interface before wash dissociation | SDS-PAGE / Western | **Tier 1 (Immediate Bench)** |
| **`E-04`** | **Bulk Scavenger Competition (`[³H]-cAMP` Channeling)** | Tests direct `1.75 nm` substrate channeling vs. bulk diffusion (`55–72%` scavenger-immune `5'-AMP`) | Radiometric / HPLC | **Tier 1 (Definitive Proof)** |
| **`E-05`** | **Fluorescence Polarization (`FP`) `60×` Bivalent Avidity** | Measures `Site 1` (`~2.8 µM`), `Site 2` (`~0.65 µM`), and bivalent `PDE4D5(1–160)` (`~42 nM`) $K_d$ | Plate-Reader `FP` / `ITC` | **Tier 1 (Quantitative $K_d$)** |
| **`E-06`** | **`pH 5.0–8.2` Dianionic `pSer126` ($\mathrm{pK_{a2}} = 5.9$) Titration** | Separates true `-2e` `pSer126` salt-bridge switch from `-1e` `S126E` phosphomimetic failure | Pull-Down / `FP` vs. pH | **Tier 2 (Chemical Proof)** |
| **`E-07`** | **`NaCl` (`50–500 mM`) Hydrophobic-Zipper Salt Test** | Separates salt-resistant `Site 1` (`Leu65/66/70 + Phe80`) from salt-screened `Site 2` (`pSer126`) | Pull-Down / `FP` vs. `[NaCl]` | **Tier 2 (Chemical Proof)** |
| **`E-08`** | **`RAID1` (`L29A/V30A`) & `RACK1` Sequestration Assay** | Tests whether endogenous `RACK1` competes via `RAID1` (`aa 22–38`) to pull `PDE4D5` away from `PKA-RIIβ` | Co-IP ± `RACK1` siRNA | **Tier 2 (`RAID1` Competition)** |
| **`E-09`** | **`S100 / P100` Particulate & `PS/PIP₂` Liposome Binding** | Tests whether uncoupled `PDE4D5 aa 42–88` (`+12` basic + `4 Phe`, `0 Asp/Glu`) binds anionic membrane lipids when freed from `PKA-RIIβ` | Ultracentrifugation / Liposome Co-Sedimentation | **Tier 2 (Membrane Partitioning)** |
| **`E-10`** | **`Stab25` vs. `PDE4D5(42–62)-Bind21` Ternary vs. Hook Test** | Resolves whether polyanionic peptides co-stabilize `PDE4D5–RIIβ` (`aa 42–62`) or mask `Site 1` (`aa 64–83`) at high dose | `FP` Dose-Response + `Sim_P5` | **Tier 2 (Probe Validation)** |
| **`E-11`** | **2-Photon Single-Spine Uncaging + `cAMPFIRE-L` Spillover** | Tests whether `TAT-PDE4D5(64–85)` disruptor causes `cAMP` escape out the `27 nm` neck into neighbor spines | Live Hippocampal Slice | **Tier 3 (Physiological Gold)** |
| **`E-12`** | **`GluA1-pSer845` vs. `CaV1.2-pSer1928` Ratio & `LTD` Eviction** | Tests "First-Bite" PSD core selectivity vs. perisynaptic rim flood & calcineurin `AKAP5`-eviction dead-zone | Phospho-Western / Slice E-phys | **Tier 3 (4-Scaffold Proof)** |
| **`E-13`** | **Cellulose `SPOT` Peptide-Array & Ala-Scan Matrix (`Slide 8`)** | Direct wet-lab footprinting of `PDE4D5(1–160)` against `PKA-RIIβ`, `PSD-95 SH3–GK`, `RACK1`, `AKAP5`, & `PKA-RIα` | `25-mer` `SPOT` Blot (`Houslay/Bolger`) | **Tier 1–2 (High-Throughput Map)** |
| **`E-14`** | **`42 °C` Febrile Firewall Collapse vs. `PEP_STAB28` Rescue (`Sim_P2`)** | Tests whether febrile condensate melting (`42 °C`, $\phi=0.04, \psi_D=0$) drives `482×` `GluA1` leak (`24.1%`) and whether `PEP_STAB28` restores `0.00%` insulation | Slice Western / `ICUE3` FRET (`37 °C` vs. `42 °C`) | **Tier 1–2 (Thermal Falsifier)** |
| **`E-15`** | **`PDE4B1` (`WT Tyr274` vs. `Y274F`) Single-Atom Gate & Selective Drugs (`Sim_P3`)** | Tests `3G45` `Tyr274` cap opening (`3.59 → 7.52 Å`, `97.3% → 0.0%` lock) and differential `Zatolmilast` (`4D`) vs. `Nerandomilast` (`4B`) pharmacology | Enzymology / `HDX-MS` / Droplet Assay | **Tier 1–2 (Subtype Gate Proof)** |
| **`E-16`** | **Opposite-Sign `PKA` Condensate Sorting in `PSD-95/AKAP5` Droplets (`Sim_P3`)** | Directly compares `PDE4D5` (`7×` core pull), `PDE4B1` (`33×` core recruit), `PDE4D9` (rim retained), and `PDE4D4`/`PDE10A2` (core eviction) | Confocal Droplet Microscopy ± `PKA-Cα` | **Tier 1–2 (Subtype Sorting Proof)** |
| **`E-17`** | **`GRK5 pSer475` `PDZ3` Groove-Wedge (`PDE4D8`) & STED `80 nm` Pitch (`Sim_P3`)** | Tests `PDZ3` `+0.62 Å` opening releasing `PDE4D8` outward (`R/C: 0.56 → 1.72`) and `AKAP5/PDE4D9` arrest of `PSD-95` pitch (`79.9 / 69.9 nm` vs. `128.8 nm`) | `FP` / Pull-Down + Dual-Color STED/PAINT | **Tier 2–3 (Nanocluster Proof)** |

---

## 0. Unified Cross-Study Subtype Architecture (`Sim_P2` + `Sim_P3` + `Sim_P5`)

Integrating our three computational campaigns establishes a **Bidirectional Postsynaptic `cAMP` Firewall** operated by three crystallographically and spatially distinct long `PDE4` isoforms (plus specialized synaptic modifiers `PDE4D8`, `PDE2A3`, `PDE4D4`, and striatal `PDE10A2`):

1. **Outside-In Insulation (`Sim_P2 Suite S1` + `Sim_P3 Suites P3A/P3C/P3D`):** When norepinephrine/isoproterenol triggers a perisynaptic `β2AR–ADCY5–CaV1.2` `cAMP` burst (`r = 34–38 nm`), `AKAP5`-anchored `PDE4D9` builds a positively charged Donnan rim moat ($\eta_{\text{cond}} = \exp(+e\psi_D/k_B T)\cdot(1-\phi)/(1+\phi) = 1.64\text{–}1.94$) backed by `33×` core-recruited `pSer133-PDE4B1`, delivering `100%` `CaV1.2 Ser1928` phosphorylation while holding off-target `PSD-95 / GluA1 Ser845` leak to `0.00–0.05%` (`1,667×–10,001×` selectivity).
2. **Inside-Out Insulation (`Sim_P5`, resolving `Sim_P3 P3C_10`):** Inside a single `80 nm` nanocluster (`L* = 79.9 nm` arrested by the `AKAP5` brush and refined to `69.9 nm` by `PDE4D9`), only `1–2` PDE dimers exist (`P3C_10` showed `n = 2` uncoupled protomers suffer `50.36%` core leak and `83.7%` spine-neck escape). `PKA` phosphorylation of `Ser126` pulls `PDE4D5` `7×` inward into the `PSD-95` core (`Rim/Core: 0.839 → 0.118`) and locks its open `3G4G` catalytic pocket `1.75 nm` from `PKA-RIIβ CNB-A` via bivalent `Site 1 + Site 2` docking, capturing `53%` of dissociating `cAMP` in `~100 ns` to block both `27 nm` spine-neck escape and outward `CaV1.2` rim flooding.

### Master Postsynaptic PDE Subtype Comparison Table (`Sim_P2` + `Sim_P3` + `Sim_P5`)

| Isoform (`UniProt`) | Unique N-Exon & `1:1` PDB Anatomy | `UCR2` Gate (`140 ns` Explicit Water, `37 °C` vs. `42 °C`) | Basal `PSD-95` Partitioning (`Sim_P3 P3A`) | `PKA` Phospho-Switch (`Table 4` Welch $p$) | Bidirectional Spine Role & Selectivity | Diagnostic Wet-Lab Falsifier |
| :--- | :--- | :--- | :--- | :--- | :--- | :--- |
| **`PDE4D9`** (`Q08499-10`) | Short **`20-aa`** N-tail (`3G4G`); **NO `RAID1`**, **NO `Site 1`** | Open `Phe196` groove (`0%` locked; ready) | **Rim Surfactant:** $K_p^{\text{reg}} = 3.05$, `R/C = 1.033`, $\Delta G = -0.69$ | `pSer60`: Rim-stable (`R/C = 0.659`, $\Delta\Delta G = +0.03$); enters core only if `No-AKAP5 + 9×pStg` ($\Delta\Delta G = -0.60$, $p=0.0020$) | **Outside-In Moat** + refines `PSD-95` pitch to `69.9 nm` (`P3D_04`); `0.05%` leak (`WT`), `0.00%` (`PEP_STAB28`) | `42 °C` melt (`24.1%` leak) vs. `PEP_STAB28` (`E-14`), `No-AKAP5` STED (`E-17`) |
| **`PDE4D5`** (`Q08499-6`) | **`88-aa`** unique exon: **`RAID1` helix (`1E9K`) + `Site 1` (`aa 64–83`) + `3G4G`** | Open `Phe196` groove (`0%` locked; instant `~100 ns` sink) | **Strong Basal Wetting:** $K_p^{\text{reg}} = 10.38$ (`86.9%` condensed), `R/C = 0.839` | **`pSer126`: `7×` Inward Core Pull** (`R/C: 0.839 → 0.118`, Core `39.6 → 61.2%`, $p=3.73\times 10^{-5}$) + `1.75 nm` `PKA-RIIβ` dock | **Inside-Out `1:1` Channeler** (`53%` direct capture, solves `P3C_10` `n=2` leak) + `LTD` dead-zone | `PDE4D5(64–85)` disruptor, `Sp-cAMPS + BS³`, `[³H]-cAMP` scavenger (`E-02`–`E-05`, `E-08`) |
| **`PDE4B1`** (`Q07343-1`) | Long `N-IDR` (`pSer133`) + **`35-aa` closed `UCR2 Tyr274` cap (`3G45`, `4WZI`)**; NO `RAID1` | **`97.3%` Locked (`3.59 ± 0.06 Å`)** at `37 °C`; `42 °C` loosens to `55.3%` (`4.25 Å`, $p=0.0028$); **`Y274F` blows open `+3.93 Å` to `7.52 Å` (`0%` lock, $p=1.18\times 10^{-5}$)** | **Core-Excluded Basal:** $K_p^{\text{reg}} = 0.19$, $\Delta G = +1.05\text{ kcal/mol}$ | **`pSer133`: `33×` Core Recruitment** ($K_p^{\text{reg}} = 6.35$, $\Delta G = -1.14$, $\Delta\Delta G = -2.19\text{ kcal/mol}$, $p=1.26\times 10^{-5}$) | **Delayed Core Brake & Dual-Layer Seal** (`P3C_04`: `PDE4D9` rim + `PDE4B1` core = `10,001×` spec, `0.00%` leak); `LTD` core partner | `Tyr274Phe` mutant, `Nerandomilast` vs. `Zatolmilast` (`E-15`), `PKA` droplet recruitment (`E-16`) |
| **`PDE4D8`** (`Q08499-9`) | Short unique N-tail; couples to `β1-AR` (`-ASESKV`) on `PSD-95 PDZ3` (`1TP3`) | Open `Phe` groove | Moderate core/rim (`Kp = 3.87`, `R/C = 0.563`) | `PKA` + **`GRK5 pSer475E`** wedges `PDZ3` `+0.624 Å` ($p=0.0055$), shifting `PDE4D8` **outward** (`R/C: 0.56 → 1.72`) | Slot-tethered `β1-AR` brake (`P3C_05`: `16.9%` core leak if sole PDE) released on agonist stimulation | `1TP3` `-ASESKV` vs. `-ASEEKV` `FP` & `β1-AR` co-IP (`E-17`) |
| **`PDE2A3`** (`O00408-3`) | N-myristoylated synaptic membrane splice (`4HTX`, dual `cAMP/cGMP`, `GAF-B`) | Open catalytic pocket (`7.90 Å`) | **High Core Affinity:** $K_p^{\text{reg}} = 16.00$ ($\Delta G = -1.73$ vs. cytosolic `PDE2A1` $-0.37$, $p=9.8\times 10^{-5}$) | `NMDAR → nNOS → cGMP` allosteric activation (`P3C_07`: `2,000×` core selectivity, `0.04%` leak) | `cGMP`-gated core backup during `NMDAR` `Ca²⁺` influx | `Bay 60-7550` (`PDE2A` inhibitor) ± `L-NAME` (`nNOS` block) |
| **`PDE4D4` / `PDE10A2`** | `PDE4D4` (`152-aa` Pro/Ala N-IDR, `pS190`) / Striatal `PDE10A2` (`2OUN`, palmitoylated `pT16`) | Open catalytic pockets (`6.41 Å` in `2OUN`) | Very high basal wetting (`PDE4D4` $K_p = 19.80$; `PDE10A2` $K_p = 34.99$) | **Opposite-Sign Core Eviction:** `PDE4D4 pS190` ($\Delta\Delta G = +1.60$, $p=2.09\times 10^{-6}$); `PDE10A2 pT16` ($\Delta\Delta G = +1.74$, $p=2.09\times 10^{-4}$) | **Eviction Negative Controls:** `PKA` *expels* them from `PSD-95` to permit signal propagation (`P3C_08`: `37.3%` leak) | Side-by-side droplet contrast against `PDE4B1`/`PDE4D5` (`E-16`) |

---

## I. Computational & Structural Simulation Experiments

### `E-01` — `Sim_P5`: `800.0 ns` (`16 × 50.0 ns`) Explicit-Water `CHARMM36m` PME Campaign (Active on Cluster)
* **Location:** `Z:\Matt\Sim_P5_PDE4D5_PKA_80nm_Spine\` (`p5_manifest.json`, `01_LAUNCH_DISTRIBUTED_WORKER_GPU0.cmd`)
* **8 Solvated All-Atom Megacomplexes (`2 reps × 50.0 ns` each, `220k–590k` explicit `CHARMM36m` + `TIP3P` + `150 mM KCl` atoms):**
  1. **`M1_WT_Unphos_Ser126_Holo`:** Unphosphorylated `WT Ser126` holo-complex (`PKA-RIIβ + 2×cAMP + PDE4D5[S126] + Zn²⁺/Mg²⁺ + AKAP5`) — tests basal `Site 1` exosite endurance without `Site 2`.
  2. **`M2_PostPhos_TwoClamp_pSer126_Holo`:** True dianionic `S2P` (`-2.00 e` `pSer126`) + `2×CAM` (`3',5'-cAMP`) bivalent holo-complex — directly tests bidentate `pSer126 ↔ Arg253–Lys265` H-bond lock and `Site 1` persistence in unbiased explicit water.
  3. **`M3_Active_Uncaged_cAMP_Channeling`:** Unrestrained `CAM 501` (`3',5'-cAMP`) initialized inside the `17.5 Å` hydrated basic cleft between `CNB-A` and `PDE4D5`'s open `Zn²⁺/Mg²⁺` catalytic mouth — directly tests all-atom substrate shuttling and cleft retention vs. bulk escape.
  4. **`M4_Resting_3TNP_PKACa_Masked_Holo`:** Includes experimental `3TNP` `PKA-Cα` catalytic subunit sterically burying `CNB-A Arg253–Lys265` — direct explicit-solvent test of the resting-state coincidence gate.
  5. **`M5_TwoClamp_plus_PEP_4D5_CLUTCH25` (`+PDE4D5-Stab25`):** Explicit-water test of the `25-aa` `Q = -11` polyanionic probe (`DEYEEYDGSNYGSDEYEEYDEGSYG`) on `PDE4D5 aa 42–88` — tests ternary stabilization vs. `Site 1` masking.
  6. **`M6_TwoClamp_plus_PEP_4D5_DECOY22` (`+PDE4D5(64–85)` Disruptor):** Explicit-water test of the competitive `22-aa` `Q = +6` peptide (`RLLRRLVLSSNIPKQRRFTVAH`) displacing `PDE4D5` from `PKA-RIIβ(75–98)`.
  7. **`M7_AKAP5_Polybasic_Only_NoPSD95`:** Pure `AKAP5` (`+20` polybasic `PCD` tract, no `PSD-95`) — tests electrostatic repulsion of `Site 1` in the `AKAP`-only cardiac/perisynaptic architecture (`Slide 6A`).
  8. **`M8_PSD95_SH3GK_Stargazin_AKAP5_Hyb`:** Full 5-protein postsynaptic LTP supramodule (`1KJW` `PSD-95 SH3–GK` + `Stargazin` C-tail + `AKAP5` + `PKA-RIIβ` + `pSer126-PDE4D5`, `Slide 6C`).
* **Key Falsifiable Readouts:** Minimum-image contact occupancies across `Site 1` (`RIIβ aa 75–98 ↔ PDE4D5 aa 64–83`) and `Site 2` (`CNB-A Arg253–Lys265 ↔ pSer126`), `Site 1` `Pro64–Ile76` spontaneous helical propensity (`DSSP` / dihedral angles validating `Slide 4`), `CAM 501 → Zn²⁺/Mg²⁺` transfer path, `3TNP` steric clash energy, and scaffold-dependent `Site 1` displacement (`M7` vs. `M8`).

### `E-01b` — Planned Phase-2 Computational Extensions (Future Runs)
1. **Point-Mutant Control Triplet (`S126E` `-1e` vs. `S126A` vs. `RIIβ R253A/R264A`, `2 × 50 ns` each):** Directly quantifies `-2e` `pSer126` vs. `-1e` `Glu126` salt-bridge weakening and `CNB-A` charge-reversal loss in explicit water.
2. **Upstream-Selective `PDE4D5(42–62)-Bind21` vs. `Stab25` Head-to-Head (`2 × 50 ns`):** Directly compares whether restricting the anionic peptide to `aa 42–62` avoids competing with `RIIβ(75–98)` at `Site 1` (`aa 64–83`).
3. **Anionic Inner-Leaflet Bilayer (`POPC : POPS : PIP₂ = 75 : 20 : 5`) Partitioning MD (`CHARMM-GUI` Membrane):** Tests whether uncoupled `PDE4D5(1–100)` spontaneously adsorbs to `PS/PIP₂` membranes via its `+12` basic / `4 Phe` patch (`aa 42–88`) while `RAID1` (`aa 22–38`, `1E9K`) remains solvent-exposed for `RACK1` capture (mechanistic basis of Bird et al., *Biochem. J.* 2010).
4. **Coarse-Grained `CALVADOS-2` / `Mpipi` Multi-Chain Condensate Comparison:** `64-chain PKA-RIα` (`4MX3`) homotypic droplet vs. solid-state `PSD-95 + AKAP5 + PKA-RIIβ + PDE4D5 / PDE4D9 / PDE4B1` sheet to quantify relative `PDE4` isoform partitioning coefficients ($K_p$).

---

## II. Pull-Down, Cross-Linking & Subcellular Sequestration Assays (Wet-Lab)

### `E-02` — Lysis-Proof Active-Complex Pull-Down (`Sp-cAMPS + Mg-ATP`)
* **Why Standard Pull-Downs Missed `Site 2`:** Adding native `cAMP` to lysates containing active `PDE4D5` allows `PDE4D5` to hydrolyze `cAMP → 5'-AMP` during incubation/washing; `apo-PKA-RIIβ` then rebinds `PKA-Cα` (`3TNP`), which sterically buries `Arg253/Arg264` (`2.57–3.03 Å` clash) and ejects `Site 2`.
* **8-Lane Core Protocol (`GST-PKA-RIIβ` bait + `Flag-PDE4D5` + `PKA-Cα`):**
  1. `Basal` (`No cyclic nucleotide, +Rolipram 10 µM`) → Weak `Site 1` basal band (`~1×`); heavy `PKA-Cα` bound.
  2. `+ 50 µM native cAMP + Mg-ATP` *(no PDE inhibitor)* → Weak (`cAMP` degraded during lysis; `Cα` re-masks `CNB-A`).
  3. **`+ 50 µM Sp-cAMPS` *(PDE-resistant agonist)* `+ 1 mM Mg-ATP + 50 nM Okadaic Acid` *(TRAP LANE)*** → `Cα` evicted, `Ser126` phosphorylated, **predicted ~5× surge in `PDE4D5` pull-down** (isoform control: `Flag-PDE4D9` lacking `aa 1–88` shows zero `Site 1` basal pull-down and negligible `Site 2` boost without `Site 1` avidity).
  4. `+ 50 µM Sp-cAMPS` *(No Mg-ATP)* → `Cα` evicted (`CNB-A` unmasked), but `Ser126` unphosphorylated (`Site 1` baseline).
  5. `+ Sp-cAMPS + Mg-ATP` with **`PDE4D5-S126A`** → Collapses active boost back to `Site 1` baseline.
  6. `+ Sp-cAMPS + Mg-ATP` with **`PKA-RIIβ(R253A/R264A)`** → Collapses active boost despite intact `pSer126` blot.
  7. `+ Sp-cAMPS + Mg-ATP + 10 µM PDE4D5(42–62)-Bind21 / Stab25` → Tests ternary stabilization vs. high-dose competition.
  8. `+ Sp-cAMPS + Mg-ATP + 20 µM PDE4D5(64–85)` *(vs. `20 µM PDE4D5(64–85)-Scr` Lane 8b)* → `Ht31`-style competitive displacement of `Site 1`.

### `E-03` — `BS³` (`11.4 Å`) Zero-Wash Covalent Trapping
* Pulse Lanes `1–8` above for `5 min` at `25 °C` with **`0.5 mM BS³`** (bis(sulfosuccinimidyl)suberate, `11.4 Å` spacer bridging `PKA-RIIβ Lys265` to `PDE4D5 Lys140` at `Cα–Cα = 11.8 Å`), quench with `50 mM Tris pH 7.5`, and blot `α-PDE4D5` + `α-RIIβ` for the **`~138 kDa` covalent `RIIβ–PDE4D5` adduct**.

### `E-08` — `RAID1` (`PDE4D5-L29A/V30A`) & `RACK1` Competitive Sequestration Test
* **Literature Grounding:** `RAID1` (`aa 22–38`, `1E9K`) binds `RACK1` (`Kd ≈ 6–20 nM`; Yarwood et al., *JBC* 1999) and competitively sequesters `PDE4D5` away from `β-arrestin2`/`β2AR` (Lynch et al., *JBC* 2005; Bolger et al., *Biochem. J.* 2006). In spines, `RACK1` anchors to `GluN2B` (`NR2B`) + `Fyn` (Yaka et al., *PNAS* 2002). Neither `PDE4D9` nor `PDE4B1` possesses `RAID1`.
* **Protocol:** Compare `WT PDE4D5` vs. **`PDE4D5-L29A/V30A` (`RAID1`-dead)** (and `± RACK1 siRNA` or recombinant `His-RACK1` competition `0.01–5 µM`) in hippocampal synaptosome `Sp-cAMPS + Mg-ATP` pull-downs of `PKA-RIIβ`.
* **Diagnostic Outcome:**
  * If `L29A/V30A` or `RACK1` knockdown **increases** `PDE4D5` co-IP with `PKA-RIIβ` (and exogenous `His-RACK1` reduces it), endogenous `RACK1` acts as a competing sink that tethers `PDE4D5` away from `AKAP5–PKA`.
  * If `His-RACK1` co-precipitates in a **ternary `RACK1–PDE4D5–PKA-RIIβ` band**, `RAID1` (`aa 22–38`) and `Site 1` (`aa 64–83`) are sterically compatible.

### `E-09` — `S100 / P100` Particulate Fractionation & `PS/PIP₂` Liposome Co-Sedimentation
* **Literature Grounding:** Bird, Baillie & Houslay (*Biochem. J.* 2010) showed `PDE4D5` associates with the particulate membrane fraction (`P100`) **independently of `RACK1`**. Our `Slide 1` sequence barcode reveals `PDE4D5 aa 42–88` has `+12 Arg/Lys + 4 Phe + 0 Asp/Glu`—a classic polybasic–aromatic electrostatic membrane motif (`MARCKS`-like), absent in `PDE4D9`.
* **Protocol:** Incubate purified `PDE4D5` (`WT` vs. `Δ42–88` vs. `L29A/V30A`) alongside `PDE4D9` with `POPC:POPS:PIP₂ (75:20:5)` large unilamellar vesicles (`LUVs`), ultracentrifuge (`100,000 × g`, `30 min`) into `S100` (soluble) and `P100` (membrane pellet), and titrate **`PKA-RIIβ(1–418)`** or **`RIIβ(75–99)` acidic peptide (`Q = -10`)**.
* **Falsifiable Prediction:** Unbound `PDE4D5` pellets with anionic `PS/PIP₂` liposomes (`P100`), whereas binding `PKA-RIIβ` neutralizes the `+12` patch (`Site 1`) and **pulls `PDE4D5` off bare membrane lipids onto the `PKA` holoenzyme**. Conversely, adding `+PDE4D5(64–85)` disruptor releases `PDE4D5` from `PKA-RIIβ` back onto anionic extrasynaptic membranes.

---

## III. Classical Enzymology & Direct Substrate Channeling Proofs

### `E-04` — Scavenger-Competition Substrate Channeling Assay (`Gold-Standard Enzymology`)
* Pre-saturate `1 µM PKA-RIIβ` with `[³H]-cAMP`, wash free `[³H]-cAMP`, mix with `1 µM pSer126-PDE4D5` (`+Mg²⁺/Zn²⁺`) vs. `1 µM pSer60-PDE4D9` vs. `1 µM PDE4B1` (`WT` / `pSer133`), and trigger turnover across `0.01–50 µM` **catalytically dead bulk `cAMP` scavenger** (`Epac1-CNB(R279E)` or high-affinity `α-cAMP` monoclonal IgG).
* **Signature of True Channeling:** Free-diffusion controls (`short PDE4D2`, `PDE4D9` lacking `Site 1`, or `PDE4D5 + 20 µM PDE4D5(64–85)` disruptor) drop `[³H]-5'-AMP` formation toward **`0%`** at high scavenger, whereas intact bivalent `pSer126-PDE4D5 + RIIβ` retains a **scavenger-immune plateau (`~50–70%`)** because `cAMP` transfers across the `1.75 nm` cleft in `~100 ns` without equilibrating with bulk solvent.

### `E-06` — `pH 5.0–8.2` Dianion Titration (`pSer126` $\mathrm{pK_{a2}} \approx 5.9$ vs. `S126E`)
* Measure `Sp-cAMPS`-bound `PKA-RIIβ ↔ PDE4D5` binding (`FP` or pull-down) across `MES/HEPES` buffers (`pH 5.0, 5.4, 5.8, 6.2, 6.6, 7.0, 7.4, 7.8, 8.2`) for `WT pSer126`, `S126E`, and `S126A`.
* **Signature:** `WT pSer126` exhibits a sharp Henderson–Hasselbalch inflection centered at **$\mathrm{pK_{a2}} \approx 5.9$** (`-1e → -2e`), whereas `S126E` (`-1e` carboxylate, $\mathrm{pK_a} \approx 4.2$) stays flat and `~4×` weaker at physiological `pH 7.4`.

### `E-07` — Ionic-Strength (`50–500 mM NaCl`) Dissection of `Site 1` vs. `Site 2`
* Titrate `NaCl` (`50, 100, 150, 250, 350, 500 mM`) on `Site 1` alone (`unphosphorylated PDE4D5` vs. `L65A/L66A/F80A` mutant) and `Site 2` alone (`FAM-pSer126(118–138)` + `CNB-A`).
* **Signature:** `Site 2` screens rapidly above `250 mM NaCl` (pure Debye–Hückel salt bridge), whereas `WT Site 1` retains hydrophobic-zipper binding (`Leu65/66/70 + Phe80 ↔ Phe76/Ala91/Phe98`) that collapses in `L65A/L66A/F80A`.

---

## IV. Biophysical Titration (`FP`, `ITC`, `HDX-MS`) & Complete Peptide Probe Table

| Peptide Name | Sequence (`N-Ac` / `C-CONH₂`) | Net Charge | Role & Experimental Readout (`E-05`, `E-10`, `E-14`) |
| :--- | :--- | :---: | :--- |
| **`PDE4D5(64–85)` Disruptor** | `RLLRRLVLSSNIPKQRRFTVAH` | `+6` | `Ht31`-style competitive inhibitor of `Site 1`; displaces `PDE4D5` from `RIIβ` (`IC₅₀ ~ 2–4 µM`) **without** inhibiting catalytic $V_{\max}$. |
| **`PDE4D5(64–85)-Scr`** | `SRLRFLPKVRQRNLITSVRLAH` | `+6` | Exact composition/charge-matched scrambled specificity control (`no displacement`). |
| **`RIIβ(75–99)` Endogenous Bait** | `NFAEEPLQSDSEDGEEEEAAPADAGF` | `-10` | Direct `FP` / `ITC` binding bait (`M81L` oxidation-safe) for `PDE4D5 Site 1`. |
| **`PDE4D5-Stab25`** | `DEYEEYDGSNYGSDEYEEYDEGSYG` | `-11` | Broad N-IDR anionic/Tyr probe (`aa 42–88`); test low-dose ternary ordering (`0.5–5 µM`) vs. high-dose `Site 1` hook (`>25 µM`). |
| **`PDE4D5(42–62)-Bind21`** | `EDEYEEYDGSGSDEYEEYDEG` | `-11` | Shorter `21-mer` restricted to `aa 42–62` upstream of `Site 1` (`aa 64–83`) to minimize competitive masking. |
| **`PEP_STAB28` (`Sim_P2` Firewall Stabilizer)** | `Sim_P2` condensate-stabilizing polyanionic/aromatic `28-mer` | `-12` | Raises perisynaptic `AKAP5–PDE4D` condensate packing ($\phi = 0.24 \to 0.36$, $\psi_D = 33.4\text{ mV}$) to lock `GluA1` leak at **`0.00%`** (`E-14`). |
| **`Neutral-Ctrl25`** | `GSNYGSGSNYGSGSNYGSGSNYGSG` | `0` | Uncharged crowding/osmolality control. |

### `E-13` — Cellulose `SPOT` Overlapping `25-mer` & Alanine-Scan Peptide Arrays (`Wet-Lab Counterpart to Slide 8`)
* **Precedent:** Directly parallels the Houslay/Bolger `SPOT` peptide-array strategy used to map `RAID1` and `β-arrestin2` on `PDE4D5` (Bolger et al., *Biochem. J.* 2006).
* **Array Design:** Synthesize `25-mer` peptides frameshifted by `5 aa` spanning `PDE4D5(1–160)` (`± synthetic pSer126` at spots covering `aa 115–140`), plus a single-residue `Ala`-scan across `aa 42–85` (`upstream PSD-95 hook + Site 1`) and `aa 120–134` (`Site 2`). Include parallel control tiles for `PDE4D9(1–65)` and `PDE4B1(1–150 ± pSer133)`.
* **Parallel Far-Western Overlays:**
  1. **`GST-RACK1`** *(Positive Benchmark, `Slide 8B`)* → Lights up `PDE4D5 aa 16–40` (`RAID1`; abolished by `L29A/V30A/R34A`); blank on `PDE4D9` and `PDE4B1`.
  2. **`GST-PKA-RIIβ + 50 µM Sp-cAMPS`** *(Predicted Bivalent Partner, `Slide 8C`)* → Lights up **`Site 1` (`aa 61–85`)** constitutively and **`Site 2` (`pSer126` spots `aa 116–140`)** strictly on `Sp-cAMPS`-bound `WT RIIβ` (lost on `R253A/R264A`).
  3. **`GST-PSD-95(SH3–GK)`** *(Predicted `LTD` Retention Partner, `Slide 8D`)* → Tests binding to `PDE4D5`'s upstream `+5 / PKLSPVIS` proline-basic motif (`aa 42–60`) via `PSD-95`'s `Asp468–Glu473 / Trp474–Trp475` `SH3` loop (`1KJW`) and compares against `PDE4B1 pSer133`.
  4. **`GST-PKA-RIα` & `GST-AKAP5(1–150)`** *(Negative/Repulsive Controls, `Slide 8E–F`)* → Predicted blank at `PDE4D5 Site 1` (`aa 61–85`), confirming isoform and scaffold selectivity side-by-side on identical membranes.

---

## V. Synaptic & Cellular Physiology Across the 4 Scaffold Architectures (`E-11`, `E-12`)

1. **Two-Photon Single-Spine Glutamate Uncaging + `cAMPFIRE-L` / `AKAR4` (`E-11`):**
   * Uncage `MNI-glutamate` + `100 nM` norepinephrine (`β2AR` co-activation) on **one target dendritic spine** in CA1 pyramidal neurons loaded with `20 µM TAT-PDE4D5(64–85)` vs. `20 µM TAT-PDE4D5(64–85)-Scr`.
   * **Predicted Outcome:** `TAT-Scr` restricts `cAMP` / `PKA` activation strictly to the stimulated `80 nm` spine head (`0%` neighbor spillover); `TAT-PDE4D5(64–85)` causes `cAMP` escape through the `27 nm` spine neck into the parent shaft and adjacent silent spines (`heterosynaptic spillover`), phenocopying `Rolipram` *without* catalytic PDE4 inhibition.
2. **Core `GluA1-pSer845` vs. Perisynaptic `CaV1.2-pSer1928` Ratio (`E-12a`):**
   * Stimulate acute hippocampal slices with sub-maximal `Isoproterenol (100 nM, 2 min)` ± `TAT-PDE4D5(64–85)` vs. `TAT-Scr`.
   * **Predicted Outcome:** Uncoupling `PDE4D5` from `PKA-RIIβ` disproportionately elevates **perisynaptic `CaV1.2-pSer1928`** (`r = 38 nm` rim flood) relative to PSD-core `GluA1-pSer845`.
3. **Chemical `LTD` (`NMDA 20 µM, 3 min`) `AKAP5`-Eviction Dead-Zone Test (`E-12b`):**
   * Induce `NMDAR/Calcineurin`-dependent `AKAP5` translocation out of spines (Architecture 2: `PSD-95`-only state) and image PSD-retained `PDE4D5-GFP` and `PDE4B1-mNeonGreen` vs. `AKAP5-mCherry`, testing whether `PSD-95` retains both `PDE4D5` (`7×`) and `pSer133-PDE4B1` (`33×`) independently of `AKAP5`.
4. **`PKA-RIα` (`LLPS`) vs. `PKA-RIIβ` (`Solid-State Spine`) Isoform Swap (`E-12c`):**
   * Compare somatic `cAMPFIRE-L` buffering (`sensitive to 1,6-hexanediol / RIα knockdown`, Architecture 4) vs. `80 nm` spine `cAMP` containment (`resistant to droplet disruption, sensitive to PDE4D5(64–85) Site 1 disruption`, Architecture 3).

---

## VI. Cross-Subtype Sorting, Thermal Firewall & Single-Atom Gate Falsification Assays (`Sim_P2` + `Sim_P3`)

### `E-14` — `42 °C` Febrile Firewall Collapse vs. `PEP_STAB28` Rescue (`Sim_P2 Suite S1`)
* **Quantitative Prediction (`Sim_P2 Table 2`):** Under `37 °C` physiological condensation (`WT`, $\phi = 0.24$, $\psi_D = +30.7\text{ mV}$, $\eta_{\text{cond}} = 1.94$), perisynaptic `β2AR → CaV1.2` bursts achieve `100%` `CaV1.2 Ser1928` hit with only **`0.05 ± 0.03%`** off-target `GluA1 Ser845` leak (`1,667×` selectivity). Heating to **`42 °C`** (febrile seizure threshold) melts the perisynaptic Donnan condensate ($\phi = 0.04$, $\psi_D = 0\text{ mV}$), crashing moat capture from `99.97% → 15.37%` and driving a **`482×` surge in off-target `GluA1 Ser845` leak (`24.08 ± 0.55%`)** — worse than catalytic `Rolipram` (`10.90%`).
* **Protocol:** Perfuse acute CA1 hippocampal slices (or primary neurons expressing `AKAP5-ICUE3` + `PSD95-ICUE3` nanosensors) with sub-maximal `Isoproterenol (50 nM)` at **`37 °C` vs. `41.5–42 °C`**, across 4 treatment arms: `(1) Vehicle`, `(2) 10 µM Rolipram`, `(3) 10 µM TAT-PEP_STAB28`, and `(4) AKAP5/PDE4D S190A` (acrodysostosis-like hypo-condensed control, predicted `11.4×` elevated baseline leak). Assay `pSer1928-CaV1.2` vs. `pSer845-GluA1` by quantitative phospho-Western blot and live `PSD95-ICUE3 / AKAP5-ICUE3` ratio imaging.
* **Diagnostic Outcome:** Selective thermal surge of `GluA1-pSer845` at `42 °C` (mimicking `Rolipram` despite intact catalytic PDE4 activity) that is reversed to baseline by `TAT-PEP_STAB28` directly validates the `Sim_P2` Branch A Donnan firewall mechanism.

### `E-15` — `PDE4B1` (`WT Tyr274` vs. `Tyr274Phe`) Single-Atom `UCR2` Gate & Isoform-Selective Pharmacology (`Sim_P3 Suites P3A/P3B`)
* **Quantitative Prediction (`Sim_P3 Tables 2 & 4`):** In `140 ns` explicit-water MD, a single phenolic hydroxyl distinguishes `PDE4B` (`3G45`, `Tyr274`, **`97.3%` locked at `3.587 ± 0.056 Å`** at `37 °C`) from `PDE4D` (`Phe` at the homologous position). Mutating `PDE4B1` to **`Tyr274Phe`** ("PDE4D-ized") swings the `UCR2` cap open **`+3.934 Å` to `7.521 ± 0.193 Å` (`0.0%` locked**, $p = 1.18\times 10^{-5}$), while `42 °C` fever loosens `WT PDE4B1` to `55.3%` locked ($p = 0.00284$).
* **Protocol:**
  1. **Enzymology & Thermal Shift:** Compare `kcat/Km`, `HDX-MS` protection across `UCR2 aa 247–281`, and `37 °C` vs. `42 °C` basal activation of recombinant `PDE4B1-WT`, `PDE4B1-Y274F`, `PDE4D5-WT`, and `PDE4D5-F196Y` ("PDE4B-ized" reciprocal swap).
  2. **Isoform-Selective Spine Pharmacology:** Test **`Zatolmilast` (`BPN14770`, `PDE4D`-selective allosteric UCR2-cap binder)** vs. **`Nerandomilast` (`BI 1015550`, `PDE4B`-preferring)** vs. **pan-PDE4 `Rolipram`** in hippocampal slices (`GluA1-pSer845` vs. `CaV1.2-pSer1928`) and `PSD-95` condensates (`P3A_30` predicts `Zatolmilast` partitions slightly stronger than `Nerandomilast` into `PSD-95` condensates, $K_p = 0.70$ vs. $0.525$, while selectively gating `PDE4D` vs. `PDE4B` cores).
* **Diagnostic Outcome:** `PDE4B1-Y274F` loses `UCR2` auto-inhibition and gains `Zatolmilast`-like `PDE4D` pharmacology (`reciprocal loss in PDE4D5-F196Y`), whereas selective `PDE4B` vs. `PDE4D` inhibitors cleanly separate **core brake (`PDE4B1`)** from **rim moat (`PDE4D9`) + `1:1` channeling (`PDE4D5`)** phenotypes in intact spines.

### `E-16` — Opposite-Sign `PKA` Condensate Sorting in Reconstituted `PSD-95 + Stargazin + AKAP5` Droplets (`Sim_P3 Suite P3A`)
* **Quantitative Prediction (`Sim_P3 Tables 1 & 4`):** `PKA` phosphorylation drives **strictly opposite spatial trajectories** inside identical postsynaptic condensates:
  * **Core-Pulled / Recruited:** `PDE4B1` (`WT` excluded $K_p = 0.19 \to$ **`pSer133` `33×` recruited** $K_p = 6.35$, $\Delta\Delta G = -2.19\text{ kcal/mol}$, $p = 1.26\times 10^{-5}$) and `PDE4D5` (**`pSer126` `7×` rim-to-core pull**, `R/C: 0.839 → 0.118`, $p = 3.73\times 10^{-5}$).
  * **Rim-Retained:** `PDE4D9` (`WT` rim surfactant $K_p = 3.05$, `R/C = 1.033`; `pSer60` stays rim-enriched `R/C = 0.659`, moving inward only when `AKAP5` is omitted + `9×pStargazin`, $\Delta\Delta G = -0.602$, $p = 0.0020$).
  * **Core-Evicted (Opposite Controls):** `PDE4D4` (`pSer190`, $\Delta\Delta G = +1.597$, $p = 2.09\times 10^{-6}$) and `PDE10A2` (`pThr16`, $\Delta\Delta G = +1.743$, $p = 2.09\times 10^{-4}$).
* **Protocol:** Form core–shell condensates of **`PSD-95 (10 µM) + Stargazin C-tail (10 µM) + SynGAP (5 µM) + AKAP5 (5 µM)`** (following Zeng et al., *Cell* 2018), add `200 nM` Alexa-labeled `PDE4D9`, `PDE4D5`, `PDE4B1`, `PDE4D4`, or `PDE10A2` (`± PKA-Cα + 1 mM Mg-ATP` or `S→A` phospho-null mutants), and quantify radial **Core vs. Rim intensity ratios** by confocal line-scan microscopy.
* **Diagnostic Outcome:** Observing `pSer133-PDE4B1` rush from the dilute phase into the `PSD-95` core while `pSer190-PDE4D4` exits the exact same droplet provides an unambiguous single-experiment falsification of `Sim_P3`'s electrostatic sorting rules.

### `E-17` — `GRK5 pSer475` `PDZ3` Groove-Wedge (`PDE4D8`) & Super-Resolution STED/PALM `80 nm` Nanocluster Pitch (`Sim_P3 Suites P3B/P3D`)
* **Part A (`PDZ3` Groove-Wedge Release of `PDE4D8`, `P3B_11–12` + `P3A_08–09`):**
  * **Prediction:** `GRK5` phosphorylation of `β1-AR` (`-ASESKV → pS475E -ASEEKV`) widens the `PSD-95 PDZ3` binding groove (`1TP3`) by **`+0.624 Å`** (`5.795 → 6.419 Å`, $p = 0.00554$), releasing `PDE4D8` outward from core to rim (`Rim/Core: 0.563 → 1.719`).
  * **Assay:** `FP` competition between `PSD-95 PDZ3` (`1TP3`) and `FITC-β1AR(-ASESKV)` vs. `FITC-β1AR(-A[pS]ESKV / -ASEEKV)` peptides, paired with `β1-AR / PDE4D8` co-IP in `WT` vs. `GRK5`-knockout neurons after isoproterenol.
* **Part B (`80 nm` `PSD-95` Nanocluster Size Arrest by `AKAP5` & `PDE4D9`, `P3D_01–04`):**
  * **Prediction:** `AKAP5` acts as a block-copolymer interfacial brush arresting `PSD-95` coarsening from **`L* = 128.8 nm` (`No-AKAP5`) down to `79.9 nm` (`WT AKAP5`, `D = 33.7 nm`)**, while `PDE4D9` rim surfactant further refines pitch to **`69.9 nm`** (`D = 33.0 nm`) and `PDE4B1` core wetting widens it to **`91.1 nm`** (`D = 36.9 nm`).
  * **Assay:** Dual-color STED or DNA-PAINT super-resolution imaging of endogenous `PSD-95` nanocluster diameter and inter-cluster pitch in CA1 spines comparing `WT`, `AKAP5 KO`, `PDE4D9 shRNA`, and `PDE4B1 shRNA` neurons (`± 1,6-hexanediol` / `cLTD` controls).
