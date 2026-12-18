# 설계 요약 · SI 공수(M/M)·WBS 일정 산정기 (PRJ-0469)

- 한 줄: 작업 목록과 난이도·투입 인원을 넣으면 공수(M/M)·기간과 간단한 간트 일정표를 만들어 주는 SI 견적 보조 도구
- 사용자: PM·PL, 프리랜서 개발자, 영업·제안 담당
- 화면 흐름: 프로젝트 → WBS → 기준표 → 결과·간트
- 범위 밖: 인원별 상세 배정·자원 평준화, 실적 공수 추적, 단가·금액 계산(견적 금액은 1차 범위 밖)
- 강조색: `#0F7B6C` (나머지는 회색 계열)

## 핵심 모듈
- `effortOf(task, rule)` → 공수(일) (난이도 기준 × 수량 × (1+단계 가산율))
- `summarize(wbs, rule)` → {totalDays, mm, byPhase[]} (M/M = 총 공수 ÷ 월 기준일)
- `businessDays(start, n, holidays)` → 종료일 (주말·공휴일 건너뜀)
- `schedule(wbs, people, cfg)` → 단계·작업별 시작·종료일 (단계 순차, 단계 안 작업은 인원만큼 병행)
- `toCsv(wbs)` → CSV 문자열 (UTF-8 BOM)

## 데이터
- **Project**: id, name, startDate, people, workDaysPerWeek, holidays[], bufferPct, ruleId
- **Task**: id, phase, name, level(상|중|하), qty, overrideDays?
- **Rule**: id, name, daysByLevel{상,중,하}, phaseExtraPct{}, daysPerMM

## 위험
- 기준 공수가 현실과 다름 → 기준표를 사용자가 고치게 하고, 예시 값임을 표시
- 공휴일 데이터 의존 → 공휴일은 사용자가 날짜로 입력(외부 API 없음), 대체공휴일 안내
- 결과를 확정 견적으로 오해 → 화면·내보내기에 '초안' 표시

작성: 2026-12-18, 이미지 없이 문서·HTML만 포함.
