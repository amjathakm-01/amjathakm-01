<!--
  SETUP
  1. Create a PUBLIC repository named exactly: amjathakm-01
  2. Add this file to it as README.md
  3. Set up the snake workflow (see the "Contribution Snake" section below)
-->

<!-- ===================== BANNER (light / dark) ===================== -->
<div align="center">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="https://capsule-render.vercel.app/api?type=waving&color=0:4A1032,50:C2477F,100:FF69B4&height=220&section=header&text=Learn%20%E2%80%A2%20Build%20%E2%80%A2%20Teach&fontSize=38&fontColor=FFFFFF&fontAlignY=38&animation=fadeIn" />
    <source media="(prefers-color-scheme: light)" srcset="https://capsule-render.vercel.app/api?type=waving&color=0:F8BBD0,50:EF93C4,100:FF69B4&height=220&section=header&text=Learn%20%E2%80%A2%20Build%20%E2%80%A2%20Teach&fontSize=38&fontColor=FFFFFF&fontAlignY=38&animation=fadeIn" />
    <img width="100%" alt="Learn, Build, Teach banner" src="https://capsule-render.vercel.app/api?type=waving&color=0:F8BBD0,50:EF93C4,100:FF69B4&height=220&section=header&text=Learn%20%E2%80%A2%20Build%20%E2%80%A2%20Teach&fontSize=38&fontColor=FFFFFF&fontAlignY=38" />
  </picture>
</div>

<!-- ===================== TITLE ===================== -->
<h1 align="center">Hey there, I'm Amjath_Akm 👋</h1>

<p align="center">
  <a href="https://github.com/amjathakm-01">
    <img src="https://readme-typing-svg.demolab.com?font=Fira+Code&weight=600&size=22&duration=3000&pause=900&color=FF69B4&center=true&vCenter=true&width=650&height=45&lines=HDIT+Student+at+ICST+University;IT+Instructor+%40+Family+and+Friends+Center;Building+with+React%2C+Node.js+%26+Firebase;Turning+ideas+into+real+projects" alt="Typing animation introducing Amjath" />
  </a>
</p>

<p align="center">
  <a href="https://github.com/amjathakm-01?tab=followers">
    <img src="https://img.shields.io/github/followers/amjathakm-01?label=Followers&style=for-the-badge&logo=github&color=FF69B4&labelColor=2D1B25" alt="GitHub followers" />
  </a>
  <a href="https://github.com/amjathakm-01?tab=repositories">
    <img src="https://img.shields.io/github/stars/amjathakm-01?affiliations=OWNER&label=Stars&style=for-the-badge&logo=github&color=EF93C4&labelColor=2D1B25" alt="Total GitHub stars" />
  </a>
  <img src="https://komarev.com/ghpvc/?username=amjathakm-01&label=Profile+Views&style=for-the-badge&color=ff69b4" alt="Profile views" />
</p>

<br />

<!-- ===================== ABOUT ME ===================== -->
<h2 align="center">🌸 About Me</h2>

<table align="center" width="100%">
  <tr>
    <td width="65%" valign="middle">
      <p>I'm <b>Amjath</b>, an IT student and instructor from Sri Lanka. I enjoy building practical software and helping others learn the skills to build their own.</p>
      <ul>
        <li>🎓 Studying for the <b>HDIT diploma</b> at <b>ICST University</b></li>
        <li>👨‍🏫 Teaching practical IT at <b>Family and Friends Center (FFC)</b></li>
        <li>🚀 Building a <b>Student Management System</b> with React, Node.js and Firebase</li>
        <li>🌱 Exploring <b>web development, databases and AI/ML</b></li>
        <li>🤝 Open to learning, collaboration and community projects</li>
        <li>📫 Reach me at <a href="mailto:amjathakm99@gmail.com">amjathakm99@gmail.com</a></li>
      </ul>
    </td>
    <td width="35%" align="center" valign="middle">
      <img src="https://github.com/amjathakm-01.png" width="230" alt="Amjath_Akm avatar" />
    </td>
  </tr>
</table>

<br />

<!-- ===================== TECH STACK ===================== -->
<h2 align="center">🛠️ Tech Stack</h2>

<p align="center">
  <a href="https://skillicons.dev">
    <img src="https://skillicons.dev/icons?i=html,css,js,react,nodejs,firebase,php,mysql,python,git,github,vscode&perline=6" alt="HTML, CSS, JavaScript, React, Node.js, Firebase, PHP, MySQL, Python, Git, GitHub and VS Code" />
  </a>
</p>

<br />

<!-- ===================== GITHUB STATS ===================== -->
<h2 align="center">📊 GitHub Activity</h2>

<p align="center">
  <img src="https://streak-stats.demolab.com?user=amjathakm-01&hide_border=true&background=00000000&ring=EF93C4&fire=FF69B4&currStreakNum=EF93C4&currStreakLabel=FF69B4&sideNums=EF93C4&sideLabels=EF93C4&dates=C2477F&stroke=F8BBD0" alt="GitHub streak stats" />
</p>

<p align="center">
  <img width="100%" src="https://github-readme-activity-graph.vercel.app/graph?username=amjathakm-01&bg_color=00000000&color=EF93C4&line=FF69B4&point=F8BBD0&area=true&area_color=F8BBD0&title_color=FF69B4&hide_border=true" alt="Contribution activity graph" />
</p>

<br />

<!-- ===================== CONTRIBUTION SNAKE ===================== -->
<h2 align="center">🐍 Contribution Snake</h2>

<!--
  The snake images appear only after this GitHub Action has run.
  Create the file .github/workflows/snake.yml with the content below,
  then open the Actions tab, choose "Generate Snake", and click "Run workflow".

name: Generate Snake

on:
  schedule:
    - cron: "0 */12 * * *"
  workflow_dispatch:
  push:
    branches: [main]

permissions:
  contents: write

jobs:
  generate:
    runs-on: ubuntu-latest
    steps:
      - name: Generate snake SVGs
        uses: Platane/snk/svg-only@v3
        with:
          github_user_name: ${{ github.repository_owner }}
          outputs: |
            dist/snake.svg?color_snake=#FF69B4&color_dots=#FDF2F8,#F8BBD0,#EF93C4,#FF69B4,#C2477F
            dist/snake-dark.svg?palette=github-dark&color_snake=#FF69B4&color_dots=#161B22,#5C2342,#A13D70,#EF93C4,#F8BBD0

      - name: Publish to the output branch
        uses: crazy-max/ghaction-github-pages@v4
        with:
          target_branch: output
          build_dir: dist
        env:
          GITHUB_TOKEN: ${{ secrets.GITHUB_TOKEN }}
-->

<div align="center">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="https://raw.githubusercontent.com/amjathakm-01/amjathakm-01/output/snake-dark.svg" />
    <source media="(prefers-color-scheme: light)" srcset="https://raw.githubusercontent.com/amjathakm-01/amjathakm-01/output/snake.svg" />
    <img width="100%" alt="Snake eating my contribution graph" src="https://raw.githubusercontent.com/amjathakm-01/amjathakm-01/output/snake.svg" />
  </picture>
</div>

<br />

<!-- ===================== CONNECT ===================== -->
<h2 align="center">💌 Connect With Me</h2>

<p align="center">
  <a href="https://www.linkedin.com/in/akm-amjath-2592922b6">
    <img src="https://img.shields.io/badge/LinkedIn-AKM.Amjath-FF69B4?style=for-the-badge&logo=linkedin&logoColor=white" alt="LinkedIn" />
  </a>
  <a href="https://www.instagram.com/akm.amjath">
    <img src="https://img.shields.io/badge/Instagram-akm.amjath-EF93C4?style=for-the-badge&logo=instagram&logoColor=white" alt="Instagram" />
  </a>
  <a href="mailto:amjathakm99@gmail.com">
    <img src="https://img.shields.io/badge/Email-Say%20Hello-C2477F?style=for-the-badge&logo=gmail&logoColor=white" alt="Email" />
  </a>
</p>

<!--
  X, TikTok and YouTube are hidden so your profile has no broken links.
  To enable them, replace the [placeholders] and move the block below
  outside this comment.

<p align="center">
  <a href="https://x.com/[your-x-username]">
    <img src="https://img.shields.io/badge/X-Follow-FF69B4?style=for-the-badge&logo=x&logoColor=white" alt="X" />
  </a>
  <a href="https://www.tiktok.com/@[your-tiktok-username]">
    <img src="https://img.shields.io/badge/TikTok-Follow-EF93C4?style=for-the-badge&logo=tiktok&logoColor=white" alt="TikTok" />
  </a>
  <a href="https://www.youtube.com/@[your-youtube-handle]">
    <img src="https://img.shields.io/badge/YouTube-Subscribe-C2477F?style=for-the-badge&logo=youtube&logoColor=white" alt="YouTube" />
  </a>
</p>
-->

<br />

<p align="center"><i>✨ Thanks for visiting. Keep learning, keep building. ✨</i></p>

<!-- ===================== FOOTER ===================== -->
<p align="center">
  <img width="100%" src="https://capsule-render.vercel.app/api?type=waving&color=0:F8BBD0,50:EF93C4,100:FF69B4&height=130&section=footer" alt="Pink waving footer" />
</p>
