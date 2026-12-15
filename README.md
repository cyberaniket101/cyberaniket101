<picture>
  <source media="(prefers-color-scheme: dark)" srcset="https://capsule-render.vercel.app/api?type=waving&height=200&color=0:0f2027,50:203a43,100:2c5364&text=Aniket%20Chikse&fontColor=ffffff&fontSize=56&fontAlignY=38&desc=Founder%20%C2%B7%20VoiceGuard%20AI&descAlignY=60&descSize=18&animation=fadeIn">
  <img width="100%" alt="Aniket Chikse" src="https://capsule-render.vercel.app/api?type=waving&height=200&color=0:a1c4fd,100:c2e9fb&text=Aniket%20Chikse&fontColor=0f2027&fontSize=56&fontAlignY=38&desc=Founder%20%C2%B7%20VoiceGuard%20AI&descAlignY=60&descSize=18&animation=fadeIn">
</picture>

<p align="center">
  <a href="https://voiceguardai.com">
    <img src="https://readme-typing-svg.demolab.com?font=Fira+Code&weight=500&size=20&pause=1200&color=2C9CDB&center=true&vCenter=true&width=600&lines=Independent+AI+security+researcher;Detecting+synthetic+media+and+deepfakes;Keeping+ML+out+of+the+authority+path;Building+VoiceGuard+AI" alt="Independent AI security researcher">
  </a>
</p>

<p align="center">
  <a href="https://voiceguardai.com"><img src="https://img.shields.io/badge/VoiceGuard_AI-Founder-0f2027?style=for-the-badge" alt="VoiceGuard AI founder"></a>
  <img src="https://img.shields.io/badge/NVIDIA-Inception_Member-76B900?style=for-the-badge&logo=nvidia&logoColor=white" alt="NVIDIA Inception member">
  <img src="https://img.shields.io/badge/IIT_Madras-Nirmaan_Pre--incubated-8B0000?style=for-the-badge" alt="Pre-incubated at Nirmaan, IIT Madras">
  <img src="https://img.shields.io/badge/IIT_Madras-OIE_Grant_2026-8B0000?style=for-the-badge" alt="IIT Madras OIE grant 2026">
</p>

I work on AI security: detecting synthetic media, and keeping machine-learning models out of the authority path in security decisions.

---

## 🔬 Research

**KAVACH: Separating Advisory AI from Authority in Blockchain-Anchored Access Control and Asset Integrity** (2026, sole author)

<p>
  <a href="https://github.com/cyberaniket101/kavach-access-control/blob/main/paper/kavach.pdf"><img src="https://img.shields.io/badge/Paper-PDF-B31B1B?style=flat-square&logo=adobeacrobatreader&logoColor=white" alt="Paper (PDF)"></a>
  <a href="https://github.com/cyberaniket101/kavach-access-control"><img src="https://img.shields.io/badge/Code-GitHub-181717?style=flat-square&logo=github" alt="Code"></a>
  <img src="https://img.shields.io/badge/arXiv-coming_soon-lightgrey?style=flat-square&logo=arxiv" alt="arXiv preprint coming soon">
</p>

An ML risk score can only restrict access, never grant it. Authority lives in Solidity contracts on a permissioned Besu QBFT chain.

```mermaid
flowchart LR
    R([Access request]) --> P{{"Solidity policy contracts<br/>Besu QBFT chain"}}
    R --> M["ML risk score<br/>advisory only"]
    M -- "can only restrict" --> P
    P -- "grant / deny" --> D([Decision])
```

<details>
<summary><b>📊 Results</b></summary>
<br>

- A randomized property test checks **2.02 million decisions** without a violation.
- One **88-step scenario** agrees across an in-memory model, a dev chain and a four-validator network.

</details>

<details>
<summary><b>⚠️ Limits, stated openly</b></summary>
<br>

- Evaluated on synthetic data.
- **39% recall** of slow insider behaviour at a 1% false-positive budget.

</details>

---

## 🛠️ Building

<table>
  <tr>
    <td width="50%" valign="top">
      <h3><a href="https://voiceguardai.com">🛡️ VoiceGuard AI</a></h3>
      <p>Multimodal deepfake detection and authenticity verification, in R&amp;D since 2023.</p>
      <img src="https://img.shields.io/badge/NVIDIA-Inception-76B900?style=flat-square&logo=nvidia&logoColor=white" alt="NVIDIA Inception">
      <img src="https://img.shields.io/badge/IIT_Madras-Nirmaan-8B0000?style=flat-square" alt="Nirmaan, IIT Madras">
      <img src="https://img.shields.io/badge/OIE_Grant-2026-8B0000?style=flat-square" alt="OIE grant 2026">
    </td>
    <td width="50%" valign="top">
      <h3><a href="https://github.com/cyberaniket101/DataPipeAI">🧪 DataPipeAI</a></h3>
      <p>Agentic dataset generation and labeling, with independent labelers, a judge model, human review of uncertain items and per-call cost tracking.</p>
      <a href="https://github.com/cyberaniket101/DataPipeAI"><img src="https://github-readme-stats.vercel.app/api/pin/?username=cyberaniket101&repo=DataPipeAI&theme=transparent&hide_border=true&description_lines_count=1" alt="DataPipeAI repository card"></a>
    </td>
  </tr>
</table>

---

## 🧰 Tools I use

| Area | Stack |
|---|---|
| **AI / ML** | <img src="https://skillicons.dev/icons?i=py,pytorch,tensorflow" alt="Python, PyTorch, TensorFlow"> |
| **Web3** | <img src="https://skillicons.dev/icons?i=solidity" alt="Solidity"> |
| **Web** | <img src="https://skillicons.dev/icons?i=js,react,nodejs" alt="JavaScript, React, Node.js"> |
| **Cloud and ops** | <img src="https://skillicons.dev/icons?i=docker,aws,gcp,linux" alt="Docker, AWS, Google Cloud, Linux"> |

---

## 📈 GitHub activity

<p align="center">
  <img height="165" src="https://github-readme-stats.vercel.app/api?username=cyberaniket101&show_icons=true&theme=transparent&hide_border=true&include_all_commits=true" alt="GitHub stats">
  <img height="165" src="https://github-readme-stats.vercel.app/api/top-langs/?username=cyberaniket101&layout=compact&theme=transparent&hide_border=true" alt="Top languages">
</p>
<p align="center">
  <img src="https://streak-stats.demolab.com?user=cyberaniket101&theme=transparent&hide_border=true" alt="GitHub contribution streak">
</p>

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="https://raw.githubusercontent.com/cyberaniket101/cyberaniket101/output/github-snake-dark.svg">
  <img width="100%" alt="Contribution graph eaten by a snake" src="https://raw.githubusercontent.com/cyberaniket101/cyberaniket101/output/github-snake.svg">
</picture>

---

## 📫 Contact

<p>
  <a href="mailto:aniket@voiceguardai.co"><img src="https://img.shields.io/badge/Email-aniket%40voiceguardai.co-D14836?style=for-the-badge&logo=gmail&logoColor=white" alt="Email aniket@voiceguardai.co"></a>
  <a href="https://www.linkedin.com/in/aniketchikse/"><img src="https://img.shields.io/badge/LinkedIn-aniketchikse-0A66C2?style=for-the-badge&logo=linkedin&logoColor=white" alt="LinkedIn"></a>
  <a href="https://cyberaniket.in"><img src="https://img.shields.io/badge/Website-cyberaniket.in-000000?style=for-the-badge&logo=googlechrome&logoColor=white" alt="Website cyberaniket.in"></a>
  <a href="https://instagram.com/cyberaniket"><img src="https://img.shields.io/badge/Instagram-%40cyberaniket-E4405F?style=for-the-badge&logo=instagram&logoColor=white" alt="Instagram @cyberaniket"></a>
</p>

<img width="100%" src="https://capsule-render.vercel.app/api?type=waving&height=100&section=footer&color=0:0f2027,50:203a43,100:2c5364" alt="">
