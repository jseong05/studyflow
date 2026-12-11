# StudyFlow — Liquid Glass Study Dashboard

**StudyFlow**는 별도의 백엔드 서버나 빌드 과정 없이 **단 하나의 독립된 HTML 파일**로 동작하는 올인원 학습 대시보드 웹 애플리케이션입니다. 밀리초(ms) 정밀 시계, 타임 피커 기반 시간표 및 개별 스톱워치, 타임어택 집중 타이머, 자정 리셋형 일일 퀘스트와 연속 스트릭 게이미피케이션을 리퀴드 글래스(Liquid Glass) UI 위에 구현했습니다.

---

## 주요 기능

| 영역 | 세부 기능 |
| :--- | :--- |
| **정밀 시계 & 유틸리티** | 머테리얼 스타일 아날로그 시계(스무스 스윕 초침 + `ms` 서브 다이얼), 디지털 시계(`HH:MM:SS.ms`), 하단 상시 날짜·시각 표시, 50개 학습 명언 타이핑 위젯 |
| **1. 시간표 보기** | 타임 피커 기반 일정 등록·수정(목표 시간 자동 계산), CRUD 확인 모달, 완료 체크(+50 EXP), 과목별 개별 스톱워치(`HH:MM:SS.ms`), XML 백업 저장 및 불러오기 |
| **2. 타임어택** | 10·20·30·50분 프리셋 및 직접 입력 카운트다운, 원형 SVG 진행 링, 조기 완주 및 시간 종료 시 자동 기록 저장(+40 EXP) |
| **3. 게임 화면** | 1분당 +10 EXP 누적 레벨 시스템, 5단계 진화형 픽셀 아트 캐릭터, 자정(00:00) 자동 리셋 일일 퀘스트 4종, 연속 학습 스트릭(`🔥 N일 연속`) |
| **테마 & PWA 지원** | `Dark / Light / Auto`(시스템 연동) 테마, Auto 선택 시 하단 테마 토글 자동 숨김, Fullscreen API 전체화면, 인라인 SVG 앱 아이콘 및 모바일 홈 화면 추가(PWA 메타) 지원 |

---

## 기술 스택 및 아키텍처

- **Core**: HTML5, CSS3 (내장 Glassmorphism & 반응형 레이아웃), Vanilla JavaScript (ES6+)
- **Zero-Build & 오프라인 친화**: 레이아웃 CSS와 SVG 아이콘을 모두 파일 내부에 직접 내장하여, 외부 CDN이 제한되는 로컬 파일(`content://`, `file://`)이나 오프라인 환경에서도 UI가 깨지지 않습니다. (폰트만 선택적으로 Google Fonts/Pretendard CDN을 참조하며 시스템 폰트 폴백을 포함합니다.)
- **Storage & Backup**: `localStorage`(`studyflow_mvp_v1`) 실시간 자동 저장 및 `Blob` / `DOMParser` 기반 XML 내보내기·가져오기
- **Audio**: Web Audio API 기반 내장 알림 효과음 합성 (외부 오디오 파일 불필요)

---

## GitHub Pages 웹 호스팅 배포 가이드

StudyFlow는 정적 단일 HTML 파일이므로 **GitHub Pages**를 통해 무료로 영구 웹 호스팅이 가능합니다.

### 1. 파일 준비 및 업로드
1. GitHub에서 저장소(예: `studyflow`)를 생성합니다.
2. 앱 파일을 저장소 루트 경로의 **`index.html`**로 둡니다.
3. `index.html`, `README.md`, `Readme.md`를 저장소 루트에 추가하고 Push합니다.

```bash
git init
git add index.html README.md Readme.md
git commit -m "feat: initial StudyFlow Liquid Glass dashboard"
git branch -M main
git remote add origin https://github.com/<YOUR_USERNAME>/studyflow.git
git push -u origin main
```

### 2. GitHub Pages 활성화
1. GitHub 저장소의 **Settings** → **Pages** 메뉴로 이동합니다.
2. **Build and deployment**의 Source를 `Deploy from a branch`로 선택합니다.
3. Branch를 `main` / `/ (root)`로 지정하고 **Save**를 클릭합니다.
4. 약 1~2분 후 `https://<YOUR_USERNAME>.github.io/studyflow/` 주소로 즉시 접속할 수 있습니다.

> **모바일/태블릿 PWA 활용 팁**: HTTPS로 호스팅된 GitHub Pages 주소를 Chrome(Android)이나 Safari(iPadOS/iOS)에서 연 뒤 **홈 화면에 추가**를 선택하면 주소창 없는 독립 앱처럼 사용할 수 있습니다.

---

## 데이터 저장 및 XML 백업 구조

모든 학습 데이터는 사용자의 브라우저 `localStorage`에 보관되며 서버로 전송되지 않습니다. 기기 간 이동이나 영구 백업을 위해 다음 구조의 XML 파일(`studyflow-backup-YYYY-MM-DD.xml`)을 지원합니다.

```xml
<?xml version="1.0" encoding="UTF-8"?>
<StudyFlowBackup exportedAt="2026-12-11T12:00:00.000Z">
  <gamification>
    <bonusExp>230</bonusExp>
    <claimedQuests>q-30m,q-ta1</claimedQuests>
    <streakCount>3</streakCount>
    <lastStreakDate>2026-12-11</lastStreakDate>
    <dailyDate>2026-12-11</dailyDate>
    <dailyStudyMs>2400000</dailyStudyMs>
    <dailyTtCompletedCount>1</dailyTtCompletedCount>
    <dailyTaCount>1</dailyTaCount>
  </gamification>
  <timetables>
    <item id="tt-sample-1">
      <timeRange>09:00 - 10:30</timeRange>
      <subjectCode>[CS101] 알고리즘 심화</subjectCode>
      <details>그래프 탐색(BFS/DFS) 및 최단 경로 문제 풀이</details>
      <targetMinutes>90</targetMinutes>
      <completed>false</completed>
      <rewarded>false</rewarded>
      <elapsedMs>1500000</elapsedMs>
    </item>
  </timetables>
  <timeAttackHistory>
    <record id="ta-1700000000000">
      <title>모의고사 1회차</title>
      <targetMinutes>20</targetMinutes>
      <actualMs>1140000</actualMs>
      <status>조기 완주</status>
      <completedAt>오후 12:15</completedAt>
    </record>
  </timeAttackHistory>
</StudyFlowBackup>
```

---

## 라이선스 (License)

이 프로젝트는 **MIT License**를 따릅니다. 상업적·비상업적 용도 모두 자유롭게 수정, 배포, 호스팅할 수 있으며, 원저작자 및 라이선스 고지만 유지하면 됩니다.

```text
MIT License

Copyright (c) 2026 MLM Team

Permission is hereby granted, free of charge, to any person obtaining a copy
of this software and associated documentation files (the "Software"), to deal
in the Software without restriction, including without limitation the rights
to use, copy, modify, merge, publish, distribute, sublicense, and/or sell
copies of the Software, and to permit persons to whom the Software is
furnished to do so, subject to the following conditions:

The above copyright notice and this permission notice shall be included in all
copies or substantial portions of the Software.

THE SOFTWARE IS PROVIDED "AS IS", WITHOUT WARRANTY OF ANY KIND, EXPRESS OR
IMPLIED, INCLUDING BUT NOT LIMITED TO THE WARRANTIES OF MERCHANTABILITY,
FITNESS FOR A PARTICULAR PURPOSE AND NONINFRINGEMENT. IN NO EVENT SHALL THE
AUTHORS OR COPYRIGHT HOLDERS BE LIABLE FOR ANY CLAIM, DAMAGES OR OTHER
LIABILITY, WHETHER IN AN ACTION OF CONTRACT, TORT OR OTHERWISE, ARISING FROM,
OUT OF OR IN CONNECTION WITH THE SOFTWARE OR THE USE OR OTHER DEALINGS IN THE
SOFTWARE.
```

---

## 제작 및 협업 (Credits)

- **Developed by**: **MLM Team**
- **Collaboration**: **Gemini × Hydrogen Collab**
