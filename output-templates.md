# 산출물 템플릿 — 최종 리포트 포맷

## Overview

Phase 7에서 이 템플릿에 맞춰 최종 리포트를 생성합니다.
Phase 2~6의 모든 결과를 종합하여 아래 6개 섹션을 생성합니다.

---

## 리포트 구조

```
# SOMA PRD/Architecture Review Report
## 리뷰 메타 정보
## 1. Executive Summary
## 2. Top 10 Issues
## 3. Traceability Matrix
## 4. Risk Register
## 5. Action Items
## 6. Open Questions
## 부록: 상세 발견사항
```

---

## 섹션별 템플릿

### 리뷰 메타 정보

```markdown
---
**리뷰 대상**: [PRD/아키텍처 문서명]
**리뷰 일시**: [날짜]
**리뷰 방법**: SOMA (Self-Orchestrating Modular Architect) 6-Phase Review
**리뷰 역할**: Orchestrator, PRD Reviewer, Architecture Reviewer, Security Reviewer, SRE Reviewer, Evaluator
**게이트 판정**: [✅ PASS / ❌ REVISION REQUIRED]
---
```

### 1. Executive Summary (5개 핵심 불릿)

이 섹션은 **의사결정자가 30초 안에 파악**할 수 있도록 작성합니다.

형식:
```markdown
## 1. Executive Summary

1. **전체 평가**: [한 줄 종합 평가 — 예: "핵심 기능은 충실하나 보안 및 운영 준비가 미흡"]
2. **주요 강점**: [잘 되어 있는 부분 — 예: "센서 데이터 파이프라인 설계가 확장성 있게 구성"]
3. **최대 리스크**: [가장 심각한 위험 — 예: "MQTT 브로커 인증 부재로 데이터 무결성 위협"]
4. **즉시 조치 필요**: [CRITICAL 이슈 수 + 핵심 항목 — 예: "CRITICAL 3건 즉시 해결 필요"]
5. **권고**: [다음 단계 — 예: "보안 아키텍처 보강 후 Phase 2 리뷰 재실행 권고"]
```

### 2. Top 10 Issues (Severity 태깅)

Evaluator가 최종 조정한 **우선순위 Top 10**을 표로 정리합니다.

```markdown
## 2. Top 10 Issues

| 순위 | ID | Severity | 영역 | 이슈 요약 | 영향 | 권고 조치 | 담당 |
|------|-----|----------|------|----------|------|----------|------|
| 1 | SEC-01 | CRITICAL | 보안 | MQTT 브로커 인증 미설정 | 외부 공격자의 데이터 주입/조작 가능 | 클라이언트 인증서 + ACL 적용 | Backend |
| 2 | ARCH-01 | CRITICAL | 아키텍처 | MQTT 브로커 단일장애점 | 전체 센서 데이터 수집 중단 | 클러스터링 또는 이중화 | Infra |
| 3 | ... | ... | ... | ... | ... | ... | ... |
```

### 3. Traceability Matrix (요구사항 → 컴포넌트 → 관측지표)

Architecture Reviewer의 Traceability Matrix를 최종 정리합니다.

```markdown
## 3. Traceability Matrix

| Req ID | 요구사항 설명 | 수용기준(AC) | 담당 컴포넌트 | 데이터/이벤트 흐름 | 관측 지표 | 상태 |
|--------|-------------|-------------|-------------|-------------------|----------|------|
| FR-001 | 센서 데이터 수집 | 1초 주기, 유실 < 0.1% | sensor-gateway | MQTT→InfluxDB | sensor_ingest_rate | ✅ 매핑 완료 |
| FR-002 | 실시간 대시보드 | 5초 이내 반영 | dashboard-svc | InfluxDB→WS | dashboard_latency | ⚠️ AC 측정방법 미정의 |
| NFR-001 | 99.9% 가용성 | 월간 다운타임 < 43분 | 전체 | - | uptime_ratio | ❌ SPOF 미해결 |

### 매핑 요약
- 총 요구사항: N개
- ✅ 매핑 완료: X개 (Y%)
- ⚠️ 부분 매핑 (Gap 있음): Z개
- ❌ 매핑 실패 (심각한 Gap): W개
```

### 4. Risk Register (위험 목록)

모든 Phase의 발견사항을 위험 관리 관점으로 통합합니다.

```markdown
## 4. Risk Register

| ID | Severity | 설명 | 영향 | 가능성 | 탐지 방법 | 현재 완화책 | 권고 완화책 | 오너 | Due | 상태 |
|----|----------|------|------|--------|----------|-----------|-----------|------|-----|------|
| R-01 | CRITICAL | MQTT 인증 부재 | 데이터 무결성 파괴 | 높음 | 현재 없음 | 없음 | 클라이언트 인증서 + ACL | Backend | [D+14] | 🔴 미해결 |
| R-02 | CRITICAL | MQTT 브로커 SPOF | 전체 서비스 중단 | 중간 | 현재 없음 | 없음 | 이중화 구성 | Infra | [D+21] | 🔴 미해결 |
| R-03 | HIGH | SLO 모니터링 부재 | SLO 위반 미감지 | 높음 | 없음 | 없음 | Grafana 대시보드 + 알림 | SRE | [D+14] | 🟡 계획중 |

### 위험 매트릭스 요약

|  | 영향: 낮음 | 영향: 중간 | 영향: 높음 | 영향: 치명적 |
|---|---|---|---|---|
| **가능성: 높음** | | | | R-01 |
| **가능성: 중간** | | | R-03 | R-02 |
| **가능성: 낮음** | | R-05 | R-04 | |
```

### 5. Action Items (우선순위별)

```markdown
## 5. Action Items

### P0 — 즉시 (빌드 전 해결 필수)

| ID | 해야 할 일 | 이유 (근거) | 산출물 | 오너 | Due | 완료 기준 |
|----|----------|-----------|--------|------|-----|----------|
| A-01 | MQTT 브로커 인증 설정 | SEC-01: 인증 없이 외부 접근 가능 | 인증 설정 문서 + 테스트 결과 | Backend | D+7 | 비인증 접속 0% |
| A-02 | MQTT 이중화 구성 | ARCH-01: SPOF로 전체 서비스 중단 위험 | 아키텍처 수정안 + PoC | Infra | D+14 | 페일오버 테스트 통과 |

### P1 — 단기 (Sprint 1~2 내 해결)

| ID | 해야 할 일 | 이유 (근거) | 산출물 | 오너 | Due | 완료 기준 |
|----|----------|-----------|--------|------|-----|----------|
| A-03 | 관측성 기본 구축 | SRE-01: 모니터링 전무 | 메트릭 정의서 + Grafana 대시보드 | SRE | D+14 | 핵심 4개 메트릭 수집 확인 |

### P2 — 중기 (Sprint 3~4 내 해결)

| ID | 해야 할 일 | 이유 (근거) | 산출물 | 오너 | Due | 완료 기준 |
|----|----------|-----------|--------|------|-----|----------|
| A-05 | PRD AC 보강 | PRD-02~07: AC 누락/모호 | 수정된 PRD v2 | PM | D+21 | 모든 FR에 검증 가능 AC 존재 |
```

### 6. Open Questions (미결 사항)

빌드를 시작하기 전에 **반드시 답해야 하는 질문**입니다.

```markdown
## 6. Open Questions

| ID | 질문 | 배경/근거 | 답변 필요 담당 | 영향받는 이슈 | 기한 |
|----|------|----------|-------------|-------------|------|
| Q-01 | 센서 데이터 유실 시 "마지막 유효값 유지"가 적절한가, 아니면 제어를 중단해야 하는가? | PRD에 Fail-safe 정책 미정의 | PM + 도메인 전문가 | PRD-01, ARCH-05 | D+7 |
| Q-02 | 멀티테넌트 지원이 필요한가? 여러 농장을 하나의 인스턴스에서 관리하는가? | 아키텍처 문서에 테넌시 모델 미기술 | PM | SEC-03, ARCH-07 | D+7 |
| Q-03 | SLO 목표 가용성은 얼마인가? (99.9% vs 99.5%) | SLO 미정의 상태 | PM + CTO | SRE-01, ARCH-01 | D+3 |
```

---

## 부록: 상세 발견사항

Phase 2~6의 모든 발견사항 테이블을 리뷰어별로 원문 그대로 첨부합니다.

```markdown
## 부록

### A. PRD 리뷰 상세 (Phase 2)
[PRD Reviewer 출력 전문]

### B. 아키텍처 리뷰 상세 (Phase 3)
[Architecture Reviewer 출력 전문]

### C. 보안 리뷰 상세 (Phase 4)
[Security Reviewer 출력 전문]

### D. SRE 리뷰 상세 (Phase 5)
[SRE Reviewer 출력 전문]

### E. Evaluator 검증 상세 (Phase 6)
[Evaluator 출력 전문]
```

---

## 출력 규칙

1. **모든 테이블의 빈 칸을 허용하지 않음** — 해당 없으면 "N/A" 또는 "미정의"로 표기
2. **CRITICAL/HIGH 이슈에는 반드시 권고 조치 + 수용 기준이 있어야 함**
3. **ID 체계 일관성 유지**:
   - PRD-XX: PRD 리뷰 발견사항
   - ARCH-XX: 아키텍처 리뷰 발견사항
   - SEC-XX: 보안 리뷰 발견사항
   - SRE-XX: SRE 리뷰 발견사항
   - EVAL-XX: Evaluator 추가 발견사항
   - R-XX: Risk Register 항목
   - A-XX: Action Item
   - Q-XX: Open Question
4. **날짜는 상대 표기**(D+7, D+14)와 **절대 표기**([YYYY-MM-DD]) 병기
5. **리포트 맨 위에 게이트 판정(PASS/REVISION REQUIRED)을 명시**
