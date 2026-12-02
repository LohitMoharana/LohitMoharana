# Lohit Moharana

Electronics and Communication Engineering undergraduate based in Bhubaneswar, India. I work on edge-AI and neuromorphic computing — bridging machine learning models with the hardware constraints they'll eventually run on.

My recent work centres on **event-driven computation**: processing signals only when something changes, with models small enough to run on microcontrollers and simple logic. I've approached this through Hyperdimensional Computing (HDC), spiking neurons in discrete hardware, and event-driven sensing for biomedical signals.

---

### 🔭 Currently working on
- **MarineSpike** — spike-driven object detection for my underwater pipeline, building on architectures like SpikeYOLO (ECCV 2024) after finding that naive post-hoc ANN→SNN conversion collapses on dense detectors.
- **Isoline** — extending the event-driven ECG detector toward hardware: firmware validation and the rev A carrier board.
- **Primordia** — searching for artificial-life worlds that keep producing new behaviour instead of settling into one dominant lineage.

### 🧠 Focus areas
- **Neuromorphic & event-driven computing:** Hyperdimensional Computing, spiking neurons, level-crossing / event-driven sensing
- **Edge ML on hardware:** microcontroller firmware, tiny models, FPGA/ASIC power estimates, PCB design
- **Computer vision:** object detection, synthetic data generation, multi-object tracking
- **Research practice:** fair evaluation protocols, documented negative results, honest limitations

### 📌 Featured projects
- **[NeuroHDC](https://github.com/LohitMoharana/NeuroHDC)** — Hyperdimensional Computing for edge ECG classification with no trained parameters and zero MACs per inference, benchmarked against 1D-CNN and 1D-ResNet baselines across MIT-BIH, PTB, European ST-T and PhysioNet 2017. Includes a documented finding that random beat-level splits inflate CNN accuracy (98.7% → 72.2% under record-grouped evaluation).
- **[Isoline](https://github.com/LohitMoharana/Isoline)** — Event-driven ECG arrhythmia detection: comparators emit events on 0.1 mV signal changes instead of continuous sampling, and a 5.2 KB integer-only boosted-tree model classifies beats into AAMI classes. ~95.6% accuracy on the MIT-BIH inter-patient split, STM32L432 firmware, and a rev A carrier PCB (designed, not yet fabricated).
- **[DeepOcean-AI](https://github.com/LohitMoharana/DeepOcean-AI)** — Underwater object detection and tracking (YOLOv8 + BoT-SORT), built through iterative real-world failure analysis rather than a single training run — documented false starts included.
- **[event-driven-temporal-net](https://github.com/LohitMoharana/event-driven-temporal-net)** — A 3-2-1 spiking neural network built from discrete TTL logic (counters, comparators, RC reset), validated in simulation up to 10 kHz.
- **[Primordia](https://github.com/LohitMoharana/Primordia)** — An artificial-life sandbox where behaviour evolves from scratch, studied through controlled multi-seed experiments and lesion tests — including what failed to evolve.

<sub>Some recent repositories were built with an AI coding assistant; each README states what it did and what I designed and decided.</sub>

---

<div align="left">
  <img src="https://raw.githubusercontent.com/LohitMoharana/LohitMoharana/output/github-contribution-grid-snake-dark.svg?v=1" alt="Contribution Snake" />
</div>
