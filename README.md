<div align="center">

<img src="./header.svg" alt="Mahmoud Kamal, AI Engineer: LLMs, RAG and Machine Learning" width="100%">

[![Email](https://img.shields.io/badge/Email-0b1220?style=for-the-badge&logo=gmail&logoColor=38bdf8)](mailto:mahmoudkamal20518@gmail.com)
[![LinkedIn](https://img.shields.io/badge/LinkedIn-0b1220?style=for-the-badge)](https://www.linkedin.com/in/kamal-mahmoud-14208136b)
[![Website](https://img.shields.io/badge/muslim--flow.com-0b1220?style=for-the-badge&logo=googlechrome&logoColor=38bdf8)](https://muslim-flow.com)
[![Google Play](https://img.shields.io/badge/Google_Play-0b1220?style=for-the-badge&logo=googleplay&logoColor=38bdf8)](https://play.google.com/store/apps/details?id=com.mahmoud.muslimflow)

**[Projects](#projects)** &nbsp;•&nbsp; **[Experience](#experience)** &nbsp;•&nbsp; **[Skills](#skills)** &nbsp;•&nbsp; **[Education](#education)**

</div>

AI Engineer with a Master's degree in Data Science and Analytics, working on LLM applications, retrieval-augmented generation (RAG), multi-agent workflows and AI automation.

**Open to:** AI Engineer · Machine Learning Engineer · Data Scientist

---

## Projects

| Project | What it is | Key point | Built with |
|:--|:--|:--|:--|
| **[AI Support Agent](https://github.com/OverStarData/ai-support-agent)** | Customer support chatbot on a local LLM | 15 evaluation cases | Qwen3, Ollama, ChromaDB, Flask |
| **[Churn Prediction](https://github.com/OverStarData/customer-churn-analytics)** | Predicts which customers will leave | ROC-AUC 0.845 | scikit-learn, Flask |
| **[HR Dashboard](https://github.com/OverStarData/HR-Analytics-Dashboard-Tableau)** | Workforce analytics | 8,950 records | Tableau, Excel |
| **[Muslim Flow](https://muslim-flow.com)** | My own web and Android app | 39 languages | Web, Android |

<details open>
<summary><b>AI Support Agent: how it works</b></summary>
<br>

```mermaid
flowchart LR
    U([Customer]) --> F["Flask API<br/>login + rate limits"]
    F --> A{{"Agent<br/>Qwen3 8B"}}
    A --> O[("Orders and shipping<br/>SQLite")]
    A --> K[("Knowledge base<br/>ChromaDB RAG")]
    A --> R["Refund request<br/>checked by guardrails"]
    A --> H["Human support ticket"]
```

| Part | Detail |
|:--|:--|
| Retrieval | `bge-small-en-v1.5` embeddings, top 3 matches from ChromaDB |
| Routing | Simple order and tracking questions go straight to the right tool |
| Safety | The model can request a refund but never decides to approve one |
| Evaluation | Tool choice, order ID extraction and escalation |
| Shipping | Conversation memory, JSON logging, Docker, Gunicorn |

</details>

<details>
<summary><b>Churn Prediction: model comparison</b></summary>
<br>

Trained on 7,043 telecom customer records and tested on 1,409.

| Model | ROC-AUC | Recall | Precision |
|:--|:-:|:-:|:-:|
| Logistic Regression | 0.845 | **0.80** | 0.51 |
| Random Forest (tuned) | 0.843 | 0.75 | 0.54 |
| Gradient Boosting (used in the app) | **0.845** | 0.50 | **0.68** |

Logistic Regression catches more leavers. Gradient Boosting raises fewer false alarms.

</details>

<details>
<summary><b>HR Dashboard: preview and live version</b></summary>
<br>

Hiring, terminations, demographics and salary, in summary and detail views. [**Open on Tableau Public →**](https://public.tableau.com/views/FinalHRProject_17500909538910/HRSummery)

<img src="./hr-dashboard.jpg" alt="HR dashboard overview built in Tableau" width="100%">

</details>

<details>
<summary><b>Muslim Flow: the product</b></summary>
<br>

Prayer times, the Quran, Qibla and more. Privacy-first with local storage and no account needed. I own it from system design to production release.

[Website](https://muslim-flow.com) · [Google Play](https://play.google.com/store/apps/details?id=com.mahmoud.muslimflow)

</details>

---

## Experience

| Role | Company | Dates |
|:--|:--|:--|
| **Generative AI Engineer** | Data Solutions Sdn Bhd (eLaw.my) | Jun 2026 – Dec 2026 |
| **Founder & Software Developer** | Muslim Flow | Oct 2026 – Present |
| **Data Science Specialist** | Two-Way Trading Solutions | Aug 2025 – May 2026 |

<details>
<summary><b>What I did in each role</b></summary>

#### Generative AI Engineer
- Built Python, Pandas and SQL pipelines to clean and structure Malaysian court decision and legislative corpora
- Developed automated validation workflows to fix metadata errors in case titles, courts, citations and judgment dates
- Prepared structured legal text for NLP, retrieval and generative AI search, and reported corpus quality in Tableau and Excel

#### Founder & Software Developer
- Designed, built and launched a web and Android app, published on Google Play
- Engineered offline-capable media caching and account-free workflows

#### Data Science Specialist
- Analyzed commercial, pricing and shipment data with Python, SQL and Pandas
- Built scikit-learn models for demand estimation, pricing analysis and supplier performance
- Automated data cleaning and reporting with Python scripts and interactive dashboards

</details>

---

## Skills

| Area | Tools and methods |
|:--|:--|
| **Generative AI & Agents** | LLMs, RAG, Multi-Agent Workflows, AI Automation, Prompt Engineering, LangChain, CrewAI, n8n, Hugging Face, Ollama, Embeddings, Sentence-Transformers |
| **AI Evaluation & Deployment** | AI Agent Evaluation, LLM Output Testing, Local LLM Deployment, Flask, REST APIs, Docker, AWS, Git, GitHub |
| **Machine & Deep Learning** | TensorFlow, Keras, Transformers, NLP, CNN, LSTM, Scikit-learn, XGBoost, Random Forest, Feature Engineering, Hyperparameter Tuning, ROC-AUC, F1 |
| **Programming & Data** | Python, SQL, Pandas, NumPy, Data Cleaning, EDA, Selenium, BeautifulSoup |
| **Databases** | Vector Databases, BigQuery |
| **Visualization** | Tableau, Excel, Matplotlib |

---

## Education

| Qualification | Institution | Date |
|:--|:--|:--|
| **Master of Data Science and Analytics** | Lincoln University College | 2025 – 2026 |
| **Bachelor of Computer Science** | Benha University | 2020 – 2024 |
| Generative AI Training Program | GeeksforGeeks | Aug 2026 |
| Artificial Intelligence Training | Impact Training Center | Sep 2024 |

**Languages:** Arabic (native) · English (professional)
