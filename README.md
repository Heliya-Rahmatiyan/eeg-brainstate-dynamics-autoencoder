# Learning Brain-State Representations from EEG Using Autoencoders and Dynamical Features

## Repository Structure
This repository contains:

- **eeg-brainstates-dynamics-autoencoder.ipynb**  
  A single Jupyter notebook including the full implementation of preprocessing, feature extraction, representation learning, and trajectory analysis.

- **README.md**  
  This document, which serves as the project report.

Notebook cell outputs are intentionally cleared for readability. All key results and figures are presented in this document.

---

## How to Run

1. Clone the repository.
2. Install required Python dependencies (e.g., NumPy, SciPy, scikit-learn, PyTorch, MNE).
3. Open and run the Jupyter notebook sequentially.

The notebook is self-contained and does not require additional configuration.

---

## Project Objective
The goal of this project is to investigate whether representation learning methods—specifically autoencoders—can capture meaningful differences between brain states (with a focus on rest and motor imagery) from EEG signals in a low-dimensional latent space.

Beyond static representations, a key objective is to examine whether **temporal dynamics**, expressed as latent trajectories, provide a more informative view of brain-state differences than isolated latent points.

---

## Dataset and Preprocessing

After selecting an EEG dataset, the following preprocessing steps were applied:

### 1. Signal Preprocessing
- Band-pass filtering of raw EEG signals to focus on the **Mu (8–13 Hz)** and **Beta (13–30 Hz)** frequency bands.  
- These bands were selected due to their known association with motor-related neural activity and motor imagery.

### 2. Event and Epoch Extraction
- EEG signals were segmented into epochs based on task-related events.
- Class labels (including rest and left-hand motor imagery) were available for all epochs.

---

## Feature Extraction

### 1. Static Features
Simple and commonly used EEG features were extracted and used as inputs to the autoencoder:

- Signal variance  
- Band power in the Mu and Beta frequency bands  

The motivation was to assess whether basic statistical and spectral features are sufficient to produce a structured and interpretable latent representation.

---

## Representation Learning with Autoencoders (Stage 1)

- An autoencoder was trained to map the extracted features into a low-dimensional latent space.
- For comparison, classical dimensionality reduction techniques (**PCA** and **t-SNE**) were also applied.

**Observation:**  
Neither PCA, t-SNE, nor the autoencoder latent space revealed a clear separation between classes.  
Latent representations corresponding to different brain states were largely overlapping and difficult to interpret.

---

## Incorporating Dynamical Features

Given the inherently temporal and dynamical nature of EEG signals, static features alone may be insufficient.  
Therefore, additional dynamical features were extracted and combined with the original feature set, including:

- Autocorrelation  
- Temporal variance  
- Entropy  
- A Lyapunov-like stability index  

A more complex autoencoder architecture was then trained using this extended feature set, and the latent space was again examined using PCA.

**Observation:**  
Despite the inclusion of dynamical features and increased model complexity, the latent space still did not exhibit a clearly interpretable structure or class separation.

---

## From Static Latent Points to Latent Trajectories

At this stage, the focus shifted from static latent representations to **temporal evolution** in latent space.

### Trajectory Construction
- Each epoch was divided into **0.5-second windows** with **0.25-second overlap**.
- For each window, features such as:
  - Mean  
  - Variance  
  - Mu-band power  
  - Beta-band power  
  were computed.
- The resulting feature vectors were passed through the trained autoencoder, producing a sequence of latent points forming a **latent trajectory** for each epoch.

---

## Qualitative Analysis of Latent Trajectories

Latent trajectories were visualized for:

- One rest epoch  
- One left-hand motor imagery epoch  
- One right-hand motor imagery epoch 

### Qualitative Observations
- Rest trajectories appeared more dispersed and variable in latent space.  
- Motor imagery trajectories were more compact and structured.  
- These differences were consistent with known neurophysiological distinctions between unconstrained and task-driven brain states.

---

## Quantitative Trajectory Metrics

To support qualitative observations with quantitative evidence, three trajectory-level metrics were computed across all rest and imagery epochs:

1. **Path length**  
2. **Mean velocity**  
3. **Trajectory variance**

### Overall Results
Rest epochs exhibited:

- Longer trajectory paths  
- Higher average velocity  
- Greater variance  

compared to motor imagery epochs.

These findings were consistent with the qualitative trajectory visualizations.

---

## Interpretation and Neurophysiological Insight

The results indicate that **resting-state EEG** exhibits freer and more variable dynamics, whereas **motor imagery** is characterized by more constrained and controlled dynamics in latent space.

This aligns with established EEG principles:

### Rest is not an “idle” state  
During rest, the brain engages in spontaneous thought processes, mind wandering, and internally driven fluctuations, leading to unconstrained and irregular neural dynamics.

### Motor imagery is task-constrained  
Although motor imagery involves intentional cognitive effort, it induces focused, goal-directed neural activity.  
This task constraint reduces variability and leads to more stable, lower-fluctuation dynamics.

As a result, rest can produce **longer, more fluctuating latent trajectories** than motor imagery, despite the latter being an “active” cognitive task.

---

## Final Conclusion

This project demonstrates that:

- Static low-dimensional representations of EEG (even when learned via autoencoders and enriched with dynamical features) may fail to reveal meaningful brain-state separation.
- In contrast, analyzing **latent trajectories** provides a more informative perspective on EEG dynamics.
- Temporal structure and dynamical variability appear to be critical for distinguishing brain states such as rest and motor imagery.

Overall, this work highlights the importance of **dynamical analysis** and **trajectory-based representations** in EEG representation learning and serves as an exploratory foundation for more extensive and statistically robust studies.

---

## Future Directions

Future work may include:

- Supervised or contrastive representation learning  
- Larger datasets  
- Statistical validation of trajectory-based metrics  
- Incorporating recurrent or temporal autoencoder architectures to enhance sensitivity to neural dynamics  
