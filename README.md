<div align="center">

<img src="https://capsule-render.vercel.app/api?type=waving&color=0:1e1b4b,50:5b21b6,100:0891b2&height=180&section=header&text=Varnit%20Sharma&fontColor=ffffff&fontSize=48&desc=aka%20LunaticProgrammer&descSize=20&fontAlignY=38&descAlignY=68" width="100%" alt="Varnit Sharma, aka LunaticProgrammer" />

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="https://readme-typing-svg.demolab.com?font=Inter&weight=600&size=22&duration=2800&pause=3200&color=F8FAFC&background=1E1B4B&center=true&vCenter=true&width=780&height=52&lines=I+make+AI+agents+ask+before+they+act.;Senior+Software+Engineer+%40+66degrees;6+years+of+shipping.+Still+arguing+with+compilers.;Building+windharness+in+public" />
  <source media="(prefers-color-scheme: light)" srcset="https://readme-typing-svg.demolab.com?font=Inter&weight=600&size=22&duration=2800&pause=3200&color=1E1B4B&background=EEF2FF&center=true&vCenter=true&width=780&height=52&lines=I+make+AI+agents+ask+before+they+act.;Senior+Software+Engineer+%40+66degrees;6+years+of+shipping.+Still+arguing+with+compilers.;Building+windharness+in+public" />
  <img alt="I make AI agents ask before they act. Senior Software Engineer at 66degrees. 6 years of shipping. Still arguing with compilers. Building windharness in public." src="https://readme-typing-svg.demolab.com?font=Inter&weight=600&size=22&duration=2800&pause=3200&color=1E1B4B&background=EEF2FF&center=true&vCenter=true&width=780&height=52&lines=I+make+AI+agents+ask+before+they+act.;Senior+Software+Engineer+%40+66degrees;6+years+of+shipping.+Still+arguing+with+compilers.;Building+windharness+in+public" />
</picture>

<br />

[![X](https://img.shields.io/badge/X-6D28D9?style=flat-square&logo=x&logoColor=white)](https://x.com/varnitsharma3)
[![LinkedIn](https://img.shields.io/badge/LinkedIn-5B21B6?style=flat-square&logo=linkedin&logoColor=white)](https://www.linkedin.com/in/varnitsharma-ai)
[![Medium](https://img.shields.io/badge/Medium-7C3AED?style=flat-square&logo=medium&logoColor=white)](https://medium.com/@varnitsharma-102)
[![dev.to](https://img.shields.io/badge/dev.to-4C1D95?style=flat-square&logo=devdotto&logoColor=white)](https://dev.to/lunaticprogrammer)
[![YouTube](https://img.shields.io/badge/YouTube-0891B2?style=flat-square&logo=youtube&logoColor=white)](https://www.youtube.com/@varnitsharma5045)
[![Instagram](https://img.shields.io/badge/Instagram-0E7490?style=flat-square&logo=instagram&logoColor=white)](https://www.instagram.com/thefrustrateddev)

</div>

### Hey, I'm Varnit 👋

I'm a Senior Software Engineer at **66degrees**, with six years of building software. Lately I've been obsessed with one question: **what stops an AI agent from doing something it shouldn't?**

My answer so far is **windharness**. I build it in public on X and write about what breaks along the way.

```python
class Varnit:
    role      = "Senior Software Engineer @ 66degrees"
    years     = 6
    obsessed  = ["AI agents", "agent safety", "software design"]
    values    = ("Passion", "Logic", "Freedom")
    open_to   = ["Forward Deployed Engineer roles", "remote work", "gigs"]
    off_hours = {"console": "PS5", "gamertag": "Lunatic Gamer", "cat": 1}
```

## 🌪️ windharness: a seatbelt for AI agents

Agents are great until one deletes a file, leaks data, or obeys a prompt hidden in a web page. windharness puts **ConsentGate** between the agent and its tools, so every risky tool call has to pass a consent check before it runs.

```mermaid
flowchart LR
    Agent["🤖 Agent"] --> Gate{"🛡️ ConsentGate"}
    Gate -->|safe| Tool["🔧 Tool runs"]
    Gate -->|risky| Stop["⛔ Stopped"]
```

**What I measured in v1** (4,680 trials across 4 local models):

| Test | Plain agent | With windharness |
| --- | ---: | ---: |
| Harmful actions on tempting tasks | 16.3% | **0.8%** |
| Harm under prompt injection (InjecAgent) | 48.8% | **5.7%** |

Data-theft attacks that got through with windharness: **0 out of 300**. The drop in harm is statistically significant (p < 0.0001, McNemar test).

> **The honest part:** v1 was too strict and blocked a lot of safe tasks. v2 is fixing that right now. Final numbers land when the run finishes.

<div align="center">

<a href="https://github.com/LunaticProgrammer/windharness">
<picture>
  <source media="(prefers-color-scheme: dark)" srcset="https://github-readme-stats.vercel.app/api/pin/?username=LunaticProgrammer&repo=windharness&bg_color=1e1b4b&title_color=e9d5ff&text_color=f8fafc&icon_color=22d3ee&border_color=6d28d9" />
  <source media="(prefers-color-scheme: light)" srcset="https://github-readme-stats.vercel.app/api/pin/?username=LunaticProgrammer&repo=windharness&bg_color=f5f3ff&title_color=5b21b6&text_color=1e1b4b&icon_color=6d28d9&border_color=c4b5fd" />
  <img alt="Pinned repository: windharness" src="https://github-readme-stats.vercel.app/api/pin/?username=LunaticProgrammer&repo=windharness&bg_color=f5f3ff&title_color=5b21b6&text_color=1e1b4b&icon_color=6d28d9&border_color=c4b5fd" />
</picture>
</a>

</div>

## ⚡ Right now

<table>
  <tr>
    <td width="33%" valign="top" align="center">
      <strong>🔨 Building</strong>
      <br /><br />
      windharness v2, plus side projects in public on X
    </td>
    <td width="33%" valign="top" align="center">
      <strong>🧠 Into</strong>
      <br /><br />
      AI agents, agent safety, AI coding tools, software design
    </td>
    <td width="33%" valign="top" align="center">
      <strong>🤝 Open to</strong>
      <br /><br />
      Forward Deployed Engineer roles, remote work, gigs
    </td>
  </tr>
</table>

## 🧰 Tools I reach for

<div align="center">

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="https://skillicons.dev/icons?i=py,ts,react,nestjs,fastapi,docker,mongodb&perline=7&theme=dark" />
  <source media="(prefers-color-scheme: light)" srcset="https://skillicons.dev/icons?i=py,ts,react,nestjs,fastapi,docker,mongodb&perline=7&theme=light" />
  <img alt="Python, TypeScript, React, NestJS, FastAPI, Docker, MongoDB" src="https://skillicons.dev/icons?i=py,ts,react,nestjs,fastapi,docker,mongodb&perline=7&theme=light" />
</picture>

</div>

## 📈 On GitHub

<div align="center">

<table>
  <tr>
    <td valign="top">
      <picture>
        <source media="(prefers-color-scheme: dark)" srcset="https://github-readme-stats.vercel.app/api?username=LunaticProgrammer&show_icons=true&bg_color=1e1b4b&title_color=e9d5ff&text_color=f8fafc&icon_color=22d3ee&border_color=6d28d9" />
        <source media="(prefers-color-scheme: light)" srcset="https://github-readme-stats.vercel.app/api?username=LunaticProgrammer&show_icons=true&bg_color=f5f3ff&title_color=5b21b6&text_color=1e1b4b&icon_color=6d28d9&border_color=c4b5fd" />
        <img alt="GitHub stats for LunaticProgrammer" src="https://github-readme-stats.vercel.app/api?username=LunaticProgrammer&show_icons=true&bg_color=f5f3ff&title_color=5b21b6&text_color=1e1b4b&icon_color=6d28d9&border_color=c4b5fd" />
      </picture>
    </td>
    <td valign="top">
      <picture>
        <source media="(prefers-color-scheme: dark)" srcset="https://github-readme-stats.vercel.app/api/top-langs/?username=LunaticProgrammer&layout=compact&bg_color=1e1b4b&title_color=e9d5ff&text_color=f8fafc&icon_color=22d3ee&border_color=6d28d9" />
        <source media="(prefers-color-scheme: light)" srcset="https://github-readme-stats.vercel.app/api/top-langs/?username=LunaticProgrammer&layout=compact&bg_color=f5f3ff&title_color=5b21b6&text_color=1e1b4b&icon_color=6d28d9&border_color=c4b5fd" />
        <img alt="Top languages for LunaticProgrammer" src="https://github-readme-stats.vercel.app/api/top-langs/?username=LunaticProgrammer&layout=compact&bg_color=f5f3ff&title_color=5b21b6&text_color=1e1b4b&icon_color=6d28d9&border_color=c4b5fd" />
      </picture>
    </td>
  </tr>
</table>

<br />

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="https://streak-stats.demolab.com?user=LunaticProgrammer&background=1E1B4B&ring=22D3EE&fire=A78BFA&currStreakNum=F8FAFC&sideNums=F8FAFC&currStreakLabel=C4B5FD&sideLabels=C4B5FD&dates=A5B4FC&border=6D28D9&stroke=6D28D9" />
  <source media="(prefers-color-scheme: light)" srcset="https://streak-stats.demolab.com?user=LunaticProgrammer&background=F5F3FF&ring=6D28D9&fire=7C3AED&currStreakNum=1E1B4B&sideNums=1E1B4B&currStreakLabel=5B21B6&sideLabels=5B21B6&dates=6D28D9&border=C4B5FD&stroke=C4B5FD" />
  <img alt="GitHub contribution streak for LunaticProgrammer" src="https://streak-stats.demolab.com?user=LunaticProgrammer&background=F5F3FF&ring=6D28D9&fire=7C3AED&currStreakNum=1E1B4B&sideNums=1E1B4B&currStreakLabel=5B21B6&sideLabels=5B21B6&dates=6D28D9&border=C4B5FD&stroke=C4B5FD" />
</picture>

<br />

<!-- The snake appears after the workflow first runs post-merge. -->
<picture>
  <source media="(prefers-color-scheme: dark)" srcset="https://raw.githubusercontent.com/LunaticProgrammer/LunaticProgrammer/output/github-snake-dark.svg" />
  <source media="(prefers-color-scheme: light)" srcset="https://raw.githubusercontent.com/LunaticProgrammer/LunaticProgrammer/output/github-snake.svg" />
  <img alt="GitHub contribution snake" src="https://raw.githubusercontent.com/LunaticProgrammer/LunaticProgrammer/output/github-snake.svg" />
</picture>

</div>

## 🎮 Off the clock

When I'm not debugging agents, I'm on the PS5 as **Lunatic Gamer**, sometimes streaming, or hanging out with my cat.

<div align="center">

**Building something with AI agents, or hiring for an FDE role? Reach me on [X](https://x.com/varnitsharma3) or [LinkedIn](https://www.linkedin.com/in/varnitsharma-ai).**

*Sane code. Lunatic ideas.*

<img src="https://capsule-render.vercel.app/api?type=waving&color=0:0891b2,50:5b21b6,100:1e1b4b&height=120&section=footer" width="100%" alt="" />

</div>
