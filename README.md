<div align="center">

<picture>
  <source media="(max-width: 600px)" srcset="./header-mobile.svg">
  <img src="./header.svg" alt="Mahmoud Kamal, AI Engineer: LLMs, RAG and Machine Learning" width="100%">
</picture>
<br><br>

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

<table>
<tr><th width="300" align="left">Project</th><th width="700" align="left">What it does</th></tr>
<tr><td><a href="https://github.com/OverStarData/ai-support-agent"><b>AI Support Agent</b></a><br><i>Qwen3 · Ollama · ChromaDB · Flask</i></td><td>Customer support chatbot on a local LLM<br><b>15 evaluation cases</b></td></tr>
<tr><td><a href="https://github.com/OverStarData/customer-churn-analytics"><b>Churn Prediction</b></a><br><i>scikit-learn · Flask</i></td><td>Predicts which customers will leave<br><b>ROC-AUC 0.845</b></td></tr>
<tr><td><a href="https://github.com/OverStarData/HR-Analytics-Dashboard-Tableau"><b>HR Dashboard</b></a><br><i>Tableau · Excel</i></td><td>Workforce analytics<br><b>8,950 records</b></td></tr>
<tr><td><a href="https://muslim-flow.com"><b>Muslim Flow</b></a><br><i>Web · Android</i></td><td>My own web and Android app<br><b>39 languages</b></td></tr>
</table>

<details open>
<summary><b>AI Support Agent: how it works</b></summary>
<br>

```mermaid
flowchart TD
    U([Customer]) --> F["Flask API<br/>login + rate limits"]
    F --> A{{"Agent: Qwen3 8B"}}
    A -->|picks a tool| T["Orders and shipping (SQLite)<br/>Knowledge base (ChromaDB)<br/>Refund request + guardrails<br/>Human support ticket"]
```

<table>
<tr><th width="300" align="left">Part</th><th width="700" align="left">Detail</th></tr>
<tr><td><b>Retrieval</b></td><td><code>bge-small-en-v1.5</code> embeddings, top 3 matches from ChromaDB</td></tr>
<tr><td><b>Routing</b></td><td>Simple order and tracking questions go straight to the right tool</td></tr>
<tr><td><b>Safety</b></td><td>The model can request a refund but never decides to approve one</td></tr>
<tr><td><b>Evaluation</b></td><td>Tool choice, order ID extraction and escalation</td></tr>
<tr><td><b>Shipping</b></td><td>Conversation memory, JSON logging, Docker, Gunicorn</td></tr>
</table>

</details>

<details>
<summary><b>Churn Prediction: model comparison</b></summary>
<br>

Trained on 7,043 telecom customer records and tested on 1,409.

<table>
<tr><th width="430" align="left">Model</th><th width="190" align="center">AUC</th><th width="190" align="center">Recall</th><th width="190" align="center">Prec.</th></tr>
<tr><td>Logistic reg.</td><td align="center">0.845</td><td align="center"><b>0.80</b></td><td align="center">0.51</td></tr>
<tr><td>Forest</td><td align="center">0.843</td><td align="center">0.75</td><td align="center">0.54</td></tr>
<tr><td>Boosting ★</td><td align="center"><b>0.845</b></td><td align="center">0.50</td><td align="center"><b>0.68</b></td></tr>
</table>

★ Used in the app. Logistic Regression catches more leavers. Gradient Boosting raises fewer false alarms.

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

<table>
<tr><th width="760" align="left">Role</th><th width="240" align="left">Dates</th></tr>
<tr><td><b>Generative AI Engineer</b><br>Data Solutions Sdn Bhd (eLaw.my)</td><td>Jun 2026 –<br>Dec 2026</td></tr>
<tr><td><b>Founder &amp; Software Developer</b><br>Muslim Flow</td><td>Oct 2026 –<br>Present</td></tr>
<tr><td><b>Data Science Specialist</b><br>Two-Way Trading Solutions</td><td>Aug 2025 –<br>May 2026</td></tr>
</table>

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

<table>
<tr><th width="300" align="left">Area</th><th width="700" align="left">Tools and methods</th></tr>
<tr><td><b>Generative AI &amp; Agents</b></td><td>LLMs, RAG, Multi-Agent Workflows, AI Automation, Prompt Engineering, LangChain, CrewAI, n8n, Hugging Face, Ollama, Embeddings, Sentence-Transformers</td></tr>
<tr><td><b>AI Evaluation &amp; Deployment</b></td><td>AI Agent Evaluation, LLM Output Testing, Local LLM Deployment, Flask, REST APIs, Docker, AWS, Git, GitHub</td></tr>
<tr><td><b>Machine &amp; Deep Learning</b></td><td>TensorFlow, Keras, Transformers, NLP, CNN, LSTM, Scikit-learn, XGBoost, Random Forest, Feature Engineering, Hyperparameter Tuning, ROC-AUC, F1</td></tr>
<tr><td><b>Programming &amp; Data</b></td><td>Python, SQL, Pandas, NumPy, Data Cleaning, EDA, Selenium, BeautifulSoup</td></tr>
<tr><td><b>Databases</b></td><td>Vector Databases, BigQuery</td></tr>
<tr><td><b>Visualization</b></td><td>Tableau, Excel, Matplotlib</td></tr>
</table>

---

## Education

<table>
<tr><th width="760" align="left">Qualification</th><th width="240" align="left">Date</th></tr>
<tr><td><b>Master of Data Science and Analytics</b><br>Lincoln University College</td><td>2025 – 2026</td></tr>
<tr><td><b>Bachelor of Computer Science</b><br>Benha University</td><td>2020 – 2024</td></tr>
<tr><td><b>Generative AI Training Program</b><br>GeeksforGeeks</td><td>Aug 2026</td></tr>
<tr><td><b>Artificial Intelligence Training</b><br>Impact Training Center</td><td>Sep 2024</td></tr>
</table>

**Languages:** Arabic (native) · English (professional)
