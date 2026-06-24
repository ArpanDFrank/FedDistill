# Local-Global Codistillation Framework Federated Learning (LG-FedDistill)

## 📌 Abstract
[cite_start]Federated Learning (FL) enables collaborative model training across distributed clients without sharing raw data[cite: 201]. [cite_start]However, in real deployment scenarios, client datasets are often imbalanced and exhibit significant statistical heterogeneity (non-IID conditions), which complicates the training process[cite: 191]. [cite_start]Conventional aggregation methods, such as Federated Averaging (FedAvg), assign equal importance to all client updates, making them vulnerable to biases caused by skewed local data distributions[cite: 193]. 

[cite_start]**LG-FedDistill** is a Local-Global Co-Distillation Federated Learning framework designed to enhance aggregation robustness across a broad range of data skew conditions[cite: 194]. [cite_start]The proposed framework arranges the exchange of prediction logits among participants and employs a composite objective function that jointly leverages local supervisory signals and distilled global knowledge, promoting stable and reliable convergence[cite: 195].

## 🚀 Key Framework Mechanisms
* [cite_start]**Logit-based knowledge exchange:** Replaces direct parameter sharing to preserve confidentiality and counter statistical heterogeneity[cite: 210].
* [cite_start]**Composite loss formula:** Balances supervised learning and distilled knowledge[cite: 211].
* [cite_start]**Exponential performance-aware aggregation:** Scales client contributions based on validation performance, ensuring better-performing clients contribute more to the teacher signal[cite: 212, 267].

## 📁 Code, Documentation, and Experimental Data Repository
Due to the large file sizes of the datasets and saved model weights, the complete codebase, documentation, and experiment results are maintained via Google Drive. 

[cite_start]The framework is evaluated on the COVID-19 Radiography Database (COVID-QU-Ex dataset) under multiple skew levels[cite: 196, 285].

### 🔬 Experiment 1: Non-IID Skew Configurations
[cite_start]This experimental track evaluates the framework using a modified LeNet-5 architecture across varying levels of non-IID data skew configurations: 0% (IID/Balanced), 20%, 40%, and 60%[cite: 269, 319]. 
* **Drive Access:** [Experiment 1: LeNet Models (0, 20, 40, 60 Splits)](https://drive.google.com/file/d/1JwWXmFpps1xfCyOZ-6IiMKl9hoV1YzgF/view?usp=sharing)

### 🔬 Experiment 2: Architectural Robustness & Target Scarcity
[cite_start]This track evaluates the architectural integrity of the framework across different lightweight Convolutional Neural Networks, specifically: LeNet-5, EfficientNet, MiniVGG, and MobileNet[cite: 268, 342]. The experiments test performance against target scarcity in two unique data distribution setups:
* [cite_start]**Scenario A:** Clients experience a scarcity of "Normal" cases[cite: 345].
* [cite_start]**Scenario B:** Clients experience a scarcity of "COVID-19" cases[cite: 345].
* **Drive Access:** [Experiment 2: Multi-Architecture Scenarios](https://drive.google.com/file/d/1onsI86fO5iSXGF3VkX2RjeCH5o_EMOB6/view?usp=sharing)

## 📝 Authors & Citation
* [cite_start]Arpan Daniel Frank [cite: 176]
* [cite_start]Param Patel [cite: 178]
* [cite_start]Udbhav Agarwal [cite: 179]
* [cite_start]Chinmayee Chaini [cite: 182]
* [cite_start]Jackulin Mahariba A [cite: 187]

*(Manuscript currently under peer review at AI & SOCIETY and The Journal of Supercomputing SPRINGER NATURE)*
