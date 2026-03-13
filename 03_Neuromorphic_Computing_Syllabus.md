# Neuromorphic Computing: Exhaustive Syllabus

**Scope:** From biological neuroscience foundations through device physics, chip architectures, SNN algorithms, software frameworks, and applications.
**Level:** Graduate / advanced self-study. Assumes undergraduate calculus, linear algebra, and basic circuit theory.
**Structure:** 14 modules. Each module lists precise reading references per sub-topic.

---

## Module 1: Biological Foundations of Neural Computation

### 1.1 Neuron Biophysics
- Resting membrane potential, ion channels (Na⁺, K⁺, Ca²⁺, Cl⁻)
- Action potential generation: depolarization, repolarization, refractory period
- Hodgkin-Huxley model: conductance-based differential equations
- Cable theory: passive signal propagation along dendrites and axons

### 1.2 Synaptic Transmission
- Chemical synapses: neurotransmitter release, receptor binding
- Excitatory (EPSP) vs. inhibitory (IPSP) postsynaptic potentials
- Synaptic delay, temporal summation, spatial summation
- Electrical synapses (gap junctions)

### 1.3 Neural Coding
- Rate coding vs. temporal coding vs. population coding
- Spike timing precision and reliability
- Information theory of neural codes (bits per spike)
- Sparse coding in sensory cortex

### 1.4 Synaptic Plasticity
- Hebbian learning: "neurons that fire together wire together"
- Long-Term Potentiation (LTP) and Long-Term Depression (LTD)
- Spike-Timing Dependent Plasticity (STDP): asymmetric learning window
  - Pre-before-post → LTP (potentiation)
  - Post-before-pre → LTD (depression)
  - Temporal window: ~20ms for LTP, ~40ms for LTD
- Homeostatic plasticity: synaptic scaling, intrinsic excitability regulation
- Metaplasticity (BCM rule): sliding threshold for LTP/LTD

### 1.5 Brain Organization Relevant to Neuromorphic Design
- Cortical columns, laminar structure
- Recurrent connectivity (>80% of cortical connections are recurrent)
- Small-world network topology
- Energy budget: ~20W for ~86 billion neurons, ~10¹⁵ synapses

**Reading:**
- Gerstner, W., Kistler, W. M., Naud, R. & Paninski, L., *Neuronal Dynamics: From Single Neurons to Networks and Models of Cognition*, Cambridge University Press (2014). ISBN: 978-1-107-06083-8. **Chapters 1–7.** Free online: https://neuronaldynamics.epfl.ch/
- Hodgkin, A. L. & Huxley, A. F., "A quantitative description of membrane current and its application to conduction and excitation in nerve," *J. Physiol.* 117(4), 500–544 (1952). **[The foundational paper of computational neuroscience]**
- Gerstner, W. & Kistler, W. M., *Spiking Neuron Models: Single Neurons, Populations, Plasticity*, Cambridge University Press (2002). ISBN: 978-0-521-89079-1. **Chapters 1–4, 10–12.**
- Markram, H., Gerstner, W. & Sjöström, P. J., "Spike-timing-dependent plasticity: a comprehensive overview," *Frontiers in Synaptic Neuroscience* 4, 2 (2012).
- Bi, G. Q. & Poo, M. M., "Synaptic modifications in cultured hippocampal neurons: dependence on spike timing, synaptic strength, and postsynaptic cell type," *J. Neurosci.* 18(24), 10464–10472 (1998). **[Seminal experimental STDP paper]**
- Dayan, P. & Abbott, L. F., *Theoretical Neuroscience: Computational and Mathematical Modeling of Neural Systems*, MIT Press (2001). ISBN: 978-0-262-04199-7. Chapters 1–8.

---

## Module 2: Spiking Neuron Models

### 2.1 Integrate-and-Fire (IF) Models
- Leaky Integrate-and-Fire (LIF): τ_m dV/dt = -(V - V_rest) + R·I(t), fire if V ≥ V_th
- Parameter space: membrane time constant τ_m, threshold V_th, reset V_reset
- Strengths: computational efficiency, analytical tractability
- Limitations: no adaptation, no subthreshold oscillations

### 2.2 Adaptive Exponential IF (AdEx)
- Exponential term models sharp spike initiation
- Adaptation variable w captures spike-frequency adaptation
- Reproduces ~96% of experimentally observed firing patterns
- Brette, R. & Gerstner, W., "Adaptive exponential integrate-and-fire model as an effective description of neuronal activity," *J. Neurophysiol.* 94, 3637–3642 (2005).

### 2.3 Izhikevich Model
- 2D system: dv/dt = 0.04v² + 5v + 140 - u + I; du/dt = a(bv - u)
- 4 parameters (a, b, c, d) reproduce 20+ firing patterns
- Computational cost: ~13 FLOPs per time step (vs. ~1200 for Hodgkin-Huxley)

### 2.4 Spike Response Model (SRM)
- Generalization of IF models using response kernels
- Membrane potential as convolution of input spikes with kernel functions
- Direct connection to GLM (Generalized Linear Model) for neural data fitting

### 2.5 Hodgkin-Huxley and Compartmental Models
- Full conductance-based model: gating variables m, h, n
- Multi-compartment models (NEURON simulator, Arbor)
- When detailed biophysics matters vs. when it doesn't

### 2.6 Stochastic Neuron Models
- Noisy threshold (escape rate models)
- Stochastic spiking in population models
- Connection to sampling-based inference (neural sampling hypothesis)

**Reading:**
- Gerstner et al., *Neuronal Dynamics* (2014), **Chapters 4–6** (LIF, AdEx, SRM).
- Izhikevich, E. M., "Simple model of spiking neurons," *IEEE Trans. Neural Networks* 14(6), 1569–1572 (2003).
- Izhikevich, E. M., *Dynamical Systems in Neuroscience: The Geometry of Excitability and Bursting*, MIT Press (2007). ISBN: 978-0-262-09043-8.
- Brette, R. et al., "Simulation of networks of spiking neurons: a review of tools and strategies," *J. Comput. Neurosci.* 23, 349–398 (2007).

---

## Module 3: Spiking Neural Network Architectures

### 3.1 Feedforward SNNs
- Tempotron: single-layer classifier based on maximum membrane potential
- SpikeProp: error backpropagation through spike times
- Multi-layer feedforward SNNs with surrogate gradients

### 3.2 Recurrent SNNs
- Liquid State Machine (LSM) / Echo State Networks for spiking systems
- Reservoir computing: random recurrent connections + trained readout
- Recurrent SNNs with BPTT (backpropagation through time)

### 3.3 Convolutional SNNs
- Spiking convolution with shared weights
- Event-driven convolution (only compute on spike arrival)
- Applications: object recognition from event cameras (DVS)

### 3.4 Spiking Transformers
- Self-attention mechanisms adapted for spike-based processing
- SpikFormer, Spike-driven Transformer
- Hybrid architectures: spiking encoders with conventional decoders

### 3.5 Deep SNNs
- ResNet-like skip connections in spiking networks
- SEW-ResNet (Spike-Element-Wise ResNet)
- Batch normalization and threshold balancing for deep SNNs

**Reading:**
- Gütig, R. & Sompolinsky, H., "The tempotron: a neuron that learns spike timing-based decisions," *Nature Neuroscience* 9, 420–428 (2006).
- Maass, W., Natschläger, T. & Markram, H., "Real-time computing without stable states: a new framework for neural computation based on perturbations," *Neural Computation* 14, 2531–2560 (2002). **[Liquid State Machine foundational paper]**
- Maass, W., "Networks of spiking neurons: the third generation of neural network models," *Neural Networks* 10(9), 1659–1671 (1997). **[Seminal paper establishing SNNs as the 3rd generation]**
- Fang, W. et al., "SpikingJelly: an open-source machine learning infrastructure platform for spike-based intelligence," (2023). https://github.com/fangwei123456/spikingjelly
- Zhou, Z. et al., "Spikformer: when spiking neural network meets transformer," *ICLR* (2023). arXiv:2209.15425.
- Fang, W. et al., "Spike-driven transformer," *NeurIPS* (2023). arXiv:2307.01694.
- Fang, W. et al., "Deep residual learning in spiking neural networks," *NeurIPS* (2021). arXiv:2102.04159.

---

## Module 4: Training Spiking Neural Networks

### 4.1 The Non-Differentiability Problem
- Spike function is a Heaviside step: ∂spike/∂V is either 0 or undefined
- This breaks standard backpropagation
- Three paradigms: (A) surrogate gradients, (B) ANN-to-SNN conversion, (C) biologically plausible local learning

### 4.2 Surrogate Gradient Learning
- Replace Heaviside derivative with smooth surrogate during backward pass
- Common surrogates: sigmoid σ(βV), arctangent, triangular, super-spike
- BPTT (Backpropagation Through Time) with surrogate gradients
- Choice of surrogate shape and steepness β affects training dynamics
- State-of-the-art accuracy: within 1–2% of equivalent ANNs on ImageNet

### 4.3 ANN-to-SNN Conversion
- Train a conventional ANN (ReLU activations)
- Replace ReLU with IF neurons, map weights
- Rate coding: higher ReLU activation → higher spike rate
- Tradeoff: conversion accuracy vs. number of timesteps (latency)
- Threshold balancing and calibration techniques

### 4.4 STDP and Local Learning Rules
- Unsupervised STDP: competitive learning, feature extraction
- Reward-modulated STDP (R-STDP): three-factor rule (pre × post × reward)
- Eligibility traces: bridging temporal credit assignment gap
- Limitations: instability in deep networks, difficulty scaling

### 4.5 Hybrid Training Methods
- STDP for unsupervised pre-training + supervised fine-tuning with surrogates
- Tandem learning: ANN teacher guides SNN student
- Online learning / continual learning with local rules on neuromorphic hardware

### 4.6 Event-Driven Backpropagation
- EventProp: exact gradient computation for spike times
- SLAYER: spike layer error reassignment in temporal domain
- Comparison: EventProp (exact but expensive) vs. surrogates (approximate but fast)

**Reading:**
- Neftci, E. O., Mostafa, H. & Zenke, F., "Surrogate gradient learning in spiking neural networks: bringing the power of gradient-based optimization to spiking neural networks," *IEEE Signal Processing Magazine* 36, 51–63 (2019). arXiv:1901.09948. **[The definitive surrogate gradient tutorial]**
- Zenke, F. & Ganguli, S., "SuperSpike: supervised learning in multilayer spiking neural networks," *Neural Computation* 30(6), 1514–1541 (2018). arXiv:1705.11146.
- Diehl, P. U. & Cook, M., "Unsupervised learning of digit recognition using STDP," *Frontiers in Computational Neuroscience* 9, 99 (2015).
- Frémaux, N. & Gerstner, W., "Neuromodulated spike-timing-dependent plasticity, and theory of three-factor learning rules," *Frontiers in Neural Circuits* 9, 85 (2016).
- Rueckauer, B. et al., "Conversion of continuous-valued deep networks to efficient event-driven networks for image classification," *Frontiers in Neuroscience* 11, 682 (2017).
- Shrestha, S. B. & Orchard, G., "SLAYER: Spike layer error reassignment in time," *NeurIPS* (2018). arXiv:1810.08646.
- Wunderlich, T. C. & Pehle, C., "Event-driven backpropagation for exact gradients in spiking neural networks," *Scientific Reports* 11, 12829 (2021). arXiv:2009.13321.
- "The Future of Brain-inspired Computing: A Survey on Large-scale Spiking Neural Networks," SSRN:5166170 (2025).

---

## Module 5: Neuromorphic Device Physics — Memristors

### 5.1 Memristor Fundamentals
- Chua's postulate (1971): the missing circuit element relating charge and flux
- Resistance switching: SET (low resistance) and RESET (high resistance)
- Analog vs. binary switching regimes
- Endurance (10⁴–10⁷ cycles), retention (>10 years target), variability

### 5.2 RRAM (Resistive RAM)
- Filamentary switching: conductive filament of metal atoms or oxygen vacancies
- Oxide materials: HfO₂, TaO₂, TiO₂
- Valence Change Mechanism (VCM) vs. Electrochemical Metallization (ECM)
- Device footprint: down to 10×10 nm²
- 3D integration: horizontal stacking in BEOL of CMOS (demonstrated at 28nm HKMG)

### 5.3 Phase Change Memory (PCM)
- Chalcogenide glass (GST: Ge₂Sb₂Te₅)
- Amorphous (high resistance) ↔ crystalline (low resistance) via Joule heating
- Programming: RESET (melt-quench to amorphous), SET (anneal to crystalline)
- Energy: ~nanojoule per switching event
- Multi-level storage via partial crystallization
- Intel/Micron 3D XPoint (discontinued, but physics remains relevant)

### 5.4 Ferroelectric Memristors (FeFET, FTJ)
- Ferroelectric polarization switching modulates tunnel current
- HfO₂-based ferroelectrics (CMOS compatible)
- Advantages: low power, high endurance
- Demonstrated: 24×24 crossbar array with 98.78% MNIST accuracy (2025)

### 5.5 Spintronic Devices
- Magnetic Tunnel Junction (MTJ): spin-transfer torque (STT-MRAM)
- Spin-orbit torque (SOT-MRAM)
- Domain wall motion devices for multi-level synaptic weights
- Advantages: near-unlimited endurance, fast switching (~ns)
- Challenges: limited resistance ratio (TMR ~200%)

### 5.6 Emerging Device Technologies
- Electrochemical RAM (ECRAM): gradual, symmetric, linear updates
- 2D material memristors (MoS₂, h-BN): atomically thin, low energy (~0.2 fJ)
- Photonic memristors for optical neuromorphic computing
- Organic memristors for flexible/wearable neuromorphic systems

**Reading:**
- Chua, L. O., "Memristor — the missing circuit element," *IEEE Trans. Circuit Theory* CT-18(5), 507–519 (1971). **[The original memristor paper]**
- Strukov, D. B. et al., "The missing memristor found," *Nature* 453, 80–83 (2008). **[First physical demonstration]**
- Ielmini, D. & Wong, H.-S. P., "In-memory computing with resistive switching devices," *Nature Electronics* 1, 333–343 (2018).
- "Review of Memristors for In-Memory Computing and Spiking Neural Networks," *Advanced Intelligent Systems* (2025). DOI: 10.1002/aisy.202500806.
- "Resistive Switching Random-Access Memory (RRAM): Applications and Requirements for Memory and Computing," *Chemical Reviews* (2024). DOI: 10.1021/acs.chemrev.4c00845.
- Boniardi, M. et al., "Phase Change Memory: A Review on Electrical Behavior and Use in Analog In-Memory-Computing Applications," *Advanced Electronic Materials* 10(12) (2024). DOI: 10.1002/aelm.202400599.
- "Brain-inspired Computing Based on Large-Scale Memristor Crossbar Arrays," *Advanced Functional Materials* (2025). DOI: 10.1002/adfm.202528309.
- "Low-Power Memristor for Neuromorphic Computing: From Materials to Applications," *PMC* (2025). DOI: 10.3390/nano15080614.
- "In-memory computing with emerging memory devices: Status and outlook," *APL Machine Learning* 1(1), 010902 (2023).

---

## Module 6: In-Memory Computing with Crossbar Arrays

### 6.1 The Von Neumann Bottleneck
- Memory wall: data movement costs dominate computation energy
- Processing-in-Memory (PIM) and Compute-in-Memory (CIM) paradigms
- Why neuromorphic naturally sidesteps this bottleneck

### 6.2 Analog Matrix-Vector Multiplication (MVM)
- Ohm's law: I = G × V (current = conductance × voltage)
- Kirchhoff's current law: column current = Σ(Gᵢⱼ × Vᵢ) = dot product
- Full MVM in a single step: O(1) time complexity
- Differential pair encoding for signed weights: W = G⁺ - G⁻

### 6.3 Crossbar Array Architectures
- Passive crossbar (1R): simple but sneak-path currents
- 1T1R (one transistor, one resistor): transistor selector eliminates sneak paths
- 1S1R (one selector, one resistor): higher density than 1T1R
- 3D stacked crossbar arrays

### 6.4 Non-Idealities and Mitigation
- Device variability (cycle-to-cycle, device-to-device)
- IR drop along metal lines (limits array size)
- ADC/DAC precision requirements and energy overhead
- Write noise, read disturb, stuck-at faults
- Variation-aware training: inject noise during training to build robustness

### 6.5 Digital vs. Analog CIM
- Analog CIM: higher throughput, lower precision (4–8 bit effective)
- Digital CIM: SRAM-based, exact computation, lower density
- Hybrid approaches: analog MVM + digital accumulation

### 6.6 Benchmarks and Metrics
- TOPS (Tera Operations Per Second)
- TOPS/W (energy efficiency)
- Compute density (TOPS/mm²)
- Comparison: GPU (~1 TOPS/W) vs. analog CIM (~10–100 TOPS/W) vs. neuromorphic (~1000 TOPS/W for sparse workloads)

**Reading:**
- Sebastian, A. et al., "Memory devices and applications for in-memory computing," *Nature Nanotechnology* 15, 529–544 (2020).
- Li, C. et al., "Analogue signal and image processing with large memristor crossbars," *Nature Electronics* 1, 52–59 (2018).
- "4K-memristor analog-grade passive crossbar circuit," *Nature Communications* 12, 5198 (2021).
- "Wafer-scale fabrication of memristive passive crossbar circuits for brain-scale neuromorphic computing," *Nature Communications* (2025). DOI: 10.1038/s41467-025-63831-2.
- "Achieving high precision in analog in-memory computing systems," *npj Unconventional Computing* (2025). DOI: 10.1038/s44335-025-00044-2.
- Yu, S. et al., "Compute-in-memory chips for deep learning: recent trends and prospects," *IEEE Circuits and Systems Magazine* 21(3), 31–56 (2021).

---

## Module 7: Digital Neuromorphic Processors

### 7.1 Intel Loihi 1 and Loihi 2
- **Loihi 1** (2018): 128 neuromorphic cores, 128K neurons, 128M synapses per chip, 14nm
- **Loihi 2** (2021): 128 asynchronous neuron cores + 6 Lakemont x86 cores, Intel 4 process
  - Up to 1 million neurons per chip
  - Programmable neuron models via microcode
  - Graded spikes (integer data payloads, not just binary)
  - On-chip STDP-like learning rules
  - 10× faster processing, 15× greater resource density vs. Loihi 1
- **Hala Point** (2024): 1,152 Loihi 2 chips, 1.15 billion neurons, 128 billion synapses
  - Largest neuromorphic system by Intel
  - Deployed at Sandia National Laboratories
- **Kapoho Point**, **Pohoiki Springs**: intermediate-scale research systems

### 7.2 IBM TrueNorth
- 1 million neurons, 256 million synapses on a single chip (2014)
- 5.4 billion transistors, 28nm CMOS
- 4096 neurosynaptic cores, each with 256 neurons
- Event-driven, no clock within cores (globally synchronous tick)
- 70 mW at real-time video classification
- Fixed neuron model (no on-chip learning)

### 7.3 SpiNNaker and SpiNNaker2
- **SpiNNaker 1** (Manchester, 2018): 1 million ARM968 cores, real-time biological neural simulation
  - Part of EU Human Brain Project
  - Simulated 1% of human brain in biological real-time
- **SpiNNaker2** (TU Dresden / SpiNNcloud, 2024):
  - 152 ARM cores per chip, 22nm process
  - 152K neurons, 152M synapses per chip
  - Distributed GPU-like accelerators per core
  - Supports both SNNs and conventional DNNs
  - World's largest neuromorphic supercomputer: 5 million cores (Dresden)
  - Deployed at Sandia National Labs (June 2025): 150–180 million neurons
  - 100× lower energy than CPU for deep rewiring algorithms

### 7.4 BrainScaleS-2 (Heidelberg)
- Mixed-signal: analog neuron/synapse circuits + digital processors
- 512 adaptive IF neurons, 131K 6-bit SRAM synapses, 65nm
- **1,000× biological real-time** (accelerated emulation, not simulation)
- Two on-chip PPUs (Plasticity Processing Units) with SIMD extension
- Hardware-in-the-loop training with PyTorch and JAX
- Freely accessible via EBRAINS platform

### 7.5 BrainChip Akida
- **Akida 1.0**: event-driven neural processor, 1.2M neurons, 10 billion synapses
- **Akida 2.0 (Akida Pulsar)**: temporal event-based processing
  - 500× lower energy than conventional AI cores (claimed)
  - On-chip learning (few-shot incremental learning)
  - Edge deployment: smart sensors, automotive, IoT
- **MetaTF** software framework (TensorFlow-compatible)

### 7.6 Other Notable Platforms
- **Tianjic** (Tsinghua/Beijing): hybrid chip supporting both ANNs and SNNs on same silicon
- **DYNAPs** (ETH Zurich / SynSense): Dynamic Neuromorphic Asynchronous Processor, mixed-signal
- **ODIN** (UC Louvain): 256 neurons, online learning, sub-mW

**Reading:**
- Davies, M. et al., "Loihi: a neuromorphic manycore processor with on-chip learning," *IEEE Micro* 38(1), 82–99 (2018).
- Intel, "Loihi 2 Technology Brief": https://www.intel.com/content/www/us/en/research/neuromorphic-computing-loihi-2-technology-brief.html
- Merolla, P. A. et al., "A million spiking-neuron integrated circuit with a scalable communication network and interface," *Science* 345(6197), 668–673 (2014). **[TrueNorth paper]**
- Furber, S. B. et al., "The SpiNNaker Project," *Proc. IEEE* 102(5), 652–665 (2014).
- "SpiNNaker2: A Large-Scale Neuromorphic System for Event-Based and Asynchronous Machine Learning," arXiv:2401.04491 (2024).
- Pehle, C. et al., "The BrainScaleS-2 accelerated neuromorphic system with hybrid plasticity," *Frontiers in Neuroscience* 16, 795876 (2022).
- Open Neuromorphic Hardware Guide: https://open-neuromorphic.org/neuromorphic-computing/hardware/
- "Neuromorphic Computing and Applications: A Topical Review," *WIREs Data Mining and Knowledge Discovery* (2025). DOI: 10.1002/widm.70014.

---

## Module 8: Software Frameworks for Neuromorphic Systems

### 8.1 SNN Simulators
- **NEST** (Neural Simulation Tool): point-neuron simulator, MPI-parallel, HPC-scale
- **Brian2**: equation-oriented SNN simulator in Python (user defines equations directly)
- **NEURON/Arbor**: detailed compartmental models (biophysics focus)
- **BindsNET**: PyTorch-based SNN simulation (machine learning focus)

### 8.2 Deep Learning Frameworks for SNNs
- **SpikingJelly** (Tsinghua): PyTorch-based, CuPy acceleration, supports surrogate gradient and ANN-to-SNN
- **snnTorch**: PyTorch-based tutorial-oriented SNN framework
- **Norse**: PyTorch-based, bio-inspired neurons, functional API
- **Lava** (Intel): open-source, hardware-agnostic, runs on CPU/GPU and Loihi
  - Communicating Sequential Processes (CSP) execution model
  - Process-based abstraction (Processes, Ports, Connections)
  - Lava-DL: deep learning library for Lava

### 8.3 Hardware-Specific Toolchains
- **Intel NxSDK** → **Lava**: Loihi programming
- **PyNN**: simulator-independent API (supports NEST, Brian2, SpiNNaker, BrainScaleS)
- **MetaTF** (BrainChip): TensorFlow-compatible Akida deployment
- **BrainScaleS OS** + **hxtorch**: JAX/PyTorch integration for BrainScaleS-2
- **SpiNNaker toolchain**: PyNN-based, sPyNNaker

### 8.4 Event Camera Integration
- **tonic**: PyTorch-compatible event data loading and augmentation
- **DV** (iniVation): Dynamic Vision processing library
- Event representations: event frames, voxel grids, time surfaces

**Reading:**
- Lava documentation: https://lava-nc.org/ and https://github.com/lava-nc/lava
- SpikingJelly documentation: https://spikingjelly.readthedocs.io/
- Eshraghian, J. K. et al., "Training spiking neural networks using lessons from deep learning," *Proc. IEEE* 111(9), 1016–1054 (2023). arXiv:2109.12894. **[Excellent tutorial covering SpikingJelly, snnTorch, surrogate gradients]**
- Stimberg, M. et al., "Brian 2, an intuitive and efficient neural simulator," *eLife* 8, e47314 (2019).
- Gewaltig, M.-O. & Diesmann, M., "NEST (Neural Simulation Tool)," *Scholarpedia* 2(4), 1430 (2007).
- Davison, A. P. et al., "PyNN: a common interface for neuronal network simulators," *Frontiers in Neuroinformatics* 2, 11 (2009).

---

## Module 9: Event-Driven Sensing and Data

### 9.1 Dynamic Vision Sensors (DVS)
- Principle: each pixel independently reports brightness changes as events (x, y, t, polarity)
- Temporal resolution: microsecond-level (vs. millisecond for frame cameras)
- Dynamic range: >120 dB (vs. ~60 dB for conventional cameras)
- No motion blur, no redundant static background data
- Key devices: iniVation DVS, DAVIS (combines frames + events), Prophesee Metavision

### 9.2 Event-Based Audio (Silicon Cochlea)
- Spike-based frequency decomposition mimicking basilar membrane
- Real-time audio processing with sub-millisecond latency
- DynapSE-based audio front-ends

### 9.3 Neuromorphic Tactile Sensors
- Event-based pressure/shear sensing
- Spike encoding of tactile features
- Applications: robotic grasping, prosthetics

### 9.4 Event Data Processing Techniques
- Event filtering (refractory filtering, nearest-neighbor filtering)
- Feature extraction: time surfaces, event histograms, spike tensors
- Spatiotemporal convolutions on event clouds

**Reading:**
- Gallego, G. et al., "Event-based vision: a survey," *IEEE Trans. Pattern Analysis and Machine Intelligence* 44(1), 154–180 (2022). arXiv:1904.08405. **[The comprehensive DVS survey]**
- Lichtsteiner, P., Posch, C. & Delbruck, T., "A 128×128 120 dB 15 μs latency asynchronous temporal contrast vision sensor," *IEEE JSSC* 43(2), 566–576 (2008). **[Original DVS paper]**
- Liu, S.-C. & Delbruck, T., "Neuromorphic sensory systems," *Current Opinion in Neurobiology* 20(3), 288–295 (2010).
- tonic library: https://github.com/neuromorphs/tonic

---

## Module 10: Applications of Neuromorphic Computing

### 10.1 Computer Vision (Event-Based)
- Object detection and tracking with DVS + SNN
- Optical flow estimation from events
- SLAM (Simultaneous Localization and Mapping) with event cameras
- Gesture recognition in real-time

### 10.2 Robotics
- Low-latency obstacle avoidance with neuromorphic vision
- Neuromorphic control of robotic arms (BrainScaleS-2 motor control demo)
- Insect-inspired navigation (CX model on Loihi)
- Drone stabilization with event cameras

### 10.3 Edge AI and IoT
- Always-on keyword spotting at microwatt power
- Predictive maintenance (vibration pattern recognition)
- Smart sensor fusion at the edge
- Heartbeat anomaly detection on neuromorphic chips

### 10.4 Optimization and Constraint Satisfaction
- Spiking Boltzmann machines for combinatorial optimization
- QUBO (Quadratic Unconstrained Binary Optimization) on Loihi
- Graph coloring, TSP approximation with neuromorphic hardware

### 10.5 Scientific Computing
- Ising model simulation on neuromorphic hardware
- Differential equation solvers with analog neuromorphic circuits
- Particle physics event filtering (CMS experiment at CERN exploring neuromorphic triggers)

### 10.6 Natural Language Processing
- LLM on Loihi 2: Eshraghian et al. (April 2025) demonstrated the first LLM on neuromorphic hardware
  - Equivalent accuracy to GPU-based LLM, 50% less energy
- Spike-based word embeddings and sequence processing

### 10.7 Continual Learning
- Neuromorphic hardware naturally supports online learning (no catastrophic forgetting with proper plasticity)
- Neuromorphic Continual Learning (NCL): combining local learning rules with memory replay

**Reading:**
- Schuman, C. D. et al., "A survey of neuromorphic computing and neural networks in hardware," arXiv:1705.06963 (2017, updated 2022). **[The most comprehensive hardware survey]**
- "Exploring Neuromorphic Computing Based on Spiking Neural Networks: Algorithms to Hardware," *ACM Computing Surveys* (2023). DOI: 10.1145/3571155.
- "Continual Learning with Neuromorphic Computing: Foundations, Methods, and Emerging Applications," arXiv:2410.09218 (2024).
- Osswald, M. et al., "A spiking neural network model of 3D perception for event-driven neuromorphic stereo vision systems (HOTS)," *Scientific Reports* 7, 40703 (2017).
- Intel Labs, "Loihi research publications": https://www.intel.com/content/www/us/en/research/neuromorphic-computing.html

---

## Module 11: Benchmarking and Evaluation

### 11.1 Neuromorphic Benchmarks
- **NeuroBench** (2023): standardized benchmarking framework for neuromorphic systems
  - Algorithm track (accuracy, sparsity, connectivity) + system track (energy, latency, area)
- **N-MNIST, N-Caltech101**: neuromorphic versions of classic datasets (recorded with DVS)
- **DVS-Gesture**: hand gesture recognition from event camera
- **SHD (Spiking Heidelberg Digits)**: temporal speech recognition benchmark

### 11.2 Metrics That Matter
- Synaptic Operations Per Second per Watt (SOP/s/W)
- Event throughput (events/second)
- Latency (sensor-to-output)
- Energy per inference (nJ or μJ per classification)
- Accuracy vs. energy Pareto frontier

### 11.3 Fair Comparison with Conventional AI
- Apples-to-apples: same task, same accuracy, compare energy/latency
- When neuromorphic wins: sparse, temporal, low-power, always-on workloads
- When GPUs win: dense matrix operations, large batch inference, training
- Honest assessment of the current gap

**Reading:**
- Yik, J. et al., "NeuroBench: advancing neuromorphic computing through collaborative, fair and representative benchmarking," arXiv:2304.04640 (2023).
- Orchard, G. et al., "Converting static image datasets to spiking neuromorphic datasets using saccades," *Frontiers in Neuroscience* 9, 437 (2015).
- Amir, A. et al., "A low power, fully event-based gesture recognition system," *CVPR* (2017).
- Cramer, B. et al., "The Heidelberg spiking datasets for the systematic evaluation of spiking neural networks," *IEEE Trans. Neural Networks and Learning Systems* (2022).

---

## Module 12: Neuromorphic Engineering Design Principles

### 12.1 Event-Driven Computation
- Compute only when data arrives (no idle clock cycles)
- Asynchronous circuits: handshake protocols, delay-insensitive logic
- Address-Event Representation (AER) for spike communication

### 12.2 Mixed-Signal Design
- Sub-threshold analog CMOS for low-power neuron/synapse circuits
- Mismatch as a feature (mimics biological variability) vs. mismatch as a bug
- Current-mode vs. voltage-mode neuron circuits

### 12.3 Network-on-Chip (NoC) for Spike Routing
- Hierarchical routing: local (intra-core) → mesh (intra-chip) → inter-chip
- Multicast spike delivery
- Congestion management for spike storms

### 12.4 Co-Design: Algorithm-Hardware
- Hardware-aware neural architecture search (NAS) for SNNs
- Mapping SNNs to neuromorphic hardware constraints (fan-in/fan-out limits, weight precision)
- Compilation: from high-level SNN description to hardware configuration

**Reading:**
- Indiveri, G. et al., "Neuromorphic silicon neuron circuits," *Frontiers in Neuroscience* 5, 73 (2011).
- Liu, S.-C., Delbruck, T., Indiveri, G., Whatley, A. & Douglas, R., *Event-Driven Neuromorphic Systems*, Wiley (2015). ISBN: 978-0-470-01849-1.
- Boahen, K. A., "Point-to-point connectivity between neuromorphic chips using address events," *IEEE Trans. Circuits and Systems II* 47(5), 416–434 (2000).
- Mead, C., *Analog VLSI and Neural Systems*, Addison-Wesley (1989). ISBN: 978-0-201-05992-8. **[The founding text of neuromorphic engineering]**

---

## Module 13: Energy Efficiency and the Path to Commercialization

### 13.1 The Energy Argument
- Training GPT-4: estimated ~$100M in electricity
- Human brain: ~20W for vastly richer cognitive processing
- Neuromorphic promise: 100–1000× energy reduction for inference on suitable workloads
- Current reality: improvements demonstrated on specific benchmarks, not general-purpose

### 13.2 Commercial Landscape (2025)
- **Intel** neuromorphic program (INRC): research focus, no mass-market chip
- **BrainChip (ASX: BRN)**: only publicly traded pure-play neuromorphic company; Akida IP licensing
- **SynSense**: DYNAP-CNN chips for edge vision; commercially available
- **SpiNNcloud Systems**: SpiNNaker2 commercially available as HPC platform
- **GrAI Matter Labs**: GrAI VIP (Vision Inference Processor), event-based edge AI
- **Innatera**: analog neuromorphic sensor processor for ultra-low-power edge
- Market projection: ~$45 billion by 2030 (various analyst estimates)

### 13.3 Barriers to Adoption
- Lack of killer application that clearly demonstrates neuromorphic superiority
- Small developer ecosystem compared to GPU/CUDA
- Limited tool maturity (compilers, debuggers, profilers)
- Device variability and yield challenges for analog implementations
- Need for new programming paradigms (event-driven, not batch-oriented)

### 13.4 The Road Ahead
- Gradient-based training now standard for digital neuromorphic (surrogate gradients)
- Convergence with edge AI market (sensor processing, always-on inference)
- Hybrid digital-analog architectures gaining traction
- Standardization efforts (NeuroBench, Open Neuromorphic community)

**Reading:**
- "The road to commercial success for neuromorphic technologies," *Nature Communications* 16 (2025). DOI: 10.1038/s41467-025-57352-1.
- "Can neuromorphic computing help reduce AI's high energy cost?" *PNAS* (2025). DOI: 10.1073/pnas.2528654122.
- "Neuromorphic Computing: Cutting-Edge Advances and Future Directions," *IntechOpen* (2025). https://www.intechopen.com/chapters/1199622
- "A Survey on Neuromorphic Architectures for Running AI Algorithms," *MDPI Electronics* 13(15), 2963 (2024).
- Open Neuromorphic community: https://open-neuromorphic.org/

---

## Module 14: Open Problems and Frontier Research

### 14.1 Scalable On-Chip Learning
- Training deep SNNs entirely on neuromorphic hardware (not just inference)
- On-chip surrogate gradient computation (requires local error signals)
- Equilibrium propagation and contrastive learning as neuromorphic-compatible alternatives to backprop
- Scellier, B. & Bengio, Y., "Equilibrium propagation: bridging the gap between energy-based models and backpropagation," *Frontiers in Computational Neuroscience* 11, 24 (2017).

### 14.2 Large-Scale Integration
- Wafer-scale neuromorphic systems (beyond BrainScaleS-1's wafer-scale approach)
- 3D stacked memristive crossbars at brain-scale density
- Thermal management for dense analog compute
- "Wafer-scale fabrication of memristive passive crossbar circuits for brain-scale neuromorphic computing," *Nature Communications* (2025).

### 14.3 Bridging the SNN-ANN Accuracy Gap
- Current gap: ~2–5% on ImageNet for equivalent architectures
- Improving temporal coding efficiency (fewer timesteps, higher accuracy)
- Attention mechanisms adapted for spikes
- Foundation models for SNNs?

### 14.4 Neuromorphic + Quantum
- Quantum neuromorphic computing: using quantum systems as neurons
- Quantum reservoir computing with spin systems
- Speculative but mathematically interesting

### 14.5 Theoretical Foundations
- Computational power of SNNs vs. ANNs (Maass: SNNs are at least as powerful as sigmoidal ANNs)
- What temporal codes can compute that rate codes cannot
- Information-theoretic limits of spike-based computation
- Formal verification of neuromorphic hardware behavior

### 14.6 Neuro-AI Convergence
- Using neuroscience to inspire better AI (original neuromorphic vision)
- Using AI to understand the brain (computational neuroscience)
- Bidirectional transfer: predictive coding, active inference, free energy principle
- Can neuromorphic hardware accelerate brain simulation for neuroscience?

**Reading:**
- Zenke, F. & Neftci, E. O., "Brain-inspired learning on neuromorphic substrates," *Proc. IEEE* 109(5), 935–950 (2021). arXiv:2010.11931.
- Maass, W., "To spike or not to spike: that is the question," *Proc. IEEE* 103(12), 2219–2224 (2015).
- Richards, B. A. et al., "A deep learning framework for neuroscience," *Nature Neuroscience* 22, 1761–1770 (2019).
- "Neuromorphic Computing 2025: Current State of the Art," https://humanunsupervised.com/papers/neuromorphic_landscape.html **[Excellent 2025 landscape overview]**
- Nature collection, "Neuromorphic Hardware and Computing 2024": https://www.nature.com/collections/jaidjgeceb

---

## Appendix: Recommended Textbooks and Core Resources (Complete List)

| # | Resource | Coverage |
|---|----------|----------|
| 1 | Mead, *Analog VLSI and Neural Systems* (1989) | Founding text of neuromorphic engineering |
| 2 | Gerstner & Kistler, *Spiking Neuron Models* (2002) | Neuron models, plasticity, populations |
| 3 | Gerstner et al., *Neuronal Dynamics* (2014, free online) | Modern computational neuroscience |
| 4 | Izhikevich, *Dynamical Systems in Neuroscience* (2007) | Bifurcation theory, neuron excitability |
| 5 | Dayan & Abbott, *Theoretical Neuroscience* (2001) | Mathematical foundations |
| 6 | Liu et al., *Event-Driven Neuromorphic Systems* (2015) | Hardware design principles |
| 7 | Schuman et al., arXiv:1705.06963 (2017) | Comprehensive hardware survey |
| 8 | Neftci et al., *IEEE Signal Proc. Mag.* (2019) | Surrogate gradient tutorial |
| 9 | Eshraghian et al., *Proc. IEEE* (2023) | Modern SNN training tutorial |
| 10 | NeuroBench (2023) | Standardized benchmarking |
| 11 | Open Neuromorphic (community) | Hardware guides, tutorials, papers |
| 12 | Gallego et al., *IEEE TPAMI* (2022) | Event-based vision survey |

---

*Syllabus compiled March 2026. References verified against arXiv, Nature, IEEE, ACM, and publisher records.*
