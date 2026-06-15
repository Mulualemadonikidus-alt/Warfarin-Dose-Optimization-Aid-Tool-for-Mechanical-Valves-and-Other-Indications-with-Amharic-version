# 🩺 Warfarin Dose Optimization Assistant

### *For Mechanical Valves and Other Indications (With Bilingual Amharic Support)*

Achieving optimal warfarin maintenance therapy within public anticoagulation clinics is an enduring clinical challenge for both physicians and patients. This intuitive, client-side **Clinical Decision Support System (CDSS)** is engineered to operationalize current global consensus protocols—integrating the **2025 ESC/EACTS** and **2020 ACC/AHA** guidelines for valvular heart disease with **2012 CHEST** maintenance standards.

By automating percentage-based weekly dose titrations and translating them into standard localized tablet configurations, this assistant streamlines clinical workflows, minimizes human calculation errors, and actively helps improve patient time-in-range.

---

## ⚡ Why It Matters: The Clinical Problem

In many low- and middle-income countries (LMICs), including high-volume tertiary settings like **Tikur Anbessa Specialized Hospital (TASH)** in Addis Ababa, Ethiopia, managing Vitamin K Antagonists (VKAs) involves severe structural hurdles:

* **The "Ping-Pong" Effect:** Outpatient clinicians managing heavy patient loads frequently resort to reactive, daily dose adjustments. This can cause a patient's INR to swing dangerously between subtherapeutic extremes (risking valve thrombosis or stroke) and supratherapeutic boundaries (risking fatal hemorrhage).
* **Logistical Barriers:** Patients often face sporadic access to multiple tablet strengths, dietary fluctuations in vitamin K intake (*gomen*), and language barriers during rapid clinical counseling.

This tool bridges this gap by shifting the clinical paradigm from daily guesswork to standardized **Total Weekly Dose (TWD)** management.

---

## ✨ Core Capabilities

### 🔹 Stratified Target INR Matrix

The tool dynamically scales therapeutic boundaries based on the patient's specific anatomy and valve generation:

* **Low-Intensity Aortic Position (On-X Series):** Targets an optimized, narrow window of **INR 1.5–2.0** (Target 1.8).
* **Standard Aortic Prosthesis:** Targets **INR 2.0–3.0** (Target 2.5).
* **Mitral / Double / Right-Sided Mechanical Valves:** Targets a high-intensity profile of **INR 2.5–3.5** (Target 3.0) to safeguard against high-stress thromboembolic states.
* **Non-Mechanical Indications:** Automatically applies standard baseline targets (**INR 2.0–3.0**) for chronic Atrial Fibrillation (AF) and Venous Thromboembolism (VTE).

### 🔹 Automated Titration Engine

* Eliminates calculation errors by executing systematic, non-reactive maintenance adjustments (**12.5%** for mild deviations; **17.5%** for severe deviations) based on the Total Weekly Dose.
* Natively rounds recommendations to the nearest **2.5 mg tablet steps**, eliminating complex split-pill fractions to improve patient compliance.

### 🔹 Bilingual Localization (English & አማርኛ)

* The entire user interface, entry hints, critical safety prompts, and final dosage readouts switch instantly between English and clinically precise Amharic. This supports direct printing or screen-sharing for effective patient counseling.

### 🔹 Built-In Clinical Safety Rails

* **Critical Subtherapeutic Alerts:** Prompts immediate physician coordination for therapeutic Low-Molecular-Weight Heparin (Enoxaparin) bridging injections for at-risk mechanical valve cohorts.
* **Toxic Supratherapeutic Thresholds (INR > 5.0):** Triggers high-visibility emergency protocols, instructing the user to halt warfarin therapy and report immediately to the emergency department.

---

## 🔒 Privacy & Deployment Architecture

* **100% Client-Side Execution:** Built using vanilla HTML5, CSS3, and modern JavaScript. The application runs entirely within the local browser session. No patient data or input metrics are ever transmitted across external networks, ensuring complete medical data privacy.
* **Offline-Ready:** Because the script is fully self-contained, it can be cached or transferred via USB to tablet stations in regional public clinics and run smoothly with zero cellular connectivity or network overhead.

---

## 🔬 Prospective Clinical Validation

This decision-support tool is subject to active academic and clinical evaluation at the **Addis Ababa University College of Health Sciences (AAU CHS) Cardiology Unit Anticoagulation Clinic at TASH**, measuring short- and mid-term primary target range attainment alongside regional bleeding and thromboembolic safety indices.
