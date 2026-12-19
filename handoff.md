# handoff.md — 인수인계서

> 도구를 넘길 때마다 **맨 위 "현재 상태"를 덮어쓰고**, 이전 내용은 아래 "작업 기록"에 한 줄로 요약해 쌓는다.
> 이 파일을 갱신하기 전에는 다른 도구로 넘기지 않는다.

---

## 현재 상태 (최신 턴)

- **날짜:** 2026-12-19
- **작업한 도구:** 안티그래비티
- **다음 차례:** 사용자 (Firebase 콘솔 1회 설정 및 실전 테스트) / 이후 P3 상의
- **git commit:** 푸시 직전 (다음 커밋에서 해시 기록)

### 방금 완료한 작업
- **2차 단계(P2 기능 4종) 구현 완료 (S-01 보안 구조 유지):**
  - **F-10 투표 바꾸기·기권:** 투표 완료 후 `🔄 투표 바꾸기`로 수정 가능, `🙋 기권하기`(`target: 'abstain'`), 교사/관전 화면에 기권 수 별도 표시 및 진행률 포함
  - **F-11 동점 재투표:** `teacher.html` 10초 자동 랜덤 카운트다운 제거 → `🎲 랜덤 탈락` / `🔁 동점자 재투표` 버튼 제공, 학생 화면 `candidates` 필터링 및 재투표 표시, 재투표에서도 동점이면 랜덤 탈락
  - **F-12 게임 기록 DB 저장·회고:** `database.rules.json`에 관리자 전용 `privateHistory` 추가, 게임 중에는 `game/history`에 요약만 공개(늦게 접속한 학생도 관전 기록 조회), 승리 확정 시 `votes`를 `game/history/{key}/votes`로 일괄 공개해 승리 화면에서 펼쳐 보기
  - **F-14 추리 메모:** 살아있는 학생이 낮 투표 화면에서 친구 버튼 꾹 누르기(450ms)로 `🤔 의심` / `👍 믿음` / `지우기` 표시(`localStorage` `mafiaMemo`, 초기화·로그아웃 시 비움, 투표 완료 후에도 수정 가능)
- **이전 완료 (1차 단계):** S-01 Firebase 보안 구조 + P1(F-06·F-07·F-08·F-09·F-13)
- **검증 결과:** `verify_p2.mjs` 자동 검증 11/11 통과 (규칙 13개 노드·`privateHistory` 관리자 전용, JS 구문, 정적 보안·기능 체크, `computeDayTally`·`getSortedHistory`·P1 회귀 테스트). *미확인:* 실제 브라우저 E2E 테스트는 Chrome 원격 디버깅 비활성화로 미실행

### 변경된 파일
| 파일 | 변경 내용 |
|---|---|
| mafia-game/database.rules.json | 관리자 전용 `privateHistory` 노드 보안 규칙 추가 |
| mafia-game/teacher.html | F-10 기권 집계, F-11 동점 재투표(자동 랜덤 제거), F-12 `game/history`·`privateHistory` 기록 및 승리 시 투표 상세 공개 |
| mafia-game/index.html | F-10 투표 바꾸기·기권, F-11 동점자 재투표 화면, F-12 DB 기반 관전 기록·승리 화면 회고, F-14 롱프레스 추리 메모 |
| mafia-game/design.md | F-10·F-11·F-12·F-14 상태 `완료` 및 DB 구조(`privateHistory`, `game/history`, `candidates`, `abstainCount`, `mafiaMemo`) 반영 |
| mafia-game/handoff.md | 현재 상태·변경 파일·작업 기록 갱신 |

### 다음 할 일
1. **Firebase 콘솔 1회 설정 (사용자):**
   - Authentication → Sign-in method에서 **익명(Anonymous)**과 **이메일/비밀번호(Email/Password)** 활성화
   - Authentication → Users에서 교사용 이메일 계정 1개 추가(UID 확인)
   - Realtime Database → 데이터에 `admins/{교사UID}: true` 등록
   - Realtime Database → 규칙(Rules)에 `database.rules.json` 최신 내용 붙여 넣어 게시
2. 교사 계정으로 `teacher.html` 로그인(기존 `students` 명단 자동 마이그레이션) 후 학생 2~3대와 한 판 전체 테스트 (P1·P2 기능 확인)
3. F-15~F-17(P3) 진행 여부는 사용자와 먼저 상의

### 주의할 점 / 알려진 버그
- `database.rules.json`에는 `privateHistory` 규칙이 추가되었으므로 콘솔 게시 시 최신 파일을 그대로 붙여 넣어야 합니다.
- `game/history/{key}/votes`는 게임 종료(`win`) 전까지 `privateHistory`에만 저장되므로 게임 중에는 학생이 절대 열람할 수 없습니다.
- GitHub 저장소 이름은 `mifia-game`(오타)이고 로컬 폴더 이름만 `mafia-game`입니다.
- 실제 Chrome 브라우저 E2E 테스트는 `chrome://inspect/#remote-debugging` 미활성화로 미실행 상태입니다.

### 다음 도구에게 묻고 싶은 것 (선택)
-

---

## 작업 기록
최신이 위로 오게 한 줄씩 쌓는다.

- 2026-12-19 · 안티그래비티 · P2(F-10·F-11·F-12·F-14) 구현 및 privateHistory 보안 규칙 추가, 검증 후 origin/main 푸시 예정
- 2026-12-19 · 안티그래비티 · S-01 Firebase 보안 구조(database.rules.json·Auth·공개/비공개 분리) + P1(F-06·F-07·F-08·F-09·F-13) 구현 및 자동 검증(13/13) 완료
- 2026-12-19 · 클로드 · 문서를 바이브코딩 루트에서 mafia-game 폴더 안으로 옮김 (루트는 빈 양식으로 복원)
- 2026-12-19 · 클로드 · F-13을 진동 → 마피아 작전 회의로 교체
- 2026-12-19 · 클로드 · 추가 기능 F-06~F-17, 보안 이슈 S-01 기획 (design.md 4장)
- 2026-12-19 · 클로드 · 학생 화면 디자인 개편 + 탈락자 관전 모드 추가
- 2026-12-19 · 클로드 · mifia-game 저장소를 mafia-game 폴더로 clone

- YYYY-MM-DD · 클로드 · 프로젝트 기본 파일 세팅 (design.md, handoff.md, CLAUDE.md, GEMINI.md)
