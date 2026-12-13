# Moving Quality Inspection Upstream in Metal 3D Printing
### A continuous-improvement project: from 10-day post-build X-ray CT inspection to in-process defect detection

**Where:** Additive Manufacturing Lab, West Virginia University (NSF Grant 2119654)
**Process:** Laser Directed Energy Deposition (DED) of Inconel 718 on a hybrid additive/CNC machine
**My role:** I did the full project: thermal camera installation and calibration, printing experiments, X-ray CT-based labeling, analysis and models. I wrote the setup procedure and trained a new graduate student on it.

<!-- ADD FIGURE: photo of the pyrometer camera mounted inside the DED chamber (thesis Fig. 4.2a) -->

---

## A3 summary

| | |
|---|---|
| **Problem** | Internal pores weaken printed metal parts, and they could only be found **after** the build with X-ray CT. |
| **Current state** | CT scan: **70 hours and $750 per part.** Manual defect labeling: **1 week per 10 layers.** Part quality was known **about 10 days after printing.** CT was too costly to run on every part. |
| **Goal** | Detect defect-linked process abnormalities **during the build** and reduce reliance on 100% CT inspection. |
| **Root-cause observations** | Higher porosity at maximum laser power and scan speed. More small pores in the lower layers than in the upper ones. |
| **Countermeasures** | (1) In-process thermal monitoring, (2) CT-to-thermal data labeling, (3) in-process defect classifier, (4) synthetic defect data for rare defects, (5) automated CT pore segmentation |
| **Standard work and 5S** | Written camera setup and calibration procedure, adopted in the lab, with a new student trained on it. Lab organized for powder storage, sample tracking and data folder structure. |
| **Results** | **98.2%** average defect-classification accuracy (**99.5%** semi-supervised, **100% precision**). Defect-detection F1 raised from **0.41 to 0.97**. Learned from **7,812 images** of a part that was never CT-scanned. |

---

## 1. Current state: post-build inspection

```
Print part  ──►  X-ray CT scan (70 h, $750)  ──►  Manual pore labeling (1 week / 10 layers)  ──►  Quality known (~10 days later)
```

- Defects are found only after material, machine time and labor are already spent.
- CT cost limited inspection to a **sample** of parts: of the two parts printed, only one was scanned.
- Manual labeling was the slowest step and depended on one person.

## 2. Observations from the process (root-cause direction)
- **Process parameters:** porosity increased at **maximum laser power combined with maximum scan speed**.
- **Build height:** the **lower layers** had more small pores than the upper layers. One hypothesis is that early layers cool faster because the substrate acts as a heat sink, which can trap gas before it escapes. The thermal data supports investigating this further.

*The project was exploratory, so these are documented patterns, not a formal designed experiment.*

## 3. Countermeasures

### 3.1 In-process thermal monitoring (measurement system)
- Mounted a two-color pyrometer camera (Stratonics ThermaViz TV200) inside the DED chamber, off-axis at **57°** so the laser head and CNC tooling would not block its view of the melt pool.
- Set the working distance at **245 ± 30 mm** with a **42 mm** focal length.
- Did **positional and temperature calibration** and calibrated a **neutral density filter** to prevent pixel saturation.
- Tuned the **exposure time (0.3 ms) by experiment**.
- Printed two Inconel 718 thin walls (40 mm, 10 layers each) at different laser powers and frame rates. That produced **9,259 thermal images**.

<!-- ADD FIGURE: normal vs abnormal melt pool thermal images (thesis Fig. 4.3) -->

### 3.2 Standard work: setup and calibration procedure
I documented the camera installation, calibration and recording steps as a written procedure. Other lab members adopted it, and I used it to train a new graduate student. This made the setup repeatable instead of dependent on one person.

<!-- OPTIONAL: link or attach the procedure (remove anything confidential) -->

### 3.3 5S: lab organization
- **Powder storage:** organized and labeled metal powder storage.
- **Sample tracking:** set up a tracking system for printed and scanned samples.
- **Data:** standardized the folder structure for thermal, CT and label data, so a CT pore location could be traced to the matching thermal frames.

<!-- ADD: one sentence per item on exactly what you did, plus before/after photos if you have them -->

### 3.4 Linking defects to the process (labeling)
I CT-scanned one part (SkyScan 1272) to find the pores between layers. Then I matched each pore location to the melt-pool images captured at that spot during printing.
**Result:** 1,447 labeled images, of which **76 were abnormal and 1,371 normal (18:1)**.

### 3.5 In-process defect classifier
- Trained classifiers (Vision Transformer) to flag abnormal melt pools from thermal images.
- **98.2% average accuracy** in 6-fold cross-validation.
- A semi-supervised version also learned from the **7,812 images of the part that was never CT-scanned**, reaching **99.5% accuracy, 100% precision and 0.95 F1**.

<!-- ADD FIGURE: confusion matrix (thesis Fig. 4.10) -->

### 3.6 Fixing the rare-defect problem
With only 1 defect image for every 18 normal ones, the classifier missed most defects. I built a domain-aware diffusion model that generates realistic synthetic thermal images of defective melt pools. With the defect class balanced, **F1 for detecting defects rose from 0.41 to 0.97**, and recall stayed above 95% in most folds.

<!-- ADD FIGURE: real vs synthetic melt pool images (thesis Fig. 5.9) -->

### 3.7 Automating the CT inspection step
To attack the manual-labeling bottleneck, I developed an automated pore segmentation method for X-ray CT images. Clustering generates the prompts that guide a vision foundation model (Segment Anything), so it needs **no manual labels or model training**. I validated it on NIST's public CT scans of cobalt-chrome parts and reached a **Dice score up to 0.88**, comparable to prompts made from reference masks.

---

## 4. Future state

```
Print part + live thermal monitoring  ──►  Classifier flags abnormal melt pools during the build  ──►  CT only to confirm flagged or sampled parts
```

Every part screened in-process instead of CT-scanned avoids **70 hours and $750 of scanning**, plus the manual labeling time. *This is a projected benefit; the system was validated offline and not yet deployed on the machine.*

**Next steps:** run the classifier on an edge device next to the machine, and run a designed experiment on laser power, scan speed and layer height to confirm the porosity patterns.

## Publications
1. Era, I. Z., et al. *In-situ melt pool characterization via thermal imaging for defect detection in directed energy deposition using vision transformers.* Journal of Manufacturing Processes 145 (2025): 11–21.
2. Era, I. Z., et al. *An unsupervised approach towards promptable defect segmentation in laser-based additive manufacturing by Segment Anything.* npj Advanced Manufacturing 2.1 (2025): 10.
3. Era, I. Z., et al. *Machine learning in directed energy deposition (DED) additive manufacturing: A state-of-the-art review.* Manufacturing Letters 35 (2023): 689–700.
