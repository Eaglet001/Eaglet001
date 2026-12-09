<div align="center">

<img src="https://capsule-render.vercel.app/api?type=venom&height=240&color=0:0B1220,45:1D4ED8,100:06B6D4&text=David%20Akhabue&fontColor=FFFFFF&fontSize=60&fontAlignY=42&desc=AI%20Engineer&descSize=22&descAlignY=66&animation=twinkling" alt="David Akhabue" width="100%"/>

<img src="https://readme-typing-svg.demolab.com?font=Space+Grotesk&weight=500&size=20&duration=3000&pause=1000&color=38BDF8&center=true&vCenter=true&width=640&lines=Artificial+Intelligence;Machine+Learning+%C2%B7+NLP+%C2%B7+Cloud;Researcher+and+Technical+Writer" alt="Typing SVG"/>

<br/><br/>

<a href="https://david-akhabue-portfolio.vercel.app"><img src="https://img.shields.io/badge/PORTFOLIO-1D4ED8?style=flat-square&logo=vercel&logoColor=white" alt="Portfolio"/></a>
<a href="https://linkedin.com/in/david-akhabue"><img src="https://img.shields.io/badge/LINKEDIN-0A66C2?style=flat-square&logo=linkedin&logoColor=white" alt="LinkedIn"/></a>
<a href="https://kaggle.com/akhabuedavid"><img src="https://img.shields.io/badge/KAGGLE-20BEFF?style=flat-square&logo=kaggle&logoColor=white" alt="Kaggle"/></a>
<a href="mailto:daviesakhs009@gmail.com"><img src="https://img.shields.io/badge/EMAIL-0B1220?style=flat-square&logo=gmail&logoColor=38BDF8" alt="Email"/></a>

</div>

<img src="https://capsule-render.vercel.app/api?type=rect&height=2&color=0:1D4ED8,100:06B6D4" width="100%" alt=""/>

<div align="center">

### AI Engineer · Data Scientist · Robotics Enthusiast · Researcher · 5x Hackathon Winner


</div>

<br/>

## 👤 About Me

I'm an **AI Engineer, Machine Learning Engineer and Data Scientist** based in **Lagos, Nigeria**, with ** years of experience** building and deploying production AI systems across e-commerce, fintech, agritech, civic tech, education and security.

I specialize in the full AI lifecycle: from **data engineering and model training** to **LLMs, RAG, agents and speech/NLP systems**, deployed on cloud and MLOps pipelines. I don't just build models; I build systems that people can trust.

- 🏆 **5x Hackathon Winner:** including 1st Place at Sahara CodeSwitch Africa 2026 and the Data Science Nigeria AI Bootcamp 2025 ML Hackathon
- 🔬 **Researcher:** Best Poster at Deep Learning Indaba 2026, plus papers on GenAI in engineering education EDUCOON 2027
- 🚀 **Lead AI Engineer at [Areaa](https://github.com/Eaglet001):** shipping AI Store Builder, Smart Search and Ask Areaa for a student marketplace built for Nigerian universities
- 🌍 **NLP for African languages:** machine translation for Yoruba, Igbo and Hausa, and voice AI for code-switched Nigerian Pidgin
- 🤖 **Robotics Enthusiast:** exploring the intersection of AI, perception and edge intelligence
- 🤝 **Community Builder:** Co-Founder of CU Tech Haven and Deputy Team Lead at Data Science Nigeria, UNIBEN
- ✍️ **Writer:** I write about building AI products in the [Plug & Play series on Medium](https://medium.com/@daviesakhs01)

<br/>

## 🔬 Research Interests

My work sits at the intersection of **artificial intelligence, NLP and robotics**. I'm drawn to language technology for African languages and code-switched speech, **edge AI** that runs on resource-constrained hardware, and **electric vehicles (EV)** as an emerging area for intelligent systems. I also research how generative AI is reshaping **assessment and learning in engineering education**, and how **federated learning** behaves in the small-client settings where real deployments begin.

<br/>

## 🚀 Featured Projects

### 🤖 Federated Anomaly Detection on Edge Devices &nbsp;·&nbsp; 🏆 Best Poster, Deep Learning Indaba 2026
**Problem:** FedAvg is assumed to beat local training on edge devices, but that assumption is untested in the minimal-client regime (2–3 physical devices) where most real deployments start.  
**Solution:** Controlled experiments on real heterogeneous hardware (Raspberry Pi 4 ARM64 + x86_64 gateway), comparing local-only, centralized and FedAvg on system-telemetry anomaly detection, then isolating client count from heterogeneity with a sub-client sweep.  
**Finding:** FedAvg fails at 2 clients (0.789 F1 vs. 0.895 centralized) and peaks at round 5 before degrading. Client count, not data heterogeneity, is the causal variable; above roughly 6 clients FedAvg recovers and wins.  
**Stack:** `Federated Learning` `FedAvg` `CNN-LSTM` `Raspberry Pi` `Edge AI` `PyTorch` `Python`

---

### 🛒 Areaa AI Platform: AI Store Builder, Smart Search &amp; Ask Areaa
**Problem:** Student sellers lose hours writing listings, and shoppers struggle to find, compare and decide on products in a fast-growing campus marketplace.  
**Solution:** Led design and deployment of a generative AI pipeline that turns raw product titles into production-ready listings (validation, context retrieval, prompt engineering, structured output), plus conversational search with multi-signal re-ranking, result diversification and stateful AI agents for recommendation, comparison and shopping assistance.  
**Impact:** Cut listing creation time by **70%**.  
**Stack:** `LLMs` `RAG` `AI Agents` `FastAPI` `Python`

---

### 🎙️ SautiCivic Bridge &nbsp;·&nbsp; 🥇 1st Place, Sahara CodeSwitch Africa 2026
**Problem:** Citizens report civic grievances in code-switched Nigerian Pidgin and English, which standard speech systems mishear and then act on wrongly.  
**Solution:** A voice-first intake system that benchmarks four ASR engines and uses an abstain/clarify gate, so it asks for clarification when unsure instead of guessing. Built with teammate Agoro Oluwatimilehin.  
**Impact:** Won 1st place and made voice reporting more reliable for code-switched speech.  
**Stack:** `Python` `FastAPI` `React` `PostgreSQL` `Whisper` `Sahara ASR`

---

### 🌍 Machine Translation for Nigerian Languages &nbsp;·&nbsp; 🥇 1st Place, DSN Bootcamp Hackathon
**Problem:** Off-the-shelf translation is unreliable for Yoruba, Igbo and Hausa and often loses natural meaning.  
**Solution:** A fine-tuned NLLB model blended with Google Translate, reinforced with translation memory, fuzzy matching and literal-fidelity reinforcement.  
**Impact:** Improved Yoruba, Igbo and Hausa translations while keeping output natural, faithful and fast, securing first place.  
**Stack:** `NLLB` `Hugging Face` `PyTorch` `Fuzzy Matching`

---

### 💳 LendraAI &nbsp;·&nbsp; Credit Access for African SMEs
**Problem:** Many African SMEs lack formal credit history, so lenders cannot assess their risk.  
**Solution:** Credit scoring from alternative transaction data with explainable XGBoost and SHAP, LSTM six-month cash-flow forecasts, and a Llama 3 (Groq) advisor for lending and growth guidance.  
**Impact:** Transparent real-time risk evaluation and loan pre-approval recommendations, with forward-looking revenue projections.  
**Stack:** `XGBoost` `SHAP` `LSTM` `Llama 3` `Groq`

---

### 🛡️ StaySafeNG &nbsp;·&nbsp; 5th Place, Lagos City Impact Hackathon
**Problem:** Kidnappings, violent attacks and mobility risks in Nigeria, with scattered and often unverified information.  
**Solution:** A real-time intelligence platform combining citizen reports, social signals and verified news. LLMs detect and deduplicate incidents, Safety Scores drive safety-weighted routing, geo-fenced alerts warn nearby users, and a RAG chatbot gives verified guidance. Hosted locally for NDPA 2023 compliance.  
**Impact:** Proactive travel risk avoidance with less misinformation.  
**Stack:** `LLMs` `RAG` `Geo-fencing`

---

### ⚖️ CivicLens AI &nbsp;·&nbsp; Legal Documents in Plain Language
**Problem:** Eviction notices, police invitations and demand letters are hard to understand, which makes legal defence out of reach for many people.  
**Solution:** OCR and LLMs read each clause, summarise it in plain language and draft a response letter under Nigerian law.  
**Impact:** Lowers the barrier to understanding and responding to legal documents.  
**Stack:** `OCR` `LLMs` `Python`

---

### 🎓 Hybrid AI + Human Research Grading &nbsp;·&nbsp; University of Benin (DRID)
**Problem:** Research assessment is slow and uneven across evaluators.  
**Solution:** A hybrid NLP grading framework combining AI and human evaluators, with ML models for originality, methodological soundness and impact. Also contributed to the institutional Research Repository System.  
**Impact:** Assessment fairness improved by **30%**; access widened to **500+** faculty research outputs.  
**Stack:** `NLP` `Machine Learning` `Python`

🗂️ **See all projects →** [github.com/Eaglet001](https://github.com/Eaglet001?tab=repositories)

<br/>

## 💼 Experience

<table width="100%">
  <tr>
    <td width="22%"><b>02/2026 – Present</b><br/><sub>Lagos, Nigeria</sub></td>
    <td><b>Lead AI Engineer</b>, Areaa<br/>
    <sub>• Architected and deployed production-grade AI systems for a student marketplace, leading system design, LLM integration and deployment.<br/>
    • Built the AI Store Builder (<b>70% faster listings</b>), Smart Search and Ask Areaa with stateful AI agents.</sub></td>
  </tr>
  <tr>
    <td><b>05/2025 – 06/2025</b><br/><sub>Lagos, Nigeria</sub></td>
    <td><b>Lead AI/ML Engineer</b>, AgroGemma<br/>
    <sub>• Led design of a <b>RAG-based multimodal assistant</b> taking text, voice and image input for quick agricultural support.</sub></td>
  </tr>
  <tr>
    <td><b>03/2025 – 08/2025</b><br/><sub>Benin, Nigeria</sub></td>
    <td><b>AI &amp; Data Engineer</b>, University of Benin (DRID)<br/>
    <sub>• Built a hybrid NLP research-grading framework (<b>30% fairer</b>) and contributed to a repository serving <b>500+</b> faculty outputs.</sub></td>
  </tr>
  <tr>
    <td><b>12/2024 – 01/2025</b><br/><sub>Lagos, Nigeria</sub></td>
    <td><b>Lead AI/ML Engineer</b>, Alpha Consultancy<br/>
    <sub>• Built <b>Remus</b>, an NLP Twitter bot with a machine-unlearning framework, and feedback loops that <b>raised interactions by 25%</b>.</sub></td>
  </tr>
</table>

<br/>

## 🛠️ Tech Stack

<div align="center">

<img src="https://skillicons.dev/icons?i=python,c,go,pytorch,sklearn,pandas,numpy,docker,aws,gcp,git,github,jupyter&theme=dark" alt="Core stack"/>

</div>

<br/>

**Languages**<br/>
<img src="https://img.shields.io/badge/Python-3776AB?style=flat-square&logo=python&logoColor=white" alt="Python"/> <img src="https://img.shields.io/badge/SQL-4479A1?style=flat-square&logo=postgresql&logoColor=white" alt="SQL"/> <img src="https://img.shields.io/badge/C-A8B9CC?style=flat-square&logo=c&logoColor=black" alt="C"/> <img src="https://img.shields.io/badge/Go-00ADD8?style=flat-square&logo=go&logoColor=white" alt="Go"/>

**AI / ML / Deep Learning**<br/>
<img src="https://img.shields.io/badge/PyTorch-EE4C2C?style=flat-square&logo=pytorch&logoColor=white" alt="PyTorch"/> <img src="https://img.shields.io/badge/scikit--learn-F7931E?style=flat-square&logo=scikitlearn&logoColor=white" alt="scikit--learn"/> <img src="https://img.shields.io/badge/Hugging_Face-FFD21E?style=flat-square&logo=huggingface&logoColor=black" alt="Hugging_Face"/> <img src="https://img.shields.io/badge/XGBoost-EB5E28?style=flat-square" alt="XGBoost"/> <img src="https://img.shields.io/badge/FAISS-0467DF?style=flat-square" alt="FAISS"/> <img src="https://img.shields.io/badge/MLflow-0194E2?style=flat-square&logo=mlflow&logoColor=white" alt="MLflow"/> <img src="https://img.shields.io/badge/Weights_%26_Biases-FFBE00?style=flat-square&logo=weightsandbiases&logoColor=black" alt="Weights_%26_Biases"/>

**Cloud &amp; MLOps**<br/>
<img src="https://img.shields.io/badge/AWS-232F3E?style=flat-square&logo=amazonwebservices&logoColor=white" alt="AWS"/> <img src="https://img.shields.io/badge/GCP-4285F4?style=flat-square&logo=googlecloud&logoColor=white" alt="GCP"/> <img src="https://img.shields.io/badge/Docker-2496ED?style=flat-square&logo=docker&logoColor=white" alt="Docker"/> <img src="https://img.shields.io/badge/FastAPI-009688?style=flat-square&logo=fastapi&logoColor=white" alt="FastAPI"/> <img src="https://img.shields.io/badge/Render-46E3B7?style=flat-square&logo=render&logoColor=black" alt="Render"/> <img src="https://img.shields.io/badge/Railway-0B0D0E?style=flat-square&logo=railway&logoColor=white" alt="Railway"/> <img src="https://img.shields.io/badge/CI/CD-2088FF?style=flat-square&logo=githubactions&logoColor=white" alt="CI/CD"/>

**Data &amp; Visualization**<br/>
<img src="https://img.shields.io/badge/Pandas-150458?style=flat-square&logo=pandas&logoColor=white" alt="Pandas"/> <img src="https://img.shields.io/badge/NumPy-013243?style=flat-square&logo=numpy&logoColor=white" alt="NumPy"/> <img src="https://img.shields.io/badge/Matplotlib-11557C?style=flat-square" alt="Matplotlib"/> <img src="https://img.shields.io/badge/Seaborn-4C72B0?style=flat-square" alt="Seaborn"/> <img src="https://img.shields.io/badge/Streamlit-FF4B4B?style=flat-square&logo=streamlit&logoColor=white" alt="Streamlit"/> <img src="https://img.shields.io/badge/Power_BI-F2C811?style=flat-square&logo=powerbi&logoColor=black" alt="Power_BI"/> <img src="https://img.shields.io/badge/Jupyter-F37626?style=flat-square&logo=jupyter&logoColor=white" alt="Jupyter"/>

<br/>

## 🏆 Awards &amp; Recognition

<div align="center">

*5x hackathon winner and podium finisher.*

</div>

| | Achievement |
| :-: | :-- |
| 🏆 | **Deep Learning Indaba 2026:** Best Poster Award, *Does Federated Learning Need a Crowd?* (Poster GP-80) |
| 🥇 | **Sahara CodeSwitch Africa 2026:** 1st Place, SautiCivic Bridge |
| 🥇 | **Data Science Nigeria AI Bootcamp 2025 ML Hackathon:** 1st Place |
| 🥈 | **TOS Innovative Hackathon 2025:** 2nd Place |
| 🥉 | **Data Science Nigeria Car Price Prediction Hackathon 2025:** 3rd Place |
| 🏅 | **Lagos City Impact Hackathon 2025:** 5th Place (4th Runner-Up), StaySafeNG |

<br/>

## 📚 Research Papers

- **Does Federated Learning Need a Crowd?** &nbsp;·&nbsp; 🏆 Best Poster, Deep Learning Indaba 2026. Federated anomaly detection on real edge hardware (CNN-LSTM), co-authored with Daniel Akhabue.
- **Does the Fix Hold? Re-Auditing GenAI-Resistant Redesigns of Engineering Assessment Tasks**
- **Whose Reasoning Counts? Detecting Authentic Student Understanding Through AI-Assisted Analysis of Reasoning and Prompt Evidence in Engineering Education**

<br/>

## ✍️ Technical Writing

**Plug &amp; Play: a series on building AI products** (Medium, [@daviesakhs01](https://medium.com/@daviesakhs01))

1. [A Series: Plug and Play](https://medium.com/@daviesakhs01/a-series-plug-and-play-7bf5a513dc43)
2. [Into the Latent Space (Ep. 2)](https://medium.com/@daviesakhs01/plug-and-play-into-the-latent-space-ep-2-3581c6684d8c)
3. [When Agents Learn to Loop (Ep. 3)](https://medium.com/@daviesakhs01/plug-play-when-agents-learn-to-loop-ep3-bc433b447251)
4. [Building AI Products People Actually Use (Ep. 4)](https://medium.com/@daviesakhs01/plug-play-building-ai-products-people-actually-use-c3c4778a6bd7)

<br/>

## 🤝 Community &amp; Teaching

- **Co-Founder &amp; Community Lead**, CU Tech Haven
- **Deputy Team Lead (Assistant Lead)**, Data Science Nigeria, UNIBEN Campus Community
- **Teaching:** taught data science and machine learning using Kaggle
- Active in: Data Science Nigeria (DSN) · Data Fest Africa · Machine Learning Collective

<br/>

## 📈 GitHub Activity

<div align="center">

<img src="https://github-readme-stats-fast.vercel.app/api?username=Eaglet001&show_icons=true&hide_border=true&bg_color=0B1220&title_color=38BDF8&icon_color=38BDF8&text_color=E5E7EB&include_all_commits=true&count_private=true" alt="GitHub stats" height="170"/>
<img src="https://github-readme-streak-stats.herokuapp.com/?user=Eaglet001&hide_border=true&background=0B1220&ring=38BDF8&fire=38BDF8&currStreakLabel=38BDF8&sideLabels=E5E7EB&dates=94A3B8&stroke=1E293B&currStreakNum=FFFFFF&sideNums=FFFFFF" alt="Streak" height="170"/>

</div>

<br/>

## 📬 Let's Connect

I'm open to collaborations on applied AI, NLP for African languages, robotics and research.

📧 [daviesakhs009@gmail.com](mailto:daviesakhs009@gmail.com) &nbsp;·&nbsp; 💼 [LinkedIn](https://linkedin.com/in/david-akhabue) &nbsp;·&nbsp; 🌐 [Portfolio](https://david-akhabue-portfolio.vercel.app) &nbsp;·&nbsp; 📊 [Kaggle](https://kaggle.com/akhabuedavid) &nbsp;·&nbsp; ✍️ [Medium](https://medium.com/@daviesakhs01) &nbsp;·&nbsp; 🐙 [GitHub](https://github.com/Eaglet001)

<br/>

<img src="https://capsule-render.vercel.app/api?type=waving&height=100&color=0:0B1220,45:1D4ED8,100:06B6D4&section=footer" width="100%" alt=""/>
