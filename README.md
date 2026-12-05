# Hi, I'm Fazari 👋

**AI Engineer & Data Scientist** · Deep learning for medical imaging · Explainable AI

🎓 Informatics @ Telkom University · 📍 Bandung, Indonesia
🟢 Open to AI/ML, Data Science internships and full-time roles

[![LinkedIn](https://img.shields.io/badge/LinkedIn-0A66C2?style=flat-square&logo=linkedin&logoColor=white)](https://linkedin.com/in/fazarirazkaa)
[![Email](https://img.shields.io/badge/Email-EA4335?style=flat-square&logo=gmail&logoColor=white)](mailto:fazari.razka50@gmail.com)
[![Instagram](https://img.shields.io/badge/Instagram-E4405F?style=flat-square&logo=instagram&logoColor=white)](https://instagram.com/fazari.razka)

---

## 🧠 About

- 🔬 Undergraduate thesis: **explainable brain tumor MRI classification** with a Convolutional Vision Transformer (CvT-21) and Integrated Gradients
- 🏥 Research on **breast cancer ultrasound classification** (CNN backbones, Grad-CAM, radiomics) at HUMIC
- 🤖 Built a **multi-agent LLM copilot** for requirements documentation (BRS/SRS) during my Telkomsel project
- 🌱 Currently learning: MLOps and deploying models as services

---

## 🚀 Featured Projects

| Project | What it does | Stack |
|---|---|---|
| [**Brain Tumor MRI Classification (CvT-21 + XAI)**](https://github.com/fazarirazkaa/brain-tumor-mri-cvt-xai) | Undergraduate thesis. Compares CvT-21 against ResNet-50, EfficientNet-B0 and ViT-B/16 on 7,200 MRI scans (4 classes): **98.06% accuracy, 0.9985 macro ROC-AUC**. Integrated Gradients overlays check that predictions focus on lesions. <!-- TODO: verify these numbers come from the final leak-free split before publishing --> | PyTorch, HF Transformers, Captum |
| [**Breast Cancer Ultrasound Classification**](https://github.com/fazarirazkaa/BreastCancerClassification) | DenseNet121 vs Xception on merged BUSI + Mendeley data (benign / malignant / normal), with median blur + CLAHE preprocessing and Grad-CAM. <!-- TODO: add accuracy / weighted F1 here once added to the repo README --> | PyTorch, timm, OpenCV |
| [**F1 Tyre Strategy Optimizer**](https://github.com/fazarirazkaa/f1-tyre-strategy-optimizer) | Fuel-corrected tyre degradation model and 1-stop vs 2-stop pit simulator for 5 races of the 2024 season. **0.447 s MAE** under 5-fold leave-one-race-out CV (9.8% better than baseline), served as a 5-tab Streamlit dashboard. | FastF1, scikit-learn, Streamlit, Plotly |
| [**BRD-Agent**](https://github.com/VeironVaya/brd_agent_v2) | Team project: a chat-based tool that guides users through a 26-question Business Requirement Document, with a dependency rules engine, sharing, and PDF/DOCX export. Powered by LiteLLM (Groq / Gemini). | FastAPI, PostgreSQL, React, Docker |
| [**NYC Taxi Fare Prediction**](https://github.com/fazarirazkaa/New-York-City-Taxi-Fare-Prediction) | Distributed regression on ~10.6M trips (5.7 GB raw). Tuned Gradient Boosted Trees reach **RMSE 3.32, R² 0.875**. | PySpark MLlib |
| [**Amazon Reviews Sentiment Analysis**](https://github.com/fazarirazkaa/Amazon-Review-Sentiment-Analysis) | 3-class sentiment on 5.68 GB of Music & Sports reviews. Fine-tuned DistilBERT (~0.92 F1) vs TF-IDF + Logistic Regression baseline (~0.87). | PySpark, PyTorch, DistilBERT |

<details>
<summary><b>More projects</b></summary>

<br>

| Project | What it does | Stack |
|---|---|---|
| [**Conditional GAN on Fashion-MNIST**](https://github.com/fazarirazkaa/cGAN_Fashion-MNIST) | Team project (team lead). Compares embedding-concat vs one-hot-concat conditioning; Fashion-FID 3.63 vs 3.36; Gradio web demo. | PyTorch, Gradio |
| [**Insurance Claim Forecasting (MCF ITB 2026)**](https://github.com/fazarirazkaa/Data-Science-Competition-MCF-ITB-2026) | Monthly claim frequency, severity and total-claim forecasting for AXA Financial Indonesia, with lag/rolling features and time-series CV. | scikit-learn, pandas |

</details>

---

## 🧪 Research & Experience

- **HUMIC**: breast cancer ultrasound classification using ResNet and DenseNet variants (TensorFlow and PyTorch), Grad-CAM, and a radiomics + LightGBM pipeline.
- **Telkomsel**: Agentic AI Operations Framework, a LangGraph-based multi-agent copilot for the software lifecycle (requirement extraction, ambiguity checks, human-in-the-loop clarification, BRS/SRS drafting).
<!-- TODO: add roles and dates for HUMIC and Telkomsel, plus the paper title/venue if published or accepted -->

---

## 🛠 Tech Stack

**Languages**

![Python](https://img.shields.io/badge/Python-3776AB?style=flat-square&logo=python&logoColor=white)
![SQL](https://img.shields.io/badge/SQL-4479A1?style=flat-square&logo=mysql&logoColor=white)
![R](https://img.shields.io/badge/R-276DC3?style=flat-square&logo=r&logoColor=white)

**Machine Learning & AI**

![PyTorch](https://img.shields.io/badge/PyTorch-EE4C2C?style=flat-square&logo=pytorch&logoColor=white)
![TensorFlow](https://img.shields.io/badge/TensorFlow-FF6F00?style=flat-square&logo=tensorflow&logoColor=white)
![scikit-learn](https://img.shields.io/badge/scikit--learn-F7931E?style=flat-square&logo=scikit-learn&logoColor=white)
![Hugging Face](https://img.shields.io/badge/HuggingFace-FFD21E?style=flat-square&logo=huggingface&logoColor=black)
![LangGraph](https://img.shields.io/badge/LangGraph-1C3C3C?style=flat-square&logo=langchain&logoColor=white)

**Data & Big Data**

![Pandas](https://img.shields.io/badge/Pandas-150458?style=flat-square&logo=pandas&logoColor=white)
![NumPy](https://img.shields.io/badge/NumPy-013243?style=flat-square&logo=numpy&logoColor=white)
![PySpark](https://img.shields.io/badge/PySpark-E25A1C?style=flat-square&logo=apachespark&logoColor=white)
![Plotly](https://img.shields.io/badge/Plotly-3F4F75?style=flat-square&logo=plotly&logoColor=white)
![Matplotlib](https://img.shields.io/badge/Matplotlib-11557C?style=flat-square&logo=python&logoColor=white)

**Apps & Tools**

![Streamlit](https://img.shields.io/badge/Streamlit-FF4B4B?style=flat-square&logo=streamlit&logoColor=white)
![FastAPI](https://img.shields.io/badge/FastAPI-009688?style=flat-square&logo=fastapi&logoColor=white)
![Docker](https://img.shields.io/badge/Docker-2496ED?style=flat-square&logo=docker&logoColor=white)
![Git](https://img.shields.io/badge/Git-F05032?style=flat-square&logo=git&logoColor=white)
![Jupyter](https://img.shields.io/badge/Jupyter-F37626?style=flat-square&logo=jupyter&logoColor=white)

---

## 📫 Let's Connect

I'm happy to talk about medical imaging, explainable AI, or data science projects. Reach me on [LinkedIn](https://linkedin.com/in/fazarirazkaa) or at [fazari.razka50@gmail.com](mailto:fazari.razka50@gmail.com).
