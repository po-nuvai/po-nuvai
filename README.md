<!-- GitHub profile README — brutalist / Soviet-constructivist edition.        -->
<!-- Palette: concrete #E4DFD6 · black #111111 · red #C8102E. No gradients.     -->

<img width="100%" src="https://raw.githubusercontent.com/po-nuvai/po-nuvai/main/assets/hero.svg" alt="PO-NUVAI — Applied Research Scientist" />

<div align="center">

<img src="https://readme-typing-svg.demolab.com?font=JetBrains+Mono&weight=800&size=22&duration=2600&pause=900&color=C8102E&center=true&vCenter=true&width=820&height=50&lines=APPLIED+RESEARCH+SCIENTIST;NUMERICAL+METHODS+%2F+SCIENTIFIC+COMPUTING;RUST+%2F+WEBASSEMBLY+%2F+GPU;RESEARCH+%E2%86%92+CODE+%E2%86%92+UPSTREAM" alt="APPLIED RESEARCH SCIENTIST" />

</div>

<img width="100%" src="https://raw.githubusercontent.com/po-nuvai/po-nuvai/main/assets/divider.svg" alt="" />

## ■ 01 — ABOUT

```
ROLE ........ APPLIED RESEARCH SCIENTIST
AT .......... NUVAI — AI-NATIVE DEVELOPER PLATFORM
FIELDS ...... NUMERICAL METHODS · SCIENTIFIC COMPUTING · ML SYSTEMS · GPU
LANGUAGE .... RUST FIRST. PYTHON, C++, CUDA WHEN NEEDED.
METHOD ...... READ THE PAPER. BUILD IT. MEASURE IT. SEND THE FIX UPSTREAM.
```

- **Research into working systems.** I turn methods from papers into code that runs in production: code intelligence, agent runtimes, graph databases.
- **Correctness in scientific software.** I find and fix numerical bugs in solvers, basis-set data and runtimes.
- **Security research.** I audit AI coding agents and report what I find.

<img width="100%" src="https://raw.githubusercontent.com/po-nuvai/po-nuvai/main/assets/divider.svg" alt="" />

## ■ 02 — OPEN-SOURCE CONTRIBUTIONS

```
MERGED ...... 17 PULL REQUESTS · 6 PROJECTS
IN REVIEW ... 9 PULL REQUESTS · 3 PROJECTS
SECURITY .... 17 FINDINGS REPORTED · 1 PROJECT
```

**MERGED**

| PROJECT | CONTRIBUTION | |
|---|---|:-:|
| **[bytecodealliance/wasmtime](https://github.com/bytecodealliance/wasmtime)** · WebAssembly runtime | [#15130](https://github.com/bytecodealliance/wasmtime/pull/15130) Evaluate trapping active element segments *before* table writes, to match the Wasm spec. | ![1](https://img.shields.io/badge/MERGED-1-111111?style=flat-square) |
| **[PyFR/PyFR](https://github.com/PyFR/PyFR)** · high-order CFD solver | [#605](https://github.com/PyFR/PyFR/pull/605) Fix the SDIRK error estimate and FSAL reuse after rejected time steps. | ![1](https://img.shields.io/badge/MERGED-1-111111?style=flat-square) |
| **[SerenityOS/serenity](https://github.com/SerenityOS/serenity)** · operating system | [#26512](https://github.com/SerenityOS/serenity/pull/26512) Retry `read()`/`write()` on EINTR · [#26513](https://github.com/SerenityOS/serenity/pull/26513) VirtIO console requires `IN_ORDER` · [#26515](https://github.com/SerenityOS/serenity/pull/26515) Atomic minor-number generation for input devices · [#26519](https://github.com/SerenityOS/serenity/pull/26519) `tar`: error instead of panic for XZ · [#26522](https://github.com/SerenityOS/serenity/pull/26522) Spelling fixes | ![5](https://img.shields.io/badge/MERGED-5-111111?style=flat-square) |
| **[powerapi-ng/pyJoules](https://github.com/powerapi-ng/pyJoules)** · energy measurement | [#38](https://github.com/powerapi-ng/pyJoules/pull/38) Handle RAPL overflow-correction errors · [#40](https://github.com/powerapi-ng/pyJoules/pull/40) Close file descriptors in `RaplDevice` · [#41](https://github.com/powerapi-ng/pyJoules/pull/41) Handle an empty device list · [#42](https://github.com/powerapi-ng/pyJoules/pull/42) More robust package-domain detection · [#39](https://github.com/powerapi-ng/pyJoules/pull/39) Spelling fixes | ![5](https://img.shields.io/badge/MERGED-5-111111?style=flat-square) |
| **[openSUSE/open-build-service](https://github.com/openSUSE/open-build-service)** · Linux package build system | [#19047](https://github.com/openSUSE/open-build-service/pull/19047) Add a PUT endpoint to update comments through the API. | ![1](https://img.shields.io/badge/MERGED-1-111111?style=flat-square) |
| **[pitchbasketballcreatives/Scoreboard](https://github.com/pitchbasketballcreatives/Scoreboard)** · scoreboard app | [#8](https://github.com/pitchbasketballcreatives/Scoreboard/pull/8) Self-updating Windows start · [#9](https://github.com/pitchbasketballcreatives/Scoreboard/pull/9) Save on export · [#10](https://github.com/pitchbasketballcreatives/Scoreboard/pull/10) 40 games per team · [#13](https://github.com/pitchbasketballcreatives/Scoreboard/pull/13) Remote-page fix | ![4](https://img.shields.io/badge/MERGED-4-111111?style=flat-square) |

**IN REVIEW**

| PROJECT | CONTRIBUTION | |
|---|---|:-:|
| **[nwchemgit/nwchem](https://github.com/nwchemgit/nwchem)** · computational chemistry | [#1329](https://github.com/nwchemgit/nwchem/pull/1329) Fix wrong exponents in the Cu 3-21G, Mg STO-6G and Y/Zr STO-3G basis sets · [#1330](https://github.com/nwchemgit/nwchem/pull/1330) TDDFT: check `targetsym` against the point group before the DFT runs | ![2](https://img.shields.io/badge/OPEN-2-C8102E?style=flat-square) |
| **[openSUSE/open-build-service](https://github.com/openSUSE/open-build-service)** · Linux package build system | [#19050](https://github.com/openSUSE/open-build-service/pull/19050) Syntax-highlighted diffs in email notifications · [#19046](https://github.com/openSUSE/open-build-service/pull/19046) End-of-life date for distributions · [#19043](https://github.com/openSUSE/open-build-service/pull/19043) [#19044](https://github.com/openSUSE/open-build-service/pull/19044) [#19045](https://github.com/openSUSE/open-build-service/pull/19045) [#19048](https://github.com/openSUSE/open-build-service/pull/19048) UI fixes | ![6](https://img.shields.io/badge/OPEN-6-C8102E?style=flat-square) |
| **[httpie/cli](https://github.com/httpie/cli)** · HTTP client | [#1686](https://github.com/httpie/cli/pull/1686) Make `--all` show the 401 response for digest auth. | ![1](https://img.shields.io/badge/OPEN-1-C8102E?style=flat-square) |

**SECURITY RESEARCH**

| PROJECT | CONTRIBUTION | |
|---|---|:-:|
| **[arbazkhan971/bharatcode-cli](https://github.com/arbazkhan971/bharatcode-cli)** · terminal AI coding agent | Full security audit: 17 findings reported (1 critical, 3 high), plus a summary report. | ![17](https://img.shields.io/badge/REPORTED-17-C8102E?style=flat-square) |

**MY OWN PROJECT**

| PROJECT | WHAT IT DOES |
|---|---|
| **[pybinaryguard](https://github.com/po-nuvai/pybinaryguard)** | Binary-compatibility intelligence for Python. Finds ABI and binary incompatibilities *before* they crash your program. |

<div align="center">

<a href="https://github.com/po-nuvai/pybinaryguard">
  <img src="https://github-readme-stats.vercel.app/api/pin/?username=po-nuvai&repo=pybinaryguard&bg_color=E4DFD6&title_color=C8102E&text_color=111111&icon_color=111111&border_color=111111&border_radius=0" alt="pybinaryguard" />
</a>

</div>

<img width="100%" src="https://raw.githubusercontent.com/po-nuvai/po-nuvai/main/assets/divider.svg" alt="" />

## ■ 03 — TOOLS

**LANGUAGES**

![Rust](https://img.shields.io/badge/RUST-C8102E?style=for-the-badge&logo=rust&logoColor=white)
![Python](https://img.shields.io/badge/PYTHON-111111?style=for-the-badge&logo=python&logoColor=white)
![C++](https://img.shields.io/badge/C%2B%2B-111111?style=for-the-badge&logo=cplusplus&logoColor=white)
![CUDA](https://img.shields.io/badge/CUDA-111111?style=for-the-badge&logo=nvidia&logoColor=white)
![TypeScript](https://img.shields.io/badge/TYPESCRIPT-111111?style=for-the-badge&logo=typescript&logoColor=white)

**RESEARCH & ML**

![PyTorch](https://img.shields.io/badge/PYTORCH-C8102E?style=for-the-badge&logo=pytorch&logoColor=white)
![WebAssembly](https://img.shields.io/badge/WEBASSEMBLY-111111?style=for-the-badge&logo=webassembly&logoColor=white)
![WebGPU](https://img.shields.io/badge/WEBGPU-111111?style=for-the-badge&logo=webgpu&logoColor=white)
![FastAPI](https://img.shields.io/badge/FASTAPI-111111?style=for-the-badge&logo=fastapi&logoColor=white)

**INFRASTRUCTURE**

![Linux](https://img.shields.io/badge/LINUX-C8102E?style=for-the-badge&logo=linux&logoColor=white)
![Docker](https://img.shields.io/badge/DOCKER-111111?style=for-the-badge&logo=docker&logoColor=white)
![Kubernetes](https://img.shields.io/badge/KUBERNETES-111111?style=for-the-badge&logo=kubernetes&logoColor=white)
![Terraform](https://img.shields.io/badge/TERRAFORM-111111?style=for-the-badge&logo=terraform&logoColor=white)
![AWS](https://img.shields.io/badge/AWS-111111?style=for-the-badge&logo=amazonwebservices&logoColor=white)
![Azure](https://img.shields.io/badge/AZURE-111111?style=for-the-badge&logo=microsoftazure&logoColor=white)
![GCP](https://img.shields.io/badge/GCP-111111?style=for-the-badge&logo=googlecloud&logoColor=white)
![PostgreSQL](https://img.shields.io/badge/POSTGRESQL-111111?style=for-the-badge&logo=postgresql&logoColor=white)

<img width="100%" src="https://raw.githubusercontent.com/po-nuvai/po-nuvai/main/assets/divider.svg" alt="" />

## ■ 04 — OUTPUT

<div align="center">

<img height="165" src="https://github-readme-stats.vercel.app/api?username=po-nuvai&show_icons=true&count_private=true&bg_color=E4DFD6&title_color=C8102E&text_color=111111&icon_color=111111&border_color=111111&border_radius=0" />
<img height="165" src="https://github-readme-stats.vercel.app/api/top-langs/?username=po-nuvai&layout=compact&langs_count=8&bg_color=E4DFD6&title_color=C8102E&text_color=111111&border_color=111111&border_radius=0" />

<br/>

<img src="https://github-readme-streak-stats.herokuapp.com/?user=po-nuvai&background=E4DFD6&border=111111&stroke=111111&ring=C8102E&fire=C8102E&currStreakNum=111111&sideNums=111111&currStreakLabel=C8102E&sideLabels=111111&dates=555555&border_radius=0" />

<br/>

<img src="https://github-readme-activity-graph.vercel.app/graph?username=po-nuvai&bg_color=E4DFD6&color=111111&title_color=C8102E&line=C8102E&point=111111&area=true&area_color=C8102E&radius=0&hide_border=false" />

</div>

<img width="100%" src="https://raw.githubusercontent.com/po-nuvai/po-nuvai/main/assets/divider.svg" alt="" />

## ■ 05 — CONTRIBUTION BLOCKS

<div align="center">

<img alt="3D contribution calendar" src="https://raw.githubusercontent.com/po-nuvai/po-nuvai/main/profile-3d-contrib/profile-gitblock.svg" />

<br/>

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="https://raw.githubusercontent.com/po-nuvai/po-nuvai/output/github-contribution-grid-snake-dark.svg" />
  <source media="(prefers-color-scheme: light)" srcset="https://raw.githubusercontent.com/po-nuvai/po-nuvai/output/github-contribution-grid-snake.svg" />
  <img alt="snake eating the contribution grid" src="https://raw.githubusercontent.com/po-nuvai/po-nuvai/output/github-contribution-grid-snake.svg" />
</picture>

</div>

<img width="100%" src="https://raw.githubusercontent.com/po-nuvai/po-nuvai/main/assets/divider.svg" alt="" />

## ■ 06 — CONTACT

<div align="center">

[![Website](https://img.shields.io/badge/NUVAI.DEV-C8102E?style=for-the-badge&logo=googlechrome&logoColor=white)](https://nuvai.dev)
[![GitHub](https://img.shields.io/badge/GITHUB-111111?style=for-the-badge&logo=github&logoColor=white)](https://github.com/po-nuvai)
[![LinkedIn](https://img.shields.io/badge/LINKEDIN-111111?style=for-the-badge&logo=linkedin&logoColor=white)](https://www.linkedin.com/in/pothihai-selvan-a57359257/)
[![Email](https://img.shields.io/badge/EMAIL-111111?style=for-the-badge&logo=gmail&logoColor=white)](mailto:po@nuvai.dev)

![Profile Views](https://komarev.com/ghpvc/?username=po-nuvai&style=for-the-badge&color=111111&label=VIEWS)

</div>

<img width="100%" src="https://raw.githubusercontent.com/po-nuvai/po-nuvai/main/assets/footer.svg" alt="end of file" />
