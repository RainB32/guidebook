@course
code: SMT
name: Surface Mount Technology
ko: 표면 실장 (Printing · Placement · Reflow)
one: PCB에 Solder Paste를 찍고, 부품을 올리고, 녹여 붙이는 공정
gb: smt

@intro
SMT는 PCB의 Pad 위에 **Solder Paste**를 찍고(Printing), 부품을 그 위에 올린 뒤(Placement), Oven에서 Paste를 녹였다 굳혀(Reflow) 부품을 전기적 · 기계적으로 붙이는 공정입니다. 사이사이에 SPI · AOI · X-ray 검사가 끼어 있습니다.

세 공정은 따로 품질을 정하지 않습니다. Printing이 납의 **양과 위치**를, Placement가 부품과 Paste의 **상대 위치와 첫 접촉**을, Reflow가 **녹음 · 젖음 · 굳음**으로 실제 접합을 만듭니다. 그래서 같은 불량이라도 어느 단계에서 처음 생겼는지를 찾는 것이 분석의 출발입니다.

이 과정은 공정 흐름과 데이터 연결부터 보고, Printing · Placement · Reflow를 차례로 익힌 뒤, 아홉 가지 대표 불량, 검사 장비, 원인 분석과 양산 관리 순서로 갑니다.

@flow
- Printing | print | Stencil 구멍을 통해 Pad에 Solder Paste를 찍는다
- SPI | inspect | 찍힌 Paste의 부피 · 높이 · 위치를 잰다
- Placement | place | Feeder에서 부품을 집어 Paste 위에 올린다
- Pre-reflow AOI | inspect | 부품 유무 · 방향 · 위치를 본다
- Reflow | reflow | Oven에서 Paste를 녹였다 굳혀 접합을 만든다
- Post-reflow AOI · X-ray | inspect | 접합 모양과 숨은 접합을 본다
- 전기 시험 · 분석 | rca | 회로 상태를 보고, 불량은 원인을 찾는다

@chain
- 재료 · 설계 (Paste · Stencil · Pad · 부품)
- Printing (양 · 위치)
- Placement (상대 위치 · 접촉)
- Reflow (녹음 · 젖음 · 굳음)
- 접합 품질 · 불량 · 신뢰성

@unit intro
part: 큰 그림
t: SMT 한눈에 보기
en: SMT flow and how quality builds up
src: 1.1 1.2 1.3
gb: concept
terms: SMT, Solder Paste, Stencil, Reflow, RefDes, Traceability
== 질문
- SMT는 어떤 순서로 진행되는가?
- 각 공정은 무엇을 만들고, 어떤 불량에 이어지는가?
- 불량 분석을 위해 데이터를 어떤 단위로 이어야 하는가?
== 본문
**흐름:** 재료 준비 → Printing → SPI → Placement → Pre-reflow AOI → Reflow → Post-reflow AOI → (필요하면) X-ray → 전기 시험 → 신뢰성 · 고장 분석. 제품에 따라 검사 위치나 세정이 더해지기도 합니다.

| 공정 | 만드는 것 | 이어지는 불량 |
|---|---|---|
| Printing | Paste 부피 · 면적 · 높이 · 위치 | 납 부족, Bridge, Solder Ball, Tombstone, Void |
| Placement | 부품 X · Y · θ, 기울기, Paste 눌림 | Shift, Tombstone, Missing, Bridge, Crack |
| Reflow | 실제 접합 온도 이력, 젖음 · 굳음 | Bridge, Ball, Void, Tombstone, Shift, HiP, Crack |
| SPI | Paste 측정값 | Printing 이상 조기 발견 |
| AOI | 부품 유무 · 극성 · 위치, 보이는 접합 | Missing · 위치 · Tombstone · 보이는 Bridge |
| X-ray · 전기 시험 | 숨은 접합, Open · Short | 광학으로 안 보이는 결함 보완 |

**데이터는 "같은 Board · 같은 부품 번호(RefDes) · 같은 좌표"로 잇습니다.** Board 평균이나 Lot 평균만으로는 원인이 섞입니다. 최소한 다음을 한 줄로 이어야 "어느 단계에서 처음 변했는가"와 "어떤 자재 · 설비 · 위치에서 반복되는가"를 함께 볼 수 있습니다.

- 제품: Board ID, PCB 개정, Panel 위치, Oven Lane · 방향
- 부품: RefDes, 품번, Package, 부품 Lot, Feeder Slot, Nozzle · Head
- 재료: Paste 종류 · Lot · 해동 · 사용 시간, PCB 표면처리 · Lot, Stencil ID
- Printing · Placement · Reflow 기록과 SPI · AOI · X-ray · 전기 시험 결과
== 오해
- Reflow가 접합을 만드니 Reflow만 잘하면 된다 => 납의 양과 위치(Printing), 상대 위치와 접촉(Placement)이 이미 결과를 상당 부분 정합니다.
- Lot 불량률로 원인을 찾을 수 있다 => Board · RefDes · 좌표 단위로 공정 전후 데이터를 이어야 원인이 분리됩니다.
== 정리
- Printing = 양 · 위치, Placement = 상대 위치 · 접촉, Reflow = 녹음 · 젖음 · 굳음.
- 검사는 그 시점에 볼 수 있는 특성만 본다.
- 분석의 기본 단위는 Board · RefDes · 좌표다.
== 확인
- 같은 Tombstone이라도 원인 공정이 다를 수 있는 이유는? => 양쪽 Paste 차이(Printing), 부품 기울기(Placement), 양쪽 녹는 시점 차이(Reflow)가 모두 같은 모양을 만들 수 있기 때문입니다.
- 불량 분석용으로 SPI와 AOI 결과를 이을 때 기준 키는? => Board ID와 RefDes(필요하면 Pad 좌표)입니다.

@unit paste
part: Printing
t: Solder Paste와 Stencil
en: Paste rheology, area ratio and transfer efficiency
src: 2.1 2.2
gb: material
figs: Stencil 개구와 Area Ratio
terms: Solder Paste, Thixotropy, Aperture, Area Ratio, Aspect Ratio, Transfer Efficiency, Slump
== 질문
- Solder Paste는 어떤 재료이고, 왜 다루기 까다로운가?
- Paste가 구멍을 채우고 빠져나오는 과정은 어떻게 나뉘는가?
- Area Ratio와 Transfer Efficiency는 무엇을 알려 주는가?
== 본문
Solder Paste는 **금속 가루 + Flux 바탕재**를 섞은 진한 반죽입니다. 밀면 묽어지고 가만두면 다시 되직해지는 성질(**Thixotropy**)이 있어, 점도 숫자 하나로 인쇄 거동을 다 설명하지 못합니다. 쉬었다 처음 찍은 것과 연속으로 찍은 것이 다르고, 온도 · 대기 시간 · 섞는 방법도 영향을 줍니다.

인쇄는 네 단계로 나눠 봅니다.

1. **채움(Filling):** Paste가 Stencil 구멍을 얼마나 채우는가
2. **빠짐(Release):** Stencil을 뗄 때 Paste가 벽에 남지 않고 Pad로 옮겨 가는가
3. **유지:** 찍힌 Paste가 퍼지거나(Slump) 번지지 않고 모양을 지키는가
4. **전환:** 젖은 Paste가 녹고 굳어 접합이 되는가

**Area Ratio(AR)**는 "구멍 바닥 면적 ÷ 구멍 벽 면적"입니다. Paste는 Pad(바닥)에 붙으려 하고 벽에도 붙으려 하므로, 바닥이 벽보다 넓을수록 잘 빠집니다.

\[ AR = \frac{L \times W}{2(L+W)\,T} \quad \text{(사각)}, \qquad AR = \frac{D}{4T} \quad \text{(원형)} \]

**Aspect Ratio** = 최소 구멍 폭 ÷ Stencil 두께. **Transfer Efficiency(TE)** = 실제 찍힌 부피 ÷ 구멍 부피 × 100%.

AR 0.66, Aspect Ratio 1.5, TE 80% 같은 값이 널리 인용되지만, 모든 Paste · Stencil · 설비에 통하는 합격선은 아닙니다. 쓰는 조합에서 검증된 값인지 확인합니다. [계산식](#/smt/calc)

SPI가 재는 것은 **젖은 Paste 부피**이지 녹은 뒤 남는 금속 부피가 아닙니다. Paste의 금속 비율만큼 줄어듭니다.
== 오해
- 점도가 같으면 인쇄도 같다 => 대기 시간 · 온도 · 연속 인쇄 여부에 따라 같은 Paste도 다르게 찍힙니다.
- SPI 부피 = 접합 납 부피 => 젖은 Paste 부피라 Flux 몫이 빠지면 줄어듭니다.
- AR 0.66을 넘으면 합격이다 => 참고값일 뿐, 쓰는 Paste · Stencil 조합에서 확인합니다.
== 정리
- Paste는 금속 가루 + Flux, 밀면 묽어지는 반죽이다.
- 인쇄 = 채움 → 빠짐 → 유지 → 전환.
- AR = 바닥 면적 / 벽 면적, TE = 찍힌 부피 / 구멍 부피.
== 확인
- 두께 100 µm Stencil에 250 µm 원형 구멍이면 AR은? => 250 / (4 × 100) = 0.625입니다.
- 같은 구멍인데 Stencil을 120 µm로 두껍게 하면 AR은 어떻게 되나? => 250 / 480 ≈ 0.52로 줄어, Paste가 빠지기 더 어려워집니다.
- 구멍 부피 0.0050 mm³, SPI 부피 0.0042 mm³면 TE는? => 84%입니다.

@unit print
part: Printing
t: Printing 운영과 불량 패턴
en: Printing parameters and SPI patterns
src: 3.1
gb: equipment
terms: Squeegee, Separation, Board Support, Gasketing, Under-stencil Wipe, Step Stencil, CV
== 질문
- 인쇄 결과를 바꾸는 입력은 무엇인가?
- SPI 패턴을 보고 무엇을 먼저 의심하는가?
- 인쇄 결과는 어떤 통계로 관리하는가?
== 본문
**동작 순서:** Paste가 Squeegee 앞에서 구르며(Rolling) 구멍을 채움 → Stencil과 PCB가 붙어 있음 → 떼어 냄(Separation) → Pad로 옮겨 감.

| 입력 | 볼 것 | 바뀌는 것 |
|---|---|---|
| Stencil | 두께, 구멍 크기 · 모양, AR, 벽면, 제작 방식, Coating | 부피, 빠짐, TE, 변동 |
| Paste | 가루 크기, 합금, Flux, Lot, 보관 · 해동 · 대기 시간 | 채움, Slump, 빠짐 |
| Printer · Squeegee | 날 종류 · 각도, 힘 단위, 속도, 방향, 떼는 속도 · 거리 | 채움, 번짐, 위치, 높이 |
| Board 받침 | Support Pin 위치 · 높이, 고정, PCB 휨, 밀착(Gasketing) | 틈, 번짐, 국부 부피 차 |
| 세정 | 밑면 닦기 주기 · 방식 · 용제 | 막힘, 밑면 오염, 재현성 |

**설계 · 운영 요점**

1. 부품마다 Pad · 두께 · 구멍 · 가루 크기로 AR을 계산한다.
2. 미세 Pitch와 납이 많이 필요한 부품이 한 Board에 섞이면 두께 하나로 맞추기 어렵다. Step Stencil이나 구멍별 모양 변경을 쓰되, 단 차이 주변 영향도 본다.
3. 제작 방식 · Coating의 우열은 실제 조합에서 TE · 변동 · 수명으로 확인한다.
4. Printer 화면의 힘 · 압력 단위가 문헌 조건과 같은지 확인한다.

**SPI 패턴 읽기**

| 패턴 | 먼저 의심 | 확인 |
|---|---|---|
| 특정 구멍만 계속 적음 | 막힘, AR, 벽면, 가루 크기 | Stencil 현미경, 세정 전후 |
| Board 한쪽만 편차 | 받침, 휨, 밀착, 정렬 | 위치별 SPI Map, Support Pin |
| 시작 직후와 연속 인쇄 차이 | 대기 시간, 온도 | 시간별 부피 · 높이 · CV |
| 이웃 Pad 사이 Paste 연결 | 구멍 간격, 번짐, 밑면 오염 | SPI Gap, Gerber 겹쳐 보기 |
| Board 전체 X · Y 치우침 | 인식 · 정렬 | 좌표별 Offset Map, 교정 |
| 닦은 뒤 좋아짐 | 밑면 잔사 · 구멍 오염 | 닦기 주기 · 잔류물 |

**관리:** 평균만 보지 않고 표준편차 · **CV**(표준편차 ÷ 평균) · P5/P95 · 위치별 Map · 시간 추세를 봅니다. TE 기준은 측정 시스템을 확인한 뒤, 부품별로 실제 필요한 납 양과 Reflow · 전기 결과를 근거로 정합니다.
== 오해
- 평균 부피가 목표면 인쇄는 좋다 => 변동(CV)과 위치 · 시간 편차가 불량을 만듭니다.
- 두꺼운 Stencil이면 납 부족이 해결된다 => 미세 구멍의 AR이 떨어져 오히려 덜 빠질 수 있습니다.
== 정리
- Stencil · Paste · Printer · 받침 · 세정 다섯 묶음이 입력이다.
- SPI 패턴(특정 구멍 · 위치 · 시간 · 이웃 연결 · 전체 치우침 · 닦기 효과)이 원인 방향을 알려 준다.
- 평균 + CV + P5/P95 + Map + 추세로 관리한다.
== 확인
- Board 왼쪽 끝 Pad들만 부피가 작다. 먼저 볼 것은? => 그 위치의 Support Pin · PCB 휨 · Stencil 밀착 상태입니다.
- 부피 평균 0.0040 mm³, 표준편차 0.0004 mm³면 CV는? => 10%입니다.

@unit place
part: Placement
t: 부품 실장(Placement)
en: Pick-and-place structure and control
src: 2.3 3.2
gb: equipment
terms: Pick and Place, Feeder, Nozzle, Fiducial, Vision Recognition, Z-height, Placement Force
== 질문
- 부품이 Feeder에서 Board까지 오는 동안 무엇이 위치를 정하는가?
- 최종 위치만 보고 Mounter Offset을 고치면 안 되는 이유는?
- Missing은 몇 단계로 나눠 보는가?
== 본문
**흐름:** Feeder가 부품을 내밀고 → Nozzle이 진공으로 집고 → Camera가 부품을 인식해 좌표를 보정하고 → Fiducial로 Board 좌표를 맞춘 뒤 → 정해진 높이 · 힘으로 내려놓습니다.

| 영역 | 핵심 변수 | 이어지는 불량 |
|---|---|---|
| Feeder · Tape | Pocket 간격, 보내기, 덮개 벗기기, 이음 | 집기 실패, 오삽, Missing |
| Nozzle · 진공 | 끝 모양, 오염 · 마모, 새는 곳, 진공 응답 | 집기 실패, 떨어뜨림, 미끄러짐 |
| Vision | 조명 · 초점, 부품 Library, 중심 정의, 교정 | 한 방향으로 일정한 X · Y · θ 오차 |
| Fiducial · 좌표 | 전체 · 국부 Fiducial, 원점, Panel 회전 | Board 전체 또는 국부 치우침 |
| 놓기 | X · Y · θ, Z 높이, 힘, 속도, 놓는 시점 | 위치 오차, 기울기, Paste 눌림, 부품 손상 |

**위치 오차를 단계로 가르기.** SPI의 Paste 중심 → 놓은 직후(Pre-AOI) 부품 중심 → Reflow 후(Post-AOI) 부품 중심을 비교합니다.

- Pre-AOI부터 같은 방향 치우침 → 프로그램 · Fiducial · Vision · Feeder · Nozzle · 교정
- Paste와 부품이 같은 방향으로 치우침 → Printing 정렬과 Placement의 상호작용
- Pre-AOI 정상, Post-AOI에서 이동 → Reflow 젖음 · Pad 모양 · 온도 차 · 휨 · 이송
- 특정 Feeder · Nozzle · Head만 → 그 부품을 바꿔 끼워 불량이 따라가는지 교환 시험

**Missing을 단계로 나누기:** ① Feeder에 부품 없음 · 보내기 실패 ② 집기 실패 ③ 옮기다 떨어뜨림 ④ Vision Reject · 프로그램 Skip ⑤ 놓기 실패 · Nozzle에 남음 ⑥ Reflow 전 이동 · 탈락 ⑦ Reflow · 이송 중 탈락 ⑧ AOI 프로그램 문제로 못 잡음. 단계마다 따로 지표를 둡니다.

설비 화면의 힘 · Z 높이 값은 설비마다 물리적 의미가 다를 수 있으니 매뉴얼과 교정 정보를 확인합니다.
== 오해
- 최종 AOI 위치가 틀리면 Mounter Offset을 고친다 => Reflow 중 이동이나 Printing 치우침일 수 있어 단계별로 먼저 가릅니다.
- Missing = 설비가 안 놓은 것 => 여덟 단계 중 어디서 사라졌는지 로그 · 사진으로 가립니다.
== 정리
- Feeder → Nozzle → Vision → Fiducial → 놓기, 각 단계가 위치를 만든다.
- SPI · Pre-AOI · Post-AOI 중심을 비교해 오차가 생긴 단계를 찾는다.
- 특정 Feeder · Nozzle 의심은 교환 시험으로 확인한다.
== 확인
- Pre-AOI는 정상인데 Post-AOI에서 θ만 커졌다. 어디를 보나? => Reflow 중 양쪽 젖음 차이, Pad · Paste 비대칭, 온도 차를 봅니다.
- Nozzle 3번에서만 Missing이 몰린다. 확인 방법은? => Nozzle을 다른 Head와 바꿔 끼워 불량이 Nozzle을 따라가는지 봅니다.

@unit reflow
part: Reflow
t: Reflow Profile과 젖음
en: Reflow profile, wetting forces and warpage
src: 2.4 2.5 2.6 3.3
gb: concept
terms: Reflow Profile, Ramp, Soak, Peak, TAL, Liquidus, Thermocouple, Self-alignment, Wetting, Warpage, MSL
== 질문
- Reflow Profile의 각 구간은 무엇을 하는가?
- Oven 설정 온도와 실제 접합 온도는 왜 다른가?
- 녹은 납의 표면장력은 부품을 어떻게 움직이는가?
== 본문
**구간별 역할**

| 구간 | 하는 일 | 볼 것 | 주의 |
|---|---|---|---|
| Ramp · 예열 | Board와 부품을 데우며 Flux가 일할 온도로 | 오르는 속도, Board 내 온도 차 | 너무 빠르면 온도 차 · 튐 · 부품 열응력 |
| Soak | 온도를 고르게, Flux 반응 시간 | 온도 · 시간, 위치별 차이 | Flux 종류에 따라 영향이 다름 |
| Peak | 합금을 충분히 녹여 젖게 | 최고 온도, 실제 접합 온도 | 부품 · Paste 상한 확인 |
| TAL | 액상선 위에 머무는 시간 | TAL, 접합별 도달 시점 | 길어도 짧아도 젖음 · Void · HiP에 영향 |
| 냉각 | 굳으며 조직이 정해짐 | 냉각 속도, Board 온도 차 | 합금 · 접합 모양 · 구속과 함께 해석 |

다섯 구간은 따로 고치는 Recipe가 아니라 **이어진 온도 이력**입니다.

**설정 온도 ≠ 실제 온도.** Oven Zone 설정은 설비 값이고, 실제 부품 · 접합이 겪는 온도는 Board 열용량, 구리층, Package 크기, Board 위치, Conveyor 조건에 따라 다릅니다. 그래서 실제 부품이 실장된 Board에 **열전대(TC)**를 붙여 Hot · Cold Spot과 접합 온도를 잽니다. 접합 온도와 Package 윗면 온도는 목적이 다르니 TC 위치를 섞지 않습니다. MSL 분류용 Reflow Profile은 실제 생산 Profile이 아닙니다.

**표면장력은 양날입니다.** 녹은 납은 Pad 쪽으로 부품을 끌어 당겨 줄을 맞춰 줍니다(**Self-alignment**). 그런데 양쪽 Pad가 녹는 시점 · 납 양 · 열용량이 다르면 회전 힘이 생겨 Tombstone이나 Shift가 됩니다. 양쪽의 젖는 힘이 **언제, 얼마나** 생기는지가 핵심입니다.

**휨은 온도에 따라 변합니다.** Package와 PCB는 재료 CTE 차이 때문에 Reflow 중 모양이 바뀝니다. 상온 휨만으로 Reflow 중 접촉을 설명하지 못합니다. BGA의 HiP가 대표적인 결과입니다.
== 오해
- Oven 설정을 같게 하면 Board마다 같은 Profile이다 => Board 열용량 · 부품 · 위치에 따라 실제 온도가 다릅니다. TC로 잽니다.
- 표면장력은 부품을 항상 바로잡아 준다 => 양쪽이 비대칭이면 오히려 세우거나 돌립니다.
- 상온 휨이 작으면 Reflow 중에도 괜찮다 => 온도에 따라 휨이 바뀝니다.
== 정리
- Ramp · Soak · Peak · TAL · 냉각은 이어진 온도 이력이다.
- 실장된 Board에 TC를 붙여 실제 접합 온도를 본다.
- 표면장력은 정렬과 Tombstone · Shift 양쪽을 만들 수 있다.
== 확인
- Profile을 바꿀 때 함께 고정해야 할 것 세 가지는? => Paste Lot, Board 표면처리, Printing · Placement 조건(그리고 분위기 · Oven Lane)입니다.
- 큰 구리 판에 붙은 Pad 쪽이 늦게 녹으면 Chip 부품은 어떻게 될 수 있나? => 먼저 녹은 쪽의 젖는 힘에 끌려 반대쪽이 들리는 Tombstone이 될 수 있습니다.

@unit tomb
part: 불량
t: Tombstone
en: Tombstoning mechanism and diagnosis
src: 4.1
gb: defect
figs: Tombstone 토크 개념도
terms: Tombstoning, Drawbridge, Thermal Mass, Thermal Via, Solderability
== 질문
- Tombstone은 왜 생기는가?
- 무엇부터 순서대로 확인하는가?
- 흔한 오진은 무엇인가?
== 본문
Chip 부품의 양 끝이 **동시에** 젖고 붙지 못하면 한쪽이 들립니다. 완전히 선 것(Tombstone)과 일부만 들린 것(Drawbridge)은 따로 적고, 위치 치우침 · 비틀림 · Non-wet과 한 코드로 묶지 않습니다.

**회전 힘을 만드는 비대칭:** 양쪽 Paste 부피 · 높이 · 위치 차이, Pad 구리 열용량 차이(Thermal Via · 큰 구리 판), 부품 방향과 Oven 진행 방향, 끝단 표면 상태. 결국 **양쪽이 액상선에 닿는 시점 차이**가 핵심입니다.

**진단 순서**

1. Board 좌표 · RefDes · 크기 · Lot · 방향 · Oven 진행 방향으로 불량 Map
2. SPI로 양쪽 부피 · 높이 · 면적 · 위치 차이 계산
3. Pre-AOI로 중심 · θ · 기울기 · 양 끝 겹침
4. Gerber로 양쪽 Pad 모양 · 구리 · Thermal Via · Mask 비대칭
5. 특정 부품 Lot에 몰리면 끝단 납땜성 · 산화 비교
6. 열 비대칭이 의심되면 0° · 90° 방향 시험판과 양쪽 TC로 온도 차 · 녹는 시점 비교
7. Profile · 분위기 · 합금 변경은 Tombstone뿐 아니라 Non-wet · Skew · Open · Solder Ball까지 함께 평가

**연결 고리:** 양쪽 Paste 비대칭 ↔ Placement 상태 ↔ Pad 열 비대칭 ↔ 젖는 시점.
== 오해
- Tombstone은 Reflow 문제다 => Printing · Pad 설계 · 부품 납땜성 원인을 먼저 가르지 않으면 Recipe만 돌게 됩니다.
- Soak를 늘리거나 N₂를 쓰면 줄어든다 => 조합에 따라 다르니 DOE로 확인합니다.
- Paste를 늘리면 해결된다 => 다른 접합의 Bridge · 납 부족이 바뀔 수 있습니다.
== 정리
- 원인은 양쪽 젖는 시점 · 힘의 비대칭.
- Map → SPI 양쪽 차이 → Pre-AOI → Pad 설계 → 부품 Lot → 방향 · TC 시험.
- 대책은 전체 불량으로 평가한다.
== 확인
- 0402 Tombstone이 Oven 진행 방향과 나란한 부품에만 많다. 무엇을 의심하나? => 진행 방향으로 앞쪽 끝이 먼저 데워져 먼저 녹는 열 비대칭입니다. 0° · 90° 시험판과 양쪽 TC로 확인합니다.
- SPI에서 왼쪽 Pad 부피가 오른쪽보다 늘 30% 크다. 다음 확인은? => Stencil 구멍 · 막힘과 Pad · 구멍 설계 비대칭입니다.

@unit bridge
part: 불량
t: Solder Bridge
en: Solder bridging paths
src: 4.2
gb: defect
terms: Solder Bridge, Paste Bridge, Solder Mask Dam, QFP, QFN, Thermal Pad
== 질문
- Bridge는 어느 단계에서 생기는가?
- 진단 첫 단계는 무엇인가?
- 대책이 다른 불량을 부르는 경우는?
== 본문
Bridge는 이웃한 Pad · Lead 사이가 의도하지 않게 납으로 이어진 것입니다. 첫 질문은 **인쇄 직후 이미 Paste가 이어져 있었나, Reflow 뒤에 새로 생겼나**입니다.

| 단계 | 원인 후보 |
|---|---|
| Printing | 구멍 간격 · 폭, Paste 과다, 번짐, 밑면 오염, 밀착 불량, 받침 · 휨, 세정 |
| 설계 | Pad Pitch · 간격, Solder Mask Dam, Land Pattern, Lead 끝 모양 |
| Placement | X · Y · θ 치우침, Lead 어긋남, 과하게 눌러 Paste가 밀려남 |
| Reflow | Paste Slump, QFP Lead · Land 길이 불일치, QFN Thermal Pad Paste 양, 젖음 |

**진단 순서**

1. SPI에서 간격 속 Paste · 이어짐 · 목 폭 · 부피 · 치우침
2. Stencil Gerber와 PCB Gerber를 겹쳐 구멍 · Pad · Mask 간격과 정렬 확인
3. Stencil 밑면 · 구멍 현미경 관찰
4. Pre-AOI로 Lead와 Pad 위치
5. 인쇄는 정상인데 Reflow 뒤 생기면 QFP Lead · Land 길이, QFN Thermal Pad 덮임, Paste 특성, Profile
6. SPI 이어짐 신호와 Reflow 후 Short를 연결해 SPI 판정 기준을 정한다

구멍 부피를 줄이거나 Thermal Pad Paste 양을 조정하면 Bridge는 줄 수 있지만 Open · 납 부족 · 접합 높이 · Thermal Pad 연속성이 나빠질 수 있습니다.
== 오해
- Bridge는 Paste가 많아서다 => 번짐 · 밑면 오염 · 정렬 · 설계 · Reflow 중 퍼짐도 원인입니다.
- 문헌의 Half Pitch · 덮임 % 숫자를 기준으로 쓰면 된다 => 해당 시험 조건에 한정된 값입니다.
== 정리
- 인쇄 직후 Bridge인가, Reflow 후 Bridge인가를 먼저 가른다.
- Gerber 겹쳐 보기와 Stencil 밑면 관찰이 빠른 단서다.
- 줄이는 대책은 Open · 납 부족과 맞바꾸지 않는지 확인한다.
== 확인
- SPI에서는 이어짐이 없는데 Reflow 후 QFP Lead 사이 Bridge가 생긴다. 볼 곳은? => Lead 끝과 Land 길이 관계, Paste Slump, Reflow Profile입니다.
- Bridge 대책으로 구멍을 줄였다. 함께 볼 응답은? => Open · 납 부족, 접합 높이, 전기 시험 결과입니다.

@unit ballvoid
part: 불량
t: Solder Ball과 Void
en: Solder balling and voiding
src: 4.3 4.4
gb: defect
terms: Solder Ball, Mid-chip Ball, Spattering, Graping, Void, Via-in-Pad, Kirkendall Void, 3D CT
== 질문
- Solder Ball은 어떤 종류로 나누는가?
- Void는 왜 종류부터 나눠야 하는가?
- Void %만 줄이면 좋아진 것인가?
== 본문
**Solder Ball 종류부터**

| 종류 | 모양 · 위치 | 먼저 볼 것 |
|---|---|---|
| Loose · Satellite Ball | 접합 둘레에 흩어진 작은 공 | Paste 뭉침성, 가루 · Flux 산화 · 수분, 분위기 |
| Mid-chip Ball · Bead | Chip 몸통 옆 가운데에 큰 공 | 몸통 아래 Paste 양 · 위치, 구멍 안쪽 벽, 눌림 |
| Spattering | 튄 자국 | 수분 · 용제 · Flux 휘발, 열 이력 |
| Graping | 포도송이처럼 덜 합쳐진 가루 | 가루 산화, 열 이력 |

종류가 다르면 원인이 다르므로 한 코드로 묶지 않습니다. Paste 뭉침성 시험 결과를 실제 Board의 Mid-chip Ball 불량률과 같은 기준으로 읽지 않습니다.

**Void 종류부터**

| 종류 | 원인 방향 |
|---|---|
| 공정 · 큰 Void | Flux 기체, 수분, 공기, 젖음 |
| 설계 · Via Void | Via-in-Pad, Via 막음, Thermal Pad 무늬, 빠질 길 |
| 수축 Void | 굳을 때 수축 |
| 계면 미세 Void | 계면 · IMC 주변 |
| Kirkendall Void | 오래 두면서 Cu-Sn 확산 (가설) |

Reflow 직후의 둥근 큰 Void와 열 노화 뒤 계면에 늘어난 미세 Void는 같은 메커니즘이 아닙니다.

**Void 진단:** 발생 시점 · 위치 · 모양 · 크기 기록 → X-ray Void 면적 % · 최대 Void · 개수와 **분석 Recipe · 문턱값**을 함께 저장 → QFN Thermal Pad는 면적뿐 아니라 납 연속성 · Via · 방열 성능 → SPI · 구멍 · Via · Pad와 연결 → 같은 시편을 3D CT · 단면과 비교해 2D 투영의 한계 확인.

**Void %만 보지 않습니다.** 빠질 길(Vent)을 내면 Void는 줄어도 납 연속성이 떨어질 수 있고, Thermal Via · 외부 조건이 Void보다 열저항에 더 크게 작용한 시험 결과도 있습니다. Vacuum Reflow도 Bridge · 접합 부풂까지 보고 적용합니다.
== 오해
- Solder Ball은 다 같은 불량이다 => Loose · Mid-chip · Spattering · Graping은 원인이 다릅니다.
- Void %가 줄면 방열 · 강도가 좋아진다 => 납 연속성 · Via · 열저항 · 강도를 따로 확인합니다.
- 2D X-ray Void %는 정확하다 => 겹침 · 문턱값에 따라 달라 CT · 단면으로 검증합니다.
== 정리
- Ball은 Loose · Mid-chip · Spattering · Graping으로 나눈다.
- Void는 공정 · 설계 · 수축 · 계면 · Kirkendall로 나눈다.
- 대책 효과는 Void %가 아니라 연속성 · 열저항 · 신뢰성으로 판단한다.
== 확인
- Chip 부품 옆 가운데에 큰 공이 일정하게 생긴다. 먼저 볼 것은? => 부품 몸통 아래로 들어간 Paste 양 · 위치(구멍 안쪽 모양)와 놓을 때 눌림입니다.
- Void %를 기록할 때 같이 남겨야 할 두 가지는? => X-ray 분석 Recipe와 문턱값입니다.

@unit insuff
part: 불량
t: 납 부족
en: Insufficient solder
src: 4.5
gb: defect
terms: Insufficient Solder, Fillet, Non-wet, Wicking, Coplanarity, NWO
== 질문
- "납이 부족하다"는 말 속에 몇 가지 다른 현상이 있는가?
- SPI가 정상인데 Fillet이 부족하면 무엇을 보는가?
- Paste를 늘리면 해결되는가?
== 본문
**무엇이 부족한가부터**

| 현상 | 뜻 |
|---|---|
| Paste 부족 | Reflow 전 찍힌 양부터 적음 |
| 최종 납 · Fillet 부족 | Reflow 후 남은 납 · 모양이 부족 |
| 젖음 불량(Non-wet) | 양과 상관없이 표면이 덜 젖음 |
| Wicking | 납이 Lead를 타고 다른 곳으로 이동 |
| 평탄도 · 접촉 문제 | 부품과 Pad가 안 닿음 |
| HiP · Open | 숨은 접합의 계면 불량 · 단선 |

**진단 순서**

1. SPI에 이미 적은 부피 · 높이 · 면적 · 빠진 Deposit이 있는가
2. SPI 정상인데 Fillet만 부족 → 부품 · PCB 납땜성, 표면처리, 평탄도, Placement, Profile, Wicking
3. 특정 구멍 · 위치 · 인쇄 회차에 반복 → 막힘 · 빠짐 · 세정
4. Pad 치수 · 평탄도 · 표면 · 산화, 부품 끝단 모양 · 평탄도 · Lot
5. Placement X · Y · θ, 높이 · 힘
6. 실제 접합 TC와 Paste TDS 비교 (덜 녹음 · 덜 젖음)
7. BGA · LGA · BTC는 X-ray와 단면으로 HiP · Non-wet · 단순 적은 양을 구분

Paste를 무조건 늘리면 Bridge · Tombstone · Ball · Void · 기울기가 늘 수 있습니다. 판정은 Fillet만이 아니라 젖음 · 덮임 · Open · 저항 · 신뢰성으로 합니다.
== 오해
- 납이 부족하면 Paste를 늘린다 => 젖음 불량 · Wicking · 접촉 문제라면 효과 없이 다른 불량만 늘어납니다.
- Fillet이 작으면 불량이다 => 젖음 · 덮임 · 전기 · 신뢰성으로 판단합니다.
== 정리
- Paste 부족 · 최종 납 부족 · 젖음 불량 · Wicking · 접촉 · HiP를 구분한다.
- SPI 정상 여부가 원인 공정을 가르는 첫 갈림길이다.
- 양을 늘리는 대책은 다른 불량과 함께 평가한다.
== 확인
- SPI 부피는 정상인데 Reflow 후 한 부품 Lead만 Fillet이 없다. 첫 가설 두 가지는? => 그 부품 Lead의 납땜성 · 산화, 그리고 평탄도(Lead가 Pad에 안 닿음)입니다.
- BGA에서 납 부족처럼 보이는 X-ray 영상을 HiP와 구별하는 방법은? => 단면 · Pry(떼어 보기)로 계면이 붙었는지 확인합니다.

@unit shift
part: 불량
t: 부품 위치 이동
en: Component shift by stage
src: 4.6
gb: defect
terms: Component Shift, Pre-reflow AOI, Post-reflow AOI, Board Bounce
== 질문
- Shift는 어느 단계들에서 생길 수 있는가?
- 관찰 패턴별로 무엇을 먼저 의심하는가?
- DOE에서 응답은 어떻게 나누는가?
== 본문
**단계별로 나눕니다:** Printing 위치 편차 / 놓을 때 이미 생긴 치우침 / Reflow 중 젖음 · 자기 정렬 · 온도 차에 의한 이동 / 굳기 전 이송 · 취급에 의한 이동 / AOI · SPI 좌표 정합 · 측정 오차. Post-AOI 값 하나만 보면 이 원인들이 섞입니다.

| 관찰 | 먼저 볼 것 |
|---|---|
| Pre-AOI부터 같은 방향 | 프로그램, Fiducial, Vision · 교정, Feeder · Nozzle |
| Paste와 부품이 같은 방향 | Printer 정렬, Paste · Pad 상호작용 |
| Pre 정상, Post에서 이동 | 젖음 · 표면장력, Pad 모양, 온도 차, 휨 |
| 특정 Feeder · Nozzle · Head | 해당 장치 위치 · 진공 · 교정 |
| Board 가장자리 · 특정 구역 | 받침 · 휨, 열용량, 열풍 그림자, Oven Lane |
| θ만 증가 | Paste · Pad 비대칭, 놓기 θ, 좌우 젖음 차 |
| Reflow 직후 정상, 다음 공정 뒤 이동 | 굳는 시점, Conveyor 레일 · 틈 · 높이, Board 튐 |

**검증:** SPI → Pre-AOI → Reflow 직후 → Post-AOI를 잇고 위치 · 부품 · 방향 · Feeder · Nozzle · Lane별 Map을 만듭니다. DOE에서는 **놓기 X · Y · θ와 Reflow X · Y · θ를 따로** 응답으로 두고, Paste 치우침 × 놓기 치우침, 양쪽 부피 차 × Pad 모양, Pad 열 비대칭 × Reflow 조건 같은 상호작용을 봅니다.
== 오해
- Shift는 Mounter 정밀도 문제다 => Printing · Reflow · 이송 · 측정 단계 원인도 같은 모양을 만듭니다.
- X · Y · θ를 거리 하나로 합쳐 보면 된다 => 방향마다 원인이 달라 따로 봅니다.
== 정리
- Shift는 Printing · 놓기 · Reflow · 이송 · 측정 다섯 단계로 나눈다.
- 관찰 패턴이 단계를 알려 준다.
- 놓기와 Reflow 이동, X · Y · θ를 각각 응답으로 둔다.
== 확인
- Reflow 직후 AOI는 정상인데 다음 검사에서 위치가 달라졌다. 의심할 곳은? => 납이 충분히 굳기 전 Conveyor 이송 · Board 튐입니다.
- Board 오른쪽 가장자리 부품만 Reflow 후 이동한다. 볼 것 두 가지는? => 그 위치의 휨 · 받침과 Oven 안 온도 차(열풍 그림자 · Lane)입니다.

@unit crack
part: 불량
t: 부품 Crack
en: Component cracks (MLCC flex, thermal, molded package)
src: 4.7
gb: defect
terms: MLCC, Flex Crack, Thermal Shock, Popcorning, Depanelization, Strain Gauge, DPA
== 질문
- 부품 Crack은 어떤 종류로 나누는가?
- MLCC Flex Crack은 어디서 힘을 받는가?
- 진단에서 시간 순서가 중요한 이유는?
== 본문
**종류:** MLCC Flex Crack, MLCC 열 Crack, MLCC 납 Crack, 끝단 Crack, Mold Package Crack · Popcorning, 내부 Die Crack. 메커니즘과 확인 방법이 달라, 특히 MLCC Flex Crack과 Mold Package의 수분 Crack을 같은 원인으로 다루지 않습니다.

**힘이 오는 길:** MLCC Flex Crack은 PCB가 휘며 생긴 변형이 납 접합을 거쳐 세라믹 몸통으로 전해지는 경로가 먼저입니다. Reflow 뒤 Panel 분리, 전기 시험 Probe, Connector 꽂기, 나사 · 하우징 체결, 취급도 원인이 됩니다. Mounter Head의 힘 · Z 높이, Nozzle, 받침, Reflow 열충격도 확인 대상입니다. Mold Package Crack은 수분 민감도 · 노출 시간 · 보관 이력과 박리를 가려 봅니다.

**진단 순서**

1. Crack 위치 · 방향 · 모양, 발견 시점, 전기 증상, Board 위치 기록
2. 종류 분류 (Flex · 열 · 납 · 끝단 · Mold · Die)
3. Mounter 힘 · Z 높이, Nozzle, 받침 확인
4. Panel 분리 · 시험 Probe · Connector · 나사 · 취급을 **시간 순서대로** 추적
5. Board 전체 휨이 아니라 부품 자리의 국부 변형 · 주 방향 · 변형 속도를 Strain Gauge로 측정
6. 열충격은 예열 · 승온 · 냉각, 부품-Board 온도 차, Rework 이력으로 평가
7. 구조에 맞는 분석(DPA · 단면 · 초음파) 선택
8. 변형 한계는 부품 공급사 · 고객 · 제품 인증에서 확인

납이 너무 많은 Fillet과 너무 적은 것 모두 확인하고, 접합 모양과 세라믹 Crack의 관계도 봅니다.
== 오해
- MLCC Crack은 Reflow 열 때문이다 => Panel 분리 · 시험 · 체결 같은 기계 변형이 먼저 의심 대상입니다.
- Board 전체 휨으로 판단하면 된다 => 부품 자리의 국부 변형과 방향 · 속도를 잽니다.
== 정리
- Crack은 Flex · 열 · 납 · 끝단 · Mold · Die로 나눈다.
- Reflow 뒤 기계 공정을 시간 순서대로 따라가며 변형을 잰다.
- 한계값은 공급사 · 고객 · 제품 기준에서 가져온다.
== 확인
- Panel 분리선 가까운 MLCC만 Crack이 난다. 첫 가설과 확인은? => Panel 분리 때 Board 휨에 의한 Flex Crack입니다. 그 자리에 Strain Gauge를 붙여 분리 중 변형을 잽니다.
- Crack 시편의 종류를 가르기 위해 먼저 할 분석은? => 위치에 맞춘 단면(또는 DPA)으로 Crack 위치 · 방향을 봅니다.

@unit missing
part: 불량
t: 부품 미실장(Missing)
en: Missing component by sequence
src: 4.8
gb: defect
terms: Missing Component, Vision Reject, Program Skip, False Accept, Challenge Sample, BOM
== 질문
- Missing은 다른 어떤 불량과 구분해야 하는가?
- 발생 시점에 따라 어디를 조사하는가?
- 예방은 어떻게 하는가?
== 본문
Missing, 다른 부품(오삽), 극성, 위치 불량, Tombstone, 납 없음 · Open은 따로 코드화합니다. 부품이 정말 없는지, 다른 부품인지, AOI가 잘못 본 것인지부터 확인합니다.

| 확인 결과 | 조사할 곳 | 핵심 증거 |
|---|---|---|
| 집으려 했으나 실패 | Feeder · Pocket · 보내기 · Nozzle · 진공 | Pocket 사진, Feeder 수량, 진공 곡선, Nozzle ID |
| 집은 뒤 Vision Reject | Vision · 조명 · Library · Reject 경로 | 인식 사진, Reject Log, Library 개정 |
| 놓기 명령 · 확인 불일치 | 옮기기 · Head · 놓기 | Head Log, 진공 끔 · Blow 시점 |
| Pre-AOI에서 이미 없음 | Mounter · Reflow 전 취급 · Paste 점착 | Pre-AOI 사진, 놓기 Log, 인쇄-실장 간격 |
| Pre 있음, Post 없음 | Reflow 입출구 · Conveyor · 취급 · AOI 착시 | 전 · 후 사진, Oven · Conveyor Log |
| AOI 정상인데 시험 · 고객에서 발견 | AOI 검사 범위 · 놓침, 다른 Open | AOI RefDes 목록, 시험 범위, X-ray · 분석 |

**예방:** BOM 개정과 Mounter · AOI 프로그램 개정을 맞추고, RefDes 실장 · Skip 설정, Feeder Map, 품번, Panel 좌표를 확인합니다. 부품을 일부러 뺀 Board(Challenge Sample)로 AOI가 정말 잡는지 확인합니다. 전기 시험이 잡을 수 있는지는 실제 시험 범위에 따라 다릅니다.

관리 지표도 **집기 실패 · 옮기다 떨어뜨림 · 놓기 실패 · Reflow 전 손실 · Reflow 후 손실 · AOI 놓침**으로 나눠 둡니다.
== 오해
- Missing은 Mounter가 안 놓은 것이다 => 여러 단계에서 사라질 수 있고 AOI 놓침도 있습니다.
- AOI가 정상이면 부품은 다 있다 => AOI 검사 범위 · 프로그램에 빠진 RefDes는 못 잡습니다.
== 정리
- 정말 없음 · 오삽 · AOI 착시를 먼저 가른다.
- 발생 시점 표로 조사 장소와 증거를 정한다.
- 프로그램 개정 일치, Challenge Sample, 단계별 지표로 예방한다.
== 확인
- Pre-AOI에는 있던 부품이 Post-AOI에 없다. 볼 증거는? => 전 · 후 사진 비교, Oven 입출구 · Conveyor Log, Board 이동 이력입니다.
- AOI가 Missing을 잡는지 확인하는 가장 직접적인 방법은? => 부품을 일부러 뺀 Challenge Board를 흘려 보는 것입니다.

@unit hip
part: 불량
t: Head-in-Pillow
en: Head-in-pillow in BGA joints
src: 4.9
gb: defect
terms: Head-in-Pillow, BGA, Dynamic Warpage, Flux Activity, Dye-and-Pry, Nitrogen Reflow
== 질문
- HiP는 무엇이고, 무엇과 구분하는가?
- 어떤 원인들이 겹쳐 생기는가?
- 불량이 Array 어디에 몰리는지로 무엇을 알 수 있는가?
== 본문
BGA Ball과 Paste가 Reflow 중 **닿기는 했지만 하나로 합쳐지지 못한** 숨은 접합 불량입니다. 베개 위에 머리를 얹은 모양이라 이런 이름이 붙었습니다. Non-wet Open, 완전 Open, 납 부족, Void, 어긋남과 구분하고, 전기 시험 통과만으로 HiP가 없다고 하지 않습니다.

**겹치는 원인**

- Reflow 중 Package · PCB 휨(Dynamic Warpage)으로 Ball과 Paste가 떨어졌다 늦게 다시 닿음
- Ball 산화 · 오염
- Flux 활성이 약하거나 열 이력 중 소진
- Paste 양 · 높이 · 정렬, Ball-Paste 정렬
- Profile, 분위기(O₂), 온도 차
- Ball 합금 · 크기 · 높이 · 평탄도, Package Lot

**분포로 가설 좁히기**

| 분포 | 먼저 의심 | 볼 자료 |
|---|---|---|
| 무작위 Ball | Ball 표면 산화 · 오염, Flux, 재료 Lot | Lot, 보관, 단면 · Pry, 표면 분석 |
| 모서리 · 바깥 줄 | 휨, 접촉 틈 | 온도별 휨 Map, 모서리 TC |
| 가운데 묶음 | 오목 휨, 받침, 온도 차 | 가운데 · 모서리 휨, 구리 배치 |
| 특정 줄 | Smile · Frown · Twist, PCB 구리 비대칭 | 줄별 HiP Map, PCB 배치 |
| 특정 Package Lot | Package 휨, Ball 높이 · 표면 | Lot · Date Code, 공급사 자료 |
| SPI 적은 양 · 치우침과 겹침 | Printing · 정렬 | 3D SPI |
| Air에서 많고 N₂에서 줆 | 산화 · Flux 보호 | O₂ ppm, 같은 조건 Air/N₂ DOE |

**검증 순서:** 확인된 HiP와 X-ray 의심을 나눠 Row · Column · Package · Board 위치 Map → SPI · 정렬 · 온도별 휨 연결 → 가운데 · 모서리 TC와 O₂ → Ball 표면 · Flux 활성 → X-ray를 단면 · Dye-and-Pry로 검증해 오판 관리 → 개선 후 확인된 HiP율과 열 Cycle 신뢰성.

N₂는 산화를 막는 보조 수단이지, 휨이나 Printing 원인을 대신하는 만능 대책이 아닙니다.
== 오해
- 전기 시험이 통과하면 HiP는 없다 => 살짝 닿아 통과하다 나중에 끊어질 수 있습니다.
- N₂로 바꾸면 해결된다 => 휨 · 인쇄 원인이라면 남습니다.
- X-ray 의심 = HiP 확정 => 단면 · Dye-and-Pry로 확인합니다.
== 정리
- HiP = 닿았지만 합쳐지지 못한 숨은 접합.
- 휨 · 산화 · Flux · Paste · Profile이 겹쳐 생긴다.
- Array 분포 Map이 가설을 좁힌다.
== 확인
- BGA 모서리 Ball에만 HiP가 몰린다. 첫 가설과 볼 자료는? => Reflow 중 Package 휨으로 모서리가 들뜬 것입니다. 온도별 휨 Map과 모서리 TC를 봅니다.
- X-ray 의심 접합이 실제 HiP인지 확인하는 방법은? => 단면이나 Dye-and-Pry로 계면이 합쳐졌는지 봅니다.

@unit inspect
part: 검사
t: SPI · AOI · X-ray
en: Inspection systems and their limits
src: 2.7 5.1 5.2 5.3
gb: equipment
terms: SPI, AOI, AXI, ICT, MSA, Gage R&R, False Call, False Accept, Escape, Golden Board
== 질문
- 검사 장비마다 무엇을 보고 무엇을 못 보는가?
- 측정 시스템은 어떻게 관리하는가?
- AOI 성능을 정확도 하나로 평가하면 안 되는 이유는?
== 본문
**검사 결과는 "결함 없음"의 증명이 아니라 그 장비가 그 조건에서 볼 수 있는 특성에 대한 결과입니다.**

| 수단 | 보는 것 | 한계 |
|---|---|---|
| SPI | Reflow 전 Paste 부피 · 높이 · 면적 · 위치 | 최종 접합 판정 아님 |
| Pre-AOI | 부품 유무 · 극성 · 위치 · 기울기 | 접합 전 상태 |
| Post-AOI | 보이는 접합 · Fillet · Bridge · Tombstone | BGA · QFN 숨은 접합 · 내부 Void 못 봄 |
| 2D X-ray | 숨은 접합 · Void 의심 | 겹침 · 각도 · 해상도 · 문턱값 |
| 3D CT | 내부 3차원 | 시간 · 비용 · 재구성 착시 |
| ICT · 기능 시험 | Open · Short · 기능 | 구조 결함 없음을 보증하지 못함 |
| 단면 · SEM/EDS | 계면 · IMC · Void · Crack | 파괴, 위치 선정 |
| Dye-and-Pry | 접합이 붙었는지 | 절차 · 판정 일관성 |

**SPI 측정 방식:** 2D 면적, 3D Laser 삼각측량, 패턴 투영(Moiré · 위상). 장비마다 센서 · 보정 · Filter가 달라 숫자가 같아도 정의가 같다고 보지 않습니다. 높이는 기준면 · PCB 휨의 영향을 받습니다.

**측정 시스템 관리**

1. 가장 작은 Pad · 대표 Package · Board 위치별로 Gage R&R · 편향 · 교정 확인
2. PCB 휨 · 기준면 · Mask 표면이 값에 주는 영향 확인
3. BOM · CAD · Stencil · Printer · SPI Recipe 개정을 맞추고 첫 Board 확인
4. 규격 한계(Specification Limit)와 관리 한계(Control Limit)를 구분
5. Printer 자동 보정(Closed-loop)은 MSA · DOE · 추적성을 갖춘 뒤 적용

**AOI 성능 지표:** False Call(정상을 불량으로), False Accept(불량을 정상으로), Escape(놓쳐서 다음 단계 · 고객으로), Recall, 재검 부담. 불량이 드문 생산 데이터에서는 정확도(Accuracy)가 높아도 실제 불량을 잡는 비율(Recall)이 낮을 수 있으니, 정의 · 분모 · 검증 시편을 분명히 합니다.

Camera · 조명 · Software · Recipe를 바꾼 뒤에는 Golden Board와 Challenge Board로 검출 성능을 다시 확인하고, X-ray · 시험 · 분석에서 찾은 Escape는 AOI 프로그램과 앞 공정에 되돌려 줍니다.
== 오해
- AOI 정확도 99%면 충분하다 => 불량이 1% 미만이면 다 정상이라고 해도 99%입니다. Recall · False Accept를 봅니다.
- 검사에서 안 나오면 결함이 없다 => 그 장비가 볼 수 있는 범위 안에서만 없다는 뜻입니다.
- Threshold를 풀어 False Call을 줄이면 좋다 => False Accept · Escape가 늘 수 있습니다.
== 정리
- 각 검사의 보는 것 · 못 보는 것을 짝으로 기억한다.
- Gage R&R · 기준면 · 개정 일치 · 규격 vs 관리 한계를 관리한다.
- AOI는 False Call · False Accept · Escape · Recall로, 분모를 밝혀 평가한다.
== 확인
- Board 1,000장 중 실제 불량 10장, AOI가 그중 6장을 잡고 정상 20장을 불량으로 판정했다. Recall은? => 6 / 10 = 60%입니다. (False Call은 정상 990장 중 20장, 약 2%)
- Post-AOI로 QFN Thermal Pad Void를 판정할 수 없는 이유는? => Package 아래 숨은 접합이라 광학으로 보이지 않아, X-ray가 필요합니다.

@unit rca
part: 분석과 관리
t: 원인 분석 절차
en: Root cause analysis procedure
src: 6.1 6.2 6.3 6.4 6.5 6.6
gb: defect
terms: Root Cause Analysis, Defect Map, Pareto, Competing Hypothesis, Block Factor
== 질문
- 원인 분석은 어떤 단계로 하는가?
- "처음 이상이 보인 단계"는 어떻게 찾는가?
- 경쟁 가설에는 무엇을 적는가?
== 본문
**1단계 · 정의와 측정 신뢰성.** 불량 코드와 사진 기준을 먼저 정하고 비슷한 불량(완전 · 일부 Tombstone, Loose · Mid-chip Ball, 큰 · 계면 Void, Shift 단계, Crack 종류)을 나눕니다. 검사 Recipe · 교정 · 좌표 정합 · 문턱값을 확인하기 전에는 공정 원인을 단정하지 않습니다.

**2단계 · 처음 생긴 단계 찾기.** 같은 RefDes로 증거를 잇습니다: 인쇄 SPI → Pre-AOI · 놓기 Log → Reflow TC · Oven Log → Post-AOI · X-ray → 시험 · 분석.

| 처음 이상이 보인 곳 | 먼저 볼 공정 | 바로 볼 것 |
|---|---|---|
| SPI | Printing · Stencil · Paste · 받침 | 구멍 · TE · 세정 · Paste 상태 · 정렬 |
| SPI 정상, Pre-AOI 이상 | Placement | X · Y · θ · Fiducial · 진공 · 힘 · 프로그램 |
| Pre-AOI 정상, Reflow 후 이상 | Reflow · 재료 · Pad · 휨 | 실제 TC · 젖음 · Flux · 분위기 · 온도 차 |
| Reflow 직후 정상, 다음 공정 뒤 이상 | 냉각 · 이송 · Panel 분리 · 시험 | 굳는 시점 · Board 변형 · 기계 하중 |
| AOI와 시험 · 분석 결과 불일치 | 검사 범위 · 측정 시스템 | 프로그램 개정 · 문턱값 · Golden · Challenge |

이 표는 원인을 확정하는 규칙이 아니라 다음에 볼 곳을 좁히는 틀입니다.

**3단계 · 불량 Map과 Pareto.** Board 위치, RefDes · Package · 크기 · 방향, 부품 · PCB · Paste Lot, Stencil 구멍 · Printer · 방향 · 닦기 회차, Feeder · Nozzle · Head, Oven Lane · 방향, 발생 단계 · 검사 장비로 층을 나눕니다. 위치 군집과 Lot · 설비 군집을 같이 보면 설계 문제와 설비 · 재료 문제를 가를 수 있습니다.

**4단계 · 경쟁 가설 2~3개.** 각 가설에 ① 맞다면 보여야 할 데이터 ② 지지 증거 ③ 맞지 않는 증거 ④ 다른 가설과 가를 실험 ⑤ 바꿀 인자와 고정할 인자를 적습니다.

**5단계 · 원인 가르는 실험.** 처음 이상 단계 전후의 인자부터, 한 번에 여러 Recipe를 바꾸지 않고, Lot · 설비를 Block으로 기록하고, 서로 다른 응답(X · Y · θ, 부피 · 높이)을 하나로 합치지 않고, 전후 검사 조건을 같게 합니다.

**6단계 · 지속성 확인.** 한 Lot의 개선을 바로 일반화하지 않고 다른 위치 · Lot · Feeder · Lane · 시간대에서 재현을 본 뒤 Control Plan과 변경 관리에 반영합니다.
== 오해
- 불량 이름을 보면 원인 공정을 안다 => 처음 이상이 보인 단계의 데이터로 좁힙니다.
- 가장 그럴듯한 원인 하나로 바로 대책을 세운다 => 경쟁 가설과 반증 데이터로 먼저 가릅니다.
== 정리
- 정의 → 처음 단계 → Map · Pareto → 경쟁 가설 → 가르는 실험 → 지속성.
- 측정 시스템 확인이 공정 원인 판단보다 먼저다.
- 위치 군집 = 설계 쪽, Lot · 설비 군집 = 재료 · 설비 쪽 단서.
== 확인
- Bridge 불량이 SPI 단계에서 이미 Paste 이어짐으로 보인다. 어느 공정부터 보나? => Printing(구멍 · 번짐 · 밑면 오염 · 정렬)입니다.
- 불량이 Board 같은 좌표에 몰리고 Lot과는 상관없다. 어느 쪽을 의심하나? => 설계(Pad · 구리 · 구멍) 또는 그 위치의 받침 · 온도 같은 위치 고정 원인입니다.

@unit dev
part: 분석과 관리
t: DOE · SPC · 양산 관리
en: DOE, SPC and control plan
src: 7.1 7.2 7.3 7.4 8.1 8.2 8.3 8.4 8.5 9.1 9.2
gb: report
terms: DOE, SPC, Cpk, Specification Limit, Control Limit, Control Plan, KPI
== 질문
- SMT DOE에서 지킬 원칙은?
- SPC에서 규격 한계와 관리 한계는 어떻게 다른가?
- 개선안마다 어떤 부작용을 함께 보는가?
== 본문
**DOE 원칙**

| 원칙 | 하는 법 |
|---|---|
| 측정 먼저 | SPI · AOI · X-ray의 Gage R&R · 편향 · 교정 확인 뒤 실험 |
| 단계별 응답 | 놓기 Shift와 Reflow Shift, SPI Paste와 최종 접합을 나눔 |
| 방향별 응답 | X · Y · θ, 부품 장축 · 단축을 나눔 |
| Package별 | 0201 · 0402 · QFP · QFN · BGA를 한 조건으로 묶지 않음 |
| Block | 위치 · 부품 Lot · Paste Lot · Feeder · Nozzle · Lane · 시간 · 근무조 기록 |
| 상호작용 | Paste 부피 × Pad 모양, 놓기 힘 × Package, 열 비대칭 × 방향 |
| 여러 응답 | 목표 불량 외 Bridge · Open · Tombstone · Void · Crack · 신뢰성 |

**SPC:** 평균만 보지 않고 표준편차 · CV · P5/P95 · 최대 · 불량률 · 위치 Map · 추세 · Cpk/Ppk를 봅니다. Cpk/Ppk는 분포 · 안정성 · 측정 시스템 · 규격의 타당성을 먼저 확인한 뒤 씁니다.

- **규격 한계:** 제품 · 고객 · 설계 요구로 정한 허용 범위
- **관리 한계:** 안정된 공정의 통계적 변동으로 계산한 경계

둘을 바꿔 쓰지 않습니다. [계산식](#/smt/calc)

**개선안과 부작용**

| 개선 | 기대 | 같이 볼 부작용 |
|---|---|---|
| Paste 늘림 | 납 부족 감소 | Bridge, Tombstone, Ball, Void, 기울기 |
| Paste 줄임 | Bridge 감소 | Open, 납 부족, 접합 높이 |
| TAL · Peak 올림 | 젖음 · 뭉침 개선 | Flux 소진, 산화, 부품 열응력, IMC 성장 |
| N₂ | 산화 억제 | 비용, Flux 상호작용, 휨 · 인쇄 원인은 그대로 |
| Vacuum Reflow | 기포 배출 | Bridge, 접합 부풂 |
| Stencil Coating | 빠짐 · 세정 개선 | Coating 열화, 수명 |
| AOI Threshold 완화 | False Call 감소 | False Accept · Escape 증가 |
| AI 재검사 | 재검 부담 감소 | Label 품질, 분포 변화, 놓침 |

**Control Plan 묶음:** 자재 입고(Paste · PCB · 부품 Lot, 보관 · 해동, 개정 일치) · Printing(Stencil 실측 · 이력, Printer 교정, 받침, 대기 시간, SPI MSA · SPC, 닦기 주기) · Placement(Feeder · Nozzle · 진공, Library · 교정, Fiducial, 힘 · 높이 의미, Log와 Pre-AOI 연계) · Reflow(TDS · 부품 한계, 실장 Board TC, Lane · 방향 차이, N₂ · O₂, 변경 후 전체 불량) · 검사(개정 정합, MSA · Golden · Challenge, 지표 분모, 불량 Map).

**KPI에는 분모를 적습니다.** 불량률이 Board당인지 부품당인지, Recall의 기준이 Golden Sample인지 분석으로 확인된 불량인지 밝힙니다.
== 오해
- 관리 한계 안이면 합격이다 => 관리 한계는 공정 안정성, 합격은 규격 한계로 판단합니다.
- 한 불량이 줄면 개선이다 => 표의 부작용까지 함께 확인합니다.
- Cpk는 데이터만 있으면 계산해 쓴다 => 분포 · 안정성 · 측정 시스템 확인이 먼저입니다.
== 정리
- 측정 먼저 · 단계 · 방향 · Package별 응답 · Block · 상호작용 · 여러 응답.
- 규격 한계 ≠ 관리 한계, Cpk는 전제 확인 뒤.
- 개선안마다 짝이 되는 부작용을 같이 잰다.
== 확인
- 규격 4.0 ~ 6.0, 평균 5.2, 표준편차 0.2일 때 Cpk는? => min(6.0 − 5.2, 5.2 − 4.0) / (3 × 0.2) = 0.8 / 0.6 ≈ 1.33입니다.
- AOI Threshold를 풀어 재검이 줄었다. 반드시 같이 확인할 것은? => False Accept와 다음 단계(X-ray · 시험 · 고객) Escape입니다.

@terms
- SMT | Surface Mount Technology | PCB 표면에 부품을 올려 납땜하는 기술 | Surface-mount_technology
- Solder Paste | | 땜납 가루와 Flux를 섞은 반죽 | Solder_paste
- Stencil | | Paste를 찍을 구멍이 뚫린 얇은 금속판 | Stencil
- Reflow | | Paste를 녹였다 굳혀 접합을 만드는 가열 | Reflow_soldering
- RefDes | Reference Designator | Board 위 부품 위치 이름 (R12, C3 등) | Reference_designator
- Traceability | | 제품 · 조건 이력을 거슬러 찾을 수 있는 것 | Traceability
- Thixotropy | | 밀면 묽어지고 가만두면 되직해지는 성질 | Thixotropy
- Aperture | | Stencil 구멍 |
- Area Ratio | AR | 구멍 바닥 면적 ÷ 구멍 벽 면적 |
- Aspect Ratio | | 최소 구멍 폭 ÷ Stencil 두께 |
- Transfer Efficiency | TE | 찍힌 Paste 부피 ÷ 구멍 부피 |
- Slump | | 찍힌 Paste가 퍼져 내려앉는 것 |
- Squeegee | | Paste를 밀어 구멍을 채우는 날 |
- Separation | | 인쇄 뒤 Stencil과 PCB를 떼는 동작 |
- Board Support | | 인쇄 · 실장 때 PCB 아래를 받치는 Pin · 지그 |
- Gasketing | | Stencil과 PCB가 틈 없이 밀착되는 것 |
- Under-stencil Wipe | | Stencil 밑면 닦기 |
- Step Stencil | | 자리마다 두께를 달리한 Stencil |
- CV | Coefficient of Variation | 표준편차 ÷ 평균 | Coefficient_of_variation
- Pick and Place | P&P | 부품을 집어 Board에 올리는 장비 · 공정 | Pick-and-place_machine
- Feeder | | Tape · Reel의 부품을 집는 위치로 내보내는 장치 |
- Nozzle | | 진공으로 부품을 집는 끝 |
- Fiducial | | Board 좌표를 맞추는 기준 표식 | Fiducial_marker
- Vision Recognition | | Camera로 부품 · 기준 위치를 인식해 좌표를 보정하는 것 | Machine_vision
- Z-height | | 부품을 내려놓는 높이 |
- Placement Force | | 부품을 누르는 힘 |
- Reflow Profile | | Reflow 중 시간에 따른 온도 곡선 | Reflow_soldering
- Ramp | | 온도를 올리는 구간 |
- Soak | | 온도를 고르게 유지하는 구간 |
- Peak | | 최고 온도 |
- TAL | Time Above Liquidus | 액상선 위에 머무는 시간 |
- Liquidus | | 합금이 완전히 녹는 온도 | Liquidus_and_solidus
- Thermocouple | TC | 두 금속 접점으로 온도를 재는 센서 | Thermocouple
- Self-alignment | | 녹은 납의 표면장력이 부품을 Pad 쪽으로 맞추는 현상 |
- Wetting | | 녹은 납이 표면에 퍼져 붙는 것 | Wetting
- Warpage | | 열 · 재료 차이로 휘는 것 |
- MSL | Moisture Sensitivity Level | 흡습에 따른 Reflow 위험 등급 | Moisture_sensitivity_level
- Tombstoning | | Chip 부품 한쪽이 들려 서는 불량 |
- Drawbridge | | 한쪽이 일부만 들린 상태 |
- Thermal Mass | | 데우는 데 드는 열의 크기 (열용량) | Heat_capacity
- Thermal Via | | 열을 빼려고 Pad 밑에 둔 Via | Via_(electronics)
- Solderability | | 표면이 납에 잘 젖는 정도 | Solderability
- Solder Bridge | | 이웃 Pad · Lead가 납으로 이어진 불량 |
- Paste Bridge | | 인쇄 단계에서 Paste가 이어진 상태 |
- Solder Mask Dam | | 이웃 Pad 사이에 남긴 Solder Mask 띠 | Solder_mask
- QFP | Quad Flat Package | 네 변에 갈매기 날개 Lead가 있는 Package | Quad_flat_package
- QFN | Quad Flat No-lead | 바닥에 단자가 드러난 Package | Flat_no-leads_package
- Thermal Pad | | Package 바닥의 큰 방열 Pad |
- Solder Ball | | 접합 밖에 생긴 작은 납 공 | Solder_ball
- Mid-chip Ball | | Chip 몸통 옆 가운데에 생긴 큰 납 공 |
- Spattering | | 가열 중 Flux · 납이 튄 것 |
- Graping | | 가루가 덜 합쳐져 포도송이처럼 남은 것 |
- Void | | 접합 속 빈 공간 |
- Via-in-Pad | | Pad 안에 둔 Via | Via_(electronics)
- Kirkendall Void | | 확산 속도 차이로 계면에 생기는 미세 공극 | Kirkendall_effect
- 3D CT | | X-ray 단층 촬영으로 내부를 3차원으로 보는 분석 | Industrial_computed_tomography
- Insufficient Solder | | 납이 부족한 접합 |
- Fillet | | 접합 가장자리의 오목한 납 모양 |
- Non-wet | | 납이 표면에 젖지 않은 것 | Wetting
- Wicking | | 납이 Lead를 타고 다른 곳으로 빨려 올라가는 것 | Capillary_action
- Coplanarity | | 단자들이 한 평면에 있는 정도 | Coplanarity
- Component Shift | | 부품이 정해진 위치에서 벗어난 것 |
- Pre-reflow AOI | | Reflow 전 광학 검사 |
- Post-reflow AOI | | Reflow 후 광학 검사 |
- Board Bounce | | 이송 중 Board가 튀는 것 |
- MLCC | Multilayer Ceramic Capacitor | 적층 세라믹 Capacitor | Ceramic_capacitor
- Flex Crack | | Board 휨으로 생긴 MLCC Crack |
- Thermal Shock | | 급한 온도 변화로 생기는 응력 | Thermal_shock
- Popcorning | | 흡습된 Package가 Reflow 중 수증기로 갈라지는 것 | Moisture_sensitivity_level
- Depanelization | | Panel을 낱장 Board로 나누는 공정 | Depaneling
- Strain Gauge | | 변형을 재는 센서 | Strain_gauge
- DPA | Destructive Physical Analysis | 부품을 갈라 내부를 보는 파괴 분석 | Failure_analysis
- Missing Component | | 부품이 없는 불량 |
- Vision Reject | | 인식 실패로 버린 부품 |
- Program Skip | | 프로그램 설정으로 실장하지 않은 자리 |
- Challenge Sample | | 일부러 불량을 넣어 검사 능력을 확인하는 시편 |
- BOM | Bill of Materials | 부품 목록 | Bill_of_materials
- Head-in-Pillow | HiP | Ball과 Paste가 닿았지만 합쳐지지 못한 불량 | Head-in-pillow_defect
- BGA | Ball Grid Array | 바닥에 Solder Ball이 격자로 있는 Package | Ball_grid_array
- Dynamic Warpage | | 온도에 따라 변하는 휨 |
- Flux Activity | | Flux가 산화막을 없애는 능력 | Flux_(metallurgy)
- Dye-and-Pry | | 염료를 스며들게 한 뒤 떼어 계면을 보는 분석 |
- Nitrogen Reflow | | 산소를 줄인 N₂ 분위기 Reflow |
- SPI | Solder Paste Inspection | 찍힌 Paste를 재는 검사 |
- AOI | Automated Optical Inspection | 자동 광학 검사 | Automated_optical_inspection
- AXI | Automated X-ray Inspection | 자동 X-ray 검사 | Automated_X-ray_inspection
- ICT | In-Circuit Test | 회로 전기 검사 | In-circuit_testing
- MSA | Measurement System Analysis | 측정 시스템 분석 | Measurement_system_analysis
- Gage R&R | | 측정 반복성 · 재현성 평가 | ANOVA_gauge_R&R
- False Call | | 정상을 불량으로 판정 |
- False Accept | | 불량을 정상으로 판정 |
- Escape | | 놓쳐서 다음 단계 · 고객으로 넘어간 불량 |
- Golden Board | | 기준으로 쓰는 승인된 Board |
- Root Cause Analysis | RCA | 근본 원인을 찾는 절차 | Root-cause_analysis
- Defect Map | | 불량 위치를 좌표에 찍은 지도 |
- Pareto | | 불량을 많은 순서로 늘어놓아 중점을 찾는 방법 | Pareto_chart
- Competing Hypothesis | | 함께 세워 비교하는 여러 원인 가설 |
- Block Factor | | Lot 같은 잡음 요인을 묶어 기록 · 분리하는 인자 | Blocking_(statistics)
- DOE | Design of Experiments | 여러 인자를 계획적으로 바꿔 효과를 보는 실험 | Design_of_experiments
- SPC | Statistical Process Control | 통계로 공정 변동을 관리하는 방법 | Statistical_process_control
- Cpk | | 규격 대비 공정 능력 지수 | Process_capability_index
- Specification Limit | | 제품 · 고객 요구로 정한 허용 범위 |
- Control Limit | | 안정된 공정의 통계적 변동 경계 | Control_chart
- Control Plan | | 무엇을 어떻게 관리하고 이상 때 무엇을 할지 적은 계획 |
- KPI | Key Performance Indicator | 핵심 관리 지표 | Performance_indicator
