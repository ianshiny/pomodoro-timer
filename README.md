<div align="center">

# 🍅 Study Pomodoro

### 오로라 속에서 몰입하는 공부 타이머 & 집중 로그

<br>

<a href="https://pomodoro-timer-nine-kappa.vercel.app"><img src="https://img.shields.io/badge/▶_지금_바로_집중하기-pomodoro--timer--nine--kappa.vercel.app-000000?style=for-the-badge&logo=vercel&logoColor=white" alt="Vercel에서 바로 써보기"></a>

<br><br>

<img src="https://img.shields.io/badge/HTML5-E34F26?style=for-the-badge&logo=html5&logoColor=white" alt="HTML5">
<img src="https://img.shields.io/badge/CSS3-1572B6?style=for-the-badge&logo=css3&logoColor=white" alt="CSS3">
<img src="https://img.shields.io/badge/Vanilla_JS-F7DF1E?style=for-the-badge&logo=javascript&logoColor=black" alt="JavaScript">
<img src="https://img.shields.io/badge/Web_Audio_API-8B5CF6?style=for-the-badge&logo=audiomack&logoColor=white" alt="Web Audio API">
<br>
<img src="https://img.shields.io/badge/dependencies-0-8b5cf6?style=flat-square" alt="의존성 0">
<img src="https://img.shields.io/badge/single_file-index.html-ec4899?style=flat-square" alt="단일 파일">
<img src="https://img.shields.io/badge/theme-dark_%7C_light-1f2333?style=flat-square" alt="다크/라이트">
<img src="https://img.shields.io/badge/export-CSV-15803d?style=flat-square" alt="CSV 내보내기">
<img src="https://img.shields.io/badge/mobile-responsive-0ea5e9?style=flat-square" alt="반응형">

<br><br>

**설정은 1초, 몰입은 25분.**<br>
과목을 고르고, 목표를 한 줄 적고, <kbd>Space</kbd>를 누르세요. 나머지는 타이머가 기억합니다.

<br>

[✨ 기능](#-주요-기능) · [🚀 시작하기](#-시작하기) · [⌨️ 단축키](#️-단축키) · [🔁 사이클](#-포모도로-사이클) · [⚙️ 설정](#️-설정) · [🛠️ 기술](#️-기술-하이라이트)

<br>

<img src="docs/main.png" alt="Study Pomodoro 메인 화면: 집중 중" width="900">

</div>

<br>

## 📸 미리보기

<table>
  <tr>
    <td align="center" width="50%">
      <img src="docs/summary.png" alt="오늘의 집중 요약과 로그"><br>
      <sub><b>📊 오늘의 집중 요약 & 로그</b>: 과목별 순공시간까지 한눈에</sub>
    </td>
    <td align="center" width="50%">
      <img src="docs/light.png" alt="라이트 모드 · 짧은 휴식"><br>
      <sub><b>☀️ 라이트 모드</b>: 모드마다 바뀌는 오로라 색감</sub>
    </td>
  </tr>
</table>

<div align="center">
  <img src="docs/mobile.png" alt="모바일 화면" width="300"><br>
  <sub><b>📱 모바일</b>: 폰을 세워두고 공부할 때도 그대로</sub>
</div>

<br>

## ✨ 주요 기능

<table>
  <tr>
    <td width="50%" valign="top">
      <h3>⏱️ 4가지 타이머 모드</h3>
      <b>집중 · 짧은 휴식 · 긴 휴식</b>의 정석 포모도로에<br>
      시간 제한 없이 재는 <b>카운트업</b>까지. 원형 링이 남은 시간을 보여줍니다.
    </td>
    <td width="50%" valign="top">
      <h3>📚 과목 칩 & 목표 메모</h3>
      국어 · 영어 · 수학 · 전공/기타 기본 제공, 자유롭게 추가·삭제.<br>
      “지금 무엇을 할지” 60자 목표를 적고 시작하세요.
    </td>
  </tr>
  <tr>
    <td width="50%" valign="top">
      <h3>📊 오늘의 집중 요약</h3>
      <b>완료 횟수 · 총 순공시간 · 연속 달성일</b> KPI와<br>
      일일 목표 진행 막대, 과목별 공부 시간 막대 그래프.
    </td>
    <td width="50%" valign="top">
      <h3>📝 집중 로그 & CSV</h3>
      세션마다 과목 · 메모 · 시각이 자동 기록됩니다.<br>
      <b>오늘 / 전체</b>로 골라 보고, 엑셀에서 바로 열리는 CSV로 저장.
    </td>
  </tr>
  <tr>
    <td width="50%" valign="top">
      <h3>🔔 알림음 & 데스크톱 알림</h3>
      Web Audio로 직접 합성한 <b>맑은 차임 · 학교 종 · 디지털 비프</b>.<br>
      다른 탭에 있어도 데스크톱 알림으로 알려줍니다.
    </td>
    <td width="50%" valign="top">
      <h3>🌌 몰입형 화면</h3>
      움직이는 오로라 배경, <b>다크 / 라이트</b> 테마, 전체화면 모드.<br>
      브라우저 탭 제목에도 남은 시간이 실시간으로 표시됩니다.
    </td>
  </tr>
</table>

<details>
<summary><b>🔍 세부 기능 전체 보기</b></summary>
<br>

| 영역 | 기능 |
|---|---|
| **타이머** | 시작 / 일시정지 · 종료 · 초기화 · 다음 단계로 건너뛰기 · 사이클 점 표시 `1 / 4 세션 · 긴 휴식까지 4회 남음` |
| **세션 종료** | 중간에 멈출 때 **기록 저장 후 종료 / 저장 안 하고 종료 / 계속 공부하기** 중 선택 |
| **과목** | 기본 4과목 · 과목 추가 · 과목 삭제 · 선택한 과목이 로그에 자동 태그 |
| **요약** | 일일 목표(1~24회, 기본 8회) · 완료 횟수 · 순공시간 · 연속 달성일 · 목표 진행률 · 과목별 시간 |
| **로그** | 오늘 / 전체 필터 · 개별 기록 삭제 · 오늘 기록 비우기 · CSV 내보내기 |
| **설정** | 시간 프리셋 3종 · 집중 1~120분 · 휴식 1~60분 · 긴 휴식 주기 2~8세션 · 알림음 3종 + 볼륨 + 미리 듣기 · 자동 진행 · 기본값 복원 |
| **화면** | 다크 / 라이트 · 모드별 색 테마 · 전체화면 · 음소거 · 탭 제목 타이머 · 반응형 |
| **접근성** | 스크린리더용 실시간 상태 안내(`aria-live`) · 탭/라디오 역할 지정 · `prefers-reduced-motion` 대응 |

</details>

<br>

## 🚀 시작하기

**🌐 웹에서 바로:** https://pomodoro-timer-nine-kappa.vercel.app

**💻 내 컴퓨터에서:**

```bash
git clone https://github.com/ianshiny/pomodoro-timer.git
start pomodoro-timer/index.html      # Windows
open  pomodoro-timer/index.html      # macOS
```

> [!TIP]
> 처음이라면 상단의 **🔔 알림 켜기**를 눌러 데스크톱 알림을 허용하세요. 다른 창에서 공부하다가도 휴식 시간을 놓치지 않아요.

> [!IMPORTANT]
> 기록은 **지금 쓰는 브라우저 안에만** 저장됩니다. 오래 쌓인 기록은 가끔 **CSV 저장**으로 백업해 두세요.

<br>

## ⌨️ 단축키

<div align="center">

| 키 | 동작 |
|:---:|---|
| <kbd>Space</kbd> | ▶️ 시작 / ⏸️ 일시정지 |
| <kbd>R</kbd> | 🔄 타이머 초기화 |
| <kbd>Esc</kbd> | ✖️ 열린 창 닫기 |

</div>

<br>

## 🔁 포모도로 사이클

```mermaid
flowchart LR
    A([📚 과목 선택<br/>+ 목표 메모]) --> B[🎯 집중<br/>25분]
    B --> C{긴 휴식<br/>차례인가?}
    C -- 아니오 --> D[☕ 짧은 휴식<br/>5분]
    C -- 4세션마다 --> E[🌙 긴 휴식<br/>15분]
    D --> B
    E --> B
    B -. 완료될 때마다 .-> F[(📝 집중 로그<br/>자동 기록)]
    F --> G([📊 오늘의 요약<br/>🔥 연속 달성일])

    style A fill:#f3e8ff,stroke:#8b5cf6,color:#1f2333
    style B fill:#8b5cf6,stroke:#8b5cf6,color:#fff
    style D fill:#ccfbf1,stroke:#0d9488,color:#134e4a
    style E fill:#dbeafe,stroke:#2563eb,color:#1e3a8a
    style F fill:#fdf2f8,stroke:#ec4899,color:#1f2333
    style G fill:#fef3c7,stroke:#f59e0b,color:#1f2333
```

<sub>※ 시간과 긴 휴식 주기는 설정에서 바꿀 수 있어요. <b>자동 진행</b>을 켜면 다음 단계가 알아서 시작됩니다.</sub>

<br>

## ⚙️ 설정

<table>
  <tr>
    <th>프리셋</th><th>🎯 집중</th><th>☕ 짧은 휴식</th><th>🌙 긴 휴식</th><th>추천</th>
  </tr>
  <tr>
    <td><b>🍅 표준</b></td><td align="center">25분</td><td align="center">5분</td><td align="center">15분</td><td>처음 시작할 때, 가벼운 과제</td>
  </tr>
  <tr>
    <td><b>🧠 딥워크</b></td><td align="center">50분</td><td align="center">10분</td><td align="center">20분</td><td>코딩, 논문, 긴 호흡이 필요한 공부</td>
  </tr>
  <tr>
    <td><b>📝 수능 교시</b></td><td align="center">45분</td><td align="center">15분</td><td align="center">25분</td><td>실전 시험 리듬에 몸 맞추기</td>
  </tr>
</table>

| 알림음 | 느낌 |
|---|---|
| 🎐 **맑은 차임** (기본) | 도 · 미 · 솔 · 도, 위로 올라가는 맑은 네 음 |
| 🔔 **부드러운 학교 종** | 미 · 도 · 레 · 솔, 쉬는 시간이 왔다는 익숙한 그 멜로디 |
| 📟 **심플 디지털 비프** | 삐 · 삐 · 삐, 짧고 분명한 전자음 세 번 |

<br>

## 🛠️ 기술 하이라이트

<details>
<summary><b>⏱️ 탭을 내려도 1초도 밀리지 않는 타이머</b></summary>
<br>

브라우저는 백그라운드 탭의 `setInterval`을 느리게 돌립니다. 그래서 1초씩 빼는 방식은 시간이 밀려요.<br>
이 앱은 **종료 시각을 저장해두고 매번 `종료 시각 - 지금`으로 다시 계산**합니다.

```js
// 남은 시간 = 목표 종료 시각 - 현재 시각
const rem = Math.max(0, timer.targetEndAt - Date.now());
```

진행 중인 세션은 `localStorage`에도 저장돼서, **새로고침하거나 창을 닫았다 열어도 이어서** 흘러갑니다. 닫혀 있는 사이에 끝난 세션은 다시 열 때 완료로 처리돼요.

</details>

<details>
<summary><b>🎵 음원 파일 없이 만드는 알림음</b></summary>
<br>

알림음은 mp3 같은 파일이 아니라 **Web Audio API의 오실레이터로 그 자리에서 합성**합니다.<br>
덕분에 `index.html` 하나만으로 소리까지 동작하고, 볼륨과 음색을 자유롭게 바꿀 수 있어요.

</details>

<details>
<summary><b>🔥 연속 달성일 계산</b></summary>
<br>

하루 완료 횟수가 **일일 목표 이상**인 날이 며칠 연속인지 셉니다.<br>
오늘 아직 목표를 못 채웠다면 **어제부터** 거슬러 세기 때문에, 아침에 앱을 열자마자 기록이 0으로 끊기지 않아요.

</details>

<details>
<summary><b>📊 엑셀에서 한글이 깨지지 않는 CSV</b></summary>
<br>

파일 맨 앞에 UTF-8 BOM(`﻿`)을 붙여서 엑셀로 바로 열어도 한글이 정상으로 보입니다.

| 날짜 | 시작시각 | 종료시각 | 모드 | 완료여부 | 집중시간(분) | 과목 | 목표메모 |
|---|---|---|---|---|---|---|---|
| 2026-12-08 | 11:10 | 11:35 | 집중 | 완료 | 25 | 수학 | 미적분 기출 15문항 |

</details>

<details>
<summary><b>🗄️ 저장 구조</b></summary>
<br>

| `localStorage` 키 | 내용 |
|---|---|
| `ax_study_pomo_v1_logs` | 집중 로그 목록 |
| `ax_study_pomo_v1_subjects` | 과목 목록과 선택한 과목 |
| `ax_study_pomo_v1_settings` | 시간 · 알림음 · 자동 진행 · 일일 목표 · 테마 |
| `ax_study_pomo_v1_active` | 진행 중인 세션 (새로고침 복원용) |

저장소를 쓸 수 없는 환경(사생활 보호 모드 등)에서도 오류 없이 동작하도록 읽기·쓰기를 모두 안전하게 감쌌습니다.

</details>

<br>

<div align="center">

| 📄 파일 | 🧩 라이브러리 | 🎵 음원 파일 | 🌐 서버 |
|:---:|:---:|:---:|:---:|
| **1개** | **0개** | **0개** | **필요 없음** |

</div>

<br>

## 📁 프로젝트 구조

```
pomodoro-timer/
├── 📄 index.html      # 앱 전체 (HTML + CSS + JS)
├── 📖 README.md
└── 🖼️ docs/           # README 스크린샷
    ├── main.png
    ├── summary.png
    ├── light.png
    └── mobile.png
```

<br>

<div align="center">

---

<sub>Made with 🍅 and ☕ · 오늘도 한 세션만 더.</sub>

</div>
