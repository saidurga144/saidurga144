<svg xmlns="http://www.w3.org/2000/svg" viewBox="0 0 820 220" width="820" height="220">
  <defs>
    <!-- Soft LED Glow Filter -->
    <filter id="led-glow" x="-40%" y="-40%" width="180%" height="180%">
      <feGaussianBlur stdDeviation="2.5" result="blur1" />
      <feGaussianBlur stdDeviation="5" result="blur2" />
      <feMerge>
        <feMergeNode in="blur2" />
        <feMergeNode in="blur1" />
        <feMergeNode in="SourceGraphic" />
      </feMerge>
    </filter>

    <!-- Matte Dark Hardware Panel Gradient -->
    <linearGradient id="panel-bg" x1="0%" y1="0%" x2="100%" y2="100%">
      <stop offset="0%" stop-color="#1e1e1e" />
      <stop offset="50%" stop-color="#141414" />
      <stop offset="100%" stop-color="#0d0d0d" />
    </linearGradient>

    <!-- Subtle Ambient Top Spotlight -->
    <radialGradient id="ambient-light" cx="50%" cy="20%" r="75%">
      <stop offset="0%" stop-color="#ffffff" stop-opacity="0.06" />
      <stop offset="100%" stop-color="#000000" stop-opacity="0" />
    </radialGradient>

    <!-- Reusable 5x7 Unlit Dot Matrix Grid -->
    <g id="matrix-grid" fill="#252525">
      <!-- Row 0 -->
      <circle cx="0" cy="0" r="4.2"/><circle cx="14" cy="0" r="4.2"/><circle cx="28" cy="0" r="4.2"/><circle cx="42" cy="0" r="4.2"/><circle cx="56" cy="0" r="4.2"/>
      <!-- Row 1 -->
      <circle cx="0" cy="14" r="4.2"/><circle cx="14" cy="14" r="4.2"/><circle cx="28" cy="14" r="4.2"/><circle cx="42" cy="14" r="4.2"/><circle cx="56" cy="14" r="4.2"/>
      <!-- Row 2 -->
      <circle cx="0" cy="28" r="4.2"/><circle cx="14" cy="28" r="4.2"/><circle cx="28" cy="28" r="4.2"/><circle cx="42" cy="28" r="4.2"/><circle cx="56" cy="28" r="4.2"/>
      <!-- Row 3 -->
      <circle cx="0" cy="42" r="4.2"/><circle cx="14" cy="42" r="4.2"/><circle cx="28" cy="42" r="4.2"/><circle cx="42" cy="42" r="4.2"/><circle cx="56" cy="42" r="4.2"/>
      <!-- Row 4 -->
      <circle cx="0" cy="56" r="4.2"/><circle cx="14" cy="56" r="4.2"/><circle cx="28" cy="56" r="4.2"/><circle cx="42" cy="56" r="4.2"/><circle cx="56" cy="56" r="4.2"/>
      <!-- Row 5 -->
      <circle cx="0" cy="70" r="4.2"/><circle cx="14" cy="70" r="4.2"/><circle cx="28" cy="70" r="4.2"/><circle cx="42" cy="70" r="4.2"/><circle cx="56" cy="70" r="4.2"/>
      <!-- Row 6 -->
      <circle cx="0" cy="84" r="4.2"/><circle cx="14" cy="84" r="4.2"/><circle cx="28" cy="84" r="4.2"/><circle cx="42" cy="84" r="4.2"/><circle cx="56" cy="84" r="4.2"/>
    </g>
  </defs>

  <style>
    .dot-lit {
      fill: #ffffff;
      filter: url(#led-glow);
      animation: pulseLed 3.2s infinite ease-in-out;
    }
    .dot-dim {
      fill: #555555;
      animation: dimPulse 3.2s infinite ease-in-out;
    }
    .scanline {
      animation: scanMove 4s linear infinite;
    }

    /* Staggered wave across SAI KUMAR */
    .c1 { animation-delay: 0.0s; }
    .c2 { animation-delay: 0.15s; }
    .c3 { animation-delay: 0.30s; }
    .c4 { animation-delay: 0.55s; }
    .c5 { animation-delay: 0.70s; }
    .c6 { animation-delay: 0.85s; }
    .c7 { animation-delay: 1.00s; }
    .c8 { animation-delay: 1.15s; }

    @keyframes pulseLed {
      0%, 100% { opacity: 0.35; }
      25%, 55% { opacity: 1; }
      80% { opacity: 0.6; }
    }

    @keyframes dimPulse {
      0%, 100% { opacity: 0.2; }
      40% { opacity: 0.65; }
    }

    @keyframes scanMove {
      0% { transform: translateY(-20px); opacity: 0; }
      20% { opacity: 0.12; }
      80% { opacity: 0.12; }
      100% { transform: translateY(220px); opacity: 0; }
    }
  </style>

  <!-- Outer Hardware Frame -->
  <rect x="4" y="4" width="812" height="212" rx="18" fill="url(#panel-bg)" stroke="#2c2c2c" stroke-width="2" />
  <rect x="4" y="4" width="812" height="212" rx="18" fill="url(#ambient-light)" />

  <!-- Dual Panel Split Divider (Matches Reference Image) -->
  <line x1="312" y1="14" x2="312" y2="206" stroke="#262626" stroke-width="2" />
  <line x1="314" y1="14" x2="314" y2="206" stroke="#0a0a0a" stroke-width="1" />

  <!-- Subtle Corner Hardware Screws/Accents -->
  <circle cx="22" cy="22" r="2.5" fill="#2a2a2a" />
  <circle cx="798" cy="22" r="2.5" fill="#2a2a2a" />
  <circle cx="22" cy="198" r="2.5" fill="#2a2a2a" />
  <circle cx="798" cy="198" r="2.5" fill="#2a2a2a" />

  <!-- ================= LEFT PANEL: "SAI" ================= -->
  
  <!-- Letter S (x=52, y=68) -->
  <g transform="translate(52, 68)">
    <use href="#matrix-grid" />
    <g class="dot-lit c1">
      <circle cx="14" cy="0" r="4.5"/><circle cx="28" cy="0" r="4.5"/><circle cx="42" cy="0" r="4.5"/>
      <circle cx="0" cy="14" r="4.5"/><circle cx="56" cy="14" r="4.5"/>
      <circle cx="0" cy="28" r="4.5"/>
      <circle cx="14" cy="42" r="4.5"/><circle cx="28" cy="42" r="4.5"/><circle cx="42" cy="42" r="4.5"/>
      <circle cx="56" cy="56" r="4.5"/>
      <circle cx="0" cy="70" r="4.5"/><circle cx="56" cy="70" r="4.5"/>
      <circle cx="14" cy="84" r="4.5"/><circle cx="28" cy="84" r="4.5"/><circle cx="42" cy="84" r="4.5"/>
    </g>
  </g>

  <!-- Letter A (x=136, y=68) -->
  <g transform="translate(136, 68)">
    <use href="#matrix-grid" />
    <g class="dot-lit c2">
      <circle cx="14" cy="0" r="4.5"/><circle cx="28" cy="0" r="4.5"/><circle cx="42" cy="0" r="4.5"/>
      <circle cx="0" cy="14" r="4.5"/><circle cx="56" cy="14" r="4.5"/>
      <circle cx="0" cy="28" r="4.5"/><circle cx="56" cy="28" r="4.5"/>
      <circle cx="0" cy="42" r="4.5"/><circle cx="14" cy="42" r="4.5"/><circle cx="28" cy="42" r="4.5"/><circle cx="42" cy="42" r="4.5"/><circle cx="56" cy="42" r="4.5"/>
      <circle cx="0" cy="56" r="4.5"/><circle cx="56" cy="56" r="4.5"/>
      <circle cx="0" cy="70" r="4.5"/><circle cx="56" cy="70" r="4.5"/>
      <circle cx="0" cy="84" r="4.5"/><circle cx="56" cy="84" r="4.5"/>
    </g>
  </g>

  <!-- Letter I (x=220, y=68) -->
  <g transform="translate(220, 68)">
    <use href="#matrix-grid" />
    <g class="dot-lit c3">
      <circle cx="14" cy="0" r="4.5"/><circle cx="28" cy="0" r="4.5"/><circle cx="42" cy="0" r="4.5"/>
      <circle cx="28" cy="14" r="4.5"/>
      <circle cx="28" cy="28" r="4.5"/>
      <circle cx="28" cy="42" r="4.5"/>
      <circle cx="28" cy="56" r="4.5"/>
      <circle cx="28" cy="70" r="4.5"/>
      <circle cx="14" cy="84" r="4.5"/><circle cx="28" cy="84" r="4.5"/><circle cx="42" cy="84" r="4.5"/>
    </g>
  </g>

  <!-- ================= RIGHT PANEL: "KUMAR" ================= -->

  <!-- Letter K (x=354, y=68) -->
  <g transform="translate(354, 68)">
    <use href="#matrix-grid" />
    <g class="dot-lit c4">
      <circle cx="0" cy="0" r="4.5"/><circle cx="56" cy="0" r="4.5"/>
      <circle cx="0" cy="14" r="4.5"/><circle cx="42" cy="14" r="4.5"/>
      <circle cx="0" cy="28" r="4.5"/><circle cx="28" cy="28" r="4.5"/>
      <circle cx="0" cy="42" r="4.5"/><circle cx="14" cy="42" r="4.5"/>
      <circle cx="0" cy="56" r="4.5"/><circle cx="28" cy="56" r="4.5"/>
      <circle cx="0" cy="70" r="4.5"/><circle cx="42" cy="70" r="4.5"/>
      <circle cx="0" cy="84" r="4.5"/><circle cx="56" cy="84" r="4.5"/>
    </g>
  </g>

  <!-- Letter U (x=438, y=68) -->
  <g transform="translate(438, 68)">
    <use href="#matrix-grid" />
    <g class="dot-lit c5">
      <circle cx="0" cy="0" r="4.5"/><circle cx="56" cy="0" r="4.5"/>
      <circle cx="0" cy="14" r="4.5"/><circle cx="56" cy="14" r="4.5"/>
      <circle cx="0" cy="28" r="4.5"/><circle cx="56" cy="28" r="4.5"/>
      <circle cx="0" cy="42" r="4.5"/><circle cx="56" cy="42" r="4.5"/>
      <circle cx="0" cy="56" r="4.5"/><circle cx="56" cy="56" r="4.5"/>
      <circle cx="0" cy="70" r="4.5"/><circle cx="56" cy="70" r="4.5"/>
      <circle cx="14" cy="84" r="4.5"/><circle cx="28" cy="84" r="4.5"/><circle cx="42" cy="84" r="4.5"/>
    </g>
  </g>

  <!-- Letter M (x=522, y=68) -->
  <g transform="translate(522, 68)">
    <use href="#matrix-grid" />
    <g class="dot-lit c6">
      <circle cx="0" cy="0" r="4.5"/><circle cx="56" cy="0" r="4.5"/>
      <circle cx="0" cy="14" r="4.5"/><circle cx="14" cy="14" r="4.5"/><circle cx="42" cy="14" r="4.5"/><circle cx="56" cy="14" r="4.5"/>
      <circle cx="0" cy="28" r="4.5"/><circle cx="28" cy="28" r="4.5"/><circle cx="56" cy="28" r="4.5"/>
      <circle cx="0" cy="42" r="4.5"/><circle cx="56" cy="42" r="4.5"/>
      <circle cx="0" cy="56" r="4.5"/><circle cx="56" cy="56" r="4.5"/>
      <circle cx="0" cy="70" r="4.5"/><circle cx="56" cy="70" r="4.5"/>
      <circle cx="0" cy="84" r="4.5"/><circle cx="56" cy="84" r="4.5"/>
    </g>
  </g>

  <!-- Letter A (x=606, y=68) -->
  <g transform="translate(606, 68)">
    <use href="#matrix-grid" />
    <g class="dot-lit c7">
      <circle cx="14" cy="0" r="4.5"/><circle cx="28" cy="0" r="4.5"/><circle cx="42" cy="0" r="4.5"/>
      <circle cx="0" cy="14" r="4.5"/><circle cx="56" cy="14" r="4.5"/>
      <circle cx="0" cy="28" r="4.5"/><circle cx="56" cy="28" r="4.5"/>
      <circle cx="0" cy="42" r="4.5"/><circle cx="14" cy="42" r="4.5"/><circle cx="28" cy="42" r="4.5"/><circle cx="42" cy="42" r="4.5"/><circle cx="56" cy="42" r="4.5"/>
      <circle cx="0" cy="56" r="4.5"/><circle cx="56" cy="56" r="4.5"/>
      <circle cx="0" cy="70" r="4.5"/><circle cx="56" cy="70" r="4.5"/>
      <circle cx="0" cy="84" r="4.5"/><circle cx="56" cy="84" r="4.5"/>
    </g>
  </g>

  <!-- Letter R (x=690, y=68) -->
  <g transform="translate(690, 68)">
    <use href="#matrix-grid" />
    <g class="dot-lit c8">
      <circle cx="0" cy="0" r="4.5"/><circle cx="14" cy="0" r="4.5"/><circle cx="28" cy="0" r="4.5"/><circle cx="42" cy="0" r="4.5"/>
      <circle cx="0" cy="14" r="4.5"/><circle cx="56" cy="14" r="4.5"/>
      <circle cx="0" cy="28" r="4.5"/><circle cx="56" cy="28" r="4.5"/>
      <circle cx="0" cy="42" r="4.5"/><circle cx="14" cy="42" r="4.5"/><circle cx="28" cy="42" r="4.5"/><circle cx="42" cy="42" r="4.5"/>
      <circle cx="0" cy="56" r="4.5"/><circle cx="28" cy="56" r="4.5"/>
      <circle cx="0" cy="70" r="4.5"/><circle cx="42" cy="70" r="4.5"/>
      <circle cx="0" cy="84" r="4.5"/><circle cx="56" cy="84" r="4.5"/>
    </g>
  </g>

  <!-- Subtle Dim Accent Dots (Like the faint collar/ear dots in reference) -->
  <g class="dot-dim">
    <circle cx="772" cy="68" r="4.2" />
    <circle cx="786" cy="82" r="4.2" />
    <circle cx="772" cy="96" r="4.2" />
  </g>

  <!-- Subtle Moving Scanline Effect -->
  <rect class="scanline" x="6" y="0" width="808" height="10" fill="#ffffff" opacity="0.06" />
</svg>

# 💫 About Me:
Hi, I'm Sai Kumar 👋<br><br>I'm a Computer Science and Engineering student specializing in **Cybersecurity**, interested in building secure, reliable, and practical technology.<br><br>🔭 I'm currently working on<br>- Developing cybersecurity and software projects, including **LinkArmor** and **PDSW**.<br>- Exploring ways to improve security, reliability, and integration in software systems.<br><br>🤝 I'm looking to collaborate on<br>- Cybersecurity and secure software development projects.<br>- Threat detection, network security, and security research.<br>- Open-source projects where I can contribute, learn, and build with others.<br><br>🆘 I'm looking for help with<br>- Improving my skills in threat detection and security operations.<br>- Learning more about cloud security and practical cybersecurity research.<br>- Building and evaluating secure, production-ready applications.<br><br>🌱 I'm currently learning<br>- Network security and security operations.<br>- Cloud security and threat detection.<br>- TypeScript and SDK connector integration.<br>- Secure software development practices.<br><br>💼 Experience<br>- **SOC Engineer Intern — CyArt Tech** *(June–October 2026)*  <br>  Worked on SDK connector integration using TypeScript, gaining practical experience with software integrations, testing, and problem-solving.<br><br>- **Cybersecurity Internship Experience**  <br>  Gained practical exposure to web application security testing and vulnerability assessment.<br><br>🚀 Projects<br>- **LinkArmor** — A phishing-detection and security-analysis platform that uses threat-intelligence services to assess suspicious links.<br>- **PDSW** — A privacy-preserving public distribution system framework focused on access control, record integrity, and anomaly detection.<br>- **AgriPredict** — A crop advisory project exploring machine-learning-based recommendations for agricultural use cases.<br><br>📜 Certification<br>- **Certified Network Security Fundamentals (CNSF)** — Red Team Leaders, November 2026.<br><br>💬 Ask me about<br>Cybersecurity, network security, TypeScript, SDK connector integration, or the projects I'm building.<br><br>⚡ Fun fact<br>I enjoy exploring how security and software engineering come together to solve real-world problems.<br><br>📫 Connect with me<br>- [LinkedIn](https://www.linkedin.com/in/sai-kumar-dungala-393538289)<br>- [GitHub](https://github.com/saidurga144)<br>- [Portfolio](https://saikumar-dungala.netlify.app)


## 🌐 Socials:
[![Bluesky](https://img.shields.io/badge/bluesky-0285FF?style=for-the-badge&logo=bluesky&logoColor=%23FFFFFF)](https://bsky.app/profile/@saikumard463.bsky.social) [![LinkedIn](https://img.shields.io/badge/LinkedIn-%230077B5.svg?logo=linkedin&logoColor=white)](https://linkedin.com/in/in/saikumard144) [![email](https://img.shields.io/badge/Email-D14836?logo=gmail&logoColor=white)](mailto:saikumard912@gmail.com) 

# 💻 Tech Stack:
![C++](https://img.shields.io/badge/c++-%2300599C.svg?style=flat&logo=c%2B%2B&logoColor=white) ![Java](https://img.shields.io/badge/java-%23ED8B00.svg?style=flat&logo=openjdk&logoColor=white) ![Python](https://img.shields.io/badge/python-3670A0?style=flat&logo=python&logoColor=ffdd54) ![TypeScript](https://img.shields.io/badge/typescript-%23007ACC.svg?style=flat&logo=typescript&logoColor=white) ![Netlify](https://img.shields.io/badge/netlify-%23000000.svg?style=flat&logo=netlify&logoColor=#00C7B7) ![Oracle](https://img.shields.io/badge/Oracle-F80000?style=flat&logo=oracle&logoColor=white) ![Render](https://img.shields.io/badge/Render-%46E3B7.svg?style=flat&logo=render&logoColor=white) ![Vercel](https://img.shields.io/badge/vercel-%23000000.svg?style=flat&logo=vercel&logoColor=white) ![GitHub](https://img.shields.io/badge/github-%23121011.svg?style=flat&logo=github&logoColor=white) ![MongoDB](https://img.shields.io/badge/MongoDB-%234ea94b.svg?style=flat&logo=mongodb&logoColor=white) ![React](https://img.shields.io/badge/react-%2320232a.svg?style=flat&logo=react&logoColor=%2361DAFB) ![Postgres](https://img.shields.io/badge/postgres-%23316192.svg?style=flat&logo=postgresql&logoColor=white) ![Supabase](https://img.shields.io/badge/Supabase-3ECF8E?style=flat&logo=supabase&logoColor=white) ![MySQL](https://img.shields.io/badge/mysql-4479A1.svg?style=flat&logo=mysql&logoColor=white) ![Figma](https://img.shields.io/badge/figma-%23F24E1E.svg?style=flat&logo=figma&logoColor=white) ![Selenium](https://img.shields.io/badge/-selenium-%43B02A?style=flat&logo=selenium&logoColor=white) ![Cypress](https://img.shields.io/badge/-cypress-%23E5E5E5?style=flat&logo=cypress&logoColor=058a5e) ![Postman](https://img.shields.io/badge/Postman-FF6C37?style=flat&logo=postman&logoColor=white) ![Docker](https://img.shields.io/badge/docker-%230db7ed.svg?style=flat&logo=docker&logoColor=white)
# 📊 GitHub Stats:
![](https://github-readme-stats.shion.dev/api?username=saidurga144&theme=onedark&hide_border=false&include_all_commits=false&count_private=false)<br/>
![](https://streak-stats.demolab.com/?user=saidurga144&theme=onedark&hide_border=false)<br/>
![](https://github-readme-stats.shion.dev/api/top-langs/?username=saidurga144&theme=onedark&hide_border=false&include_all_commits=false&count_private=false&layout=compact)

---
[![](https://komarev.com/ghpvc/?username=saidurga144&icon=6&color=11)](https://visitcount.itsvg.in)

<!-- Proudly created with GPRM ( https://gprm.itsvg.in ) -->
