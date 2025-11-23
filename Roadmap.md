# Project Roadmap 🗺️

We are moving from **Description** (talking about the problem) to **Construction** (building the solution).

### ✅ Phase 1: The Blueprint (Current)
*   **Goal:** Codify the Nursing Process (ADPIE) into technical rules.
*   **Deliverable:** The Open Nursing Core FHIR Implementation Guide.
*   **Status:** Published v0.1.0.
*   **Next Steps:** Community review and balloting.

### 🚧 Phase 2: The Truth Meter (In Progress)
*   **Goal:** Validate that AI hears us correctly before it writes our notes.
*   **Deliverable:** A low-code "Transcript Validation App" (PowerApps/Bubble) that allows nurses to audit ASR accuracy.
*   **Metric:** Establishing a clinically safe "Word Error Rate" baseline.

### 🔮 Phase 3: The Firewall
*   **Goal:** Enforce the standard at the infrastructure level.
*   **Deliverable:** A configured Google Cloud FHIR Store that programmatically rejects any AI-generated note that violates the ONC Standard.
*   **Impact:** "Hallucinations" are blocked before they enter the patient record.

### 🚀 Phase 4: The Crystal Ball
*   **Goal:** Move from documentation to prediction.
*   **Deliverable:** Predictive AI models (AutoML) trained on ONC-structured data to forecast patient risk (e.g., Sepsis, Pressure Injury, Falls).