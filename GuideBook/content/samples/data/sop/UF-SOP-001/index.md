---
type: sop
schema: 1
id: UF-SOP-001
title: Syringe · Needle 교체 (예시)
process: [UF]
equipment: Underfill Dispenser (예시)
version: 1.0
updated: 2026-12-23
updated_by: test01
origin: sample
reviewed: true
status: active
---

# Syringe · Needle 교체 (예시)

## 목적

교체 뒤 섞인 공기 · 높이 틀어짐 때문에 Void · 도포량 이상이 생기는 것을 막는다. 모든 내용은 가상 예시다.

## 적용 범위

Underfill Dispenser의 도포 헤드. Syringe를 다 썼거나 사용 가능 시간이 지났을 때, Needle이 막혔을 때.

## 준비물

- 설비: Underfill Dispenser (예시)
- 지그·공구: 새 Syringe · Needle, 저울, 무진 와이퍼
- 보호구: 장갑, 보안경

## 안전·주의

- 압력을 뺀 뒤에 Syringe를 분리한다.
- Stage가 뜨거우니 손이 닿지 않게 한다.

## 작업 순서

### 1. 해동 · 사용 시간 확인

- 요점: 정해진 시간 해동했는지, 사용 가능 시간이 남았는지 본다 (예시)
- 이유: 점도가 오르면 흐름이 느려진다

### 2. Syringe · Needle 장착

- 요점: 종류를 Tool RFID(또는 라벨)로 검증하고 단단히 끼운다
- 이유: Needle 굵기가 다르면 도포량이 달라진다

### 3. 공기 빼기 · 높이 기준

- 요점: 빈 곳에 정해진 양을 흘려 공기를 빼고 Needle 높이를 다시 잡는다
- 이유: 남은 공기가 Void가 되고, 낮으면 칩을 친다

### 4. 도포 무게 확인

- 요점: 저울로 도포 무게를 재고 첫 Unit의 Fillet을 본다
- 이유: 교체 뒤 도포량이 정상인지 확인

## 판정 기준

| 구분 | 기준 |
| --- | --- |
| OK | 도포 무게 · Fillet 높이 기준 안 (예시) |
| NG | 기준 밖 → 이상 시 조치 |

## 이상 시 조치

- 생산을 멈추고 같은 설비 · Tool로 만든 앞 물량을 구분해 둔다.
- [불량 유형](#/uf/defect)에서 증상에 맞는 원인을 좁힌다.

## 관련 자료

- 공정 지식: [Needle · Syringe 교체](#/uf/atlas/i/uf-ops-needle)
- 설비 구조도: [UF 공정 상세 Step](#/uf/concept)

## 개정 이력

| 버전 | 날짜 | 작성 | 내용 |
| --- | --- | --- | --- |
| 1.0 | 2026-12-23 | test01 | 최초 작성 (예시) |
