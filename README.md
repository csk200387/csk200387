# 차성겸 · csk200387

**데이터를 신호로, 신호를 도구로.**

AI·빅데이터공학을 전공하며 일상에서 쓸 수 있는 AI 도구와 웹 서비스를 만듭니다. AI 에이전트의 화면 조작 비용을 줄이고, 음성 파일을 외부 서버로 보내지 않고 텍스트로 바꾸는 방법을 실험합니다.

[포트폴리오](https://csk200387.github.io/csk-portfolio/) · [학습 노트](https://csk200387.github.io/)

## 대표 프로젝트

### [ComputerUseOptimizer](https://github.com/csk200387/ComputerUseOptimizer) — AI 에이전트의 화면 조작 비용 줄이기

단계마다 스크린샷을 보내는 대신 macOS 접근성 트리를 읽고, 이전 단계에서 바뀐 내용만 전달합니다. 데스크톱 작업 12개를 두 방식으로 각각 3회씩 실행한 벤치마크에서 스크린샷 방식 대비 **API 비용을 43.9% 줄였습니다** (`$3.48 → $1.95`).

[![같은 계산기 작업을 스크린샷 방식과 접근성 트리 방식으로 수행하는 비교 GIF](https://raw.githubusercontent.com/csk200387/ComputerUseOptimizer/main/docs/images/compare_motion.gif)](https://github.com/csk200387/ComputerUseOptimizer)

### [AnniCal · 기념일 도감](https://www.annical.me/) — 세계 기념일 큐레이션

세계 각지의 다양한 기념일을 한곳에서 찾아볼 수 있는 웹 서비스를 만들고 운영합니다. 기념일 데이터는 조사 범위를 나눠 여러 서브에이전트를 병렬로 실행하고, 각 에이전트가 검색 API로 자료를 찾도록 해 짧은 기간에 수집했습니다.

### [LocalSTT](https://github.com/csk200387/LocalSTT) — 로컬 한국어 음성 인식

네이버 클로바노트의 음성 변환 시간 한도를 계기로, 내 PC에서 직접 실행하는 음성 인식 웹 도구를 만들었습니다. Whisper large-v3-turbo와 Qwen3-ASR을 로컬에서 실행해 음성을 텍스트로 바꾸고, 외부 서버로 전송하지 않고 화자도 구분합니다.

같은 한국어 대학 강의 음성을 두 로컬 모델과 클로바노트로 변환한 뒤, 기준 전사와 대조해 글자 오류율(CER)과 단어 오류율(WER)을 비교했습니다. 외래어를 한글로 표기한 평가에서 **Qwen3-ASR의 글자 오류율은 5.60%, 클로바노트는 4.20%**였습니다.

## 기술 스택

**언어**  
![Python](https://img.shields.io/badge/Python-3776AB?style=flat-square&logo=python&logoColor=white)
![JavaScript](https://img.shields.io/badge/JavaScript-F7DF1E?style=flat-square&logo=javascript&logoColor=black)
![TypeScript](https://img.shields.io/badge/TypeScript-3178C6?style=flat-square&logo=typescript&logoColor=white)
![SQL](https://img.shields.io/badge/SQL-475569?style=flat-square)

**데이터 분석 · 머신러닝**  
![pandas](https://img.shields.io/badge/pandas-150458?style=flat-square&logo=pandas&logoColor=white)
![NumPy](https://img.shields.io/badge/NumPy-013243?style=flat-square&logo=numpy&logoColor=white)
![scikit-learn](https://img.shields.io/badge/scikit--learn-F7931E?style=flat-square&logo=scikitlearn&logoColor=black)

**AI 에이전트 · 음성 인식**  
[![Hermes Agent](https://img.shields.io/badge/Hermes_Agent-5B3CC4?style=flat-square)](https://github.com/NousResearch/hermes-agent)
![Claude Code](https://img.shields.io/badge/Claude_Code-D97757?style=flat-square&logo=claudecode&logoColor=white)
![Whisper](https://img.shields.io/badge/Whisper-412991?style=flat-square)
![Qwen3-ASR](https://img.shields.io/badge/Qwen3--ASR-615CED?style=flat-square)

**웹**  
![HTML](https://img.shields.io/badge/HTML-E34F26?style=flat-square&logo=html5&logoColor=white)
![CSS](https://img.shields.io/badge/CSS-663399?style=flat-square&logo=css&logoColor=white)
![Node.js](https://img.shields.io/badge/Node.js-339933?style=flat-square&logo=nodedotjs&logoColor=white)

**버전 관리 · 배포**  
![Git](https://img.shields.io/badge/Git-F05032?style=flat-square&logo=git&logoColor=white)
![GitHub Actions](https://img.shields.io/badge/GitHub_Actions-2088FF?style=flat-square&logo=githubactions&logoColor=white)
![Vercel](https://img.shields.io/badge/Vercel-000000?style=flat-square&logo=vercel&logoColor=white)

**운영체제 · 터미널**  
![Linux](https://img.shields.io/badge/Linux-FCC624?style=flat-square&logo=linux&logoColor=black)
![macOS](https://img.shields.io/badge/macOS-000000?style=flat-square&logo=macos&logoColor=white)
[![Windows](https://img.shields.io/badge/Windows-0078D4?style=flat-square)](https://www.microsoft.com/windows/)
![iTerm2](https://img.shields.io/badge/iTerm2-202124?style=flat-square&logo=iterm2&logoColor=white)

**기록 · 협업**  
![Obsidian](https://img.shields.io/badge/Obsidian-7C3AED?style=flat-square&logo=obsidian&logoColor=white)
![Slack](https://img.shields.io/badge/Slack-4A154B?style=flat-square)

## 알고리즘 풀이

[![Solved.ac 프로필](https://mazassumnida.wtf/api/v2/generate_badge?boj=csk200387)](https://solved.ac/csk200387/)
