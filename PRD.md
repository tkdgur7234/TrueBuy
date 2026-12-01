# TrueBuy PRD (Product Requirements Document)

## 1. 서비스 개요
제품명을 입력하면 웹 후기에서 광고·홍보성 텍스트를 1차 필터링하고, 실사용자의 치명적 단점과 출처 URL을 교차 검증해 구매 판정을 제공하는 멀티 에이전트 웹 서비스.

## 2. 명시적 범위 및 한계 (Scope & Limitations)
- **광고 탐지 범위:** 네이버 검색 Open API는 본문 전체가 아닌 제목과 앞부분 요약문(Snippet)만 반환하므로, 본 서비스의 광고 필터링은 **"요약문 기준의 홍보성 문체·협찬 키워드 1차 탐지"**로 명확히 한정한다.
- **크롤링 금지:** 쇼핑몰 직접 HTML 크롤링은 구현하지 않는다. 공식 API(네이버 검색 Open API)와 Gemini Google Search Grounding만 사용한다.
- **데이터 부족 대응:** 광고 제외 후 유효 실사용 후기가 3건 미만이면 억지 판정을 차단하고 `INSUFFICIENT_DATA` 상태를 반환한다.
- **DB 저장 방식 (BigQuery Append-Only):** BigQuery의 UPDATE 제약을 피하기 위해 모든 분석 결과와 로그는 `INSERT` 전용으로 적재하며, 조회 시 `created_at DESC LIMIT 1`로 최신 데이터를 불러온다.

## 3. 멀티 에이전트 파이프라인 (순차 + 조건부 분기)
1. **Cache Check (BigQuery):** `products` 테이블에 24시간 이내 분석 결과가 있으면 즉시 반환.
2. **Collector (Python Tool):** 네이버 블로그/카페 API + Gemini Search Grounding 병렬 수집 후 단일 리스트(`raw_reviews`) 통합. 수집 결과 3건 미만 시 제품명 뒤 옵션 키워드 제거 후 1회 재검색.
3. **Ad Skeptic Agent (`Gemini Flash`):** 통합 리스트 전체에서 요약문 기준 홍보성 문체·키워드 분류 및 `ad_suspicion_score (0~100)` 산출.
4. **Gatekeeper (Python Code):** `is_ad == False`인 `clean_reviews` 추출. 3건 미만이면 LLM 추가 호출 없이 `INSUFFICIENT_DATA` 반환(DB 미저장).
5. **Flaw & Verdict Agent (`Gemini Pro`):** `clean_reviews`만 입력받아 치명적 단점(카테고리, 요약, 심각도, 언급 횟수, 출처 URL)과 구매 판정 초안 생성.
6. **Verifier Agent (Python + `Gemini Pro`):**
   - 1차(코드): 초안의 `evidence_urls`가 실제 `clean_reviews`에 존재하는지 대조.
   - 2차(LLM): 추출된 단점이 원문과 일치하는지 검증.
   - 실패 시 사유를 담아 5단계로 최대 1회 수정 요청 후 최종 확정 및 BigQuery 적재.

## 4. 웹 화면 구성 (React, 3개 탭)
1. **메인 분석 탭:** 제품 검색창, 사전 배치된 인기 제품 카드, SSE 실시간 진행 로그, 판정 배지, 광고 의심 지수 게이지, 3줄 요약, 단점 리스트(출처 링크 포함), 제외된 광고 목록.
2. **1:1 비교 탭:** BigQuery에 저장된 동일 카테고리 제품 2개 선택 시 광고 지수·치명적 단점·판정 나란히 비교.
3. **성능 로그 탭:** `agent_logs` 집계 차트 (모델별 평균 응답 시간, JSON 파싱 성공률, Verifier 1차 통과율 및 재시도 복구율).