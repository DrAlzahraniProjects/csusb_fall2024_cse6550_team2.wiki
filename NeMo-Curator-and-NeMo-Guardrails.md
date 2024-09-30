# **NeMo Curator and Guardrails for the Academic Chatbot Advisor Project**

This page details the role of [NeMo Curator and Guardrails](https://www.nvidia.com/en-us/ai-data-science/products/nemo/) in the development of our Academic Chatbot Advisor. These components are crucial for ensuring the chatbot's conversational accuracy, adherence to guidelines, and maintaining the intended functionality.

---

### **What is NeMo Curator?**

[NeMo Curator](https://developer.nvidia.com/blog/curating-trillion-token-datasets-introducing-nemo-data-curator/) is part of [NVIDIA’s NeMo (Neural Modules) framework](https://docs.nvidia.com/nemo-framework/user-guide/latest/nemotoolkit/core/neural_modules.html) . It offers a suite of tools for building, curating, and deploying conversational AI models. NeMo Curator allows us to fine-tune pre-trained language models, adapt them to specific use cases, and improve the chatbot’s ability to provide contextually accurate academic advice.

---

### **Features of NeMo Curator:**

Model Fine-tuning: Curator allows us to adapt NeMo's pre-trained language models to the academic domain by fine-tuning them on specific datasets (e.g., course catalogs, university policies).
Data Augmentation: Helps generate synthetic data to improve the chatbot's training and make it more robust in answering diverse queries.
Evaluation Metrics: Provides tools to assess model accuracy and identify areas for improvement, such as response quality or domain-specific relevance.

---

### **Why NeMo Curator?**

In the context of our project, NeMo Curator is used to:

1. Enhance the chatbot’s understanding of academic terminology.

2. Improve response quality in areas such as course selection, scheduling, and graduation requirements.

3. Ensure that the responses are contextually relevant and aligned with university policies.

---

### **What are NeMo Guardrails?**
[NeMo Guardrails](https://docs.nvidia.com/nemo/guardrails/index.html) are the mechanisms in place to ensure the safety, reliability, and compliance of the chatbot's interactions. In AI-driven systems, especially ones providing academic advice, guardrails are essential to avoid providing incorrect or misleading information.

---

### **Types of Guardrails:**

Accuracy Guardrails:
These ensure that the chatbot does not provide inaccurate academic guidance, such as incorrect course prerequisites or GPA calculations.

Ethical Guardrails:
Guardrails that prevent biased or harmful content in the chatbot's responses, ensuring it adheres to ethical guidelines and treats all users fairly.

Policy Compliance Guardrails:
These enforce the chatbot's adherence to university policies, academic regulations, and privacy laws (e.g., FERPA compliance).

---

### **Why Guardrails?**

Implementing guardrails is crucial for:

1. Ensuring that the chatbot does not give erroneous advice that could affect students’ academic standing.
2. Maintaining the ethical integrity of the chatbot’s interactions.
3. Preventing the chatbot from accessing or sharing private student data without proper authorization.
4. How We Use NeMo Curator and Guardrails in the Project.
5. NeMo Curator enables the fine-tuning of our chatbot to understand academic-specific queries more accurately and respond with contextually appropriate answers.
6. Guardrails ensure that every interaction is reliable, ethical, and complies with university regulations, avoiding potential errors that could mislead students.

---

### **Technologies Supporting NeMo Curator and Guardrails**

* NeMo Framework: Leveraged for building and fine-tuning the chatbot’s language models, ensuring they are optimized for academic purposes.
* Guardrail Integration: Safeguards like filtering harmful content and verifying response accuracy are implemented using custom rules and ethical guidelines to uphold the chatbot’s integrity.

---
### **Development Phases for NeMo Curator and Guardrails Integration**

Phase 1 - Basic Guardrails:
Implement guardrails for accuracy and ethics.
Fine-tune models using NeMo Curator on general academic queries.

Phase 2 - Advanced Guardrails:
Extend guardrails to ensure policy compliance.
Use NeMo Curator for complex academic scenarios like course planning and GPA calculation.

Phase 3 - Continuous Improvement:
Continuously update the guardrails and retrain models using NeMo Curator as more student data and feedback are collected.

---

### **Contributing to NeMo Curator and Guardrails Development**

We welcome contributions from team members to improve the functionality and safety of NeMo Curator and Guardrails. Please refer to our [Contribution Guidelines](https://github.com/DrAlzahraniProjects/csusb_fall2024_cse6550_team2/wiki/NeMo-Curator-and-NeMo-Guardrails/_edit#) for details on how to get involved.

---
### **Useful Links:**
Project Repository: 
```bash
https://github.com/DrAlzahraniProjects/csusb_fall2024_cse6550_team2
```

NeMo Curator Documentation:
```bash
https://github.com/DrAlzahraniProjects/csusb_fall2024_cse6550_team2/wiki/NeMo-Curator-and-NeMo-Guardrails/_edit#
```

Contribution Guidelines:
```bash
https://github.com/DrAlzahraniProjects/csusb_fall2024_cse6550_team2/wiki/NeMo-Curator-and-NeMo-Guardrails/_edit#
```

Academic Advisor Chatbot Introduction:
```bash
https://github.com/DrAlzahraniProjects/csusb_fall2024_cse6550_team2/wiki/NeMo-Curator-and-NeMo-Guardrails/introduction
```
---

This section of the wiki outlines the importance of NeMo Curator and Guardrails in making the chatbot both effective and reliable for academic advising at CSUSB.