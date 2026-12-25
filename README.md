<p align="center">
  <img src="./assets/header.svg" alt="Vaibhav Choudhary — M.Tech CS &amp; Data Processing, IIT Kharagpur" width="100%" />
</p>

<p align="center">
  <a href="https://giraffosportfolio.netlify.app/">
    <img src="https://img.shields.io/badge/Portfolio-giraffosportfolio.netlify.app-7aa2f7?style=for-the-badge&logo=googlechrome&logoColor=0f111a" alt="Portfolio" />
  </a>
  <a href="https://github.com/SweetGiraffo?tab=repositories">
    <img src="https://img.shields.io/badge/Public_Repos-22-bb9af7?style=for-the-badge&logo=github&logoColor=0f111a" alt="Repositories" />
  </a>
  <a href="https://github.com/SweetGiraffo/leetcode-studio-native/releases/latest">
    <img src="https://img.shields.io/badge/Latest_Release-LeetCode_Studio_Native-9ece6a?style=for-the-badge&logo=windows&logoColor=0f111a" alt="Latest Release" />
  </a>
</p>

---

### About Me

- **M.Tech in Computer Science & Data Processing** @ **IIT Kharagpur** *(2027 · CGPA 8.39/10)*
- **B.Tech** @ **NIT Hamirpur** *(2024 · CGPA 8.12/10)*
- **Teaching Assistant** — *Statistics Software Lab (MA39209)*, Dept. of Mathematics, IIT Kharagpur *(supporting 70+ students)*
- Previously **Research Analyst (L1)** @ **iCUERIOUS Research Services** *(Jul–Nov 2024 — patent invalidity mining with Boolean logic & semantic search)*
- Qualified **GATE across 3 disciplines**: **CS (2024)** · **EC (2024)** · **EE (2025)**, and **JEE Main & Advanced (2020)**

---

### Research & Featured Projects

<table>
  <tr>
    <td width="50%" valign="top">
      <h4><a href="https://github.com/SweetGiraffo/speculative-decoding-nanogpt">Speculative Decoding NanoGPT</a></h4>
      <sub><i>Research Internship · Prof. Pawan Kumar · May–Jun 2026</i></sub>
      <p>Built a <b>10.8M</b> decoder-only Transformer (9L, 272d, 10K BPE) from scratch on TinyStories (2.04 val loss in 3K iters). Distilled a <b>1.0M</b> draft model via KL-divergence with fused SDPA, KV-cache rollback &amp; Leviathan rejection sampling — <b>~60% acceptance, 1.24x mean / 1.5x peak speedup</b>.</p>
      <img src="https://img.shields.io/badge/PyTorch-9ece6a?style=flat-square&logo=pytorch&logoColor=0f111a" alt="PyTorch" />
      <img src="https://img.shields.io/badge/Speculative_Decoding-24283b?style=flat-square" alt="Speculative Decoding" />
    </td>
    <td width="50%" valign="top">
      <h4><a href="https://github.com/SweetGiraffo/correctiverag">Chimera: Cross-Modal KG RAG (CRAG)</a></h4>
      <sub><i>Project · Prof. Pratima Panigrahi · Ongoing</i></sub>
      <p>Multimodal CRAG unifying text, PDF, image &amp; audio into cross-modal entity graphs (<b>NetworkX &amp; Qdrant</b>) via PyMuPDF, Faster-Whisper &amp; VLMs (&gt;0.9 semantic linking). Uses a <b>LangGraph</b> relevance-grading state machine &amp; <b>Personalized PageRank</b> for multi-hop retrieval.</p>
      <img src="https://img.shields.io/badge/LangGraph-bb9af7?style=flat-square" alt="LangGraph" />
      <img src="https://img.shields.io/badge/Qdrant-24283b?style=flat-square" alt="Qdrant" />
      <img src="https://img.shields.io/badge/FastAPI-24283b?style=flat-square" alt="FastAPI" />
    </td>
  </tr>
  <tr>
    <td width="50%" valign="top">
      <h4><a href="https://github.com/SweetGiraffo/information-theoretic-context-pruning-rag">Information-Theoretic Context Pruning</a></h4>
      <sub><i>Self Project · Dec 2025–Jan 2026</i></sub>
      <p>Bi-encoder context pruning pipeline countering <i>Lost-in-the-Middle</i> and cutting TTFT latency. Formulated a <b>PMI + token cross-entropy</b> semantic density filter compressing retrieved context payloads by <b>60%–75%</b> while preserving factual grounding.</p>
      <img src="https://img.shields.io/badge/RAG-7aa2f7?style=flat-square" alt="RAG" />
      <img src="https://img.shields.io/badge/Information_Theory-24283b?style=flat-square" alt="Information Theory" />
    </td>
    <td width="50%" valign="top">
      <h4><a href="https://github.com/SweetGiraffo/steam-game-recommender">Steam Game Recommender</a></h4>
      <sub><i>Self Project · Oct–Nov 2025</i></sub>
      <p>Hybrid recommender on <b>200K+ Steam logs</b> combining Implicit ALS matrix factorization with TF-IDF content matching &amp; log-scaled confidence weights. Late fusion expanded catalog coverage from <b>27.7% to 43.4%</b>, served via FastAPI &amp; Streamlit.</p>
      <img src="https://img.shields.io/badge/Implicit_ALS-e0af68?style=flat-square" alt="Implicit ALS" />
      <img src="https://img.shields.io/badge/FastAPI-24283b?style=flat-square" alt="FastAPI" />
      <img src="https://img.shields.io/badge/Streamlit-24283b?style=flat-square" alt="Streamlit" />
    </td>
  </tr>
  <tr>
    <td width="50%" valign="top">
      <h4><a href="https://github.com/SweetGiraffo/livelab-exam-platform">LiveLab: Online Coding Exam Platform</a></h4>
      <sub><i>Self Project · Jul–Aug 2026</i></sub>
      <p>Full-stack proctored exam portal (<b>Flask, SQLite, Waitress</b>) serving <b>70+ concurrent users</b> with UUID-isolated R execution sandboxes, memory/timeout limits, and deterministic submission staggering (<code>roll % 70 * 350ms</code>) verified via Locust.</p>
      <img src="https://img.shields.io/badge/Flask-2ac3de?style=flat-square" alt="Flask" />
      <img src="https://img.shields.io/badge/SQLite-24283b?style=flat-square" alt="SQLite" />
      <img src="https://img.shields.io/badge/Locust-24283b?style=flat-square" alt="Locust" />
    </td>
    <td width="50%" valign="top">
      <h4><a href="https://github.com/SweetGiraffo/leetcode-studio-native">LeetCode Studio Native</a></h4>
      <sub><i>Desktop App · C# / .NET 8 (WPF)</i></sub>
      <p>100% native Windows LeetCode client with <b>AvalonEdit</b> (<code>.xshd</code> syntax highlighting, block surround, shortcuts), <b>FlowDocument</b> rendering, 11 themes, virtualized 3,000+ problem table &amp; SQLite cache. Zero WebView2 or Electron.</p>
      <img src="https://img.shields.io/badge/C%23_%2F_.NET_8-7aa2f7?style=flat-square&logo=dotnet&logoColor=0f111a" alt="C# .NET" />
      <img src="https://img.shields.io/badge/WPF-24283b?style=flat-square" alt="WPF" />
    </td>
  </tr>
</table>

---

### Skills & Stack

| Area | Tools & Technologies |
|---|---|
| **Languages** | `Python` · `C++` · `SQL` · `C#` · `TypeScript` |
| **GenAI & LLM** | `Transformers` · `KV-Caching` · `Speculative Decoding` · `Knowledge Distillation` · `Multi-Agent Systems` · `CRAG` |
| **Retrieval & RAG** | `LangGraph` · `Sentence-Transformers` · `FAISS` · `Qdrant` · `NetworkX` · `Personalized PageRank` |
| **Frameworks** | `PyTorch` · `Hugging Face` · `Scikit-Learn` · `Faster-Whisper` |
| **Backend & Systems** | `FastAPI` · `Flask` · `Waitress` · `Streamlit` · `SQLite` · `WPF / .NET 8` |

---

### GitHub Activity

<p align="center">
  <img height="165" src="https://github-readme-stats.vercel.app/api?username=SweetGiraffo&show_icons=true&hide_border=true&bg_color=13141f&title_color=7aa2f7&icon_color=bb9af7&text_color=c0caf5&ring_color=7aa2f7" alt="SweetGiraffo's GitHub Stats" />
  <img height="165" src="https://github-readme-stats.vercel.app/api/top-langs/?username=SweetGiraffo&layout=compact&hide_border=true&bg_color=13141f&title_color=7aa2f7&text_color=c0caf5" alt="Top Languages" />
</p>
