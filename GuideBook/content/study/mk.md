@course
code: MK
name: Laser Marking
ko: Package 표면 Laser Marking
one: Laser로 EMC 표면을 바꿔 문자 · 로고 · 2D Code를 새기는 공정
gb: mk

@intro
Laser Marking은 Mold가 끝난 Package의 **EMC 표면**에 Laser를 쏘아, 색 · 광택 · 높이를 국부적으로 바꿔 문자 · 로고 · 2D Code를 남기는 공정입니다. 잉크를 바르는 것이 아니라 **표면 재료 자체를 바꾸는 일**입니다.

좋은 Mark는 "까맣게 잘 보이는 자국"으로 끝나지 않습니다. 잘 보이고, 모양이 반듯하고, 너무 깊지 않고, 부스러기가 없고, Reader가 읽을 수 있고, 안쪽 Die · Wire에 영향을 주지 않아야 합니다. 이 여러 조건을 한꺼번에 맞추는 범위를 찾는 것이 공정 개발입니다.

이 과정은 설비와 재료를 먼저 보고, Laser 변수를 식으로 정리한 뒤, 품질 · 2D Code · 내부 영향, 불량과 분석, 마지막으로 개발과 양산 관리 순서로 갑니다.

@flow
- Package 공급 · 고정 | system | Strip 또는 낱개 Package를 정해진 위치 · 높이에 놓는다
- 정렬 · 초점 | system | Vision으로 위치를 맞추고, Package 높이에 초점을 맞춘다
- Laser 조사 | param | Galvo Scanner가 Beam을 움직여 문자 · Code를 그린다
- 연기 · 입자 포집 | carbon | 국소 배기가 Plume과 부스러기를 빨아들인다
- Mark 검사 | quality | 대비 · 선폭 · 깊이 · 오염을 본다
- Code 판독 | code | Verifier 등급과 실제 Reader 판독을 따로 확인한다

@chain
- Laser · 광학 조건
- EMC의 흡수 · 산란
- 에너지가 쌓이는 깊이 · 범위
- 재료 반응 (변색 · 분해 · 제거)
- 표면 Mark 품질 · 내부 영향

@unit intro
part: 큰 그림
t: Laser Marking 한눈에 보기
en: What laser marking does
src: 1.1 1.2 1.3
gb: concept
figs: Laser Marking 단면 개념도
terms: Laser Marking, EMC, DPM, Data Matrix, CTQ
== 질문
- Laser Marking은 표면에서 무엇을 바꾸는가?
- "잘 된 Mark"의 조건은 몇 가지인가?
- Recipe 숫자와 Mark 품질 사이에는 무엇이 있는가?
== 본문
Laser가 EMC에 닿으면 일부는 반사되고, 일부는 Filler에 부딪혀 흩어지고, 일부가 흡수되어 열이 됩니다. 이 열과 빛이 표면을 **변색 · 분해 · 탄화 · 제거**시키며 주변과 다르게 보이는 자국을 만듭니다.

잘 된 Mark는 아래 다섯 가지를 함께 만족해야 합니다.

1. 요구된 대비와 모양이 나온다.
2. 문자 · Code가 정해진 판독 조건에서 읽힌다.
3. 깊이 · 열 변형 · 부스러기 · 그을음이 관리 범위 안에 있다.
4. 안쪽 Die · 금속 배선 · Wire · 계면에 허용되지 않는 영향이 없다.
5. 설비 · 재료 Lot · Mold Cavity · Package 위치가 바뀌어도 재현된다.

Recipe 숫자에서 Mark 품질로 바로 건너뛰면 원인을 놓칩니다. 그 사이에 **EMC가 빛을 얼마나 흡수 · 산란하는지 → 에너지가 어디에 쌓이는지 → 재료가 어떻게 반응하는지 → 어떻게 재는지**가 있습니다. 불량을 만나면 이 사슬의 어느 고리에서 시작됐는지를 먼저 묻습니다.

품질 영역도 하나가 아닙니다.

| 영역 | 보는 것 | 하나만 보면 놓치는 것 |
|---|---|---|
| 보임새 | 대비 · 색차 | 대비가 높아도 Code는 안 읽힐 수 있음 |
| 형상 | 선폭 · 경계 · Cell 모양 | 흐림이 광학 문제인지 재료 변형인지 |
| 깊이 | 함몰 깊이 · 남은 Mold 두께 | 함몰량 ≠ 제거 깊이 ≠ 변질층 |
| 오염 | 그을음 · 부스러기 | 색만으로 성분을 정할 수 없음 |
| 판독 | Verifier 등급 · Reader 판독률 | 둘은 서로 다른 응답 |
| 신뢰성 | 내부 손상 · 박리 · 전기 특성 | 겉이 좋아도 안은 따로 확인 |
== 오해
- Laser Marking은 표면에 무엇을 칠하는 것이다 => EMC 표면 재료 자체를 바꾸는 일입니다.
- 진하게 보이면 좋은 Mark다 => 대비 · 형상 · 깊이 · 오염 · 판독 · 신뢰성을 함께 봅니다.
- 겉이 깨끗하면 안쪽도 괜찮다 => 표면 외관과 Package 내부 영향은 따로 확인합니다.
== 정리
- Laser 에너지가 EMC에 흡수 · 산란되어 표면을 바꾸면서 Mark가 생긴다.
- 품질은 보임새 · 형상 · 깊이 · 오염 · 판독 · 신뢰성 · 재현성의 여러 응답이다.
- Recipe와 결과 사이의 중간 고리(흡수 → 에너지 분포 → 반응 → 측정)를 본다.
== 확인
- Mark 대비가 아주 좋은데 Reader가 못 읽는 경우가 생기는 이유는? => 대비와 판독은 다른 응답이기 때문입니다. 선폭이 넓어져 Cell 모양이 무너지거나 Finder Pattern이 손상되면 대비가 좋아도 읽지 못합니다.
- 불량 원인을 찾을 때 Recipe 다음에 볼 고리는? => EMC가 그 파장의 빛을 얼마나 흡수 · 산란하는지, 즉 재료와 빛의 상호작용입니다.

@unit system
part: 설비와 재료
t: 설비 구성과 실제값
en: System components and workpiece values
src: 2.1 2.2
gb: equipment
terms: Galvo Scanner, F-theta Lens, Focus Offset, Beam Profiler, Power Meter, Fume Extraction, Verifier
== 질문
- Marking 설비는 어떤 부품으로 이루어지는가?
- 설비 화면의 값과 Package 위의 실제값은 왜 다른가?
- 설비를 정기적으로 무엇으로 확인하는가?
== 본문
Beam이 지나가는 길을 따라가면 설비가 보입니다.

| 부품 | 하는 일 | 공정 개발에서 볼 것 |
|---|---|---|
| Laser Source | 파장 · Pulse · 출력을 만든다 | 실제 출력 · Pulse Energy · 안정도 |
| Beam 전달 · 확대 | Beam을 Head로 보내고 굵기를 맞춘다 | 광학 손실, 정렬, 보호창 오염 |
| Galvo Scanner + F-theta Lens | 거울 두 장으로 XY를 그리고 평면에 초점을 모은다 | Field 중앙 · 가장자리 차이, 왜곡 |
| Z · 초점 Stage | Package 높이에 초점을 맞춘다 | 두께 · 휨, 초점 기준, Offset 부호 |
| 고정 지그 | Package 위치를 반복해서 잡는다 | XYθ 반복성, 높이 · 기울기 |
| Vision | 위치 정렬, Code 확인 | 해상도, 조명, 노출 |
| 국소 배기 · Air | 연기 · 입자를 빨아들인다 | 노즐 거리 · 각도, 유량, 필터 |
| Verifier · Reader | Code 등급과 실제 판독 | 표준 판, 조명, 각도, 교정 |

**설정값과 실제값은 다릅니다.** 화면의 `Power %`, `Frequency`, `Speed`, `Focus Offset`은 설비 내부 설정입니다. Recipe끼리, 설비끼리 비교하려면 Package 표면(Workpiece) 기준으로 바꿔 적습니다.

| 설비 설정 | Workpiece 기준으로 적을 것 |
|---|---|
| Power % | 측정한 평균 출력 [W] |
| Pulse 설정 | Pulse Energy [J], Pulse 폭과 그 정의 |
| 공칭 Spot | 실제 Beam 지름과 Profile |
| Focus Offset | Package 표면 기준 Z 위치 |
| Scan 속도 | 가감속 구간을 뺀 실제 속도 |
| Hatch | 실제 줄 간격 |

렌즈 · 보호창 교체나 청소 뒤에는 기준 Coupon으로 Mark 모양과 출력 반복성을 다시 확인합니다.
== 오해
- Power %가 같으면 같은 조건이다 => 설비 · Source 상태 · 광학 오염에 따라 실제 출력이 다릅니다. 측정값으로 비교합니다.
- Field 안 어디에 찍어도 같다 => 중앙과 가장자리는 초점 · Spot 크기 · 위치 정확도가 다를 수 있습니다.
== 정리
- Beam 길: Source → 전달 · 확대 → Galvo · F-theta → Package, 옆에 Vision · 배기 · Verifier.
- 설정값이 아니라 Workpiece 실제값으로 기록 · 비교한다.
- 광학 부품을 건드린 뒤에는 기준 Coupon으로 다시 확인한다.
== 확인
- 두 설비에서 같은 Recipe인데 Mark 깊이가 다르다. 먼저 맞춰 볼 것은? => Package 표면에서 잰 실제 평균 출력 · Pulse Energy와 Spot 크기 · 초점 위치입니다.
- 보호창을 청소한 뒤 해야 할 일은? => 기준 Coupon으로 Mark 형상과 출력 반복성을 다시 확인합니다.

@unit emc
part: 설비와 재료
t: EMC 재료와 파장
en: EMC composition and laser wavelength
src: 2.3 3.1 3.2 3.3 3.4 3.5
gb: material
terms: Epoxy Resin, Silica Filler, Carbon Black, Pigment, Wavelength, Absorption, Scattering, Integrating Sphere, Photothermal, Photochemical
== 질문
- EMC의 어떤 성분이 Laser에 반응하는가?
- 파장이 바뀌면 무엇이 달라지는가?
- 투과가 낮으면 흡수가 많다고 말할 수 있는가?
== 본문
EMC는 **Epoxy 수지 + 경화제 + 많은 양의 Silica Filler + Carbon Black · 안료 + 첨가제**로 된 복합재입니다. 성분마다 빛을 다루는 방식이 다릅니다.

| 성분 | Marking에서 하는 일 | 생길 수 있는 일 |
|---|---|---|
| Epoxy 수지 · 경화제 | 바탕을 이루고 열로 변색 · 분해 | 탄화 · 잔사 · 거칠기 |
| Silica Filler | 빛을 굴절 · 산란 | 입자 노출 · 탈락, 국부 광경로 |
| Carbon Black | 검은 색, 빛을 흡수 | 초기 흑도, 그을음 |
| 안료 · 착색제 | 색과 파장별 응답 | 색차, 표면 잔사 |
| 이형제 · 첨가제 | 성형성 · 이형성 | Wax Stain · Flow Mark 같은 표면 상태 |

**대표 파장군**

| 종류 | 파장 | 성격 |
|---|---|---|
| CO₂ | 10.6 µm | 중적외선 |
| Fiber · Nd:YAG | 약 1064 nm | 근적외선, Package Marking에 흔함 |
| Green | 532 nm | 가시광 |
| UV | 355 nm | 광자 에너지가 큼 |

같은 EMC라도 파장이 바뀌면 흡수 · 산란 · 반응이 달라지므로, 한 파장의 결과를 다른 파장에 옮기지 않습니다.

**흡수 · 반사 · 산란 · 투과는 다른 것입니다.** 빛이 덜 통과했다고 그만큼 흡수된 것은 아닙니다. 반사와 산란도 투과를 줄입니다. 그래서 적분구로 **전체 반사(R)와 전체 투과(T)**를 재고, 흡수 ≈ 1 − R − T 로 추정합니다.

**광열 · 광화학.** 흡수된 빛이 열이 되어 분해 · 탄화를 일으키는 경로(광열)와, 광자가 결합을 직접 끊는 경로(광화학)가 있습니다. "UV면 광화학, IR이면 광열"이라고 자동으로 정하지 않습니다. 실험으로 가르지 못했다면 "광열이 주된 것으로 추정"처럼 근거 수준을 붙여 말합니다.

Marking 불량이 **특정 EMC Lot · Cavity · 재료 변경**과 함께 나타나면, Recipe를 크게 바꾸기 전에 재료와 표면 상태부터 확인합니다.
== 오해
- 검은 EMC는 모두 빛을 똑같이 흡수한다 => Carbon Black · 안료의 종류 · 함량 · 분산에 따라 파장별 응답이 다릅니다.
- 투과가 낮으면 흡수가 많다 => 반사 · 산란도 투과를 줄입니다. R과 T를 함께 잽니다.
- Carbon Black은 많을수록 좋다 => 공개 특허마다 권장 함량이 달라 공통 최적값은 없습니다.
== 정리
- EMC = 수지 + Filler + Carbon Black · 안료 + 첨가제, 성분마다 빛 반응이 다르다.
- 파장이 바뀌면 흡수 · 산란 · 반응이 바뀐다.
- 흡수는 전체 R · T로 추정하고, 재료 Lot 변화를 먼저 의심할 줄 안다.
== 확인
- 어떤 EMC 시편의 R이 0.30, T가 0.05였다. 흡수 비율은 대략? => 1 − 0.30 − 0.05 = 0.65, 약 65%입니다.
- 새 EMC Lot부터 Mark가 옅어졌다. Power를 먼저 올리면 안 되는 이유는? => 재료 · 표면 변화가 원인이면 Power를 올려도 깊이 · 그을음 · 내부 영향만 늘 수 있습니다. 재료 Lot과 표면 상태부터 비교합니다.

@unit param
part: Laser 변수
t: 출력 · Pulse · Fluence
en: Power, pulse energy, peak power and fluence
src: 4.1 4.2
gb: atlas
figs: Gaussian Fluence 와 제거 문턱
terms: Average Power, Pulse Energy, Peak Power, Pulse Width, Frequency, Fluence, Gaussian Beam, Top-hat, Threshold
== 질문
- 평균 출력 · Pulse Energy · Peak Power는 어떻게 이어지는가?
- Fluence는 무엇이고, Beam 모양에 따라 어떻게 다른가?
- 같은 평균 출력이라도 결과가 다른 이유는?
== 본문
Laser는 짧은 빛 덩어리(Pulse)를 초당 f번 쏩니다. 세 가지 양을 구분합니다.

\[ P_{avg} = E_p \, f \]

- 평균 출력 P_avg [W]: 1초 동안 나온 에너지
- Pulse Energy E_p [J]: Pulse 하나의 에너지
- 반복 주파수 f [Hz]

\[ P_{peak} \approx \frac{E_p}{\tau} \]

Peak Power는 Pulse 하나 안의 순간 세기입니다. τ는 Pulse 폭이며, 이 식은 Pulse를 직사각형으로 볼 때의 근사입니다. 설비의 Pulse 폭이 FWHM인지 다른 정의인지 확인합니다.

**같은 평균 출력, 다른 결과.** 10 W라도 20 kHz면 Pulse당 0.5 mJ, 100 kHz면 0.1 mJ입니다. 재료는 Pulse 하나가 **문턱(Threshold)**을 넘느냐에 민감하므로, 평균 출력만으로 공정 세기를 말하지 않습니다.

**Fluence**는 면적당 에너지입니다.

\[ F = \frac{E_p}{A} \quad \text{(Top-hat)} \]

Beam 안 세기가 고르면 위 식으로 충분합니다. 실제 Beam은 가운데가 센 **Gaussian**인 경우가 많습니다. w를 1/e² 반지름이라 하면

\[ F_0 = \frac{2E_p}{\pi w^2} \]

중심 Fluence는 같은 원 면적 평균의 두 배입니다. 그래서 문턱을 넘는 부분만 반응하고, 실제 Mark 폭은 Beam 지름보다 좁거나 넓어질 수 있습니다. 1/e² 지름, FWHM 지름, Mark 폭은 서로 다른 값입니다. [계산식](#/mk/calc)

Fluence는 **들어온** 에너지 밀도이지, EMC가 **흡수한** 양이 아닙니다.
== 오해
- 평균 출력이 같으면 같은 세기다 => 주파수가 다르면 Pulse당 에너지와 Peak Power가 다릅니다.
- Beam 지름 = Mark 폭 => 문턱을 넘는 범위, 열 확산, 초점에 따라 달라집니다.
- Fluence = 흡수된 에너지 => 반사 · 산란을 뺀 흡수량은 따로입니다.
== 정리
- P_avg = E_p · f, P_peak ≈ E_p / τ.
- Top-hat F = E_p / A, Gaussian 중심 F₀ = 2E_p / (πw²).
- 지름의 정의(1/e² · FWHM)와 Pulse 폭의 정의를 기록한다.
== 확인
- 평균 출력 8 W, 40 kHz일 때 Pulse Energy는? => 8 / 40000 = 0.2 mJ입니다.
- Pulse Energy 0.2 mJ, 1/e² 반지름 25 µm Gaussian Beam의 중심 Fluence는? => 2 × 0.2 mJ / (π × (25 µm)²) ≈ 20.4 J/cm²입니다.
- 주파수만 올렸는데 Mark가 옅어졌다. 가장 먼저 떠올릴 이유는? => 평균 출력이 거의 같으면 Pulse당 에너지가 줄어 문턱을 덜 넘었을 수 있습니다.

@unit scan
part: Laser 변수
t: 겹침 · 누적 Dose · 열
en: Pulse overlap, hatch, areal dose and heat
src: 4.3 4.4 4.5 4.6 4.7
gb: atlas
terms: Pulse Overlap, Hatch, Areal Dose, Pass, Pass Delay, Thermal Diffusivity, Heat Accumulation, HAZ
== 질문
- Scan 속도와 주파수는 Pulse 간격을 어떻게 정하는가?
- 줄 간격(Hatch)과 반복 횟수(Pass)는 무엇을 바꾸는가?
- 겹침 %와 실제 열은 같은 것인가?
== 본문
Beam을 움직이며 Pulse를 찍으면 점들이 선이 되고, 선들이 면이 됩니다.

**Scan 방향 간격과 겹침**

\[ \Delta x = \frac{v}{f}, \qquad O_p = \left(1 - \frac{\Delta x}{d}\right)\times 100\% \]

Scan 속도 v를 올리거나 주파수 f를 내리면 점 사이가 벌어지고, 너무 벌어지면 선이 끊깁니다. d를 무엇으로 잡았는지(1/e², FWHM, 가공 유효 지름) 함께 적습니다.

**줄 사이 겹침**

\[ O_h = \left(1 - \frac{h}{d}\right)\times 100\% \]

O_p와 O_h는 방향이 달라 하나의 "Overlap %"로 섞지 않습니다.

**면적 누적 Dose**

\[ D_A \approx \frac{P_{avg}}{v\,h} \]

일정한 출력 · 속도 · 줄 간격으로 면을 채울 때 면적당 들어간 평균 에너지입니다. 같은 D_A라도 Pulse Energy가 다르면 결과가 다를 수 있습니다. D_A는 "얼마나 많이", 중심 Fluence는 "한 번에 얼마나 세게"입니다.

**Pass와 열.** 같은 자리를 여러 번 지나면 누적 Dose와 열이 쌓입니다. 다음 Pass 전 기다리는 시간(Pass Delay)과 그리는 순서가 열이 빠질 시간을 정합니다. 열이 퍼지는 거리는 대략

\[ L_d \sim \sqrt{4\alpha t} \]

로 가늠합니다. EMC는 수지와 Silica가 섞인 복합재라 이 식은 크기를 가늠하는 1차 근사이지, 열영향부(HAZ)를 정확히 맞히는 식이 아닙니다. [계산식](#/mk/calc)

**변수끼리 얽힘**

| 바꾼 것 | 같이 바뀌는 것 | 보이는 결과 |
|---|---|---|
| 주파수 | Pulse Energy(설비 방식에 따라), 점 간격, 식을 시간 | 선 연속성, 열 누적 |
| Scan 속도 | 점 간격, 길이당 에너지, D_A | 대비, 흐림, 깊이 |
| 초점 | Spot 크기 · 세기 | 흐림, 선폭, 깊이 편차 |
| Hatch | 줄 겹침, D_A | 면 균일도, 깊이 |
| Pass · Delay | 누적 Dose, 식는 시간 | 탄화, 변형, 그을음 |
== 오해
- Power를 올리면 무조건 깊어진다 => 설비 동작 방식 · 재료 · Scan 조건에 따라 달라집니다.
- 주파수를 올리면 무조건 열이 쌓인다 => Pulse Energy가 함께 줄어드는 설비도 있습니다.
- 겹침 %가 높으면 표면이 깨끗하다 => 열 누적과 그을음 · 경계 번짐이 늘 수 있습니다.
- 짧은 Pulse면 열 영향이 없다 => 반복 Pulse의 열 누적은 따로 생깁니다.
== 정리
- Δx = v / f, O_p = 1 − Δx/d, O_h = 1 − h/d (방향별 따로).
- D_A ≈ P_avg / (v·h)는 누적량, F₀는 한 번의 세기.
- 열은 Pass · Delay · 순서에 따라 쌓이고, L_d ~ √(4αt)는 크기 가늠용이다.
== 확인
- Scan 속도 1000 mm/s, 주파수 50 kHz, Spot 지름 40 µm일 때 점 간격과 겹침은? => Δx = 1000 / 50000 = 0.02 mm = 20 µm, 겹침 = 1 − 20/40 = 50%입니다.
- 평균 출력 10 W, 속도 1000 mm/s, Hatch 20 µm일 때 D_A는? => 10 / (100 cm/s × 0.002 cm) = 50 J/cm²입니다.
- 열확산계수 0.3 mm²/s인 재료에서 1 µs 동안 열이 퍼지는 거리는 대략? => √(4 × 0.3 mm²/s × 1 µs) ≈ 1.1 µm입니다.

@unit quality
part: 품질과 판독
t: Mark 품질과 Trade-off
en: Mark CTQs and trade-offs
src: 5.1 5.2
gb: defect
terms: Contrast, Mark Width, Edge Sharpness, Geometric Depth, Residual Mold Cap, Confocal Microscope, 3D Profilometer
== 질문
- Mark 품질은 무엇으로 재는가?
- 대비 · 선폭 · 깊이는 왜 서로 부딪히는가?
- 깊이를 잴 때 무엇을 고정해야 하는가?
== 본문
**Mark 품질 항목**

| 항목 | 뜻 | 잴 때 고정할 것 |
|---|---|---|
| 대비 · 색차 | Mark와 바탕의 밝기 · 색 차이 | 조명 · 노출 · 시야, 이미지 처리 방식 |
| 선폭 · Cell 크기 | 설계 대비 실측 폭 | 화소 교정, Module 크기 |
| 경계 선명도 | 경계가 얼마나 넓게 퍼졌나 | 광학 흐림과 실제 돌출 · 함몰 구분 |
| 함몰 깊이 | 기준면과 Mark 바닥의 높이 차 | 기준면, 기울기 보정, 거칠기 처리 |
| 남은 Mold 두께 | Mark 표면에서 가장 가까운 Die · Wire까지 | 위치별 최소값 |
| 그을음 · 부스러기 | 면적당 개수 · 크기 · 면적 비율 | 표면 잔사와 공기 중 입자 구분 |

**서로 부딪히는 이유**

- 대비를 올리려고 에너지를 넣으면 경계가 번져 Cell 모양이 무너질 수 있습니다.
- 깊게 파면 색차는 커지지만, 남은 Mold 두께가 줄어 안쪽 위험이 커집니다.
- Spot을 키우면 선은 굵어지고 중심 세기는 낮아집니다. 초점이 어긋나면 선폭 · 대비 · 깊이가 함께 바뀝니다.
- 겹침 · Pass를 늘리면 끊김은 줄지만 열 누적 · 그을음 · 번짐이 늘 수 있습니다.

그래서 Mark 품질은 숫자 하나로 최적화하지 않고 **대비 · 선폭 · 깊이 · Code 등급 · 오염 · 신뢰성**을 동시에 응답으로 둡니다.

**깊이는 네 가지입니다.** 겉으로 잰 함몰 깊이, 실제로 떼어 낸 깊이, 탄화 · 변질층 깊이, 열영향 깊이. 3D 측정기로 잰 값은 첫 번째뿐입니다. 나머지는 단면 분석으로 확인합니다.
== 오해
- 깊이 = 3D 측정기 값 하나 => 함몰 · 제거 · 변질 · 열영향 깊이가 따로 있습니다.
- 대비가 가장 높은 Recipe가 최적이다 => 선폭 · 깊이 · 판독 · 오염 · 신뢰성을 함께 만족하는 범위를 찾습니다.
== 정리
- 항목마다 측정 조건(조명 · 기준면 · 화소 교정)을 고정해야 비교할 수 있다.
- 대비 · 선폭 · 깊이 · 오염은 서로 부딪히므로 다중 응답으로 관리한다.
- 깊이는 함몰 · 제거 · 변질 · 열영향 네 가지로 나눈다.
== 확인
- 이미지 처리 문턱값을 바꾼 뒤 대비 수치가 좋아졌다. 바로 개선이라고 할 수 있나? => 아닙니다. 측정 방식이 바뀌었으므로 같은 시편을 옛 방식과 새 방식으로 함께 재 비교해야 합니다.
- 깊이를 늘려 색차를 키우려 할 때 반드시 같이 볼 것은? => 그 위치의 남은 Mold 두께와 안쪽 Die · Wire 위치입니다.

@unit code
part: 품질과 판독
t: 2D Code와 판독
en: Data Matrix, DPM verification and readers
src: 5.3
gb: defect
terms: Data Matrix, Finder Pattern, Clock Track, Quiet Zone, ISO/IEC 16022, ISO/IEC 15415, ISO/IEC 29158, ISO/IEC 15426-2, Verifier, Reader
== 질문
- Data Matrix의 어느 부분이 판독을 좌우하는가?
- 관련 표준은 각각 무엇을 다루는가?
- Verifier 등급이 좋은데 Reader가 실패하는 이유는?
== 본문
**Data Matrix 구조**

- **Finder Pattern:** 두 변을 따라 이어진 L자 실선. 심벌을 찾는 기준.
- **Clock Track:** 맞은편 두 변의 점선. 격자 간격을 알려 준다.
- **Data 영역:** 정보가 담긴 Module들.
- **Quiet Zone:** 둘레의 빈 여백.

오류 정정 기능이 있어 일부 Module이 상해도 읽히지만, Finder나 Clock Track이 무너져 격자를 못 찾으면 **아예 읽지 못합니다.** 그래서 Code 전체를 그릴 때는 Finder · Clock · 여백까지 포함해 평가합니다.

**표준 역할 나누기**

| 표준 | 다루는 것 |
|---|---|
| ISO/IEC 16022 | Data Matrix의 구조 · 인코딩 (Symbology) |
| ISO/IEC 15415 | 인쇄형 2D 심벌의 품질 측정 |
| ISO/IEC 29158 | 표면에 직접 새긴 Mark(DPM)의 품질 측정과 조명 |
| ISO/IEC 15426-2 | Verifier 장비 자체의 측정 성능 |

Package Marking은 표면에 직접 새기는 **DPM**이라 반사 · 거칠기 때문에 조명에 따라 등급이 달라집니다. 29158에는 동축 · 확산 · 사방 · 양방 · 단방 같은 조명 구성이 있습니다. 표준은 판(Edition)이 바뀌므로 적용 전에 최신판을 확인합니다.

**운영 순서**

1. 고객이 정한 Symbology · 표준 판 · 등급 · 측정 조건을 먼저 확인한다.
2. DPM이면 29158 적용 여부를 본다.
3. Verifier의 조명 · 조리개 · 각도 · 판을 기록한다.
4. 같은 Package를 실제 양산 Reader로도 읽어, 등급과 판독률을 따로 남긴다.
5. 합격 경계는 고객 규격이나 승인된 사내 기준으로 정한다.
== 오해
- Verifier 등급이 좋으면 라인에서도 다 읽힌다 => Reader의 조명 · 각도 · 거리 · Decoder가 달라 따로 확인합니다.
- 오류 정정이 있으니 일부가 상해도 괜찮다 => Finder · Clock Track이 상하면 격자를 못 찾아 판독 자체가 실패합니다.
- 15415로 DPM을 평가하면 된다 => 표면 직접 Mark는 29158의 조명 · 측정 조건을 검토합니다.
== 정리
- Finder · Clock · Quiet Zone이 판독의 뼈대다.
- 16022 구조, 15415 인쇄 품질, 29158 DPM 품질, 15426-2 Verifier 성능.
- Verifier 등급과 Reader 판독률은 서로 다른 응답으로 기록한다.
== 확인
- Code 일부 Data Module이 흐린데 읽힌다. Finder 한 변이 끊긴 Code는 안 읽힌다. 차이는? => Data는 오류 정정으로 복원되지만, Finder가 끊기면 심벌 위치 · 방향을 찾지 못합니다.
- Verifier 결과를 기록할 때 꼭 함께 적을 것 세 가지는? => 표준 판(Edition), 조명 구성, 조리개 · 각도 등 측정 설정입니다.

@unit inside
part: 내부 영향과 신뢰성
t: 열영향과 Package 내부
en: HAZ, internal paths and reliability
src: 6.1 6.2 6.3 6.4 6.5
gb: atlas
terms: HAZ, Mold Cap, C-SAM, Cross-section, Delamination, Passivation, FIB
== 질문
- 열영향부(HAZ)는 눈에 보이는 변색 띠와 같은가?
- Laser가 Package 안쪽에 영향을 주는 길은 몇 가지인가?
- 신뢰성은 어떤 순서로 확인하는가?
== 본문
**영향 범위는 단계로 나눕니다.**

1. **Mark 홈:** 높이가 바뀌거나 재료가 빠진 곳
2. **보이는 변화:** 색 · 광택 · 모양이 달라진 곳
3. **표면 아래 변화:** 수지 열화 · 산화 · 미세 Crack · 계면 변화가 있을 수 있는 곳
4. **Package 안쪽 반응:** Die · 금속 · Passivation · Wire · 계면에서 영향이 잡히는 곳

겉의 변색만으로 안쪽 손상을 단정하지 않고, 겉이 깨끗하다고 안쪽이 괜찮다고도 하지 않습니다.

**안쪽으로 가는 두 길**

- **열 전도:** 표면에서 흡수된 열이 두께 · 옆 방향으로 퍼진다. Pulse 폭 · 주파수 · 겹침 · Pass · EMC 열 성질 · 구조가 정한다.
- **빛 전파:** 흡수되지 않은 빛이 Filler · 계면 · 공극에서 흩어지고 굴절되어 안쪽 국부로 모일 수 있다. Silica 구가 빛의 통로가 되어 Die 금속이 손상된 고장 사례가 학회에 보고된 적이 있습니다(공개 초록 수준).

두 길은 다른 가설입니다. Filler가 빛 길에 관여한다고 열도 같은 길로 간다는 뜻은 아닙니다.

**남은 Mold 두께**가 안쪽을 지키는 구조 여유입니다. Mark 위치마다 Die 윗면 · Die 가장자리 · Wire Loop와 겹치는지, Marking 전 높이와 후 깊이, 휨과 Mold 두께 편차를 함께 봅니다. 특허 예시 값은 설계 예일 뿐, 제품 허용 깊이가 아닙니다.

**확인 순서**

| 단계 | 목적 | 방법 | 비교군 |
|---|---|---|---|
| 기준 | Marking 전 상태 | 외관 · 전기 특성 · C-SAM | Mark 안 한 시편 |
| 외관 | 모양 · 표면 이상 | OM · 색 · 3D | 같은 EMC Lot 짝 |
| 비파괴 | 계면 이상 선별 | C-SAM | Mark 유무, 강 · 약 Dose |
| 단면 | 깊이 · 남은 두께 · Crack | 단면 · SEM/EDS | 의심 위치와 정상 위치 |
| 국부 | 미세 손상 | FIB · TEM | 의심 영역과 대조 |
| 기능 | 누설 · Open/Short · 특성 변화 | 전기 시험 | 전 · 후 같은 조건 |

C-SAM은 계면 박리에 강하지만 모든 미세 손상을 보여 주지는 않습니다. 단면은 자른 위치가 빗나가면 놓치므로 좌표를 먼저 정하고 시편을 여럿 씁니다.

Laser Marking 자체가 Die 계면 박리를 일으킨다는 전 · 후 비교 자료는 공개 자료에서 찾지 못했습니다. "Marking 뒤 박리를 확인해야 할 위험 가설"로 다룹니다.
== 오해
- 변색 띠 = HAZ => 보이는 변화 아래에 표면 아래 · 안쪽 반응 단계가 따로 있습니다.
- Filler가 빛을 안쪽으로 보내면 열도 그 길로 간다 => 빛 전파와 열 전도는 다른 가설입니다.
- 특허의 Mold 두께 예시가 안전 기준이다 => 제품마다 구조 · 위치별 최소 두께로 따로 평가합니다.
- Laser Marking은 박리를 일으킨다 => 공개 자료로 입증된 것이 아니라 확인할 위험 가설입니다.
== 정리
- 영향 범위: 홈 → 보이는 변화 → 표면 아래 → Package 안쪽.
- 안쪽 경로는 열 전도와 빛 전파, 두 가설로 나눈다.
- 기준 → 외관 → C-SAM → 단면 → 국부 → 전기 순으로, 항상 비교군과 함께.
== 확인
- C-SAM이 깨끗하면 안쪽 손상이 없다고 할 수 있나? => 아닙니다. C-SAM은 계면 박리에 강하지만 금속 미세 손상 등은 단면 · FIB · 전기 시험으로 따로 봅니다.
- 신뢰성 비교에 "Mark 안 한 시편"이 꼭 필요한 이유는? => 이상이 Marking 때문인지, 원래 Mold · 재료 상태 때문인지 가르기 위해서입니다.

@unit defect
part: 불량과 분석
t: Blur · Bleeding · 과다 깊이
en: Blur, bleeding and excessive depth
src: 7.1 7.2 7.3 7.4
gb: defect
terms: Blur, Bleeding, Defocus, Halo, Rim, Wax Stain, Flow Mark
== 질문
- 불량 이름보다 먼저 기록할 것은?
- Blur · Bleeding · 과다 깊이에는 어떤 경쟁 가설이 있는가?
- 가설을 가르는 실험은 무엇인가?
== 본문
현장의 Blur · Bleeding · 그을음 같은 말은 설비 · 부서마다 뜻이 다릅니다. 이름을 붙이기 전에 **관찰을 먼저 적습니다.**

1. 위치: Mark 안 / 경계 / 주변 / Package 전체 / 특정 Field · Cavity
2. 모양: 연속 띠 / 흩어진 입자 / 솟은 테두리 / 함몰 / 선폭 증가 / 색 변화 / 균열
3. 시점: 직후 / 세정 후 / 보관 후 / 다음 공정 후
4. 지워지나: 공기 · 진공 · 세정 · 테이프 전후
5. 방향: Scan · Hatch · 배기 · Tray 접촉 방향
6. 반복: 같은 Recipe · EMC Lot · Cavity · 설비 · Field 위치에서 재현되나

**Blur (경계가 흐리거나 넓어짐)**

| 가설 | 단서 | 가르는 방법 |
|---|---|---|
| 초점 어긋남 | Field 가장자리 · Package 높이에 따라 달라짐 | Z 초점 Sweep, 중앙 · 가장자리 비교 |
| 열 · 재료 번짐 | 경계 둘레 띠, 솟은 테두리 | 3D, SEM, 단면, 분광 |
| 노광 부족 | 선 · Cell이 끊김 | 주파수 × 속도 DOE, 점 간격 계산 |
| Mold 표면 | 안 찍은 곳에도 얼룩 · Flow Mark | Marking 전 · 후 사진, Cavity · Lot Map |
| 검사 착시 | 조명 · 초점에 따라 달라짐 | 같은 Mark를 여러 조명으로, 원본 이미지 |

**Bleeding (Mark 밖으로 번져 보임)**은 하나의 현상이 아닙니다. 경계 바깥 연속 변색(열), 솟은 테두리(녹았다 굳음), 그을음 · 부스러기 재부착, 첨가제 · 안료의 표면 이동, **찍기 전부터 있던 Mold 얼룩**으로 나눕니다. 경화된 EMC는 열가소성 수지처럼 녹아 흐르는 재료가 아니므로, 솟은 테두리를 보면 재부착 · Filler 노출 · 국부 박리도 같이 의심합니다.

**과다 깊이**

| 가설 | 단서 | 가르는 실험 |
|---|---|---|
| 국부 Fluence 과다 | 특정 Spot · Field만 깊음 | Workpiece Pulse Energy · Spot · Profile 측정 |
| 누적 Dose 과다 | 느린 속도 · 큰 겹침 · 작은 Hatch · Pass와 같이 감 | 같은 단일 Pulse로 선 · 면 DOE, Pass · Delay 나눔 |
| 초점 · Field | Field나 높이에 따라 깊이 편차 | Field Map, Z Map |
| EMC Lot | 같은 Recipe인데 Lot마다 다름 | Lot Block DOE, R · T 비교 |
| 표면 · 구조 | 휨 · 초기 높이 · 국부 Mold 두께 | Marking 전 높이 지도, Mold 두께 |
| 측정 착시 | 기준면 · 거칠기 처리에 따라 결과 변화 | 같은 기준면으로 다시 재고 단면과 비교 |
== 오해
- 불량 이름이 같으면 원인도 같다 => 이름은 부서마다 다르니 위치 · 모양 · 시점 · 제거성 · 방향 · 반복을 먼저 적습니다.
- Bleeding은 수지가 녹아 흐른 것이다 => 재부착 · 첨가제 이동 · 기존 Mold 얼룩 등 여러 유형이 있습니다.
- 깊으면 출력이 높았던 것이다 => 누적 Dose · 초점 · Lot · 구조 · 측정 방식도 경쟁 가설입니다.
== 정리
- 관찰 6가지(위치 · 모양 · 시점 · 제거성 · 방향 · 반복)를 먼저 적는다.
- 가설은 둘 이상 세우고, 각 가설이 맞다면 보일 것과 반증 조건을 적는다.
- Marking 전 사진과 Mark 안 한 시편이 가장 강한 비교 자료다.
== 확인
- Field 가장자리 Package만 Blur가 심하다. 첫 가설과 확인 방법은? => 초점 · Field 편차입니다. Z 초점 Sweep과 Field 중앙 · 가장자리 비교로 확인합니다.
- 번져 보이는 자국이 Mark 안 한 자리에도 있다. 무엇을 의심하나? => 찍기 전부터 있던 Mold 얼룩(Wax Stain · Flow Mark)입니다. Marking 전 사진과 Cavity · Lot Map으로 확인합니다.

@unit carbon
part: 불량과 분석
t: 탄화 · 그을음 · 부스러기
en: Carbonization, soot and debris
src: 7.5 7.6
gb: defect
terms: Carbonization, Char, Soot, Debris, Raman Spectroscopy, FTIR, XPS, SEM, EDS, Plume
== 질문
- 검은 것은 다 탄화인가?
- 부스러기는 어떤 종류로 나누는가?
- 표면이 깨끗해지면 공기 중 입자도 줄었는가?
== 본문
**검은 것의 다섯 이름**

| 이름 | 무엇인가 | 조심할 점 |
|---|---|---|
| Carbon Black | EMC에 원래 넣은 검은 착색제 | 원료와 안 찍은 EMC가 기준 |
| Carbonization (탄화) | 수지가 열분해되어 탄소질로 바뀜 | 검다고 탄화로 단정 못 함 |
| Char | 열분해 뒤 남은 고체 잔사 | Carbon Black과 섞여 있을 수 있음 |
| Soot (그을음) | 연소 · 분해 · 응축으로 생긴 미세 탄소 입자 | 재부착인지, 화학적 기원 확인 |
| Debris | 다시 내려앉은 입자 전체 | 탄소 · 유기물 · Filler · 취급 오염 다 포함 |

Raman의 D · G 띠는 탄소 구조가 있다는 것은 알려 주지만, 그 탄소가 **원래 Carbon Black인지 수지에서 생긴 Char인지**는 혼자 정하지 못합니다. 기준 Carbon Black, 안 찍은 EMC, 일부러 태운 EMC, 실제 부스러기를 같은 조건으로 재고 FTIR · XPS · SEM/EDS와 맞춰 봅니다.

**부스러기 종류**

| 종류 | 어디서 오나 | 먼저 볼 분석 |
|---|---|---|
| 굵은 파편 | 수지 + Filler 조각, 표면층 | OM, SEM, EDS |
| 미세 응축 입자 | 수지가 기화했다 식으며 응축 | 입자 계수기, 필터, SEM |
| 탄소질 그을음 | Carbon Black 또는 수지 유래 탄소 | Raman, XPS, FTIR |
| Filler 많은 입자 | Silica 등 무기 입자 | SEM 반사전자상, EDS Map |
| 공구 · 취급 오염 | Magazine · Tray · Mold · 이전 Lot | Laser 끈 대조군, Tray 빈 시편 |

**표면 부스러기와 공기 중 입자는 다른 응답입니다.** 배기를 세게 해 표면이 깨끗해졌다고 공기 중 입자가 줄었다고 결론 내리지 않습니다. 둘을 따로 재고 국소 배기 노즐 위치 · 거리 · 유량을 맞춥니다. 렌즈 · 보호창 오염도 같이 봅니다.
== 오해
- 검으면 탄화다 => Carbon Black · Char · Soot · 오염을 기준 시료와 함께 가릅니다.
- Raman으로 탄소 기원을 정할 수 있다 => 구조 존재는 보여 주지만 기원은 여러 분석을 맞춰야 합니다.
- 표면이 깨끗하면 입자 발생도 줄었다 => 표면 재부착과 공기 중 입자는 따로 잽니다.
== 정리
- 검은 것: Carbon Black(원료) · 탄화(반응) · Char(잔사) · Soot(입자) · Debris(전체).
- 기원은 기준 시료 + Raman · FTIR · XPS · SEM/EDS 교차로 판단한다.
- 표면 부스러기와 공기 중 입자는 별개 응답, 배기 조건을 함께 관리한다.
== 확인
- 검은 점에서 EDS로 Si · O가 많이 나왔다. 무엇을 의심하나? => Silica Filler가 많은 입자(파편)입니다. 탄소 그을음과는 다른 종류로 봅니다.
- "Laser를 끈 채 같은 경로로 지나간 시편"을 두는 이유는? => 공구 · Tray · 취급에서 온 오염인지, Laser가 만든 부스러기인지 가르기 위해서입니다.

@unit analysis
part: 불량과 분석
t: 분석 장비와 원인 분석
en: Analysis tools and root cause analysis
src: 7.7 8.0 8.1
gb: defect
terms: Optical Microscope, Colorimeter, Confocal Microscope, SEM, EDS, Raman Spectroscopy, C-SAM, Particle Counter, Root Cause Analysis
== 질문
- 어떤 질문에 어떤 분석 장비를 쓰는가?
- 증상별로 어떤 순서로 분석하는가?
- 원인 분석에서 꼭 남길 기록은?
== 본문
**질문에 맞는 장비 고르기**

| 묻는 것 | 장비 | 한계 |
|---|---|---|
| 어디에 얼마나? | 광학 현미경 | 성분은 모름, 조명 · 배율 고정 |
| 대비 · 경계 · Cell 모양은? | 교정된 카메라 · 이미지 분석 | 노출 · 문턱값 · 버전 고정 |
| 색차는? | 색차계 | 광택 · 측정 구멍 영향 |
| 실제 높이 · 깊이 · 테두리는? | 3D 측정기 · Confocal | 기준면 · 기울기 처리 |
| 입자 · 표면 모양은? | SEM | EMC 대전, 코팅 영향 |
| 무슨 원소? | EDS | 가벼운 원소 정량 한계 |
| 탄소 구조? | Raman | 기원 단독 확정 불가 |
| 유기 작용기? | FTIR | 미세 입자는 신호 약함 |
| 최표면 화학 상태? | XPS | 표면만 봄 |
| 안쪽 계면 박리? | C-SAM | 모든 미세 손상은 못 봄 |
| 깊이와 안쪽 구조 관계? | 단면 | 자르는 위치가 중요 |
| 국부 미세 손상? | FIB · TEM | 비싸고 파괴적 |
| 전기 기능 변화? | 전기 시험 | 위치 · 원인은 모름 |
| 공기 중 입자 수 · 크기? | 입자 계수기 | 장비별 크기 정의 차이 |

**증상별 순서 예**

- **검은 주변 오염:** 광학 Map → 테이프 · 세정 시험 → SEM → EDS → 필요하면 Raman · FTIR · XPS
- **흐림 · 경계 번짐:** 표준 조건 광학 → 초점 · 조명 확인 → 3D → 필요하면 SEM · 단면 → Scan · 초점 DOE
- **과다 깊이:** 3D Map → 기준면 확인 → 단면으로 남은 Mold 두께 → Mark 좌표와 Die · Wire 겹치기 → C-SAM · 전기 시험
- **Die 손상 의심:** 전 · 후 전기 시험 → 위치를 정한 개봉 또는 단면 → SEM · FIB · TEM → 같은 Lot의 Mark 안 한 시편과 비교

**원인 분석 흐름:** 현상 · 위치 · 시점 기록 → 기준 사진 · Laser 끈 대조군 확보 → 유형 분류 → **경쟁 가설 둘 이상** → 가설별 예상 결과와 반증 조건 → 가장 잘 가르는 분석 · 실험 → Lot · Cavity를 Block으로 둔 재현 DOE → 원인 확정 → 개선 → 품질 · 신뢰성 · 판독 · 생산성 재확인.

꼭 남길 것: 문제 정의, 원본 이미지, 시편 이력, 그때의 Recipe, 설비 상태, 재료 Lot, 검사 조건, 가설표(지지 · 반대 근거), 결과, 부작용, Control Plan 갱신.
== 오해
- 분석 장비를 많이 돌리면 원인이 나온다 => 가설을 먼저 세우고, 그 가설을 가장 잘 가르는 장비를 고릅니다.
- 전기 시험이 정상이면 손상이 없다 => 전기 시험은 기능만 보며, 물리 손상의 위치 · 원인은 따로 봅니다.
== 정리
- 장비는 "무엇을 묻는가"로 고르고, 각 장비의 한계를 같이 적는다.
- 증상마다 비파괴 · 저비용에서 파괴 · 고비용 순서로 간다.
- 경쟁 가설 · 반증 조건 · 대조군이 원인 분석의 중심이다.
== 확인
- 부스러기가 Filler인지 그을음인지 가장 빨리 가르는 조합은? => SEM으로 모양을 보고 EDS로 Si · O(Filler)와 C(탄소)를 비교합니다.
- 원인 분석 전에 "Laser 끈 대조군"을 확보하는 이유는? => 현상이 Laser 때문인지, 그 전부터 있던 것인지 가르는 가장 강한 비교이기 때문입니다.

@unit dev
part: 개발과 양산
t: Process Window 개발
en: Process window and staged DOE
src: 9.1 9.2 9.3 9.4
gb: report
terms: Process Window, DOE, Response Surface, Interaction, Blocking, OFAT, Golden Sample
== 질문
- Process Window는 무엇인가?
- DOE는 어떤 단계로 진행하는가?
- 실험 데이터에서 꼭 따로 남길 것은?
== 본문
**Process Window**는 대비가 가장 높은 한 점이 아니라, 고객 · 제품 규격을 지키면서 깊이 · 경계 · 그을음 · 부스러기 · Code 판독 · 신뢰성 · 생산성을 **함께 만족하는 조건의 범위**입니다.

**최소 응답 8가지:** 대비 · 색차, 선폭 · 경계 · Cell 모양, 함몰 깊이 · 균일도, Verifier 등급, 양산 Reader 판독률, 그을음 · 부스러기, 신뢰성 · 전기 특성(제품 위험에 따라), Takt Time · 설비 오염.

**단계별 진행**

| 단계 | 할 일 |
|---|---|
| 0 요구 · 재료 고정 | 고객 Code 요구 · 표준 판 · 등급 · Reader 조건 확보, EMC Lot · Cavity · 경화 이력 기록 |
| 1 Laser · 광학 특성 | Workpiece 출력 · Pulse Energy · 폭 · Profile · Spot · 초점 · Field 차이 측정 |
| 2 재료 선별 | 표면 색 · 거칠기 · 얼룩 기준, 파장별 R · T, Lot별 Coupon |
| 3 점 · 선 시험 | Pulse Energy와 초점을 먼저, 점에서 문턱 · 색 · 홈, 선에서 폭 · 연속성 · 깊이 |
| 4 면 · Code DOE | 주파수 × 속도(점 간격), Hatch, Pass · Delay, Finder · Clock · 여백 포함 |
| 5 다중 응답 창 | 중요 인자 · 상호작용 확인 → 후보 창 주변 반응 표면, Lot · Cavity · 위치 · Field는 Block |
| 6 검증 | 강 · 중 · 약 Dose 시편 신뢰성 비교, Verifier + Reader, 장시간 가동 후 오염 · Drift |

**상호작용 후보:** Energy × 주파수, 주파수 × 속도, Spot × Hatch, 초점 × Spot, Pass × Delay, Carbon Black × Fluence, Filler × 파장, Lot × Recipe, Mold 두께 × Fluence, 휨 × 초점, Air × 배기.

한 번에 하나만 바꾸는 시험(OFAT)으로는 상호작용을 놓칩니다. 부분 요인 설계도 Alias 구조를 확인하고, 결론은 확인 실험으로 재현합니다.

**데이터에서 꼭 따로 남길 것**

- 설정값과 Workpiece 실측값은 다른 칸에.
- 반복 수 · 순서 · 환경 · 설비 Warm-up 상태.
- Mark 이미지는 원본과 분석 버전 · 문턱값 · 조명을 함께.
- 깊이는 기준면 · 측정 영역 · Filter · 이상치 처리.
- Verifier 등급은 판 · 조명 · 조리개 · 각도 · 교정.
- EMC Lot · Cavity · 위치를 숨은 변수로 두지 않는다.
== 오해
- 최적 Recipe = 대비가 가장 높은 점 => 여러 응답을 함께 만족하는 검증된 범위입니다.
- OFAT로 하나씩 바꾸면 충분하다 => 주파수 × 속도처럼 얽힌 변수는 상호작용을 놓칩니다.
- 실험 표에는 설정값만 적으면 된다 => 실측값을 같은 표에 따로 적어야 설비 간 비교가 됩니다.
== 정리
- Process Window = 다중 응답을 함께 만족하는 범위.
- 요구 고정 → 설비 특성 → 재료 → 점 · 선 → 면 · Code → 다중 응답 → 검증.
- 설정 · 실측 분리, 측정 조건 기록, Lot · Cavity를 Block으로.
== 확인
- 점 · 선 시험을 면 · Code DOE보다 먼저 하는 이유는? => 단일 Pulse의 문턱과 선 형성 조건을 먼저 알아야 겹침 · Pass 효과를 따로 해석할 수 있기 때문입니다.
- 후보 Process Window에서 장시간 가동 시험을 하는 이유는? => 렌즈 · 보호창 오염과 출력 Drift로 시간이 지나며 Mark가 바뀌는지 보기 위해서입니다.

@unit prod
part: 개발과 양산
t: 양산 관리와 문제 해결
en: Control plan, changeover and troubleshooting
src: 10.1 10.2 10.3 10.4
gb: report
terms: Control Plan, Reaction Plan, Changeover, Bridge Study, Recipe Checksum, Traceability
== 질문
- 양산에서 무엇을 어떤 방법으로 관리하는가?
- Lot 시작 · 기종 변경 때 무엇을 확인하는가?
- 증상별로 무엇부터 보는가?
== 본문
**관리 영역**

| 영역 | 관리 항목 | 방법 | 바뀌면 |
|---|---|---|---|
| Laser 출력 | 평균 출력 · Pulse Energy · 주파수 | Workpiece 기준 정기 확인 | Source · 광학 교체 · PM 뒤 재측정 |
| Beam · 초점 | Spot · 초점 기준 · Field 균일도 | Beam Profiler · 초점 Coupon · Field Map | 렌즈 · Z · 지그 변경 시 |
| Scan | 속도 · Hatch · 경로 · Pass | Recipe 버전 · Checksum + Coupon | 변경 승인 |
| 재료 | EMC Lot · Grade · 경화 · 외관 | Lot 이력, 기준 Coupon | 새 Lot · 공급사 변경 시 Bridge Study |
| 구조 | 휨 · Mold 두께 · Mark 위치 | 도면 검토, 샘플 측정 | Mold · 설계 변경 시 재인증 |
| Mark 품질 | 대비 · 선폭 · 경계 · 깊이 | Golden Sample + 정기 3D · OM | 추세 이동 시 Reaction Plan |
| Code | Verifier 등급 · Reader 판독률 | 지정 표준 · 양산 Reader | Reader · 조명 · 내용 변경 시 |
| 오염 | 그을음 · 부스러기 · 렌즈 | 육안 · 입자 감시 | 배기 · 필터 PM |
| 추적성 | Recipe · Lot · 설비 · Field · 시각 | 이력 기록 | 이력 빠지면 출하 보류 검토 |

**Lot 시작 · 기종 변경 점검** (가이드북 10.2의 점검 목록을 묶어서)

- 제품 · 재료: 제품 · Package 개정, EMC Grade · Lot · 보관, Mold Lot · Cavity, 휨 · 얼룩, Mark 위치와 Die · Wire 겹침
- Laser · 광학: 파장 · Pulse 방식, Recipe 버전 · Checksum, Workpiece 출력 기준 유효, Spot · Profile · 초점, Field 보정, 렌즈 · 배기 상태
- 품질 · 검사: Golden Sample, 첫 시편 대비 · 선폭 · 깊이, Verifier 판 · 조명, Reader 판독, 오염, Reaction Plan 준비

**증상별로 먼저 볼 것**

| 증상 | 먼저 볼 것 | 방향 |
|---|---|---|
| 전체적으로 옅음 | 실제 Pulse Energy, 재료 Lot, 초점, 표면 색 | 원인 확인 뒤 DOE. 무조건 Power 증가 금지 |
| 일부만 흐림 | Field 위치, 높이 · 휨 | Field · 초점 보정, 지그 |
| 경계에 띠 | 조명 착시인지 실제 변화인지 | 열 · 재료 · 검사 가설 분리 |
| 선 · Cell 끊김 | 점 간격 · 속도 · 경로 | 부족과 과다 겹침 둘 다 고려 |
| 깊이 증가 | Fluence · Spot · 초점 · Pass · Lot | 국부 세기와 누적 Dose 따로 |
| 검은 주변 분진 | 그을음 · Char · Carbon Black · 공구 오염 | 생성량과 재부착 · 포집을 분리 |
| 흰 입자 | Filler 파편 · 먼지 · 취급 | SEM/EDS로 기원 확인 |
| 등급 좋은데 Reader 실패 | Reader 광학 · 조명 · Decoder | 라인 Reader 조건 맞추기 |
| Marking 뒤 전기 특성 변화 | Die · 금속 손상 | 신뢰성 담당과 고장 분석 |
| 렌즈 오염 증가 | 배기 위치 · 유량 · 필터 | 포집 위치 · 유량 최적화 |
== 오해
- Mark가 옅으면 Power를 올린다 => 실제 출력 · 재료 Lot · 초점 · 표면부터 확인합니다.
- 새 EMC Lot은 같은 Grade라 확인이 필요 없다 => Lot · 공급사 변경 때는 Bridge Study로 확인합니다.
- Recipe 이름이 같으면 내용도 같다 => 버전 · Checksum으로 확인합니다.
== 정리
- 출력 · 초점 · Scan · 재료 · 구조 · 품질 · Code · 오염 · 추적성을 관리 영역으로 나눈다.
- Lot 시작 때 제품 · 재료, Laser · 광학, 품질 · 검사 세 묶음을 점검한다.
- 증상은 "먼저 볼 것"부터, 무조건 Power 증가는 금지.
== 확인
- Lot 시작 때 Golden Sample을 먼저 찍어 보는 이유는? => 설비 · 광학 상태가 기준과 같은지 제품을 찍기 전에 확인하기 위해서입니다.
- Verifier 등급은 A인데 라인 Reader가 자주 실패한다. 어디부터 보나? => 라인 Reader의 조명 · 각도 · 거리 · Decoder 설정과 원본 이미지입니다.

@terms
- Laser Marking | | Laser로 표면 재료를 바꿔 글자 · 기호를 남기는 일 | Laser_engraving
- EMC | Epoxy Molding Compound | Chip을 감싸는 Epoxy 수지 + Silica Filler 복합재 | Epoxy
- DPM | Direct Part Marking | 제품 표면에 직접 새긴 Mark | Direct_part_marking
- Data Matrix | | 정사각 Module 격자로 된 2D Code | Data_Matrix
- CTQ | Critical to Quality | 품질을 좌우하는 핵심 항목 | Critical_to_quality
- Galvo Scanner | | 거울 두 장을 돌려 Beam을 XY로 움직이는 장치 | Galvanometer
- F-theta Lens | | Scan 각도에 비례해 평면 위에 초점을 맺는 렌즈 |
- Focus Offset | | 기준 초점에서 Z로 옮긴 양 |
- Beam Profiler | | Beam 단면의 세기 분포를 재는 장비 | Laser_beam_profiler
- Power Meter | | Laser 평균 출력을 재는 장비 |
- Fume Extraction | | Marking 연기 · 입자를 빨아들이는 국소 배기 | Fume_hood
- Verifier | | 표준 조건으로 Code 품질 등급을 매기는 장비 | Barcode
- Reader | | 라인에서 Code를 읽는 장비 | Barcode_reader
- Epoxy Resin | | EMC의 바탕이 되는 열경화 수지 | Epoxy
- Silica Filler | | EMC에 많이 넣는 SiO₂ 입자 | Silicon_dioxide
- Carbon Black | | 검은 색을 내는 탄소 미립자 착색제 | Carbon_black
- Pigment | | 색을 내는 입자 | Pigment
- Wavelength | | 빛의 파장 | Wavelength
- Absorption | | 빛 에너지가 재료에 흡수되는 것 | Absorption_(electromagnetic_radiation)
- Scattering | | 입자 · 계면에서 빛의 진행 방향이 바뀌는 것 | Scattering
- Integrating Sphere | | 흩어진 빛까지 모아 전체 반사 · 투과를 재는 공 모양 장치 | Integrating_sphere
- Photothermal | | 흡수된 빛이 열이 되어 일으키는 반응 | Photothermal_effect
- Photochemical | | 광자가 화학 결합을 직접 바꾸는 반응 | Photochemistry
- Average Power | P_avg | 1초 동안 나온 평균 에너지 [W] |
- Pulse Energy | E_p | Pulse 하나의 에너지 [J] |
- Peak Power | P_peak | Pulse 안의 순간 최대 세기, 근사 E_p / τ | Peak_power
- Pulse Width | τ | Pulse 지속 시간 (FWHM 등 정의 확인) | Pulse_duration
- Frequency | f | 초당 Pulse 수 [Hz] |
- Fluence | F | 면적당 에너지 [J/cm²] | Radiant_exposure
- Gaussian Beam | | 가운데가 가장 세고 바깥으로 약해지는 Beam | Gaussian_beam
- Top-hat | | 단면 세기가 고른 Beam | Tophat_beam
- Threshold | | 반응이 시작되는 최소 Fluence |
- Pulse Overlap | O_p | Scan 방향 이웃 Pulse의 겹침 비율 |
- Hatch | h | 면을 채우는 Scan 줄 사이 간격 |
- Areal Dose | D_A | 면적당 누적 입사 에너지 ≈ P_avg / (v·h) |
- Pass | | 같은 자리를 다시 그리는 횟수 |
- Pass Delay | | 다음 Pass까지 기다리는 시간 |
- Thermal Diffusivity | α | 열이 퍼지는 빠르기 [m²/s] | Thermal_diffusivity
- Heat Accumulation | | 반복 Pulse 사이에 열이 다 빠지지 못하고 쌓이는 것 |
- HAZ | Heat-Affected Zone | 열 때문에 성질이 바뀐 영역 | Heat-affected_zone
- Contrast | | Mark와 바탕의 밝기 · 색 차이 | Contrast_(vision)
- Mark Width | | 실제로 새겨진 선 · Cell 폭 |
- Edge Sharpness | | Mark 경계가 얼마나 좁게 바뀌는가 |
- Geometric Depth | | 기준면과 Mark 바닥의 높이 차 |
- Residual Mold Cap | | Mark 표면에서 가장 가까운 Die · Wire까지 남은 Mold 두께 |
- Confocal Microscope | | 초점면만 골라 보아 3D 형상을 재는 현미경 | Confocal_microscopy
- 3D Profilometer | | 표면 높이 분포를 재는 장비 | Profilometer
- Finder Pattern | | Data Matrix 두 변의 L자 실선 |
- Clock Track | | Data Matrix 맞은편 두 변의 점선 |
- Quiet Zone | | Code 둘레의 빈 여백 |
- ISO/IEC 16022 | | Data Matrix 구조 · 인코딩 표준 |
- ISO/IEC 15415 | | 인쇄형 2D 심벌 품질 측정 표준 |
- ISO/IEC 29158 | | 직접 새긴 Mark(DPM) 품질 측정 표준 |
- ISO/IEC 15426-2 | | 2D Verifier 성능 표준 |
- Mold Cap | | Die · Wire 위를 덮은 Mold 두께 |
- C-SAM | Scanning Acoustic Microscopy | 초음파로 안쪽 박리 · 공극을 보는 장비 | Scanning_acoustic_microscope
- Cross-section | | 시편을 잘라 연마해 단면을 보는 분석 |
- Delamination | | 계면이 떨어지는 박리 | Delamination
- Passivation | | Die 표면을 보호하는 절연막 | Passivation_(chemistry)
- FIB | Focused Ion Beam | 이온 Beam으로 국부를 깎아 단면을 만드는 장비 | Focused_ion_beam
- Blur | | Mark 경계가 흐리거나 넓어진 상태 |
- Bleeding | | Mark 영역 밖으로 변화가 번진 것처럼 보이는 현상 |
- Defocus | | 초점이 어긋난 상태 | Defocus_aberration
- Halo | | Mark 경계 둘레의 연속 변색 띠 |
- Rim | | Mark 경계에 솟은 테두리 |
- Wax Stain | | Mold 이형제가 표면에 남긴 얼룩 |
- Flow Mark | | Mold 수지 흐름 자국 |
- Carbonization | | 유기물이 열분해되어 탄소질로 바뀌는 것 | Carbonization
- Char | | 열분해 뒤 남은 고체 탄소 잔사 | Char
- Soot | | 연소 · 분해로 생긴 미세 탄소 입자 | Soot
- Debris | | 다시 내려앉은 입자 전체를 이르는 말 |
- Plume | | Laser 조사 때 솟는 증기 · 입자 기둥 |
- Raman Spectroscopy | | 분자 진동으로 탄소 구조 등을 보는 분광 | Raman_spectroscopy
- FTIR | Fourier-Transform Infrared | 적외선 흡수로 유기 작용기를 보는 분광 | Fourier-transform_infrared_spectroscopy
- XPS | X-ray Photoelectron Spectroscopy | 최표면 원소 · 화학 결합 상태 분석 | X-ray_photoelectron_spectroscopy
- SEM | Scanning Electron Microscope | 전자 Beam으로 미세 형상을 보는 현미경 | Scanning_electron_microscope
- EDS | Energy-Dispersive X-ray Spectroscopy | SEM에 붙여 원소를 보는 분석 | Energy-dispersive_X-ray_spectroscopy
- Optical Microscope | OM | 빛으로 보는 현미경 | Optical_microscope
- Colorimeter | | 색을 수치(L*a*b*)로 재는 장비 | Colorimeter_(chemistry)
- Particle Counter | | 공기 중 입자 수 · 크기를 세는 장비 | Particle_counter
- Root Cause Analysis | RCA | 근본 원인을 찾는 절차 | Root-cause_analysis
- Process Window | | 모든 요구를 함께 만족하는 조건 범위 | Process_window
- DOE | Design of Experiments | 여러 인자를 계획적으로 바꿔 효과를 보는 실험 | Design_of_experiments
- Response Surface | | 인자와 응답의 관계를 곡면으로 맞추는 방법 | Response_surface_methodology
- Interaction | | 한 인자의 효과가 다른 인자 수준에 따라 달라지는 것 | Interaction_(statistics)
- Blocking | | Lot 같은 잡음 요인을 묶어 효과에서 떼어 내는 방법 | Blocking_(statistics)
- OFAT | One Factor At a Time | 한 번에 하나만 바꾸는 시험 | One-factor-at-a-time_method
- Golden Sample | | 기준으로 삼는 승인된 시편 |
- Control Plan | | 무엇을 어떻게 관리하고 이상 때 무엇을 할지 적은 계획 |
- Reaction Plan | | 이상이 생기면 할 조치 |
- Changeover | | 기종 · Lot 바꾸기 | Changeover
- Bridge Study | | 재료 · 공급사 변경 전 · 후를 비교하는 확인 시험 |
- Recipe Checksum | | Recipe 내용이 같은지 확인하는 검사값 | Checksum
- Traceability | | 제품 · 조건 이력을 거슬러 찾을 수 있는 것 | Traceability
