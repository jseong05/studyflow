StudyFlow — Liquid Glass Study Dashboard

<p align="center">
  <strong>몰입의 리듬을 설계하는 올인원 학습 대시보드</strong>
  <br>
  <sub>Make Every Minute Count.</sub>
</p><p align="center">
  <a href="https://jseong05.github.io/studyflow/">Live Demo</a> ·
  <a href="https://github.com/jseong05/studyflow">GitHub Repository</a>
</p>---

📖 About

StudyFlow는 시간표, 학습 시간 측정, 집중 타이머, 학습 통계 및 게이미피케이션을 통합한 웹 기반 학습 관리 애플리케이션입니다.

Liquid Glass 디자인을 기반으로 직관적인 인터페이스를 제공하며, 학습 계획부터 실행, 기록 및 성취 관리까지 하나의 공간에서 경험할 수 있도록 설계했습니다.

별도의 백엔드 서버 없이 브라우저의 로컬 저장소를 활용하며, 단일 HTML 애플리케이션 구조와 PWA 구성을 통해 데스크톱과 모바일 환경을 지원합니다.

✨ Features

1. Precision Clock & Utilities

- Analog Clock: 스무스 스윕 초침을 적용한 아날로그 시계
- Millisecond Sub-dial: 밀리초 단위 표시를 지원하는 서브 다이얼
- Digital Clock: 디지털 시계 및 날짜 표시
- Study Quotes: 50개의 학습 명언을 순환하는 타이핑 애니메이션
- Live Date & Time: 하단 고정 날짜 및 시간 표시

2. Timetable & Stopwatch

- 타임 피커 기반 학습 일정 등록 및 수정
- 일정 삭제 및 확인 모달
- 시작·종료 시간을 기반으로 목표 학습 시간 계산
- 과목별 개별 스톱워치
- 일정 완료 체크 및 보상 지급 (+50 EXP)
- 과목 등록 및 색상 관리
- XML 데이터 내보내기 및 가져오기
- 시간표별 학습 기록 관리

3. Time Attack

집중 학습을 위한 카운트다운 타이머입니다.

- 기본 프리셋: 10 / 20 / 30 / 50분
- 사용자 지정 시간 설정 (1~180분)
- SVG 기반 원형 진행 링
- 학습 과제 및 시간표 과목 연동
- 시작, 리셋 및 조기 완료 기능
- 타이머 종료 및 조기 완료 시 학습 기록 저장
- 완료 보상 지급 (+40 EXP)
- 타임어택 기록 목록 관리

4. Gamification

학습의 지속성과 성취감을 높이기 위한 게임화 시스템입니다.

EXP & Level

- 학습 시간에 따른 경험치 누적
- 경험치 기반 레벨 및 등급 시스템
- 5단계 진화형 픽셀 아트 캐릭터
- 누적 경험치 및 레벨 진행도 표시

Daily Quests

- 일일 퀘스트 4종
- 학습 시간 및 일정 완료 횟수 기반 목표
- 타임어택 완료 기반 목표
- 퀘스트별 경험치 보상
- 매일 자정(00:00) 기준 일일 진행 데이터 초기화

Study Streak

- 연속 학습 스트릭 시스템
- 일일 퀘스트 달성을 통한 스트릭 기록
- 연속 학습 일수 표시

Subject Statistics

- 과목별 누적 학습 시간 통계
- 과목별 학습 시간 비율 시각화
- 기존 시간표 기록과 등록 과목 통합 관리

5. Customization & Interface

- Dark / Light / Auto 테마
- 시스템 색상 테마 자동 감지
- 테마 변경에 따른 UI 색상 동기화
- Auto 모드에서 빠른 테마 전환 버튼 자동 숨김
- Fullscreen API 기반 전체화면 지원
- 인라인 SVG 아이콘
- Liquid Glass 및 Glassmorphism 디자인
- 데스크톱·태블릿·모바일 반응형 레이아웃
- 모바일 Safe Area 대응

6. PWA Support

웹 애플리케이션을 독립적인 앱 환경에서도 사용할 수 있도록 PWA 구성을 적용했습니다.

- "manifest.json" 기반 앱 정보 및 표시 설정
- Standalone 디스플레이 모드
- SVG 기반 앱 아이콘
- Android 및 iOS 홈 화면 추가를 위한 메타데이터
- "sw.js" 서비스 워커 기반 리소스 캐싱
- 캐시 버전 관리 및 업데이트
- 네트워크 요청 실패 시 캐시 리소스 활용

---

🛠 Tech Stack

Technology| Purpose
HTML5| 애플리케이션 구조
CSS3| Liquid Glass UI 및 반응형 디자인
Vanilla JavaScript (ES6+)| 핵심 기능 및 상태 관리
SVG| 시계, 아이콘, 진행률 시각화
localStorage| 사용자 데이터 저장
Blob API| XML 백업 파일 생성
DOMParser| XML 데이터 파싱
Web Audio API| 알림 효과음 생성
Service Worker API| PWA 리소스 캐싱
Cache API| 정적 리소스 캐시 관리
Fullscreen API| 전체화면 기능

🏗 Architecture

Zero-Build & Client-Side Architecture

StudyFlow는 별도의 프레임워크나 번들러에 의존하지 않는 브라우저 중심 구조를 채택했습니다.

- HTML, CSS, JavaScript 기반의 클라이언트 애플리케이션
- 별도의 백엔드 서버 및 데이터베이스 불필요
- 브라우저 "localStorage"를 통한 데이터 관리
- XML 기반 데이터 백업 및 복원
- PWA 지원을 위한 별도 Manifest 및 Service Worker 구성

Project Structure

StudyFlow/
│
├── index.html       # 메인 애플리케이션
├── manifest.json    # PWA 앱 설정 및 메타데이터
├── sw.js            # Service Worker 및 캐시 관리
├── README.md        # 프로젝트 문서
└── LICENSE          # MIT License

---

💾 Data Management

StudyFlow는 기본적으로 사용자의 브라우저 내부에 학습 데이터를 저장합니다.

Storage

- Storage API: "localStorage"
- Storage Key: "studyflow_mvp_v1"
- JSON 기반 상태 데이터 관리
- 데이터 변경 시 자동 저장

Backup & Restore

XML 형식의 데이터 내보내기 및 가져오기를 지원합니다.

백업 파일명:

"studyflow-backup-YYYY-MM-DD.xml"

주요 백업 데이터:

Category| Stored Data
Gamification| EXP, 퀘스트 달성 상태, 스트릭
Subjects| 과목명 및 색상
Timetables| 일정, 과목, 목표 시간, 완료 상태, 스톱워치 기록
Time Attack| 과제명, 목표 시간, 실제 측정 시간, 완료 상태

«Data Privacy: 학습 데이터는 브라우저 로컬 저장소에 보관되며, 별도의 백엔드 서버로 전송하지 않습니다. 기기 간 자동 동기화는 지원하지 않습니다.»

---

📜 License

This project is licensed under the MIT License.

Copyright (c) 2026 MLM Team

상업적·비상업적 사용, 수정 및 재배포를 허용합니다. 단, 저작권 및 라이선스 고지를 유지해야 합니다.

---

🤝 Credits & Development

Developed by MLM Team

AI-Assisted Development

StudyFlow는 바이브 코딩(Vibe Coding) 방식으로 개발되었습니다.

AI 도구를 개발 과정의 협업 파트너로 활용하여 아이디어를 구체화하고, 실제 동작하는 애플리케이션으로 구현했습니다.

Role| Contribution
Project Direction| 프로젝트 기획 및 기능 방향 설정
UI/UX Design| 인터페이스 및 사용자 경험 설계
AI Collaboration| Gemini × Hydrogen
Development| AI 보조 코드 구현 및 기능 통합
Testing & Refinement| 실행 테스트, 오류 수정 및 개선

AI를 활용하는 것에 그치지 않고, 프로젝트의 방향을 설정하고 결과물을 검토하며 지속적으로 개선하는 과정을 중요하게 생각했습니다.

---

<p align="center">
  <strong>StudyFlow</strong>
  <br>
  <sub>Make Every Minute Count.</sub>
  <br><br>
  © 2026 MLM Team
</p>
