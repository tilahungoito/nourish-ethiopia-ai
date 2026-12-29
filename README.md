# Nourish Ethiopia AI

**Graduation research: AI-assisted child nutrition assessment and local-food recognition for Ethiopia.**

`Python` `FastAPI` `scikit-learn` `TensorFlow / Keras` `Next.js` `Flutter` `PostgreSQL`

## Problem

Child malnutrition is a major public-health problem in Ethiopia, and guidance that fits local diets is hard to reach. Parents need a tool that (1) tells them where a child sits against international growth standards, (2) recognises the foods they actually cook, and (3) turns that into practical advice, ideally on a phone with unreliable connectivity.

## What it does

| Module | Approach |
|---|---|
| **Child health assessment** | WHO/UNICEF growth standards (height-, weight- and weight-for-height z-scores) feed a Random Forest that classifies a child as normal, stunted, wasted, underweight or overweight, each with moderate and severe levels |
| **Food recognition** | A MobileNetV2 transfer-learning CNN identifies 29 local foods and weaning foods (for example shiro, injera, gomen, fafa, atmit, ayib), then looks up nutrients in the Ethiopian Food Composition Table (EFCT 2025) |
| **Deficiency detection** | A Nutrient Sufficiency Ratio engine flags critical gaps and prioritises corrective meals, such as iron-rich lentils |
| **Nutrition education** | An LLM chatbot answers parents' questions using the system's own nutrition data |

## Architecture

```mermaid
flowchart LR
    W[Web app<br/>Next.js] --> A[FastAPI service]
    M[Mobile app<br/>Flutter, local-first] -->|atomic sync| A
    A --> R[Status classifier<br/>WHO z-scores + Random Forest]
    A --> C[Food CNN<br/>MobileNetV2]
    C --> E[(EFCT 2025<br/>nutrient table)]
    R --> D[Deficiency engine<br/>NSR]
    E --> D
    D --> L[Nutrition education<br/>LLM chatbot]
    A --> DB[(PostgreSQL)]
```

- **Web:** Next.js (App Router) and Tailwind
- **API and ML:** FastAPI, with scikit-learn and TensorFlow/Keras models served lazily
- **Mobile:** Flutter client with local-first storage and atomic sync
- **Data:** PostgreSQL with Prisma in production, SQLite in development
- **Models exported** to `.h5`, ONNX and TFLite for server and on-device use

**Designed for constrained hosting.** Models load on first request, memory is reclaimed after each heavy inference to stay inside a 512 MB instance, and the mobile client saves assessments locally before syncing, so a server restart never loses a record.

## Results

| Model | Data | Result |
|---|---|---|
| Food recognition CNN | 29 classes, 725 training and 285 validation images | **80% validation accuracy**, macro F1 0.73 (precision 0.74, recall 0.74) |
| Child status classifier | Synthetic WHO-distribution records, 8 classes | Reproduces the WHO rules it was trained from (see note) |

**Reading the numbers honestly.**
- The food model was trained on a small, hand-collected image set. Several classes (such as meat stew and boiled lentil) are weaker than others. A larger and more varied dataset is the clearest next step.
- The child status classifier is trained on **synthetic data** generated from WHO z-score distributions, so that no protected health information is used. Its near-perfect score on held-out synthetic data shows it has learned the WHO classification rules, **not** that it would perform that well on real clinical records. Validation on real, consented field data is future work.
- This is a research prototype and not a medical device.

## What I built

Everything end to end: the data pipeline and synthetic-data generation, model training and evaluation notebooks, the FastAPI service, the Next.js web app, the Flutter client and the deployment setup.

## Next steps

- Validate the status classifier on real, consented field data with a health partner
- Expand the food dataset and add per-class evaluation on a held-out test set
- Add growth-chart visualisation and longitudinal tracking per child

## About this repository

This repository is a public write-up of my graduation research. The source code, trained models and image dataset live in a private repository. I'm happy to walk through the code, the notebooks and a live demo on request.

**Author:** [Tilahun Goitom](https://github.com/tilahungoito) · [Portfolio](https://tilahungoitomg.vercel.app/) · [LinkedIn](https://www.linkedin.com/in/tilahun-goitom-559401302/) · [Email](mailto:tilahun1goitomg@gmail.com)
