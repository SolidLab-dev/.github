<div align="center">

<a href="https://solidlab.dev">
  <img src="./assets/banner.svg" alt="SolidLab — Simpler Life with Solid Solutions." width="100%" />
</a>

<br />

[![Website](https://img.shields.io/badge/Website-solidlab.dev-0076DD?style=flat-square&logo=googlechrome&logoColor=white)](https://solidlab.dev)
[![Mirror](https://img.shields.io/badge/Portal-sldev.kr-18181B?style=flat-square)](https://sldev.kr)
[![Contact](https://img.shields.io/badge/Contact-contacts%40sldev.kr-18181B?style=flat-square&logo=gmail&logoColor=white)](mailto:contacts@sldev.kr)
[![Location](https://img.shields.io/badge/Location-South%20Korea-18181B?style=flat-square)](https://solidlab.dev)

</div>

<br />

> **"Commit Your Work."** *(Proverbs 16:3)*
>
> **SolidLab(솔리드랩)** 은 일상과 엔지니어링 현장의 반복되는 비효율을 개발자의 시선으로 포착해, 단단한 기반(Solid Rock) 위의 견고한 소프트웨어로 풀어내는 **독립 소프트웨어 엔지니어링 스튜디오**입니다.

---

## 01 · Engineering Philosophy

기술 자체를 과시하기보다, 실제로 동작하고 신뢰할 수 있는 결과물을 남기는 데 집중합니다.

| Principle | Description |
| :--- | :--- |
| **사용자 중심의 직관적 설계** | 복잡한 기능을 나열하기보다 사용자의 흐름에 맞춘 직관적인 인터페이스와 반응성을 추구합니다. |
| **프라이버시 & 로컬 우선** | 민감한 개인 데이터와 로컬 자원을 불필요한 서버 저장 없이 안전하게 다루는 아키텍처를 지향합니다. |
| **신뢰할 수 있는 아키텍처** | 화려한 겉모습보다 결함에 견고하고, 예외 상황에서도 안정적으로 자가 회복하는 소프트웨어를 만듭니다. |
| **본질에 집중한 도구** | 과시용 기술과 불필요한 레이어를 과감히 덜어내고, 일상과 업무의 실제 마찰을 제거하는 데 집중합니다. |

---

## 02 · Active Products

현재 SolidLab이 집중적으로 연구 및 구축 중인 핵심 소프트웨어 라인업입니다.

<table>
  <tr>
    <td width="50%" valign="top">
      <h3>Ark</h3>
      <p><sub><code>Core Project</code> · <code>dev.solidlab.ark</code> · AI Personal CFO</sub></p>
      <p>복식부기 용어를 몰라도 말·영수증·결제 캡처만 던지면 자동으로 정리하고 <strong>진짜 쓸 수 있는 돈(Safe-to-Spend)</strong>을 알려주는 AI 개인 CFO 가계부 앱입니다. Drift 로컬 원장과 Zero-Retention 멀티모달 프록시, 오프라인 폴백 파서를 결합했습니다.</p>
      <p><code>Flutter</code> <code>Drift</code> <code>Cloudflare Workers</code> <code>Gemini</code> <code>Adapty</code></p>
    </td>
    <td width="50%" valign="top">
      <h3>소찬 (Sochan)</h3>
      <p><sub><code>Mobile App</code> · <code>dev.solidlab.sochan</code> · <a href="https://sochan-solidlab.web.app">Web Docs</a></sub></p>
      <p>1인 가구를 위한 <strong>맞춤형 AI 식단 + 식사 가계부</strong> 앱입니다. <code>KkiniPig</code> 프로토타입을 Editorial Wellness UI와 날짜별 영구 보존 원장(Day Ledger) 구조로 전면 리부트하여 스토어 출시를 준비 중입니다.</p>
      <p><code>Flutter</code> <code>Riverpod</code> <code>Firebase</code> <code>Gemini</code> <code>Adapty</code></p>
    </td>
  </tr>
  <tr>
    <td width="50%" valign="top">
      <h3>KartDraft (카트드래프트)</h3>
      <p><sub><code>MVP</code> · <a href="https://kartdraft.com">kartdraft.com</a> · Match Analytics</sub></p>
      <p>Gemini 기반 스크린샷 OCR과 다자간 페어와이즈/팀전 ELO 레이팅 알고리즘을 결합한 카트라이더 클럽 내전 전적·랭킹 분석 플랫폼입니다.</p>
      <p><code>Next.js</code> <code>TypeScript</code> <code>Hono</code> <code>PostgreSQL</code> <code>Gemini</code></p>
    </td>
    <td width="50%" valign="top">
      <h3>SL-WinPE</h3>
      <p><sub><code>Internal Lab</code> · <code>v1.1.1</code> · Enterprise Provisioning</sub></p>
      <p>불변 Base WIM 런타임과 외부 PowerShell 비즈니스 로직을 분리해, 대량 PC 자동 프로비저닝·Win11 설치 UI 시뮬레이션·OTA 업데이트를 지원하는 커스텀 WinPE 프레임워크입니다.</p>
      <p><code>Windows ADK</code> <code>PowerShell</code> <code>DISM / FFU</code> <code>Git</code></p>
    </td>
  </tr>
</table>

---

## 03 · Open Source & Public Repositories

### SolidLab Organization

| Repository | Description | Stack | Links |
| :--- | :--- | :--- | :--- |
| **[`sldev.kr`](https://github.com/SolidLab-dev/sldev.kr)** | SolidLab 공식 스튜디오 웹사이트 (Notion DB 동적 프로젝트 연동) | `Next.js` `TypeScript` `Notion API` | [solidlab.dev](https://solidlab.dev) · [sldev.kr](https://sldev.kr) |
| **[`BOJ-extension`](https://github.com/SolidLab-dev/BOJ-extension)** | 백준 온라인 저지(BOJ) VS Code 확장 프로그램 이슈 트래커 *(누적 2,200+ 설치 · Archived)* | `TypeScript` `VS Code API` | [Marketplace](https://marketplace.visualstudio.com/items?itemName=dltkdgns00.BOJ-EX) · [Issues](https://github.com/SolidLab-dev/BOJ-extension/issues) |
| **[`BOJ-action`](https://github.com/SolidLab-dev/BOJ-action)** | VS Code BOJ-Extension 연계 자동화 GitHub Action | `Python` `GitHub Actions` | [Repo](https://github.com/SolidLab-dev/BOJ-action) |
| **[`ytmusic-sharer`](https://github.com/SolidLab-dev/ytmusic-sharer)** | YouTube Music 공유 시 고화질 앨범 아트와 메타데이터를 채워주는 리치 미리보기 생성기 | `Cloudflare Workers` `iOS Shortcuts` | [Live](https://ytmusic-sharer.vercel.app) |
| **[`SL-Driver`](https://github.com/SolidLab-dev/SL-Driver)** | Windows 환경 드라이버 및 초기 셋업 자동화 유틸리티 | `Python` `PowerShell` `CustomTkinter` | [Repo](https://github.com/SolidLab-dev/SL-Driver) |

### Founder's Homelab & Utility OSS ([`@dltkdgns00`](https://github.com/dltkdgns00))

| Repository | Description | Stack | Links |
| :--- | :--- | :--- | :--- |
| **[`sl-desk`](https://github.com/dltkdgns00/sl-desk)** | Galaxy S22 가로 거치 전용 홈랩 데스크 컨트롤러 PWA (모니터 전환 · Homebridge · WOL · AI 쿼터 · CalDAV) | `FastAPI` `React` `CalDAV` | [desk.sldev.kr](https://desk.sldev.kr) |
| **[`moonlight-ios`](https://github.com/dltkdgns00/moonlight-ios)** | **BB Moonlight** — Backbone Pro 및 물리 컨트롤러 최적화 가로 콘솔 런처 & 원격 잠금 해제 | `Objective-C` `Swift` `iOS` | [Repo](https://github.com/dltkdgns00/moonlight-ios) |
| **[`homebridge-smartthings`](https://github.com/dltkdgns00/homebridge-smartthings)** | **homebridge-smartthings-sl (`v1.6.1`)** — Samsung SmartThings ↔ Apple HomeKit 연동 플러그인 개선판 | `TypeScript` `Homebridge` | [Repo](https://github.com/dltkdgns00/homebridge-smartthings) |
| **[`Lunar_Calendar`](https://github.com/dltkdgns00/Lunar_Calendar)** | 음력 생일 양력 변환 및 동적 OG 카드 공유 웹 애플리케이션 | `Vanilla JS` `HTML/CSS` | [Live](http://sldev.kr/Lunar_Calendar/) |

---

## 04 · Engineering Archive

SolidLab이 구축하고 검증해 온 실험·공모전·산업용 하드웨어 제어 프로젝트 기록입니다.

<details>
<summary>아카이브 프로젝트 펼쳐보기</summary>

<br />

| Project | Description | Tech Stack | Status |
| :--- | :--- | :--- | :--- |
| **[ZeroGStudio](https://github.com/SolidLab-dev/ZeroG)** | 홈랩 하드웨어와 LLM 멀티 에이전트 워크플로우를 결합한 자율 실행 자동화 스튜디오 인프라 | `Python` `AutoGen` `Ollama` `Gemini` | Paused |
| **KkiniPig (끼니피그)** | Gemini API 기반 예산 맞춤형 식단 구성 웹 프로토타입 *(`소찬(Sochan)`으로 리부트)* | `Flutter Web` `Riverpod` `Gemini API` | Paused |
| **CodeLearn (BookMate)** | OpenAI 임베딩 기반 기술 문서 및 e-Book 인터랙티브 Q&A 플랫폼 *(교내 ChatGPT 챌린지 장려상)* | `Python` `Flask` `OpenAI Embeddings` | Completed |
| **Aily** | YOLOv5 비전 모델과 임베디드 제어를 결합한 자동 재활용 분리수거 키오스크 *(KES 2023 출품)* | `Flutter` `YOLOv5` `Arduino` `Python` | Completed |
| **Taehwan Proaster Control SW** | 산업용 커피 로스팅 머신 하드웨어 제어 및 WebSocket 기반 키오스크 웹 인터페이스 | `Raspberry Pi CM4` `Python` `Modbus/RS485` | Completed |
| **CPR Training Kiosk** | Jetpack Compose 기반 응급처치 교육 및 실습 판정 안드로이드 키오스크 | `Android` `Kotlin` `Jetpack Compose` | Completed |
| **Nugu (누구)** | 배리어프리 유니버설 디자인을 적용한 스마트 IoT 초인종 시스템 | `IoT Hardware` `Embedded System` | Completed |

</details>

---

## 05 · Tech Stack

<p>
  <img src="https://img.shields.io/badge/TypeScript-3178C6?style=flat-square&logo=typescript&logoColor=white" alt="TypeScript" />
  <img src="https://img.shields.io/badge/Next.js-09090B?style=flat-square&logo=nextdotjs&logoColor=white" alt="Next.js" />
  <img src="https://img.shields.io/badge/React-20232A?style=flat-square&logo=react&logoColor=61DAFB" alt="React" />
  <img src="https://img.shields.io/badge/Hono-E36002?style=flat-square&logo=hono&logoColor=white" alt="Hono" />
  <img src="https://img.shields.io/badge/Python-3776AB?style=flat-square&logo=python&logoColor=white" alt="Python" />
  <img src="https://img.shields.io/badge/FastAPI-009688?style=flat-square&logo=fastapi&logoColor=white" alt="FastAPI" />
  <img src="https://img.shields.io/badge/Flutter-02569B?style=flat-square&logo=flutter&logoColor=white" alt="Flutter" />
  <img src="https://img.shields.io/badge/Dart-0175C2?style=flat-square&logo=dart&logoColor=white" alt="Dart" />
  <img src="https://img.shields.io/badge/PowerShell-2671BE?style=flat-square" alt="PowerShell" />
  <img src="https://img.shields.io/badge/Cloudflare%20Workers-F38020?style=flat-square&logo=cloudflareworkers&logoColor=white" alt="Cloudflare Workers" />
  <img src="https://img.shields.io/badge/Firebase-DD2C00?style=flat-square&logo=firebase&logoColor=white" alt="Firebase" />
  <img src="https://img.shields.io/badge/Supabase-3ECF8E?style=flat-square&logo=supabase&logoColor=white" alt="Supabase" />
  <img src="https://img.shields.io/badge/PostgreSQL-4169E1?style=flat-square&logo=postgresql&logoColor=white" alt="PostgreSQL" />
  <img src="https://img.shields.io/badge/SQLite%20/%20Drift-003B57?style=flat-square&logo=sqlite&logoColor=white" alt="SQLite" />
  <img src="https://img.shields.io/badge/Gemini%20API-4285F4?style=flat-square&logo=googlegemini&logoColor=white" alt="Gemini API" />
  <img src="https://img.shields.io/badge/Ollama-18181B?style=flat-square&logo=ollama&logoColor=white" alt="Ollama" />
</p>

---

## Contact & Partnership

신규 소프트웨어 개발, AI 프로덕트 엔지니어링, 시스템·인프라 자동화 구축 및 기술 협업 문의를 환영합니다.

- **Official Website:** [https://solidlab.dev](https://solidlab.dev) *(Mirror: [https://sldev.kr](https://sldev.kr))*
- **Email:** [contacts@sldev.kr](mailto:contacts@sldev.kr)
- **GitHub:** [https://github.com/SolidLab-dev](https://github.com/SolidLab-dev)

<sub>© SolidLab (솔리드랩). Simpler Life with Solid Solutions.</sub>
