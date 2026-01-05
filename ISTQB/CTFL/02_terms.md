---
tags:
  - istqb
  - ctfl
  - glossary
  - index
---
---

> © 2026 [sojeong kim]. This document is licensed for **non-commercial use only**.  
> **Attribution is required** when sharing or adapting. Commercial use is prohibited. See `LICENSE`.

# ISTQB CTFL 용어 정리 (개념흐름 + 가나다 인덱스)

> 원칙
> - 개념 흐름(묶음)으로 먼저 이해하고
> - 필요할 때는 가나다/알파벳 인덱스에서 바로 점프한다
> - 각 용어는 **`### 용어 (EN / KR)`** 형식으로 통일한다

---
## Index (개념흐름)

- [1 요구사항 → 인수 판단 비즈니스 관점](#section-1)
- [2 SDLC 수명주기 모델 개발 방식 & 테스트 레벨 연결](#section-2)
- [3 정적 테스트 리뷰 감사 흐름](#section-3)
- [4 결함 장애 인시던트 & 디버깅 이슈 관리 흐름](#section-4)
- [5 테스트 프로세스 ISO 29119 흐름 & 산출물 Testware](#section-5)
- [6 테스트 설계 기법 블랙박스 경험 모델](#section-6)
- [7 화이트박스 구조 기반 & 커버리지 측정](#section-7)
- [8 테스트 도구 자동화 하네스 실행 지원](#section-8)
- [9 품질 특성 ISO 25010 & 품질 경영](#section-9)
- [10 리스크 기반 시험 단골 흐름](#section-10)
- [기타 약어 영문표기](#section-abbrev)

---
## Index (가나다)
> 찾기용. 용어 본문은 개념흐름 섹션에만 둔다.

### ㄱ
- [ ] [용어 (contractual acceptance testing / 계약 인수 테스팅)](#term-contractual-acceptance-testing)
- [ ] [용어 (decision outcome / 결정 결과값)](#term-decision-outcome)
- [ ] [용어 (decision coverage / 결정 커버리지)](#term-decision-coverage)
- [ ] [용어 (decision table / 결정 테이블)](#term-decision-table)
- [ ] [용어 (decision table testing / 결정 테이블 테스팅)](#term-decision-table-testing)
- [ ] [용어 (decision testing / 결정 테스팅)](#term-decision-testing)
- [ ] [용어 (decision / 결정문)](#term-decision)
- [ ] [용어 (defect management tool / 결함 관리 도구)](#term-defect-management-tool)
- [ ] [용어 (defect management / 결함 관리)](#term-defect-management)
- [ ] [용어 (defect report / 결함 보고서)](#term-defect-report)
- [ ] [용어 (defect density / 결함 밀도)](#term-defect-density)
- [ ] [용어 (defect / 결함)](#term-defect)
- [ ] [용어 (result / 결과)](#term-result)
- [ ] [용어 (complexity / 복잡도)](#term-complexity)
- [ ] [용어 (robustness / 강건성)](#term-robustness)
- [ ] [용어 (boundary value / 경계값)](#term-boundary-value)
- [ ] [용어 (boundary value analysis / 경계값 분석)](#term-boundary-value-analysis)
- [ ] [용어 (statement / 구문)](#term-statement)
- [ ] [용어 (statement coverage / 구문 커버리지)](#term-statement-coverage)
- [ ] [용어 (statement testing / 구문 테스팅)](#term-statement-testing)
- [ ] [용어 (root cause / 근본 원인)](#term-root-cause)
- [ ] [용어 (root cause analysis / 근본 원인 분석)](#term-root-cause-analysis)

### ㄷ
- [ ] [용어 (data-driven testing / 데이터 주도 테스팅)](#term-data-driven-testing)
- [ ] [용어 (data flow / 데이터 흐름)](#term-data-flow)
- [ ] [용어 (dynamic analysis / 동적 분석)](#term-dynamic-analysis)
- [ ] [용어 (dynamic analysis tool / 동적 분석 도구)](#term-dynamic-analysis-tool)
- [ ] [용어 (dynamic testing / 동적 테스팅)](#term-dynamic-testing)
- [ ] [용어 (peer review / 동료 리뷰)](#term-peer-review)
- [ ] [용어 (driver / 드라이버)](#term-driver)
- [ ] [용어 (debugging / 디버깅)](#term-debugging)
- [ ] [용어 (unreachable code / 도달할 수 없는 코드)](#term-unreachable-code)

### ㄹ
- [ ] [용어 (Rational Unified Process (RUP) / 래셔널 통합 프로세스)](#term-rational-unified-process-rup)
- [ ] [용어 (review / 리뷰)](#term-review)
- [ ] [용어 (review plan / 리뷰 계획서)](#term-review-plan)
- [ ] [용어 (reviewer / 리뷰어)](#term-reviewer)
- [ ] [용어 (risk / 리스크)](#term-risk)
- [ ] [용어 (risk analysis / 리스크 분석)](#term-risk-analysis)
- [ ] [용어 (risk level / 리스크 수준)](#term-risk-level)
- [ ] [용어 (risk management / 리스크 관리)](#term-risk-management)
- [ ] [용어 (risk mitigation / 리스크 경감)](#term-risk-mitigation)
- [ ] [용어 (risk type / 리스크 유형)](#term-risk-type)
- [ ] [용어 (risk-based testing / 리스크 기반 테스팅)](#term-risk-based-testing)
- [ ] [용어 (regression / 리그레션)](#term-regression)
- [ ] [용어 (regression testing / 리그레션 테스팅)](#term-regression-testing)

### ㅁ
- [ ] [용어 (master test plan / 마스터 테스트 계획)](#term-master-test-plan)
- [ ] [용어 (milestone / 마일스톤)](#term-milestone)
- [ ] [용어 (metric / 메트릭)](#term-metric)
- [ ] [용어 (memory leak / 메모리 누수)](#term-memory-leak)
- [ ] [용어 (model-based testing (MBT) / 모델 기반 테스팅)](#term-model-based-testing-mbt)
- [ ] [용어 (monitoring tool / 모니터링 도구)](#term-monitoring-tool)
- [ ] [용어 (moderator / 중재자)](#term-moderator)
- [ ] [용어 (measure / 측정치)](#term-measure)
- [ ] [용어 (measurement / 측정)](#term-measurement)
- [ ] [용어 (maturity / 성숙도)](#term-maturity)

### ㅂ
- [ ] [용어 (beta testing / 베타 테스팅)](#term-beta-testing)
- [ ] [용어 (verification / 베리피케이션)](#term-verification)
- [ ] [용어 (validation / 밸리데이션)](#term-validation)
- [ ] [용어 (burndown chart / 번다운 차트)](#term-burndown-chart)
- [ ] [용어 (non-functional requirement / 비기능 요구사항)](#term-non-functional-requirement)
- [ ] [용어 (non-functional testing / 비기능 테스팅)](#term-non-functional-testing)
- [ ] [용어 (informal review / 비공식 리뷰)](#term-informal-review)
- [ ] [용어 (informal group review / 비공식 집단 리뷰)](#term-informal-group-review)
- [ ] [용어 (fail / 불합격)](#term-fail)
- [ ] [용어 (security / 보안성)](#term-security)
- [ ] [용어 (security testing / 보안성 테스팅)](#term-security-testing)

### ㅅ
- [ ] [용어 (scrum / 스크럼)](#term-scrum)
- [ ] [용어 (spiral / 리스크 중심 반복)](#term-extreme-programming-spiral)
- [ ] [용어 (scribe / 서기)](#term-scribe)
- [ ] [용어 (scenario-based reviewing / 시나리오 기반 리뷰)](#term-scenario-based-reviewing)
- [ ] [용어 (session-based testing / 세션 기반 테스팅)](#term-session-based-testing)
- [ ] [용어 (severity / 심각도)](#term-severity)
- [ ] [용어 (system integration testing / 시스템 통합 테스팅)](#term-system-integration-testing)
- [ ] [용어 (system testing / 시스템 테스팅)](#term-system-testing)
- [ ] [용어 (system under test (SUT) / 테스트 대상 시스템)](#term-system-under-test-sut)
- [ ] [용어 (simulation / 시뮬레이션)](#term-simulation)
- [ ] [용어 (simulator / 시뮬레이터)](#term-simulator)
- [ ] [용어 (software development lifecycle / 소프트웨어 개발 수명주기)](#term-software-development-lifecycle)
- [ ] [용어 (software lifecycle / 소프트웨어 수명주기)](#term-software-lifecycle)
- [ ] [용어 (software quality / 소프트웨어 품질)](#term-software-quality)
- [ ] [용어 (sequential development model / 순차적 개발 모델)](#term-sequential-development-model)
- [ ] [용어 (static analysis / 정적 분석)](#term-static-analysis)
- [ ] [용어 (static testing / 정적 테스팅)](#term-static-testing)
- [ ] [용어 (structural coverage / 구조적 커버리지)](#term-structural-coverage)
- [ ] [용어 (standard / 표준)](#term-standard)
- [ ] [용어 (stability / 안정성)](#term-stability)
- [ ] [용어 (state diagram / 상태 다이어그램)](#term-state-diagram)
- [ ] [용어 (state transition / 상태 전이)](#term-state-transition)
- [ ] [용어 (state transition testing / 상태 전이 테스팅)](#term-state-transition-testing)
- [ ] [용어 (commercial off-the-shelf (COTS) / 상용)](#term-commercial-off-the-shelf-cots)
- [ ] [용어 (compatibility / 호환성)](#term-compatibility)
- [ ] [용어 (interoperability / 상호운용성)](#term-interoperability)
- [ ] [용어 (interoperability testing / 상호운용성 테스팅)](#term-interoperability-testing)

### ㅇ
- [ ] [용어 (acceptance criteria / 인수 조건)](#term-acceptance-criteria)
- [ ] [용어 (acceptance testing / 인수 테스팅)](#term-acceptance-testing)
- [ ] [용어 (user acceptance testing / 사용자 인수 테스팅)](#term-user-acceptance-testing)
- [ ] [용어 (operational acceptance testing / 운영 인수 테스팅)](#term-operational-acceptance-testing)
- [ ] [용어 (regulatory acceptance testing / 규정 인수 테스팅)](#term-regulatory-acceptance-testing)
- [ ] [용어 (actual result / 실제 결과)](#term-actual-result)
- [ ] [용어 (expected result / 기대 결과)](#term-expected-result)
- [ ] [용어 (input / 입력)](#term-input)
- [ ] [용어 (output / 아웃풋)](#term-output)
- [ ] [용어 (exercised / 실행된)](#term-exercised)
- [ ] [용어 (executable statement / 실행문)](#term-executable-statement)
- [ ] [용어 (anomaly / 이상 현상)](#term-anomaly)
- [ ] [용어 (error / 오류)](#term-error)
- [ ] [용어 (error guessing / 오류 추정)](#term-error-guessing)
- [ ] [용어 (priority / 우선순위)](#term-priority)
- [ ] [용어 (maintenance / 유지보수)](#term-maintenance)
- [ ] [용어 (maintainability / 유지보수성)](#term-maintainability)
- [ ] [용어 (maintenance testing / 유지보수 테스팅)](#term-maintenance-testing)
- [ ] [용어 (testable requirement / 테스트 가능한 요구사항)](#term-testable-requirement)
- [ ] [용어 (availability / 가용성)](#term-availability)
- [ ] [용어 (audit / 감사)](#term-audit)
- [ ] [용어 (finding / 발견)](#term-finding)
- [ ] [용어 (review / 리뷰)](#term-review)
- [ ] [용어 (walkthrough / 워크스루)](#term-walkthrough)
- [ ] [용어 (inspection / 인스펙션)](#term-inspection)
- [ ] [용어 (technical review / 기술적 리뷰)](#term-technical-review)
- [ ] [용어 (formal review / 공식 리뷰)](#term-formal-review)
- [ ] [용어 (ad hoc reviewing / 애드혹 리뷰)](#term-ad-hoc-reviewing)
- [ ] [용어 (facilitator / 촉진자)](#term-facilitator)

### ㅈ
- [ ] [용어 (accessibility / 접근성)](#term-accessibility)
- [ ] [용어 (accessibility testing / 접근성 테스팅)](#term-accessibility-testing)
- [ ] [용어 (entry criteria / 시작 조건)](#term-entry-criteria)
- [ ] [용어 (exit criteria / 완료 조건)](#term-exit-criteria)
- [ ] [용어 (lifecycle model / 수명주기 모델)](#term-lifecycle-model)
- [ ] [용어 (incremental development model / 점진적 개발 모델)](#term-incremental-development-model)
- [ ] [용어 (iterative development model / 반복적 개발 모델)](#term-iterative-development-model)

### ㅊ
- [ ] [용어 (checklist-based reviewing / 체크리스트 기반 리뷰)](#term-checklist-based-reviewing)
- [ ] [용어 (checklist-based testing / 체크리스트 기반 테스팅)](#term-checklist-based-testing)

### ㅋ
- [ ] [용어 (code coverage / 코드 커버리지)](#term-code-coverage)
- [ ] [용어 (coverage / 커버리지)](#term-coverage)
- [ ] [용어 (coverage item / 커버리지 항목)](#term-coverage-item)
- [ ] [용어 (coverage tool / 커버리지 도구)](#term-coverage-tool)
- [ ] [용어 (cost of quality / 품질 비용)](#term-cost-of-quality)
- [ ] [용어 (compliance / 준수성)](#term-compliance)
- [ ] [용어 (component / 컴포넌트)](#term-component)
- [ ] [용어 (component testing / 컴포넌트 테스팅)](#term-component-testing)
- [ ] [용어 (component integration testing / 컴포넌트 통합 테스팅)](#term-component-integration-testing)
- [ ] [용어 (component specification / 컴포넌트 명세서)](#term-component-specification)
- [ ] [용어 (configuration / 형상)](#term-configuration)
- [ ] [용어 (configuration item / 형상 항목)](#term-configuration-item)
- [ ] [용어 (configuration management / 형상 관리)](#term-configuration-management)
- [ ] [용어 (configuration management tool / 형상 관리 도구)](#term-configuration-management-tool)
- [ ] [용어 (condition / 조건)](#term-condition)
- [ ] [용어 (control flow / 제어 흐름)](#term-control-flow)

### ㅌ
- [ ] [용어 (testing / 테스팅)](#term-testing)
- [ ] [용어 (test / 테스트)](#term-test)
- [ ] [용어 (test approach / 테스트 접근법)](#term-test-approach)
- [ ] [용어 (test analysis / 테스트 분석)](#term-test-analysis)
- [ ] [용어 (test automation / 테스트 자동화)](#term-test-automation)
- [ ] [용어 (test basis / 테스트 베이시스)](#term-test-basis)
- [ ] [용어 (test case / 테스트 케이스)](#term-test-case)
- [ ] [용어 (test case specification / 테스트 케이스 명세)](#term-test-case-specification)
- [ ] [용어 (high-level test case / 상위 수준 테스트 케이스)](#term-high-level-test-case)
- [ ] [용어 (low-level test case / 하위 수준 테스트 케이스)](#term-low-level-test-case)
- [ ] [용어 (test charter / 테스트 차터)](#term-test-charter)
- [ ] [용어 (test completion / 테스트 완료)](#term-test-completion)
- [ ] [용어 (test condition / 테스트 컨디션)](#term-test-condition)
- [ ] [용어 (test control / 테스트 제어)](#term-test-control)
- [ ] [용어 (test cycle / 테스트 주기)](#term-test-cycle)
- [ ] [용어 (test data / 테스트 데이터)](#term-test-data)
- [ ] [용어 (test data preparation tool / 테스트 데이터 준비 도구)](#term-test-data-preparation-tool)
- [ ] [용어 (test design / 테스트 설계)](#term-test-design)
- [ ] [용어 (test design tool / 테스트 설계 도구)](#term-test-design-tool)
- [ ] [용어 (test environment / 테스트 환경)](#term-test-environment)
- [ ] [용어 (test estimation / 테스트 예측)](#term-test-estimation)
- [ ] [용어 (test execution / 테스트 실행)](#term-test-execution)
- [ ] [용어 (test execution schedule / 테스트 실행 일정)](#term-test-execution-schedule)
- [ ] [용어 (test execution tool / 테스트 실행 도구)](#term-test-execution-tool)
- [ ] [용어 (test harness / 테스트 하네스)](#term-test-harness)
- [ ] [용어 (test implementation / 테스트 구현)](#term-test-implementation)
- [ ] [용어 (test infrastructure / 테스트 인프라)](#term-test-infrastructure)
- [ ] [용어 (test input / 테스트 입력)](#term-test-input)
- [ ] [용어 (test item / 테스트 항목)](#term-test-item)
- [ ] [용어 (test leader / 테스트 리더)](#term-test-leader)
- [ ] [용어 (test level / 테스트 레벨)](#term-test-level)
- [ ] [용어 (test management / 테스트 관리)](#term-test-management)
- [ ] [용어 (test management tool / 테스트 관리 도구)](#term-test-management-tool)
- [ ] [용어 (test manager / 테스트 관리자)](#term-test-manager)
- [ ] [용어 (test monitoring / 테스트 모니터링)](#term-test-monitoring)
- [ ] [용어 (test object / 테스트 대상)](#term-test-object)
- [ ] [용어 (test objective / 테스트 목적)](#term-test-objective)
- [ ] [용어 (test oracle / 테스트 오라클)](#term-test-oracle)
- [ ] [용어 (test plan / 테스트 계획서)](#term-test-plan)
- [ ] [용어 (test planning / 테스트 계획)](#term-test-planning)
- [ ] [용어 (test policy / 테스트 정책)](#term-test-policy)
- [ ] [용어 (test procedure / 테스트 절차)](#term-test-procedure)
- [ ] [용어 (test process / 테스트 프로세스)](#term-test-process)
- [ ] [용어 (test process improvement / 테스트 프로세스 개선)](#term-test-process-improvement)
- [ ] [용어 (test progress report / 테스트 진행상황 보고서)](#term-test-progress-report)
- [ ] [용어 (test report / 테스트 보고서)](#term-test-report)
- [ ] [용어 (test reporting / 테스트 보고)](#term-test-reporting)
- [ ] [용어 (test schedule / 테스트 일정)](#term-test-schedule)
- [ ] [용어 (test script / 테스트 스크립트)](#term-test-script)
- [ ] [용어 (test session / 테스트 세션)](#term-test-session)
- [ ] [용어 (test strategy / 테스트 전략)](#term-test-strategy)
- [ ] [용어 (test suite / 테스트 스위트)](#term-test-suite)
- [ ] [용어 (test summary report / 테스트 요약 보고서)](#term-test-summary-report)
- [ ] [용어 (test technique / 테스트 기법)](#term-test-technique)
- [ ] [용어 (test tool / 테스트 도구)](#term-test-tool)
- [ ] [용어 (test type / 테스트 유형)](#term-test-type)
- [ ] [용어 (testability / 테스트 가능성)](#term-testability)
- [ ] [용어 (tester / 테스터)](#term-tester)
- [ ] [용어 (testware / 테스트웨어)](#term-testware)
- [ ] [용어 (confirmation testing / 확인 테스팅)](#term-confirmation-testing)

### ㅍ
- [ ] [용어 (pass / 합격)](#term-pass)
- [ ] [용어 (portability / 이식성)](#term-portability)
- [ ] [용어 (portability testing / 이식성 테스팅)](#term-portability-testing)
- [ ] [용어 (postcondition / 사후조건)](#term-postcondition)
- [ ] [용어 (precondition / 사전조건)](#term-precondition)
- [ ] [용어 (probe effect / 탐사 효과)](#term-probe-effect)
- [ ] [용어 (process / 프로세스)](#term-process)
- [ ] [용어 (process improvement / 프로세스 개선)](#term-process-improvement)
- [ ] [용어 (product risk / 제품 리스크)](#term-product-risk)
- [ ] [용어 (project / 프로젝트)](#term-project)
- [ ] [용어 (project risk / 프로젝트 리스크)](#term-project-risk)
- [ ] [용어 (performance efficiency / 성능 효율성)](#term-performance-efficiency)
- [ ] [용어 (performance indicator / 성능 지표)](#term-performance-indicator)
- [ ] [용어 (performance testing / 성능 테스팅)](#term-performance-testing)
- [ ] [용어 (performance testing tool / 성능 테스팅 도구)](#term-performance-testing-tool)
- [ ] [용어 (load testing / 부하 테스팅)](#term-load-testing)
- [ ] [용어 (planning poker / 플래닝 포커)](#term-planning-poker)
- [ ] [용어 (perspective-based reading / 관점 기반 읽기)](#term-perspective-based-reading)

### ㅎ
- [ ] [용어 (white-box testing / 화이트박스 테스팅)](#term-white-box-testing)
- [ ] [용어 (white-box test technique / 화이트박스 테스트 기법)](#term-white-box-test-technique)
- [ ] [용어 (black-box test technique / 블랙박스 테스트 기법)](#term-black-box-test-technique)
- [ ] [용어 (equivalence partition / 동등 분할)](#term-equivalence-partition)
- [ ] [용어 (equivalence partitioning / 동등 분할 기법)](#term-equivalence-partitioning)
- [ ] [용어 (experience-based testing / 경험 기반 테스팅)](#term-experience-based-testing)
- [ ] [용어 (experience-based test technique / 경험 기반 테스트 기법)](#term-experience-based-test-technique)
- [ ] [용어 (exploratory testing / 탐색적 테스팅)](#term-exploratory-testing)
- [ ] [용어 (keyword-driven testing / 키워드 주도 테스팅)](#term-keyword-driven-testing)
- [ ] [용어 (use case / 유스케이스)](#term-use-case)
- [ ] [용어 (use case testing / 유스케이스 테스팅)](#term-use-case-testing)
- [ ] [용어 (usability / 사용성)](#term-usability)
- [ ] [용어 (usability testing / 사용성 테스팅)](#term-usability-testing)
- [ ] [용어 (reliability / 신뢰성)](#term-reliability)
- [ ] [용어 (reliability growth model / 신뢰성 성장 모델)](#term-reliability-growth-model)
- [ ] [용어 (failure / 장애)](#term-failure)
- [ ] [용어 (failure rate / 장애율)](#term-failure-rate)
- [ ] [용어 (safety / 안전성)](#term-safety)
- [ ] [용어 (quality / 품질)](#term-quality)
- [ ] [용어 (software quality / 소프트웨어 품질)](#term-software-quality)
- [ ] [용어 (quality characteristic / 품질 특성)](#term-quality-characteristic)
- [ ] [용어 (quality assurance / 품질 보증)](#term-quality-assurance)
- [ ] [용어 (quality control / 품질 제어)](#term-quality-control)
- [ ] [용어 (quality management / 품질 관리)](#term-quality-management)
- [ ] [용어 (quality risk / 품질 리스크)](#term-quality-risk)
- [ ] [용어 (retrospective meeting / 회고 회의)](#term-retrospective-meeting)

### 기타(약어/영문표기)
- [ ] [용어 (Extreme Programming (XP) / 익스트림 프로그래밍)](#term-extreme-programming-xp)
- [ ] [용어 (V-model / V-모델)](#term-v-model)
- [ ] [용어 (IDEAL / IDEAL)](#term-ideal)
- [ ] [용어 (GUI / GUI)](#term-gui)
- [ ] [용어 (Wideband Delphi / 와이드밴드 델파이)](#term-wideband-delphi)
- [ ] [용어 (system under test (SUT) / 테스트 대상 시스템)](#term-system-under-test-sut)
- [ ] [용어 (commercial off-the-shelf (COTS) / 상용)](#term-commercial-off-the-shelf-cots)

---
<a id="section-1"></a>
# 1 요구사항 → 인수 판단 비즈니스 관점

<a id="term-requirement"></a>
### 용어 (requirement / 요구사항)
- **참조**: ISO 24765
- **정의**: 충족시켜야 할 기준이 포함된 조항
- **핵심 포인트**: 무엇을 어떻게 얼마나 명시적으로 강제하는 기준으로 기능/비기능 모두 포함
- **헷갈리는 비교**: 사용자 스토리
- **예시**:
	- 기능 요구사항
		- 회원가입 시 이메일 인증을 필수로 한다.
	- 비기능 요구사항(성능/보안/가용성 등)
		- 응답시간: 인증코드는 6자리 숫자이며 10분 후 만료된다.

<a id="term-user-story"></a>
### 용어 (user story / 사용자 스토리)
- **정의**: 애자일 소프트웨어 개발에서 보편적으로 사용되는 상위 수준의 사용자 또는 비즈니스 요구사항으로 일상 언어나 비즈니스 언어로 된 하나의 문장으로 구성되며 사용자에게 필요한 기능, 필요한 이유, 연관된 비기능적 기준, 인수 조건 등을 설명
- **핵심 포인트**: 사용자의 목표/가치를 중심으로 한 짧은 요구 표현으로 구현 상세가 아니라 왜 무슨 가치가 핵심
	- As a 사용자 유형, I want 하고 싶은 것, so that 얻는 가치/이유
- **헷갈리는 비교**: 요구사항
- **예시**: 고객이 이메일 인증으로 회원가입하고 싶다. 내 계정을 보호할 수 있다.

<a id="term-acceptance-criteria"></a>
### 용어 (acceptance criteria / 인수 조건)
- **참조**: ISO 24765
- **정의**: 사용자, 고객, 기타 권한을 지닌 사람이 제품을 인수하기 위해 컴포넌트나 시스템이 만족시켜야하는 기준
- **핵심 포인트**: 사용자 스토리가 완료(인수) 됐다고 말할 수 있는 테스트 가능한 체크리스트
	- 애매한 말(빠르게/좋게/안전하게)을 숫자/규칙/메시지/경계값/예외처리로 바꾸는 것
- **헷갈리는 비교**:
- **예시**: 사용자는 회원가입 시 이메일 인증을 하고 싶다일 때
	- 체크리스트1. 회원가입 시 이메일 인증을 완료해야만 가입 완료가 된다.
	- 체크리스트2. 인증코드는 6자리이며 발송 후 10분 뒤 만료된다.

<a id="term-testable-requirement"></a>
### 용어 (testable requirement / 테스트 가능한 요구사항)
- **참조**: IEEE 610
- **정의**: 요구사항 충족 여부를 결정하기 위한 테스트 설계(이후 테스트 케이스)와 테스트 실행이 가능한 형식으로 작성된 요구사항
- **핵심 포인트**: 누가 봐도 테스트로 참/거짓을 판단할 수 있게 조건이 명확한 요구사항
- **헷갈리는 비교**:
- **예시**:
	- 나쁜 예: 검색은 빨라야한다.
	- 좋은 예: 검색 결과 화면은 95퍼센타일 1초 이내 로드되어야한다.

<a id="term-validation"></a>
### 용어 (validation / 밸리데이션)
- **참조**: ISO 9000
- **정의**: 의도된 특정 용도 또는 용도에 대한 요구사항이 충족되었음을 보증하기 위해 객관적 증거와 조사를 통해 확인하는 것
- **핵심 포인트**: Value(가치) 기준
	- 우리가 올바른 걸 만들었나? 사용자/비즈니스를 만족하나? -> 보통 사용 목적/가치 기준
- **헷갈리는 비교**: verification
- **예시**: 실제 사용자/비즈니스 관점에서 확인
	- 5회 실패 잠금이 사용자에게 너무 불편하지 않은지

<a id="term-verification"></a>
### 용어 (verification / 베리피케이션)
- **참조**: ISO 9000
- **정의**: 특정 요구사항이 모두 구현되었는지를 객관적 증거와 조사를 통해 확인하는 것
- **핵심 포인트**: Spec(명세)기준
	- 우리가 올바르게 만들고 있나? 명세대로 구현했나? -> 보통 개발 산출물/명세 기준
- **헷갈리는 비교**: validation
- **예시**: 요구사항: 비밀번호 5회 실패 시 10분 잠금
	- 테스트: 5회 실패하면 잠금 상태로 바뀌는지, 잠금 시 "10분 후 다시 시도" 메시지가 뜨는지

<a id="term-acceptance-testing"></a>
### 용어 (acceptance testing / 인수 테스팅)
- **참조**: ISO 24765
- **정의**: 시스템이 사용자의 필요 및 요구사항, 비즈니스 프로세스 측면에서 인수 조건을 만족하는지 확인하고 사용자, 고객, 기타 권한을 지닌 사람이 시스템의 인수 여부를 결정하기 위해 수행하는 공식 테스팅
- **핵심 포인트**: 인수 조건(AC) 기반으로 인수/반려 결정을 내리기 위한 공식 테스트로 권한자가 최종 판단을 함
- **헷갈리는 비교**:
- **예시**: 신규 회원가입(이메일 인증) 기능을 릴리즈하기 전 고객/업무담당자가 인수 조건을 기준으로 확인
		- AC1: 이메일 인증 완료 전에는 가입 완료 불가
		- AC2: 인증코드는 6자리 숫자
	- 결과: 인수 조건이 충족되면 "인수(승인)", 아니면 "반려/수정 요청" 결정

<a id="term-contractual-acceptance-testing"></a>
### 용어 (contractual acceptance testing / 계약 인수 테스팅)
- **정의**: 시스템이 계약상의 요구사항을 충족시키는지 검증하는 인수 테스팅
- **핵심 포인트**: 기준은 계약서 검수 기준표이고 분쟁 예방용 체크
- **헷갈리는 비교**:
- **예시**: 외주 개발 계약서에 회원가입 시 이메일 인증 + 만료시간 10분 + 재전송 기능 포함이 명시되어있을 때
		- 계약 항목 체크: 재선송 버튼 제공, 재전송 시 기존 코드는 무효 처리, 만료시간 10분
	- 결과: 계약서 기준 미충족이면 검수 불합격

<a id="term-regulatory-acceptance-testing"></a>
### 용어 (regulatory acceptance testing / 규정 인수 테스팅)
- **정의**: 시스템이 관련 법규나 정책, 규정을 준수하는지 확인하기 위해 수행하는 인수 테스팅
- **핵심 포인트**: 기준은 법/규정/내부정책/보안감사 기준이다.
- **헷갈리는 비교**:
- **예시**: 서비스가 개인정보/보안 규정을 준수해야하는 조건이 있을 때
		- 회원가입 과정에서 이메일 주소를 로그에 남길 경우 마스킹/암호화/보관기간 준수 여부 확인
	- 결과: 규정 위반이면 인수 불가

<a id="term-operational-acceptance-testing"></a>
### 용어 (operational acceptance testing / 운영 인수 테스팅)
- **정의**: 인수 테스트 단계에서의 운영 테스팅. 일반적으로 운영 및 시스템 관리 직원에 의해 운영 환경에서 수행되며 주로 북구성, 리소스-동작, 설치성, 기술 준수성 등 운영상의 측면에 중점을 두고 있음
- **핵심 포인트**: 운영 관점에서 운영이 가능한가를 확인함. 즉 배포/복구/모니터링/성능/용량
- **헷갈리는 비교**: 생산 인수 테스팅
- **예시**: 운영팀이 운영환경에서 운영 관점으로 점검
		- 배포 후 서비스 기동/헬스체크 정상인지
		- 모니터링 알람 기준치 설정 / 동작 확인
	- 결과: 운영 준비가 안됐으면 릴리즈 보류

<a id="term-user-acceptance-testing"></a>
### 용어 (user acceptance testing / 사용자 인수 테스팅)
- **정의**: 자신의 필요. 요구사항, 비즈니스 프로세스 등에 맞춰 예상된 사용자가 실제 또는 시물레이션된 운영환경에서 수행하는 인수 테스팅
- **핵심 포인트**: 실제 사용자/현업이 업무 시나리오로 쓸 수 있는지 확인
- **헷갈리는 비교**:
- **예시**: 실사용자가 실제 사용 흐름으로 확인
		- 신규 사용자가 가입 화면에서 이메일 입력 -> 인증 메일 수신 -> 코드 입력 -> 가입 완료까지 자연스럽게 가능한지
	- 결과: 사용자 입장에서 불편/혼란이 크면 반려

---

<a id="section-2"></a>
# 2 SDLC 수명주기 모델 개발 방식 & 테스트 레벨 연결

- 모델 선택 기준
	- 요구 변경 가능성이 높다 -> 애자일/반복,점진/프로토타입
	- 규제/감사/계약 검수가 강하다 -> 워터플/V-model/RUP
	- 기술 리스크가 높다(신기술/성능/대규모) -> 스파이럴/RUP(아키텍쳐 선검증)
	- 배포 빈도가 높다 -> DevOps/CI-CD 전체
	- 안전/보안/생명 관련(실패 비용 큼) -> 엄격한 검증(V-model 계열 + 강한 리뷰/테스트)
<a id="term-software-development-lifecycle"></a>
### 용어 (software development lifecycle / 소프트웨어 개발 수명주기)
- **정의**: 소프트웨어 개발의 각 단계에서 수행되는 활동들 그 활동들의 논리적 시간적 관계
- **핵심 포인트**: 집을 짓는 공장
	- 소프트웨어를 만들고(개발) 전달하는 과정
	- 범위: 기획/요구사항 -> 설계 -> 구현 -> 테스트 -> 배포(릴리즈)
	- 관심사: 개발 산출물, 개발 프로세스, 품질 확보(테스트/리뷰), 일정/비용/범위 관리
- **헷갈리는 비교**: 소프트웨어 수명주기
- **예시**: 이번 기능은 스프린트로 개발하고 CI에서 테스트 돌리고 릴리즈한다.

<a id="term-software-lifecycle"></a>
### 용어 (software lifecycle / 소프트웨어 수명주기)
- **정의**: 소프트웨어 제품에 대한 구상이 시작된 시점에서부터 그 제품을 더 이상 사용하지 않아 종료되는 시점에 이르기까지 전 과정 기간
	- 개념 단계, 요구사항 단계, 설계 단계, 구현 단계, 테스트 단계, 설치 및 체크아웃 단계, 운영 및 유지보수 단계
	- 병렬 또는 점진적으로 수행
- **핵심 포인트**: 집의 평생
	- 소프트웨어가 태어나서 사라질 때까지 전체 생애
	- 범위: 구상/타당성 -> 개발 -> 배포 -> 운영/유지보수 -> 업그레이드/이행 -> 폐기(서비스종료)
	- 관심사: 운영 단계의 변경관리, 장애/인시던트, 유지보수 비용, 버전/호환성, 마이그레이션
- **헷갈리는 비교**: 소프트웨어 개발 수명주기
- **예시**: 이 시스템은 10년 운영 후 클라우드로 이관하고 구버전은 종료한다.

<a id="term-lifecycle-model"></a>
### 용어 (lifecycle model / 수명주기 모델)
- **참조**: CMMI
- **정의**: 시스템의 개발, 전달, 유지보수, 단종에 사용되는 프로세스 및 워크플로우 활동 등에 대한 설명
- **핵심 포인트**:
	- 우리 프로젝트를 어떤 방식으로 굴릴지 정하는 큰 틀(단계/반복/검증 포인트)
	- 산출물(요구/설계/코드/테스트/릴리즈)과 의사결정 게이트(승인/검수/릴리즈)를 어디에 둘 지 결정
- **헷갈리는 비교**: 소프트웨어 수명주기(제품의 평생), SDLC(개발 중심 활동)
- **예시**:
	- 공공기관 SI는 요구사항 동결 + 단계별 승인이 필요해 워터폴/V-모델을 선택
	- B2C앱은 기능이 자주 바뀌어 2주 스프린트 + 빠른 배포로 스크럼/DevOps 선택
	- 신기술/성능 미지수가 크면 리스크분석/프로토타입 검증 중심으로 스파이럴/RUP 선택

<a id="term-sequential-development-model"></a>
### 용어 (sequential development model / waterfall 순차적 개발 모델)
- **정의**: 전체 시스템이 서로 겹치지 않는 여러 개의 개별적, 연속적 단계를 통해 개발되는 개발 수명주기 모델의 한 유형
- **핵심 포인트**: 개발 수명 주기 모델 유형
	- 흐름: 요구사항 0> 설계 -> 구현 -> 테스트 -> 배포
- **헷갈리는 비교**: 애자일/반복(변경 수용), V-모델(테스트레벨 대응 강조)
- **예시**:
	- 외주 계약 SI에서 요구사항 명세서 승인 후 변경은 CR(변경요청)로만 처리
	- 테스트는 보통 후반에 몰리기 쉬워 결함 비용이 커실 수 있음

<a id="term-iterative-development-model"></a>
### 용어 (iterative development model / 반복적 개발 모델)
- **정의**: 한 프로젝트를 다수의 이터레이션으로 세분화하는 개발 수명주기 모델
	- 하나의 이터레이션은 하나의 완전한 개발 과정이며, 매 이터레이션 결과로 실행 가능한 제품이 내부 혹은 외부로 릴리즈됨
	- 이런 일리즈는 개발 중인 최종 제품의 하위 서브셋이며 이터레이션이 진행될 때마다 점진적으로 성장하여 최종 제품이 됨
- **핵심 포인트**: 기능을 전체를 완성하는 것보다 한 번에 더 나은 버전으로 반복 개발하는 것
- **헷갈리는 비교**: 점진적 개발 모델(기능을 조각으로 추가)
- **예시**:
	- 검색 기능을 한 번에 완성하지 않고 반복 개선
	- 매 이터레이션마다 작동 가능한 버전을 내부 배포하고 피드백으로 다음 반복 목표를 조정

<a id="term-incremental-development-model"></a>
### 용어 (incremental development model / 점진적 개발 모델)
- **참조**: PMBOK
- **정의**: 프로젝트 범위는 일반적으로 프로젝트 수명주기 초기에 결정되고 시간 및 비용 견적은 제품에 대한 프로젝트 팀의 이해도가 높아지면서 정기적으로 수정되는 개발 수명주기 모델
- 제품은 일련의 반복되는 주기들을 거쳐 개발되며 각 주기는 제품 기능에 무언가를 성공적으로 추가하는 증분을 전달함
- **핵심 포인트**: 기능을 조각(인크리먼트)으로 나눠서 완성된 기능을 단계별로 릴리즈
- **헷갈리는 비교**: 반복적 개발 모델(같은 기능을 개선 반복)
- **예시**:
	- 회원 기능을 인크리먼트로 쪼개 릴리즈
		- Inc1: 회원가입/로그인
		- Inc2: 비밀번호 재설정/잠금 정책
	- 각 인크리먼트는 완결된 기능 덩어리로 운영 반영 가능(기능 범위가 누적)

<a id="term-v-model"></a>
### 용어 (V-model / V-모델)
- **정의**: 소프트웨어 개발의 주요 단계들과 상응하는 테스트레벨 사이의 일대일 대응 관계를 설명하는 순차적 개발 수명주기 모델
- **핵심 포인트**: 개발 단계마다 대응하는 테스트 단계를 미리 매칭
- **헷갈리는 비교**: 워터폴(단계/순차), RUP/애자일(반복/점진)
- **예시**:
	- 전자금융/공공/규제 강한 프로젝트에서 흔함
	- 매칭 예시
		- 사용자/비즈니스 요구사항 <-> 인수 테스트
		- 시스템 요구사항 <-> 시스템 테스트
		- 아키텍처/상세 설계 <-> 통합 테스트
		- 모듈/코드 <-> 단위 테스트

<a id="term-rational-unified-process-rup"></a>
### 용어 (Rational Unified Process (RUP) / 래셔널 통합 프로세스)
- **정의**: 프로젝트 수명주기의 4가지 단계
	- 도입(Inception), 구체화(Elabration), 구축(Construction), 전이(transition) 로 구성된 반복적 소프트웨어 개발 프로세스 프레임워크
- **핵심 포인트**: 반복/점진 + 유스케이스 중심 + 아키텍처 중심
- **헷갈리는 비교**: 스크럼(가벼운 프레임), V-모델(순차/검증 대응)
- **예시**:
	- 트래픽 10배 증가 예상 + 기술스택 전환 같은 상황에서
		- 도입: 범위/비즈니스 목표/대략 견적
		- 구체화: 아키텍처 선검증
		- 구축: 기능을 반복/점진으로 구현
		- 전이: 교육/배포/운영이관

<a id="term-scrum"></a>
### 용어 (scrum / 스크럼)
- **정의**: 애자일 소프트웨어 개발에서 일반적으로 사용되는 프로젝트 관리를 위한 반복적 점진적 프레임워크
- **핵심 포인트**: 변화 수용, 짧은 주기, 지속적 피드백, 작동하는 소프트웨어
- **구성**: 역할: PO / 개발팀 / 스크럼마스터
	- 이벤트: 스프린트 계획/데일리/리뷰/회고
	- 산출: 백로그, 인크리먼트, DoD
- **헷갈리는 비교**: 익스트림 프로그래밍
- **예시**:
	- 2주 스프린트 운영
		- 스프린트 계획: 로그인 개선 스토리 8개 선정
		- 데일리: 장애/블로커 공유
		- 리뷰: 실제 동작 데모 + PO 승인
		- 회고: QA 늦게 붙어서 결함 많이 났다 -> 다음 스프린트부터 PR 머지 조건에 테스트 추가

<a id="term-extreme-programming-xp"></a>
### 용어 (Extreme Programming (XP) / 익스트림 프로그래밍)
- **정의**: 짝 프로그래밍, 철저한 코드 리뷰, 모든 코드에 대한 단위 테스팅, 간단하고 명확한 코드 등과 같은 실천법을 핵심으로 삼는 소프트웨어 공학 방법론
- **핵심 포인트**: 엔지니어링 실천법이 강함, TDD, Pair programming, Continuous Intergration
	- 테스트가 문서가 아니라 코드(자동화)로 남는 문화
- **헷갈리는 비교**: 스크럼
- **예시**:
	- 결제 모듈 개발에서 XP 적용
		- 개잘 전 테스트 작성(TDD) -> 구현 -> 리팩토링
		- PR 머지 조건: 단위테스트 90% 이상, 정적분석 경고 0
		- Pair Programming으로 결제 예외/경계값을 함께 설계

<a id="term-extreme-programming-spiral"></a>
### 용어 (Spiral / 리스크 중심 반복)
- **정의**: 반복 루프
	- 흐름: 목표 설정 -> 리스크 분석/대응 -> 개발/검증 -> 평가/다음 계획
- **핵심 포인트**: 리스크 기반 테스팅이 자연스럽게 녹아듦, 기능 개발보다 리스크 제거가 매 회전의 중심이 됨
- **헷갈리는 비교**: 스크럼(주기/피드백), RUP(단계/산출물 구조)
- **예시**:
	- 실시간 대규모 트래픽 처리 서비스
		- 1회전: 목표(동시 5만) -> 리스크(병목/DB락) -> POC(부하테스트) -> 결과 평가

<a id="term-burndown-chart"></a>
### 용어 (burndown chart / 번다운 차트)
- **정의**: 이터레이션의 시간 대비 잔여 작업을 나타내는 차트
	- X축: 스프린트 일수
	- Y축: 남은 작업(일반적으로 추정된 엔지니어링 시간이나 스토리 포인트)
- **핵심 포인트**: 스프린트가 계획대로 소진되고 있는지 시각적으로 확인
	- 급격한 평탄화는 블로커/과도한 WIP/추정 실패 신호
- **헷갈리는 비교**: 번업(burn-up: 완료량 누적), 누적흐름도(CFD)
- **예시**:
	- 스프린트 10일 중 5일 째인데 잔여 스토리포인트가 거의 안 줄어듦
		- 원인: 테스트 환경 지연 + PR 리뷰 병목
		- 대응: 테스트 환경 우선 확보, PR 리뷰 SLA 설정, 스코프 재조명

<a id="term-milestone"></a>
### 용어 (milestone / 마일스톤)
- **정의**: 정해진 (중간)산출물과 결과가 준비완료되어야하는 프로젝트의 특정 시점
- **핵심 포인트**: 진척의 체크포인트로 산출물 승인/의사결정이 붙음
	- 일정관리에서 WBS와 함께 필수 완료 기준으로 사용
- **헷갈리는 비교**: 데드라인(마감일), 스프린트 종료(반복 이벤트)
- **예시**:
	- M1: 요구사항서 승인 완료(변경관리 시작)
	- M2: 아키텍처/보안 설계 리뷰 통과
	- M3: 통합테스트 종료(치명결함0, 주요결함 <= n)

<a id="term-retrospective-meeting"></a>
### 용어 (retrospective meeting / 회고 회의)
- **정의**: 프로젝트가 종료될 때 프로젝트 팀원들이 그동안의 프로젝트를 평가하고 다음 프로젝트에 적용할 수 있는 교훈을 공유하는 회의
- **핵심 포인트**: 개선 실험을 정하는 자리
- **헷갈리는 비교**: 프로젝트 종료 후 회의(종결 보고)
- **예시**: 이번 스프린트 문제: 결함이 후반에 몰림
	- 원인: QA가 스프린트 후반에만 참여, 요구사항 AC가 불명확
	- 개선: 스토리 작성 시 AC 필수 + PR에 테스트케이스 링크 룰 도입
	- 다음 스프린트에서 결함 유입률/재오픈률로 효과 측정

---

<a id="section-3"></a>
# 3 정적 테스트 리뷰 감사 흐름

<a id="term-static-testing"></a>
### 용어 (static testing / 정적 테스팅)
- **정의**: 코드를 실행하지 않은 상태로 작업 산출물을 테스팅하는 것
- **핵심 포인트**: 실행없이 결함을 조기에 잡는 활동 
	- 대표방식: 리뷰(사람)+ 정적분석(도구)
	- 결과물: 코멘트, 이슈/결함 후보, 개선 권고, 승인/반려 기록
- **헷갈리는 비교**: 동적 테스팅
- **예시**:
	- 요구사항 문서에서 빠르게 같은 애매한 표현 발견 -> 95퍼센타일 1초 이내로 수정 권고

<a id="term-review"></a>
### 용어 (review / 리뷰)
- **참조**: IEEE 1028
- **정의**: 이슈를 발견하고 개선 방법을 제공하기 위해 한 명 이상이 작업 산출물 또는 프로세스를 평가하는 정적 테스팅의 한 유형
- **핵심 포인트**:
	- 목적: 결함 탐지 + 품질 향상 + 공통 이해/표준 정렬
	- 대상: 요구사항, 설계서, 테스트 케이스, 코드, 운영 절차 등 산출물 전부
- **헷갈리는 비교**: 인스펙션(가장 엄격한 공식 리뷰), 워커스로우(작성자 주도 설명형)
- **예시**:
	- 회원가입 이메일 인증 스펙 리뷰에서 예외 케이스 누락 발견

<a id="term-formal-review"></a>
### 용어 (formal review / 공식 리뷰)
- **참조**: ISO 20246
- **정의**: 공식 산출물로 정의된 프로세스를 따르는 리뷰 유형
- **핵심 포인트**: 문서화된 절차/역할/기준이 존재
- **헷갈리는 비교**: 비공식 리뷰, ad hoc(즉흥 개별)
- **예시**: 배포 전 릴리즈 리뷰를 공식 프로세스로 수행: 참가자/체크리스트/결론 기록 남김

<a id="term-informal-review"></a>
### 용어 (informal review / 비공식 리뷰)
- **참조**: ISO 20246
- **정의**: 공식(문서화된) 절차 없이 진행되는 리뷰의 유형
- **핵심 포인트**: 빠르고 가볍게 수행(메신저/구두/간단 PR 코멘트)
- **헷갈리는 비교**: formal review, peer review
- **예시**:
	- 이 로직 위험해 보여요 PR 댓글로 개선 제안

<a id="term-informal-group-review"></a>
### 용어 (informal group review / 비공식 집단 리뷰)
- **참조**: ISO 20246
- **정의**: 3명 이상의 인원으로 수행되는 비공식 리뷰
- **핵심 포인트**: 여러 관점(개발/QA/기획/운영)으로 빠르게 리스크를 발견
- **헷갈리는 비교**:
- **예시**: 신규 기능 스펙 초안을 30분 회의로 훑고 누락사항만 정리

<a id="term-ad-hoc-reviewing"></a>
### 용어 (ad hoc reviewing / 애드혹 리뷰)
- **참조**: ISO 20246
- **정의**: 공식 프로세스없이 독립된 검토자에 의해 비공식으로 실행되는 리뷰 기법
- **핵심 포인트**: 체크리스트나 역할 없이 그때그때 경험으로 보는 방식
- **헷갈리는 비교**: 체크리스트 베이스 리뷰
- **예시**: 급한 핫픽스 PR을 시니어가 빠르게 훑고 치명 이슈만 잡아 머지

<a id="term-peer-review"></a>
### 용어 (peer review / 동료 리뷰)
- **참조**: ISO 20246
- **정의**: 동일 작업을 수행할 자격이 있는 다른 사람이 작업 산출물에 대해 수행하는 리뷰
- **핵심 포인트**:
- **헷갈리는 비교**:
- **예시**:

<a id="term-walkthrough"></a>
### 용어 (walkthrough / 워크스루)
- **참조**: ISO 20246
- **정의**: 작성자가 작업 산출물에 대한 리뷰를 주도하고 참가자들은 발생 가능 이슈에 대한 질문과 의견을 제시하는 리뷰 유형
- **핵심 포인트**:
- **헷갈리는 비교**: 구조적 워크스루
- **예시**:

<a id="term-inspection"></a>
### 용어 (inspection / 인스펙션)
- **참조**: ISO 20246
- **정의**: 작업 산출물의 이슈를 식별하기 위한 공식 리뷰 유형. 리뷰 프로세스와 소프트웨어 개발 프로세스를 개선하는데 필요한 정보를 제공
- **핵심 포인트**:
- **헷갈리는 비교**:
- **예시**:

<a id="term-technical-review"></a>
### 용어 (technical review / 기술적 리뷰)
- **참조**: Gilb and Graham, IEEE 1028
- **정의**: 기술 자격을 갖춘 인원으로 구성된 팀에 의해 수행되는 공식적인 리뷰의 한 유형. 작업 산출물이 의도한 용도에 적합한지 적합성을 확인하고 명세 및 표준과 불일치를 식별
- **핵심 포인트**:
- **헷갈리는 비교**:
- **예시**:

<a id="term-checklist-based-reviewing"></a>
### 용어 (checklist-based reviewing / 체크리스트 기반 리뷰)
- **참조**: ISO 20246
- **정의**: 질문 목록이나 확인해야 하는 특성을 기반으로 수행하는 리뷰 기법
- **핵심 포인트**:
- **헷갈리는 비교**:
- **예시**:

<a id="term-perspective-based-reading"></a>
### 용어 (perspective-based reading / 관점 기반 읽기)
- **참조**: ISO 20246
- **정의**: 여러 관점에서 작업 산출물을 평가하는 리뷰 기법
- **핵심 포인트**:
- **헷갈리는 비교**: 관점 기반 리뷰
- **예시**:

<a id="term-perspective-based-reviewing"></a>
### 용어 (perspective-based reviewing / 관점 기반 리뷰)
- **참조**:
- **정의**:
- **핵심 포인트**:
- **헷갈리는 비교**:
- **예시**:

<a id="term-role-based-reviewing"></a>
### 용어 (role-based reviewing / 역할 기반 리뷰)
- **참조**: ISO 20246
- **정의**: 리뷰어가 다른 이해관계자의 역할 관점에서 작업 산출물을 평가하는 리뷰 기법
- **핵심 포인트**:
- **헷갈리는 비교**:
- **예시**:

<a id="term-scenario-based-reviewing"></a>
### 용어 (scenario-based reviewing / 시나리오 기반 리뷰)
- **참조**: ISO 20246
- **정의**: 특정 시나리오를 지원하는 작업 산출물의 능력을 판단해가면서 진행하는 리뷰 기법
- **핵심 포인트**:
- **헷갈리는 비교**:
- **예시**:

<a id="term-review-plan"></a>
### 용어 (review plan / 리뷰 계획서)
- **참조**:
- **정의**: 리뷰 활동의 일정, 리소스 접근법 등을 설명하는 문서
	- 즉 리뷰 계획 프로세스에 대한 기록
	- 리뷰 대상 문서와 코드가 지정되어있을 뿐아니라 사용하게 될 리뷰 유형과 리뷰 참여자, 공식 리뷰에서 적용해야할 시작/완료 조건. 그 선택에 대한 근거 등이 포함됨.ㅣ
- **핵심 포인트**:
- **헷갈리는 비교**:
- **예시**:

<a id="term-reviewer"></a>
### 용어 (reviewer / 리뷰어)
- **참조**: ISO 20246
- **정의**: 작업 산출물의 이슈를 식별하는 리뷰 작업 참여자
- **핵심 포인트**:
- **헷갈리는 비교**: 확인자, 검사자
- **예시**:

<a id="term-facilitator"></a>
### 용어 (facilitator / 촉진자)
- **참조**: IEEE 1028
- **정의**: 인스펙션이나 리뷰 프로세스를 책임지고 있는 리더 및 주요 담당자
- **핵심 포인트**:
- **헷갈리는 비교**:
- **예시**:

<a id="term-moderator"></a>
### 용어 (moderator / 중재자)
- **정의**: 사용성 테스트 세션을 수행하는 중립적인 사람
- **핵심 포인트**:
- **헷갈리는 비교**: 인스펙션 리더
- **예시**:

<a id="term-scribe"></a>
### 용어 (scribe / 서기)
- **참조**: IEEE 1028
- **정의**: 리뷰 회의 중에 정보를 기록하는 사람
- **핵심 포인트**:
- **헷갈리는 비교**: 기록자
- **예시**:

<a id="term-audit"></a>
### 용어 (audit / 감사)
- **참조**: IEEE 1028
- **정의**: 명세, 표준, 계약상의 합의사항, 그 밖의 기준에 대한 준수 여부를 평가하고자 제 3자가 수행하는 작업 산출물.
	- 프로세스 또는 프로세스 집합에 대한 독립적인 검사
- **핵심 포인트**:
- **헷갈리는 비교**:
- **예시**:

<a id="term-finding"></a>
### 용어 (finding / 발견)
- **정의**: 어떤 중요한 이슈나 문제, 기회를 식별하는 평가의 결과
- **핵심 포인트**:
- **헷갈리는 비교**:
- **예시**:

---

<a id="section-4"></a>
# 4 결함 장애 인시던트 & 디버깅 이슈 관리 흐름

<a id="term-anomaly"></a>
### 용어 (anomaly / 이상 현상)
- **참조**:
- **정의**:
- **핵심 포인트**:
- **헷갈리는 비교**:
- **예시**:

<a id="term-defect"></a>
### 용어 (defect / 결함)
- **참조**:
- **정의**:
- **핵심 포인트**:
- **헷갈리는 비교**:
- **예시**:

<a id="term-defect-density"></a>
### 용어 (defect density / 결함 밀도)
- **참조**:
- **정의**:
- **핵심 포인트**:
- **헷갈리는 비교**:
- **예시**:

<a id="term-defect-report"></a>
### 용어 (defect report / 결함 보고서)
- **참조**:
- **정의**:
- **핵심 포인트**:
- **헷갈리는 비교**:
- **예시**:

<a id="term-defect-management"></a>
### 용어 (defect management / 결함 관리)
- **참조**:
- **정의**:
- **핵심 포인트**:
- **헷갈리는 비교**:
- **예시**:

<a id="term-defect-management-tool"></a>
### 용어 (defect management tool / 결함 관리 도구)
- **참조**:
- **정의**:
- **핵심 포인트**:
- **헷갈리는 비교**:
- **예시**:

<a id="term-error"></a>
### 용어 (error / 오류)
- **참조**:
- **정의**:
- **핵심 포인트**:
- **헷갈리는 비교**:
- **예시**:

<a id="term-failure"></a>
### 용어 (failure / 장애)
- **참조**:
- **정의**:
- **핵심 포인트**:
- **헷갈리는 비교**:
- **예시**:

<a id="term-failure-rate"></a>
### 용어 (failure rate / 장애율)
- **참조**:
- **정의**:
- **핵심 포인트**:
- **헷갈리는 비교**:
- **예시**:

<a id="term-problem"></a>
### 용어 (problem / 문제)
- **참조**:
- **정의**:
- **핵심 포인트**:
- **헷갈리는 비교**:
- **예시**:

<a id="term-incident-report"></a>
### 용어 (incident report / 인시던트 보고서)
- **참조**:
- **정의**:
- **핵심 포인트**:
- **헷갈리는 비교**:
- **예시**:

<a id="term-debugging"></a>
### 용어 (debugging / 디버깅)
- **참조**:
- **정의**:
- **핵심 포인트**:
- **헷갈리는 비교**:
- **예시**:

<a id="term-root-cause"></a>
### 용어 (root cause / 근본 원인)
- **참조**:
- **정의**:
- **핵심 포인트**:
- **헷갈리는 비교**:
- **예시**:

<a id="term-root-cause-analysis"></a>
### 용어 (root cause analysis / 근본 원인 분석)
- **참조**:
- **정의**:
- **핵심 포인트**:
- **헷갈리는 비교**:
- **예시**:

<a id="term-severity"></a>
### 용어 (severity / 심각도)
- **참조**:
- **정의**:
- **핵심 포인트**:
- **헷갈리는 비교**:
- **예시**:

<a id="term-priority"></a>
### 용어 (priority / 우선순위)
- **참조**:
- **정의**:
- **핵심 포인트**:
- **헷갈리는 비교**:
- **예시**:

<a id="term-regression"></a>
### 용어 (regression / 리그레션)
- **참조**:
- **정의**:
- **핵심 포인트**:
- **헷갈리는 비교**:
- **예시**:

<a id="term-regression-testing"></a>
### 용어 (regression testing / 리그레션 테스팅)
- **참조**:
- **정의**:
- **핵심 포인트**:
- **헷갈리는 비교**:
- **예시**:

<a id="term-confirmation-testing"></a>
### 용어 (confirmation testing / 확인 테스팅)
- **참조**:
- **정의**:
- **핵심 포인트**:
- **헷갈리는 비교**:
- **예시**:

---

<a id="section-5"></a>
# 5 테스트 프로세스 ISO 29119 흐름 & 산출물 Testware

<a id="term-testing"></a>
### 용어 (testing / 테스팅)
- **참조**:
- **정의**:
- **핵심 포인트**:
- **헷갈리는 비교**:
- **예시**:

<a id="term-test"></a>
### 용어 (test / 테스트)
- **참조**:
- **정의**:
- **핵심 포인트**:
- **헷갈리는 비교**:
- **예시**:

<a id="term-test-process"></a>
### 용어 (test process / 테스트 프로세스)
- **참조**:
- **정의**:
- **핵심 포인트**:
- **헷갈리는 비교**:
- **예시**:

<a id="term-test-management"></a>
### 용어 (test management / 테스트 관리)
- **참조**:
- **정의**:
- **핵심 포인트**:
- **헷갈리는 비교**:
- **예시**:

<a id="term-test-control"></a>
### 용어 (test control / 테스트 제어)
- **참조**:
- **정의**:
- **핵심 포인트**:
- **헷갈리는 비교**:
- **예시**:

<a id="term-test-monitoring"></a>
### 용어 (test monitoring / 테스트 모니터링)
- **참조**:
- **정의**:
- **핵심 포인트**:
- **헷갈리는 비교**:
- **예시**:

<a id="term-test-policy"></a>
### 용어 (test policy / 테스트 정책)
- **참조**:
- **정의**:
- **핵심 포인트**:
- **헷갈리는 비교**:
- **예시**:

<a id="term-test-strategy"></a>
### 용어 (test strategy / 테스트 전략)
- **참조**:
- **정의**:
- **핵심 포인트**:
- **헷갈리는 비교**:
- **예시**:

<a id="term-test-approach"></a>
### 용어 (test approach / 테스트 접근법)
- **참조**:
- **정의**:
- **핵심 포인트**:
- **헷갈리는 비교**:
- **예시**:

<a id="term-test-plan"></a>
### 용어 (test plan / 테스트 계획서)
- **참조**:
- **정의**:
- **핵심 포인트**:
- **헷갈리는 비교**:
- **예시**:

<a id="term-master-test-plan"></a>
### 용어 (master test plan / 마스터 테스트 계획)
- **참조**:
- **정의**:
- **핵심 포인트**:
- **헷갈리는 비교**:
- **예시**:

<a id="term-test-planning"></a>
### 용어 (test planning / 테스트 계획)
- **참조**:
- **정의**:
- **핵심 포인트**:
- **헷갈리는 비교**:
- **예시**:

<a id="term-entry-criteria"></a>
### 용어 (entry criteria / 시작 조건)
- **참조**:
- **정의**:
- **핵심 포인트**:
- **헷갈리는 비교**:
- **예시**:

<a id="term-exit-criteria"></a>
### 용어 (exit criteria / 완료 조건)
- **참조**:
- **정의**:
- **핵심 포인트**:
- **헷갈리는 비교**:
- **예시**:

<a id="term-test-analysis"></a>
### 용어 (test analysis / 테스트 분석)
- **참조**:
- **정의**:
- **핵심 포인트**:
- **헷갈리는 비교**:
- **예시**:

<a id="term-test-condition"></a>
### 용어 (test condition / 테스트 컨디션)
- **참조**:
- **정의**:
- **핵심 포인트**:
- **헷갈리는 비교**:
- **예시**:

<a id="term-test-objective"></a>
### 용어 (test objective / 테스트 목적)
- **참조**:
- **정의**:
- **핵심 포인트**:
- **헷갈리는 비교**:
- **예시**:

<a id="term-test-design"></a>
### 용어 (test design / 테스트 설계)
- **참조**:
- **정의**:
- **핵심 포인트**:
- **헷갈리는 비교**:
- **예시**:

<a id="term-test-implementation"></a>
### 용어 (test implementation / 테스트 구현)
- **참조**:
- **정의**:
- **핵심 포인트**:
- **헷갈리는 비교**:
- **예시**:

<a id="term-test-execution"></a>
### 용어 (test execution / 테스트 실행)
- **참조**:
- **정의**:
- **핵심 포인트**:
- **헷갈리는 비교**:
- **예시**:

<a id="term-test-completion"></a>
### 용어 (test completion / 테스트 완료)
- **참조**:
- **정의**:
- **핵심 포인트**:
- **헷갈리는 비교**:
- **예시**:

<a id="term-test-case"></a>
### 용어 (test case / 테스트 케이스)
- **참조**:
- **정의**:
- **핵심 포인트**:
- **헷갈리는 비교**:
- **예시**:

<a id="term-high-level-test-case"></a>
### 용어 (high-level test case / 상위 수준 테스트 케이스)
- **참조**:
- **정의**:
- **핵심 포인트**:
- **헷갈리는 비교**:
- **예시**:

<a id="term-low-level-test-case"></a>
### 용어 (low-level test case / 하위 수준 테스트 케이스)
- **참조**:
- **정의**:
- **핵심 포인트**:
- **헷갈리는 비교**:
- **예시**:

<a id="term-precondition"></a>
### 용어 (precondition / 사전조건)
- **참조**:
- **정의**:
- **핵심 포인트**:
- **헷갈리는 비교**:
- **예시**:

<a id="term-postcondition"></a>
### 용어 (postcondition / 사후조건)
- **참조**:
- **정의**:
- **핵심 포인트**:
- **헷갈리는 비교**:
- **예시**:

<a id="term-test-data"></a>
### 용어 (test data / 테스트 데이터)
- **참조**:
- **정의**:
- **핵심 포인트**:
- **헷갈리는 비교**:
- **예시**:

<a id="term-test-input"></a>
### 용어 (test input / 테스트 입력)
- **참조**:
- **정의**:
- **핵심 포인트**:
- **헷갈리는 비교**:
- **예시**:

<a id="term-input"></a>
### 용어 (input / 입력)
- **참조**:
- **정의**:
- **핵심 포인트**:
- **헷갈리는 비교**:
- **예시**:

<a id="term-output"></a>
### 용어 (output / 아웃풋)
- **참조**:
- **정의**:
- **핵심 포인트**:
- **헷갈리는 비교**:
- **예시**:

<a id="term-expected-result"></a>
### 용어 (expected result / 기대 결과)
- **참조**:
- **정의**:
- **핵심 포인트**:
- **헷갈리는 비교**:
- **예시**:

<a id="term-actual-result"></a>
### 용어 (actual result / 실제 결과)
- **참조**:
- **정의**:
- **핵심 포인트**:
- **헷갈리는 비교**:
- **예시**:

<a id="term-result"></a>
### 용어 (result / 결과)
- **참조**:
- **정의**:
- **핵심 포인트**:
- **헷갈리는 비교**:
- **예시**:

<a id="term-pass"></a>
### 용어 (pass / 합격)
- **참조**:
- **정의**:
- **핵심 포인트**:
- **헷갈리는 비교**:
- **예시**:

<a id="term-fail"></a>
### 용어 (fail / 불합격)
- **참조**:
- **정의**:
- **핵심 포인트**:
- **헷갈리는 비교**:
- **예시**:

<a id="term-test-oracle"></a>
### 용어 (test oracle / 테스트 오라클)
- **참조**:
- **정의**:
- **핵심 포인트**:
- **헷갈리는 비교**:
- **예시**:

<a id="term-test-procedure"></a>
### 용어 (test procedure / 테스트 절차)
- **참조**:
- **정의**:
- **핵심 포인트**:
- **헷갈리는 비교**:
- **예시**:

<a id="term-test-script"></a>
### 용어 (test script / 테스트 스크립트)
- **참조**:
- **정의**:
- **핵심 포인트**:
- **헷갈리는 비교**:
- **예시**:

<a id="term-test-suite"></a>
### 용어 (test suite / 테스트 스위트)
- **참조**:
- **정의**:
- **핵심 포인트**:
- **헷갈리는 비교**:
- **예시**:

<a id="term-test-cycle"></a>
### 용어 (test cycle / 테스트 주기)
- **참조**:
- **정의**:
- **핵심 포인트**:
- **헷갈리는 비교**:
- **예시**:

<a id="term-test-schedule"></a>
### 용어 (test schedule / 테스트 일정)
- **참조**:
- **정의**:
- **핵심 포인트**:
- **헷갈리는 비교**:
- **예시**:

<a id="term-test-execution-schedule"></a>
### 용어 (test execution schedule / 테스트 실행 일정)
- **참조**:
- **정의**:
- **핵심 포인트**:
- **헷갈리는 비교**:
- **예시**:

<a id="term-test-reporting"></a>
### 용어 (test reporting / 테스트 보고)
- **참조**:
- **정의**:
- **핵심 포인트**:
- **헷갈리는 비교**:
- **예시**:

<a id="term-test-report"></a>
### 용어 (test report / 테스트 보고서)
- **참조**:
- **정의**:
- **핵심 포인트**:
- **헷갈리는 비교**:
- **예시**:

<a id="term-test-progress-report"></a>
### 용어 (test progress report / 테스트 진행상황 보고서)
- **참조**:
- **정의**:
- **핵심 포인트**:
- **헷갈리는 비교**:
- **예시**:

<a id="term-test-summary-report"></a>
### 용어 (test summary report / 테스트 요약 보고서)
- **참조**:
- **정의**:
- **핵심 포인트**:
- **헷갈리는 비교**:
- **예시**:

<a id="term-testware"></a>
### 용어 (testware / 테스트웨어)
- **참조**:
- **정의**:
- **핵심 포인트**:
- **헷갈리는 비교**:
- **예시**:

<a id="term-test-infrastructure"></a>
### 용어 (test infrastructure / 테스트 인프라)
- **참조**:
- **정의**:
- **핵심 포인트**:
- **헷갈리는 비교**:
- **예시**:

<a id="term-test-environment"></a>
### 용어 (test environment / 테스트 환경)
- **참조**:
- **정의**:
- **핵심 포인트**:
- **헷갈리는 비교**:
- **예시**:

---

<a id="section-6"></a>
# 6 테스트 설계 기법 블랙박스 경험 모델

## 6-1 블랙박스 명세 기반

<a id="term-black-box-test-technique"></a>
### 용어 (black-box test technique / 블랙박스 테스트 기법)
- **참조**:
- **정의**:
- **핵심 포인트**:
- **헷갈리는 비교**:
- **예시**:

<a id="term-equivalence-partition"></a>
### 용어 (equivalence partition / 동등 분할)
- **참조**:
- **정의**:
- **핵심 포인트**:
- **헷갈리는 비교**:
- **예시**:

<a id="term-equivalence-partitioning"></a>
### 용어 (equivalence partitioning / 동등 분할 기법)
- **참조**:
- **정의**:
- **핵심 포인트**:
- **헷갈리는 비교**:
- **예시**:

<a id="term-boundary-value"></a>
### 용어 (boundary value / 경계값)
- **참조**:
- **정의**:
- **핵심 포인트**:
- **헷갈리는 비교**:
- **예시**:

<a id="term-boundary-value-analysis"></a>
### 용어 (boundary value analysis / 경계값 분석)
- **참조**:
- **정의**:
- **핵심 포인트**:
- **헷갈리는 비교**:
- **예시**:

<a id="term-decision-table"></a>
### 용어 (decision table / 결정 테이블)
- **참조**:
- **정의**:
- **핵심 포인트**:
- **헷갈리는 비교**:
- **예시**:

<a id="term-decision-table-testing"></a>
### 용어 (decision table testing / 결정 테이블 테스팅)
- **참조**:
- **정의**:
- **핵심 포인트**:
- **헷갈리는 비교**:
- **예시**:

<a id="term-state-diagram"></a>
### 용어 (state diagram / 상태 다이어그램)
- **참조**:
- **정의**:
- **핵심 포인트**:
- **헷갈리는 비교**:
- **예시**:

<a id="term-state-transition"></a>
### 용어 (state transition / 상태 전이)
- **참조**:
- **정의**:
- **핵심 포인트**:
- **헷갈리는 비교**:
- **예시**:

<a id="term-state-transition-testing"></a>
### 용어 (state transition testing / 상태 전이 테스팅)
- **참조**:
- **정의**:
- **핵심 포인트**:
- **헷갈리는 비교**:
- **예시**:

<a id="term-use-case"></a>
### 용어 (use case / 유스케이스)
- **참조**:
- **정의**:
- **핵심 포인트**:
- **헷갈리는 비교**:
- **예시**:

<a id="term-use-case-testing"></a>
### 용어 (use case testing / 유스케이스 테스팅)
- **참조**:
- **정의**:
- **핵심 포인트**:
- **헷갈리는 비교**:
- **예시**:

## 6-2 경험 기반

<a id="term-experience-based-testing"></a>
### 용어 (experience-based testing / 경험 기반 테스팅)
- **참조**:
- **정의**:
- **핵심 포인트**:
- **헷갈리는 비교**:
- **예시**:

<a id="term-experience-based-test-technique"></a>
### 용어 (experience-based test technique / 경험 기반 테스트 기법)
- **참조**:
- **정의**:
- **핵심 포인트**:
- **헷갈리는 비교**:
- **예시**:

<a id="term-checklist-based-testing"></a>
### 용어 (checklist-based testing / 체크리스트 기반 테스팅)
- **참조**:
- **정의**:
- **핵심 포인트**:
- **헷갈리는 비교**:
- **예시**:

<a id="term-error-guessing"></a>
### 용어 (error guessing / 오류 추정)
- **참조**:
- **정의**:
- **핵심 포인트**:
- **헷갈리는 비교**:
- **예시**:

<a id="term-exploratory-testing"></a>
### 용어 (exploratory testing / 탐색적 테스팅)
- **참조**:
- **정의**:
- **핵심 포인트**:
- **헷갈리는 비교**:
- **예시**:

<a id="term-session-based-testing"></a>
### 용어 (session-based testing / 세션 기반 테스팅)
- **참조**:
- **정의**:
- **핵심 포인트**:
- **헷갈리는 비교**:
- **예시**:

<a id="term-test-charter"></a>
### 용어 (test charter / 테스트 차터)
- **참조**:
- **정의**:
- **핵심 포인트**:
- **헷갈리는 비교**:
- **예시**:

<a id="term-test-session"></a>
### 용어 (test session / 테스트 세션)
- **참조**:
- **정의**:
- **핵심 포인트**:
- **헷갈리는 비교**:
- **예시**:

## 6-3 모델 데이터 기반

<a id="term-model-based-testing-mbt"></a>
### 용어 (model-based testing (MBT) / 모델 기반 테스팅)
- **참조**:
- **정의**:
- **핵심 포인트**:
- **헷갈리는 비교**:
- **예시**:

<a id="term-data-driven-testing"></a>
### 용어 (data-driven testing / 데이터 주도 테스팅)
- **참조**:
- **정의**:
- **핵심 포인트**:
- **헷갈리는 비교**:
- **예시**:

<a id="term-keyword-driven-testing"></a>
### 용어 (keyword-driven testing / 키워드 주도 테스팅)
- **참조**:
- **정의**:
- **핵심 포인트**:
- **헷갈리는 비교**:
- **예시**:

---

<a id="section-7"></a>
# 7 화이트박스 구조 기반 & 커버리지 측정

<a id="term-white-box-testing"></a>
### 용어 (white-box testing / 화이트박스 테스팅)
- **참조**:
- **정의**:
- **핵심 포인트**:
- **헷갈리는 비교**:
- **예시**:

<a id="term-white-box-test-technique"></a>
### 용어 (white-box test technique / 화이트박스 테스트 기법)
- **참조**:
- **정의**:
- **핵심 포인트**:
- **헷갈리는 비교**:
- **예시**:

<a id="term-statement"></a>
### 용어 (statement / 구문)
- **참조**:
- **정의**:
- **핵심 포인트**:
- **헷갈리는 비교**:
- **예시**:

<a id="term-executable-statement"></a>
### 용어 (executable statement / 실행문)
- **참조**:
- **정의**:
- **핵심 포인트**:
- **헷갈리는 비교**:
- **예시**:

<a id="term-exercised"></a>
### 용어 (exercised / 실행된)
- **참조**:
- **정의**:
- **핵심 포인트**:
- **헷갈리는 비교**:
- **예시**:

<a id="term-statement-testing"></a>
### 용어 (statement testing / 구문 테스팅)
- **참조**:
- **정의**:
- **핵심 포인트**:
- **헷갈리는 비교**:
- **예시**:

<a id="term-statement-coverage"></a>
### 용어 (statement coverage / 구문 커버리지)
- **참조**:
- **정의**:
- **핵심 포인트**:
- **헷갈리는 비교**:
- **예시**:

<a id="term-decision"></a>
### 용어 (decision / 결정문)
- **참조**:
- **정의**:
- **핵심 포인트**:
- **헷갈리는 비교**:
- **예시**:

<a id="term-decision-outcome"></a>
### 용어 (decision outcome / 결정 결과값)
- **참조**:
- **정의**:
- **핵심 포인트**:
- **헷갈리는 비교**:
- **예시**:

<a id="term-decision-testing"></a>
### 용어 (decision testing / 결정 테스팅)
- **참조**:
- **정의**:
- **핵심 포인트**:
- **헷갈리는 비교**:
- **예시**:

<a id="term-decision-coverage"></a>
### 용어 (decision coverage / 결정 커버리지)
- **참조**:
- **정의**:
- **핵심 포인트**:
- **헷갈리는 비교**:
- **예시**:

<a id="term-condition"></a>
### 용어 (condition / 조건)
- **참조**:
- **정의**:
- **핵심 포인트**:
- **헷갈리는 비교**:
- **예시**:

<a id="term-control-flow"></a>
### 용어 (control flow / 제어 흐름)
- **참조**:
- **정의**:
- **핵심 포인트**:
- **헷갈리는 비교**:
- **예시**:

<a id="term-path"></a>
### 용어 (path / 경로)
- **참조**:
- **정의**:
- **핵심 포인트**:
- **헷갈리는 비교**:
- **예시**:

<a id="term-data-flow"></a>
### 용어 (data flow / 데이터 흐름)
- **참조**:
- **정의**:
- **핵심 포인트**:
- **헷갈리는 비교**:
- **예시**:

<a id="term-structural-coverage"></a>
### 용어 (structural coverage / 구조적 커버리지)
- **참조**:
- **정의**:
- **핵심 포인트**:
- **헷갈리는 비교**:
- **예시**:

<a id="term-code-coverage"></a>
### 용어 (code coverage / 코드 커버리지)
- **참조**:
- **정의**:
- **핵심 포인트**:
- **헷갈리는 비교**:
- **예시**:

<a id="term-coverage"></a>
### 용어 (coverage / 커버리지)
- **참조**:
- **정의**:
- **핵심 포인트**:
- **헷갈리는 비교**:
- **예시**:

<a id="term-coverage-item"></a>
### 용어 (coverage item / 커버리지 항목)
- **참조**:
- **정의**:
- **핵심 포인트**:
- **헷갈리는 비교**:
- **예시**:

<a id="term-coverage-tool"></a>
### 용어 (coverage tool / 커버리지 도구)
- **참조**:
- **정의**:
- **핵심 포인트**:
- **헷갈리는 비교**:
- **예시**:

---

<a id="section-8"></a>
# 8 테스트 도구 자동화 하네스 실행 지원

<a id="term-test-tool"></a>
### 용어 (test tool / 테스트 도구)
- **참조**:
- **정의**:
- **핵심 포인트**:
- **헷갈리는 비교**:
- **예시**:

<a id="term-test-management-tool"></a>
### 용어 (test management tool / 테스트 관리 도구)
- **참조**:
- **정의**:
- **핵심 포인트**:
- **헷갈리는 비교**:
- **예시**:

<a id="term-requirements-management-tool"></a>
### 용어 (requirements management tool / 요구사항 관리 도구)
- **참조**:
- **정의**:
- **핵심 포인트**:
- **헷갈리는 비교**:
- **예시**:

<a id="term-defect-management-tool"></a>
### 용어 (defect management tool / 결함 관리 도구)
- **참조**:
- **정의**:
- **핵심 포인트**:
- **헷갈리는 비교**:
- **예시**:

<a id="term-test-execution-tool"></a>
### 용어 (test execution tool / 테스트 실행 도구)
- **참조**:
- **정의**:
- **핵심 포인트**:
- **헷갈리는 비교**:
- **예시**:

<a id="term-performance-testing-tool"></a>
### 용어 (performance testing tool / 성능 테스팅 도구)
- **참조**:
- **정의**:
- **핵심 포인트**:
- **헷갈리는 비교**:
- **예시**:

<a id="term-test-data-preparation-tool"></a>
### 용어 (test data preparation tool / 테스트 데이터 준비 도구)
- **참조**:
- **정의**:
- **핵심 포인트**:
- **헷갈리는 비교**:
- **예시**:

<a id="term-test-design-tool"></a>
### 용어 (test design tool / 테스트 설계 도구)
- **참조**:
- **정의**:
- **핵심 포인트**:
- **헷갈리는 비교**:
- **예시**:

<a id="term-dynamic-analysis"></a>
### 용어 (dynamic analysis / 동적 분석)
- **참조**:
- **정의**:
- **핵심 포인트**:
- **헷갈리는 비교**:
- **예시**:

<a id="term-dynamic-analysis-tool"></a>
### 용어 (dynamic analysis tool / 동적 분석 도구)
- **참조**:
- **정의**:
- **핵심 포인트**:
- **헷갈리는 비교**:
- **예시**:

<a id="term-monitoring-tool"></a>
### 용어 (monitoring tool / 모니터링 도구)
- **참조**:
- **정의**:
- **핵심 포인트**:
- **헷갈리는 비교**:
- **예시**:

<a id="term-test-automation"></a>
### 용어 (test automation / 테스트 자동화)
- **참조**:
- **정의**:
- **핵심 포인트**:
- **헷갈리는 비교**:
- **예시**:

<a id="term-test-harness"></a>
### 용어 (test harness / 테스트 하네스)
- **참조**:
- **정의**:
- **핵심 포인트**:
- **헷갈리는 비교**:
- **예시**:

<a id="term-driver"></a>
### 용어 (driver / 드라이버)
- **참조**:
- **정의**:
- **핵심 포인트**:
- **헷갈리는 비교**:
- **예시**:

<a id="term-stub"></a>
### 용어 (stub / 스텁)
- **참조**:
- **정의**:
- **핵심 포인트**:
- **헷갈리는 비교**:
- **예시**:

<a id="term-simulation"></a>
### 용어 (simulation / 시뮬레이션)
- **참조**:
- **정의**:
- **핵심 포인트**:
- **헷갈리는 비교**:
- **예시**:

<a id="term-simulator"></a>
### 용어 (simulator / 시뮬레이터)
- **참조**:
- **정의**:
- **핵심 포인트**:
- **헷갈리는 비교**:
- **예시**:

<a id="term-probe-effect"></a>
### 용어 (probe effect / 탐사 효과)
- **참조**:
- **정의**:
- **핵심 포인트**:
- **헷갈리는 비교**:
- **예시**:

---

<a id="section-9"></a>
# 9 품질 특성 ISO 25010 & 품질 경영

## 9-1 제품 품질 특성

<a id="term-software-quality"></a>
### 용어 (software quality / 소프트웨어 품질)
- **참조**:
- **정의**:
- **핵심 포인트**:
- **헷갈리는 비교**:
- **예시**:

<a id="term-quality-characteristic"></a>
### 용어 (quality characteristic / 품질 특성)
- **참조**:
- **정의**:
- **핵심 포인트**:
- **헷갈리는 비교**:
- **예시**:

<a id="term-functional-suitability"></a>
### 용어 (functional suitability / 기능 적합성)
- **참조**:
- **정의**:
- **핵심 포인트**:
- **헷갈리는 비교**:
- **예시**:

<a id="term-usability"></a>
### 용어 (usability / 사용성)
- **참조**:
- **정의**:
- **핵심 포인트**:
- **헷갈리는 비교**:
- **예시**:

<a id="term-accessibility"></a>
### 용어 (accessibility / 접근성)
- **참조**:
- **정의**:
- **핵심 포인트**:
- **헷갈리는 비교**:
- **예시**:

<a id="term-compatibility"></a>
### 용어 (compatibility / 호환성)
- **참조**:
- **정의**:
- **핵심 포인트**:
- **헷갈리는 비교**:
- **예시**:

<a id="term-interoperability"></a>
### 용어 (interoperability / 상호운용성)
- **참조**:
- **정의**:
- **핵심 포인트**:
- **헷갈리는 비교**:
- **예시**:

<a id="term-interoperability-testing"></a>
### 용어 (interoperability testing / 상호운용성 테스팅)
- **참조**:
- **정의**:
- **핵심 포인트**:
- **헷갈리는 비교**:
- **예시**:

<a id="term-reliability"></a>
### 용어 (reliability / 신뢰성)
- **참조**:
- **정의**:
- **핵심 포인트**:
- **헷갈리는 비교**:
- **예시**:

<a id="term-reliability-growth-model"></a>
### 용어 (reliability growth model / 신뢰성 성장 모델)
- **참조**:
- **정의**:
- **핵심 포인트**:
- **헷갈리는 비교**:
- **예시**:

<a id="term-failure-rate"></a>
### 용어 (failure rate / 장애율)
- **참조**:
- **정의**:
- **핵심 포인트**:
- **헷갈리는 비교**:
- **예시**:

<a id="term-availability"></a>
### 용어 (availability / 가용성)
- **참조**:
- **정의**:
- **핵심 포인트**:
- **헷갈리는 비교**:
- **예시**:

<a id="term-security"></a>
### 용어 (security / 보안성)
- **참조**:
- **정의**:
- **핵심 포인트**:
- **헷갈리는 비교**:
- **예시**:

<a id="term-safety"></a>
### 용어 (safety / 안전성)
- **참조**:
- **정의**:
- **핵심 포인트**:
- **헷갈리는 비교**:
- **예시**:

<a id="term-performance-efficiency"></a>
### 용어 (performance efficiency / 성능 효율성)
- **참조**:
- **정의**:
- **핵심 포인트**:
- **헷갈리는 비교**:
- **예시**:

<a id="term-maintainability"></a>
### 용어 (maintainability / 유지보수성)
- **참조**:
- **정의**:
- **핵심 포인트**:
- **헷갈리는 비교**:
- **예시**:

<a id="term-portability"></a>
### 용어 (portability / 이식성)
- **참조**:
- **정의**:
- **핵심 포인트**:
- **헷갈리는 비교**:
- **예시**:

<a id="term-robustness"></a>
### 용어 (robustness / 강건성)
- **참조**:
- **정의**:
- **핵심 포인트**:
- **헷갈리는 비교**:
- **예시**:

<a id="term-testability"></a>
### 용어 (testability / 테스트 가능성)
- **참조**:
- **정의**:
- **핵심 포인트**:
- **헷갈리는 비교**:
- **예시**:

<a id="term-complexity"></a>
### 용어 (complexity / 복잡도)
- **참조**:
- **정의**:
- **핵심 포인트**:
- **헷갈리는 비교**:
- **예시**:

<a id="term-stability"></a>
### 용어 (stability / 안정성)
- **참조**:
- **정의**:
- **핵심 포인트**:
- **헷갈리는 비교**:
- **예시**:

<a id="term-unreachable-code"></a>
### 용어 (unreachable code / 도달할 수 없는 코드)
- **참조**:
- **정의**:
- **핵심 포인트**:
- **헷갈리는 비교**:
- **예시**:

<a id="term-memory-leak"></a>
### 용어 (memory leak / 메모리 누수)
- **참조**:
- **정의**:
- **핵심 포인트**:
- **헷갈리는 비교**:
- **예시**:

## 9-2 품질 경영 메트릭

<a id="term-quality"></a>
### 용어 (quality / 품질)
- **참조**:
- **정의**:
- **핵심 포인트**:
- **헷갈리는 비교**:
- **예시**:

<a id="term-quality-assurance"></a>
### 용어 (quality assurance / 품질 보증)
- **참조**:
- **정의**:
- **핵심 포인트**:
- **헷갈리는 비교**:
- **예시**:

<a id="term-quality-control"></a>
### 용어 (quality control / 품질 제어)
- **참조**:
- **정의**:
- **핵심 포인트**:
- **헷갈리는 비교**:
- **예시**:

<a id="term-quality-management"></a>
### 용어 (quality management / 품질 관리)
- **참조**:
- **정의**:
- **핵심 포인트**:
- **헷갈리는 비교**:
- **예시**:

<a id="term-compliance"></a>
### 용어 (compliance / 준수성)
- **참조**:
- **정의**:
- **핵심 포인트**:
- **헷갈리는 비교**:
- **예시**:

<a id="term-standard"></a>
### 용어 (standard / 표준)
- **참조**:
- **정의**:
- **핵심 포인트**:
- **헷갈리는 비교**:
- **예시**:

<a id="term-cost-of-quality"></a>
### 용어 (cost of quality / 품질 비용)
- **참조**:
- **정의**:
- **핵심 포인트**:
- **헷갈리는 비교**:
- **예시**:

<a id="term-measurement"></a>
### 용어 (measurement / 측정)
- **참조**:
- **정의**:
- **핵심 포인트**:
- **헷갈리는 비교**:
- **예시**:

<a id="term-measure"></a>
### 용어 (measure / 측정치)
- **참조**:
- **정의**:
- **핵심 포인트**:
- **헷갈리는 비교**:
- **예시**:

<a id="term-metric"></a>
### 용어 (metric / 메트릭)
- **참조**:
- **정의**:
- **핵심 포인트**:
- **헷갈리는 비교**:
- **예시**:

<a id="term-maturity"></a>
### 용어 (maturity / 성숙도)
- **참조**:
- **정의**:
- **핵심 포인트**:
- **헷갈리는 비교**:
- **예시**:

<a id="term-performance-indicator"></a>
### 용어 (performance indicator / 성능 지표)
- **참조**:
- **정의**:
- **핵심 포인트**:
- **헷갈리는 비교**:
- **예시**:

<a id="term-process"></a>
### 용어 (process / 프로세스)
- **참조**:
- **정의**:
- **핵심 포인트**:
- **헷갈리는 비교**:
- **예시**:

<a id="term-process-improvement"></a>
### 용어 (process improvement / 프로세스 개선)
- **참조**:
- **정의**:
- **핵심 포인트**:
- **헷갈리는 비교**:
- **예시**:

<a id="term-test-process-improvement"></a>
### 용어 (test process improvement / 테스트 프로세스 개선)
- **참조**:
- **정의**:
- **핵심 포인트**:
- **헷갈리는 비교**:
- **예시**:

<a id="term-ideal"></a>
### 용어 (IDEAL / IDEAL)
- **참조**:
- **정의**:
- **핵심 포인트**:
- **헷갈리는 비교**:
- **예시**:

---

<a id="section-10"></a>
# 10 리스크 기반 시험 단골 흐름

<a id="term-risk"></a>
### 용어 (risk / 리스크)
- **참조**:
- **정의**:
- **핵심 포인트**:
- **헷갈리는 비교**:
- **예시**:

<a id="term-risk-analysis"></a>
### 용어 (risk analysis / 리스크 분석)
- **참조**:
- **정의**:
- **핵심 포인트**:
- **헷갈리는 비교**:
- **예시**:

<a id="term-risk-level"></a>
### 용어 (risk level / 리스크 수준)
- **참조**:
- **정의**:
- **핵심 포인트**:
- **헷갈리는 비교**:
- **예시**:

<a id="term-risk-management"></a>
### 용어 (risk management / 리스크 관리)
- **참조**:
- **정의**:
- **핵심 포인트**:
- **헷갈리는 비교**:
- **예시**:

<a id="term-risk-mitigation"></a>
### 용어 (risk mitigation / 리스크 경감)
- **참조**:
- **정의**:
- **핵심 포인트**:
- **헷갈리는 비교**:
- **예시**:

<a id="term-risk-type"></a>
### 용어 (risk type / 리스크 유형)
- **참조**:
- **정의**:
- **핵심 포인트**:
- **헷갈리는 비교**:
- **예시**:

<a id="term-product-risk"></a>
### 용어 (product risk / 제품 리스크)
- **참조**:
- **정의**:
- **핵심 포인트**:
- **헷갈리는 비교**:
- **예시**:

<a id="term-project-risk"></a>
### 용어 (project risk / 프로젝트 리스크)
- **참조**:
- **정의**:
- **핵심 포인트**:
- **헷갈리는 비교**:
- **예시**:

<a id="term-quality-risk"></a>
### 용어 (quality risk / 품질 리스크)
- **참조**:
- **정의**:
- **핵심 포인트**:
- **헷갈리는 비교**:
- **예시**:

<a id="term-risk-based-testing"></a>
### 용어 (risk-based testing / 리스크 기반 테스팅)
- **참조**:
- **정의**:
- **핵심 포인트**:
- **헷갈리는 비교**:
- **예시**:

---

<a id="section-abbrev"></a>
# 기타 약어 영문표기

<a id="term-gui"></a>
### 용어 (GUI / GUI)
- **참조**:
- **정의**:
- **핵심 포인트**:
- **헷갈리는 비교**:
- **예시**:

<a id="term-wideband-delphi"></a>
### 용어 (Wideband Delphi / 와이드밴드 델파이)
- **참조**:
- **정의**:
- **핵심 포인트**:
- **헷갈리는 비교**:
- **예시**:

<a id="term-system-under-test-sut"></a>
### 용어 (system under test (SUT) / 테스트 대상 시스템)
- **참조**:
- **정의**:
- **핵심 포인트**:
- **헷갈리는 비교**:
- **예시**:

<a id="term-commercial-off-the-shelf-cots"></a>
### 용어 (commercial off-the-shelf (COTS) / 상용)
- **참조**:
- **정의**:
- **핵심 포인트**:
- **헷갈리는 비교**:
- **예시**:
