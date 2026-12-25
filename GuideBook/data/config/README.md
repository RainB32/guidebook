# data/config

CSV 설정 파일 (spec/59). 팀이 같이 쓰는 목록 = 파일 1개. 엑셀로 고쳐 UTF-8 CSV로 저장한 뒤 이 폴더에 두면 앱이 읽습니다.

- Work_link.csv : 업무 사이트 (묶음, 이름, 주소, 설명)
- eqp_<공정>.csv : 설비 (설비명, 라인, 모델, 설명, 그 뒤는 특이점 항목. 예: eqp_sba.csv)
- newcheck_<공정>.csv : 신제품 점검표 (#, 항목, 단위, LSL, Target, USL, 비고. 예: newcheck_sba.csv, newcheck_ss.csv, newcheck_smt.csv)

게시판 파일 (앱의 [추출] 단추로 만듦, 손으로 고치지 않음):

- SOP.json : SOP 게시판
- Standard.json : 표준정보 게시판
- Checklist.json : Commonality 체크리스트

예시 파일(가상 값): content/samples/data/config/ . 새 버전을 덮어써도 이 폴더의 CSV는 바뀌지 않습니다.
