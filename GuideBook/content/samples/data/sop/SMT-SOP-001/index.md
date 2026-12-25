---
type: sop
schema: 1
id: SMT-SOP-001
title: Solder Paste 해동 · 교체 (예시)
process: [SMT]
equipment: Paste 인쇄기 (예시)
version: 1.1
updated: 2026-12-20
updated_by: test02
origin: sample
reviewed: true
status: active
---

# Solder Paste 해동 · 교체 (예시)

## 목적

냉장 보관한 Paste를 이슬 없이 꺼내 쓰고, 작업 시간을 넘긴 Paste를 쓰지 않는다. 모든 내용은 가상 예시다.

## 적용 범위

SMT 라인의 Paste 인쇄기. 새 Paste를 투입할 때와 작업 시간이 다 됐을 때.

## 준비물

- 설비: Paste 인쇄기 (예시)
- 지그·공구: Paste 교반기, 스패츌러
- 보호구: 장갑

## 안전·주의

- 인쇄기 Squeegee가 멈춘 뒤에 Stencil 위에 손을 넣는다.

## 작업 순서

### 1. 해동

- 요점: 냉장고에서 꺼낸 뒤 뚜껑을 닫은 채 정해진 시간 둔다 (예시)
- 이유: 차가운 채 열면 이슬이 맺혀 솔더볼의 원인이 된다

### 2. 교반 · 투입

- 요점: 정해진 시간 섞은 뒤 Stencil 위에 투입, 투입 시각을 적는다
- 이유: 작업 시간 관리의 시작점

### 3. 첫 인쇄 확인

- 요점: 첫 Strip의 SPI 부피 · 높이를 보고 이상이 없으면 생산한다
- 이유: 새 Paste의 인쇄 상태를 확인

### 4. 교체

- 요점: 작업 시간을 넘긴 Paste는 버리고 새 것으로 (예시)
- 이유: 점도 · 점착력이 바뀌어 인쇄 불량이 늘어난다

## 판정 기준

| 구분 | 기준 |
| --- | --- |
| OK | 첫 Strip SPI 부피 · 높이 기준 안 (예시) |
| NG | 기준 밖 → 이상 시 조치 |

## 이상 시 조치

- 체크리스트 SMT-CHK-001 (Tombstone 발생 시 확인)을 연다.

## 관련 자료

- 체크리스트: [SMT-CHK-001](#/smt/commonality/SMT-CHK-001)
- 표준정보: [SMT-STD-001](#/com/standard/SMT-STD-001)

## 개정 이력

| 버전 | 날짜 | 작성 | 내용 |
| --- | --- | --- | --- |
| 1.1 | 2026-12-20 | test02 | 첫 인쇄 확인 · 판정 기준 추가 (예시) |
| 1.0 | 2026-12-08 | test02 | 최초 작성 (예시) |
