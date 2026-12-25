---
type: checklist
schema: 1
id: SMT-CHK-001
title: Tombstone 발생 시 확인 (예시)
process: [SMT]
defects: [Tombstone]
ppt_template: (양식 PPT 위치 · 예시)
version: 1.0
updated: 2026-12-20
updated_by: test02
origin: sample
reviewed: true
status: active
---

# Tombstone 발생 시 확인 (예시)

## 언제 쓰나

실장 검사에서 Tombstone · 들뜸이 나왔을 때. 모든 시스템 이름과 내용은 가상 예시다.

## 확인 순서

| # | 확인할 것 | 시스템 | 접속 경로 | 링크 | 설명 |
| --- | --- | --- | --- | --- | --- |
| 1 | SPI 양쪽 Pad 부피 차 | 시스템 A | 메뉴 › 검사 | (주소) | 한쪽만 적은지 |
| 2 | Reflow Profile 변경 | 시스템 B | 메뉴 › 레시피 | (주소) | 변경 여부 |
| 3 | MLCC · Paste Lot 변경 | 시스템 C | 메뉴 › 자재 | (주소) | 재료 바뀐 시점 |
| 4 | Paste 해동 · 교체 | — | SOP | [SMT-SOP-001](#/com/sop/SMT-SOP-001) | 작업 시간 확인 |

## 보고서 양식

- 양식 PPT: (위치 링크 · 예시)

## 개정 이력

| 버전 | 날짜 | 작성 | 내용 |
| --- | --- | --- | --- |
| 1.0 | 2026-12-20 | test02 | 최초 작성 (예시) |
