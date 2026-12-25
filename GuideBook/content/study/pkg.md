@course
code: PKG
name: Package Engineering
ko: 패키징 전반
one: 공정 하나가 아니라 Package 전체가 갖춰야 할 특성, 공정끼리 주고받는 영향, 기술이 가는 방향
gb: 

@intro
앞의 네 과정은 공정 하나씩을 깊이 봤습니다. 이 과정은 한 걸음 물러서서 **Package 전체**를 봅니다. Package는 Chip을 세상과 잇는 물건이고, 그 일을 하려면 전기 · 열 · 기계 · 환경(습기) 특성을 동시에 갖춰야 합니다. 각 특성은 여러 공정이 나눠 만들고, 앞 공정의 결과가 뒤 공정의 출발점이 됩니다.

순서는 이렇습니다. Package가 하는 일과 요구 특성을 먼저 보고, 전기 · 열 · 열기계 · 습기 특성을 하나씩 식과 함께 봅니다. 그다음 재료 체계와 공정 사슬, 신뢰성 시험 체계를 보고, 마지막으로 기술이 가는 방향(트렌드)과 그것이 우리 공정(SBA · SS · MK · SMT)에 주는 뜻을 정리합니다.

교과서(예: Tummala의 Microelectronics Packaging 계열, Lau의 Advanced Packaging 계열)와 IEEE EPS의 이종 집적 로드맵(HIR) 같은 공개 자료의 틀을 따랐습니다. 숫자는 경향을 보이는 대략 값입니다.

@flow
- 요구 특성 | need | Package가 하는 네 가지 일과 그 일에 필요한 특성
- 전기 | elec | 저항 · 인덕턴스 · 커패시턴스, 신호와 전원
- 열 | thermal | 열 저항 사슬과 접합부 온도
- 열기계 | mech | CTE 차이가 만드는 휨과 응력
- 습기 | moist | 흡습 · 증기압 · Popcorn
- 재료 | mat | 층마다 다른 재료와 맞바꿈
- 공정 사슬 | chain | 앞 공정이 뒤 공정에 넘기는 것
- 신뢰성 체계 | rel | 시험이 재현하는 고장 기구
- 트렌드 | trend | 미세화 · 이종 집적 · 새 기판 · 열
- 우리 공정에 주는 뜻 | ours | SBA · SS · MK · SMT가 맞을 변화

@chain
- 시스템 요구 (성능 · 크기 · 비용 · 수명)
- Package 특성 (전기 · 열 · 열기계 · 습기)
- 구조 · 재료 선택
- 공정 사슬 (앞 공정 결과 = 뒤 공정 출발점)
- 신뢰성 · 수율 · 고객 실장

@unit need
part: 큰 그림
t: Package가 하는 일과 요구 특성
en: Package functions and requirements
src: 
gb: 
terms: Package, Interconnect, Junction Temperature, CTE, MSL
== 질문
- Package는 Chip에게 무엇을 해 주는가?
- 요구 특성은 어떻게 묶어 볼 수 있는가?
- 특성끼리 부딪히는 경우는?
== 본문
Package는 Chip을 **잇고, 지키고, 식히고, 나눠 주는** 물건입니다.

| 하는 일 | 무엇을 | 필요한 특성 |
|---|---|---|
| 잇기 (Interconnect) | Chip의 미세한 단자를 보드의 큰 단자로 | 낮은 저항 · 인덕턴스, 신호 품질, 단자 수 · Pitch |
| 지키기 (Protection) | 습기 · 오염 · 충격 · 빛에서 | 밀봉 · 접착, 흡습 저항, 기계 강도 |
| 식히기 (Thermal) | Chip이 낸 열을 밖으로 | 낮은 열 저항 |
| 나눠 주기 (Power · Space) | 전원을 고르게, 공간을 작게 | 전원 임피던스, 얇고 작은 크기 |

여기에 **만들 수 있는가(공정성 · 수율)**, **오래 가는가(신뢰성)**, **값이 맞는가(비용)**가 더해집니다.

**특성은 부딪힙니다.** 얇게 만들면 휨이 커지고, 열을 잘 빼려 Cu를 늘리면 CTE 차이가 커지며, 습기를 막는 수지는 응력을 키울 수 있습니다. Package 설계는 이 맞바꿈을 정하는 일이고, 공정은 정해진 설계를 흔들림 없이 만들어 내는 일입니다.
== 오해
- Package는 Chip을 담는 상자다 => 전기 · 열 · 기계 특성이 Chip 성능과 수명을 함께 정하는 부품입니다.
- 특성 하나를 최고로 올리면 좋은 Package다 => 특성끼리 맞바꿈이 있어 시스템 요구에 맞춘 균형이 목표입니다.
== 정리
- Package의 일 = 잇기 · 지키기 · 식히기 · 나눠 주기, 여기에 공정성 · 신뢰성 · 비용.
- 특성끼리 부딪히므로 설계는 맞바꿈의 선택이다.
== 확인
- Package를 얇게 할 때 먼저 걱정할 특성은? => 휨(열기계)과 기계 강도, 그리고 습기가 빨리 들어오는 것입니다.
- 열을 빼려 Cu를 늘리면 생기는 부작용은? => Cu와 수지 · Si의 CTE 차이로 휨 · 응력이 커질 수 있습니다.

@unit elec
part: 특성
t: 전기 특성: 신호와 전원
en: Electrical performance
src: 
gb: 
terms: Inductance, Signal Integrity, Power Integrity, Electromigration
== 질문
- 연결 하나에는 어떤 전기 성분이 있는가?
- 빠른 신호에서 왜 인덕턴스가 문제인가?
- 전류가 많을 때 생기는 고장은?
== 본문
Chip과 보드를 잇는 길(Wire · Bump · 배선 · Ball)은 모두 **저항 R, 인덕턴스 L, 커패시턴스 C**를 가집니다.

| 성분 | 무엇이 정하나 | 문제 |
|---|---|---|
| R | 길이 · 단면 · 재료 | 전압 강하, 발열 |
| L | 길이 · 전류 고리 넓이 | 전원 흔들림, 신호 왜곡 |
| C | 이웃 도체와 거리 · 유전율 | 신호 지연, 누화(Crosstalk) |

**신호 품질(Signal Integrity).** 신호가 빨라지면(올라가는 시간이 짧아지면) 길이가 짧은 연결도 전송선처럼 행동합니다. 길이 · 폭 · 기준면이 바뀌는 곳에서 반사가 생깁니다.

**전원 품질(Power Integrity).** 많은 회로가 한꺼번에 바뀌면 전류가 급히 변하고, 전원 길의 인덕턴스가 전압을 흔듭니다(\( V = L\,di/dt \)). 그래서 전원 · 접지 단자를 여러 개 두고, 연결을 짧게 합니다. Wire보다 Flip Chip, Flip Chip보다 짧은 수직 연결이 유리한 이유입니다.

**전류가 많으면** 금속 원자가 전자에 밀려 움직이는 Electromigration이 생겨, 접합부에 빈 곳과 언덕이 생깁니다. 단자 하나당 전류와 온도가 함께 수명을 정합니다.
== 오해
- 연결이 짧으면 전기 문제는 없다 => 신호가 빠를수록 짧은 연결도 L · C가 문제가 됩니다.
- 전원 단자는 하나면 된다 => 인덕턴스와 전류 밀도 때문에 여러 개로 나눕니다.
== 정리
- 연결 = R · L · C. 빠른 신호는 L · C, 큰 전류는 R과 Electromigration.
- 짧고 넓은 수직 연결, 많은 전원 · 접지 단자가 전기적으로 유리하다.
== 확인
- 같은 전류 변화에서 전원 흔들림을 절반으로 줄이려면? => 전원 길의 인덕턴스를 절반으로(짧게 · 여러 갈래로) 합니다.
- Electromigration 수명에 가장 크게 듣는 두 가지는? => 전류 밀도와 온도입니다.

@unit thermal
part: 특성
t: 열 특성: 열 저항 사슬
en: Thermal management
src: 
gb: 
terms: Thermal Resistance, Junction Temperature, TIM, Thermal Conductivity
== 질문
- Chip 온도는 무엇으로 정해지는가?
- 열은 어떤 길로 빠져나가는가?
- 가장 큰 저항은 어디에 있는가?
== 본문
Chip이 낸 열 P는 여러 층을 지나 공기나 방열판으로 빠집니다. 각 층은 **열 저항**(°C/W)을 가지고, 전기 회로처럼 직렬로 더해집니다.

| 길 | 지나는 층 | 주로 쓰는 Package |
|---|---|---|
| 위로 | Die → TIM → Lid · 방열판 → 공기 | 고성능 Flip Chip |
| 아래로 | Die → Die Attach · Bump → Substrate → Ball → 보드 | 일반 BGA · QFN(노출 Pad) |
| 옆으로 | EMC · Substrate 면 방향 | 얇은 Package |

**접합부 온도** \( T_j = T_a + P \cdot \theta_{ja} \). θ_ja는 Package와 보드 · 공기 조건을 포함한 값이라, 같은 Package라도 보드 · 바람에 따라 달라집니다(JEDEC 측정 조건이 따로 있음).

**가장 큰 저항은 대개 계면**(TIM · Die Attach · 공기)입니다. 얇아도 열전도율이 낮아서입니다. 열 설계는 "어느 층이 가장 큰가"를 찾고 그 층을 줄이는 일입니다.
== 오해
- θ_ja는 Package 고유 값이다 => 보드 · 공기 흐름 · 장착 조건이 포함된 값입니다. 조건을 같이 봅니다.
- 열은 Cu를 늘리면 해결된다 => 계면 저항이 크면 Cu를 늘려도 효과가 작고, 휨이 커질 수 있습니다.
== 정리
- 열 저항은 층마다 직렬로 더해지고, \( T_j = T_a + P\theta \).
- 가장 큰 저항(대개 계면)을 찾아 줄이는 것이 열 설계다.
== 확인
- 2 W Chip, θ_ja 40 °C/W, 주변 45 °C면 T_j는? => 45 + 2 × 40 = 125 °C입니다.
- Die Attach에 Void가 많으면 열에서 무엇이 바뀌나? => 열이 지나는 면적이 줄어 그 층의 열 저항이 커지고, T_j가 오릅니다.

@unit mech
part: 특성
t: 열기계 특성: CTE 차이
en: Thermo-mechanical behavior
src: 
gb: 
terms: CTE, Warpage, Glass Transition, Young's Modulus
== 질문
- 왜 Package는 온도가 바뀌면 휘는가?
- 재료마다 CTE는 얼마나 다른가?
- 휨과 응력은 어느 공정에 영향을 주는가?
== 본문
재료는 데우면 늘어나는데, 그 비율(CTE)이 재료마다 다릅니다. 붙어 있는 두 재료의 CTE가 다르면 온도가 바뀔 때 **휨과 응력**이 생깁니다.

| 재료 | CTE (대략, ppm/K) |
|---|---|
| Si | 약 2.6 ~ 3 |
| Cu | 약 17 |
| EMC (Tg 아래) | 약 7 ~ 15 (Filler 양에 따라) |
| 유기 Substrate · PCB | 약 13 ~ 18 (면 방향) |
| Solder (SAC) | 약 20 ~ 23 |

**Tg(유리 전이 온도)를 넘으면** 수지의 CTE가 몇 배로 커지고 탄성률은 크게 떨어집니다. 그래서 Reflow 온도(Tg 위)와 상온(Tg 아래)에서 휨 방향 · 크기가 다릅니다.

**어디에 영향을 주나.** Mold 뒤 Strip 휨은 Saw · Ball Mount의 안착 · 정렬에, Reflow 중 Package 휨은 SBA Ball 높이 · SMT HiP · 열린 접합에, 상온 휨은 Coplanarity 판정과 고객 실장에 영향을 줍니다. 반복되는 온도 변화는 Solder 접합에 피로를 쌓습니다.
== 오해
- 휨은 상온 값 하나로 관리하면 된다 => Tg 위아래에서 달라지므로 온도별 휨이 필요합니다.
- CTE가 비슷한 재료만 쓰면 된다 => 전기 · 열 · 비용 때문에 CTE가 다른 재료를 함께 쓸 수밖에 없고, 두께 · 탄성률 배분으로 균형을 맞춥니다.
== 정리
- 휨 · 응력은 CTE 차이 × 온도 차이에서 나오고, 두께 · 탄성률 배분이 크기를 정한다.
- Tg를 넘으면 수지 성질이 바뀌어 온도별 휨이 필요하다.
== 확인
- Si와 유기 Substrate의 CTE 차이는 대략 얼마인가? => 약 10 ~ 15 ppm/K입니다.
- Reflow 중 휨이 SMT에서 일으키는 대표 불량은? => Head-in-Pillow와 열린 접합(Non-wet Open)입니다.

@unit moist
part: 특성
t: 습기: 흡습과 Popcorn
en: Moisture and package cracking
src: 
gb: 
terms: MSL, Moisture Diffusion, Vapor Pressure, Popcorn Cracking
== 질문
- 습기는 Package에 어떻게 들어오는가?
- Reflow 때 습기가 왜 위험한가?
- MSL과 보관 시간은 무엇을 뜻하는가?
== 본문
EMC · Substrate · Die Attach 같은 수지는 공기 중 습기를 **확산**으로 흡수합니다. 흡수된 물은 Reflow 때 순간적으로 데워져 **증기압**이 크게 오르고, 계면을 벌리거나(박리) Package를 깨뜨립니다(Popcorn Crack).

| 단계 | 일어나는 일 |
|---|---|
| 보관 | 공기 중 습기가 수지로 확산, 계면에 모임 |
| Reflow 상승 | 물이 증기가 되어 압력 상승 |
| Peak 근처 | 수지는 Tg 위라 약하고, 압력은 최대 |
| 결과 | 계면 박리, 심하면 Crack, Wire 손상 |

**MSL(Moisture Sensitivity Level)**은 IPC/JEDEC J-STD-020 시험으로 정하는 등급이고, 방습 포장을 연 뒤 Reflow까지 허용되는 바닥 시간(Floor Life)을 정합니다. 시간이 넘으면 굽기(Bake)로 습기를 뺍니다.

얇은 Package는 습기가 빨리 들어오고 빨리 나갑니다. 큰 Package · 두꺼운 수지는 오래 걸리지만 한번 들어오면 빼기도 오래 걸립니다.
== 오해
- 방습 포장 안이면 언제까지나 괜찮다 => 포장 상태 · 습도 지시 카드를 확인하고, 연 뒤에는 바닥 시간을 셉니다.
- 굽기는 많이 할수록 좋다 => 오래 구우면 산화 · 금속간 화합물 · Solder 성질 변화가 생길 수 있어 규정된 조건만 씁니다.
== 정리
- 습기는 확산으로 들어와 Reflow 때 증기압으로 계면을 벌린다.
- MSL = 시험으로 정한 등급, 포장을 연 뒤 바닥 시간을 지킨다.
== 확인
- Popcorn이 Reflow 중 Peak 근처에서 잘 생기는 두 가지 이유는? => 증기압이 가장 높고, 수지가 Tg 위라 가장 약하기 때문입니다.
- 두께가 2배인 수지는 습기가 차는 데 몇 배 걸리는가? => 확산 시간은 두께의 제곱에 비례해 약 4배입니다.

@unit mat
part: 구조와 재료
t: 재료 체계와 맞바꿈
en: Materials system
src: 
gb: 
terms: EMC, Substrate, Underfill, Solder, TIM
== 질문
- Package의 층마다 어떤 재료가 쓰이는가?
- 재료를 고를 때 무엇을 맞바꾸는가?
- 재료 하나를 바꾸면 어디까지 영향이 가는가?
== 본문
| 층 | 대표 재료 | 맞바꿈 |
|---|---|---|
| Die | Si (얇게 갈아 씀) | 얇을수록 휨 · 깨짐 위험 |
| Die Attach | Epoxy · Film · Solder · 소결 Ag | 열 전도 ↔ 응력 ↔ 공정 온도 |
| 연결 | Au · Cu Wire, Cu Pillar · Bump | 전기 ↔ 비용 ↔ 신뢰성 |
| Underfill | Epoxy + Silica | 접합 보호 ↔ 흐름 · Void |
| 봉지 | EMC (Epoxy + Silica + 착색제) | CTE · 탄성률 ↔ 흐름 ↔ 흡습 |
| Substrate | 유기 수지 + 유리섬유 + Cu (Leadframe은 Cu 합금) | 배선 밀도 ↔ 휨 ↔ 비용 |
| 외부 단자 | SAC Solder Ball, 도금 | 젖음 ↔ 충격 · 피로 신뢰성 |

**EMC 하나를 바꾸면** Mold 흐름 · Wire 휩쓸림(Wire Sweep), 휨(CTE · 경화 수축), Saw 절삭(Filler 양), Laser Marking(착색제 · 흡수), 흡습 · MSL, 신뢰성까지 바뀝니다. 재료 변경이 여러 공정의 재평가를 부르는 이유입니다.

**Filler**(Silica)를 늘리면 CTE가 낮아지고 흡습이 줄지만, 점도가 올라 흐름이 나빠지고 Blade 마모가 커집니다. 재료 하나 안에서도 맞바꿈이 있습니다.
== 오해
- 재료 변경은 그 재료를 쓰는 공정만 확인하면 된다 => 뒤 공정과 신뢰성까지 영향이 갑니다. 영향 공정 목록을 만들어 확인합니다.
== 정리
- 층마다 재료와 맞바꿈이 있고, 재료 하나가 여러 공정 · 특성에 걸친다.
- 재료 변경 = 영향 공정 목록 + 신뢰성 재확인.
== 확인
- EMC Filler를 늘리면 Strip Saw에는 어떤 영향이 있나? => 단단한 Silica가 늘어 Blade 마모 · Chipping 쪽 부담이 커질 수 있습니다.
- EMC 착색제를 바꾸면 Laser Marking에 생기는 일은? => 흡수가 바뀌어 같은 조건에서 대비 · 깊이가 달라집니다.

@unit chain
part: 공정 사슬
t: 공정 사슬: 앞이 뒤에 넘기는 것
en: Process chain interactions
src: 
gb: 
terms: Rolled Throughput Yield, Warpage, Traceability
== 질문
- 공정끼리는 무엇을 주고받는가?
- 뒤 공정의 불량이 앞 공정에서 시작되는 예는?
- 사슬 전체의 수율은 어떻게 보는가?
== 본문
Package 공정은 앞 공정의 결과가 뒤 공정의 **출발 조건**이 되는 사슬입니다.

| 앞 공정 | 넘기는 것 | 뒤 공정에서 나타나는 곳 |
|---|---|---|
| Back Lap (두께) | Die 두께 · 거칠기 · 강도 | DA 깨짐, Mold 휨, 신뢰성 |
| Die Attach | Die 기울기 · Void · Fillet | WB 품질, 열 저항, 박리 |
| Wire Bond | Loop 높이 · 모양 | Mold Wire Sweep, Marking 깊이 여유 |
| Mold | 휨 · EMC 두께 · Void · 흡습 상태 | Saw 정렬, Marking, SBA 안착, 박리 |
| Strip Saw | 치수 · Chipping · 박리 | 검사 · 고객 실장 |
| Marking | 깊이 · 열영향 | 내부 박리, 판독 |
| SBA | Ball 높이 · Coplanarity · IMC | 고객 SMT 젖음 · HiP · 신뢰성 |

**앞에서 생긴 원인이 뒤에서 보입니다.** 예를 들어 SMT의 HiP는 SMT 조건만이 아니라 Mold의 휨 성질과 SBA의 Ball 표면 상태에서 시작될 수 있습니다. Saw 뒤 박리는 Mold의 Void · 흡습이 출발점일 수 있습니다.

그래서 **추적성(Traceability)**, 곧 Lot · Strip · Unit이 어느 공정에서 어떤 조건을 겪었는지 이어 보는 기록이 원인 분석의 바탕입니다.
== 오해
- 불량은 그것이 발견된 공정의 문제다 => 앞 공정에서 시작된 원인이 뒤에서 드러나는 경우가 많습니다.
== 정리
- 공정 사슬: 앞 결과 = 뒤 출발점. 원인은 앞에, 증상은 뒤에 있을 수 있다.
- 추적성으로 Unit이 겪은 조건을 이어 본다.
== 확인
- Saw 뒤 박리가 특정 Mold Lot에서만 나면 무엇을 먼저 보나? => 그 Lot의 Mold Void · EMC 흡습 상태 · 경화 조건입니다.
- Marking 깊이 여유를 정하는 앞 공정 값은? => Wire Loop 높이와 Mold 위 EMC 두께입니다.

@unit rel
part: 신뢰성
t: 신뢰성 시험 체계
en: Reliability qualification framework
src: 
gb: 
terms: Temperature Cycling, HAST, Preconditioning, Failure Mechanism
== 질문
- 신뢰성 시험은 무엇을 재현하는가?
- 시험 순서(전처리)는 왜 있는가?
- 고장 기구마다 맞는 시험은?
== 본문
신뢰성 시험은 Package가 쓰이는 동안 겪을 **스트레스를 짧게, 세게 재현**합니다. 시험마다 겨냥하는 고장 기구가 있습니다.

| 시험 (JEDEC 계열 예) | 스트레스 | 겨냥하는 고장 기구 |
|---|---|---|
| 전처리 (Preconditioning) | 흡습 + Reflow 반복 | 실장 때 생기는 박리 · Crack을 먼저 만듦 |
| 온도 사이클 (TC) | 온도 반복 | Solder 피로, 박리 진행, Die · EMC Crack |
| 고온 고습 · HAST | 온도 + 습도 (+ 전압) | 부식, 이온 이동, 계면 약화 |
| 고온 보관 (HTS) | 고온 | IMC 성장, Wire 접합 열화 |
| 낙하 · 굽힘 | 충격 · 변형 | 접합 · Pad 파괴 |

**전처리가 먼저인 이유.** 실제 Package는 고객 실장에서 흡습 상태로 Reflow를 겪습니다. 그때 생긴 작은 박리가 이후 시험에서 자랍니다. 그래서 전처리를 먼저 하고 본 시험을 합니다.

**가속 모델**은 시험 조건과 사용 조건을 잇습니다. 온도는 Arrhenius, 온도 차는 Coffin-Manson 계열, 습도는 Peck 모델을 흔히 씁니다. 모델과 상수가 결론을 크게 바꾸므로 고장 기구에 맞는 모델을 고릅니다.
== 오해
- 시험을 통과하면 현장 수명이 보장된다 => 시험은 정해진 고장 기구를 정해진 조건에서 본 것입니다. 사용 조건과 다른 기구는 따로 봅니다.
- 모든 시험에 같은 가속 모델을 쓴다 => 고장 기구마다 모델이 다릅니다.
== 정리
- 시험 = 고장 기구별 스트레스 재현, 전처리가 먼저.
- 가속 모델(Arrhenius · Coffin-Manson · Peck)은 기구에 맞춰 고른다.
== 확인
- 전처리 없이 TC만 하면 무엇을 놓칠 수 있나? => 실장 Reflow에서 생긴 박리가 TC 중 자라는 경로를 놓칩니다.
- HAST가 주로 보는 고장 기구는? => 습기에 의한 부식 · 이온 이동 · 계면 약화입니다.

@unit trend
part: 트렌드
t: 기술이 가는 방향
en: Packaging technology trends
src: 
gb: 
terms: Heterogeneous Integration, Chiplet, Interposer, Through-silicon Via, Hybrid Bonding, Fan-out Wafer-level Packaging, Glass Core Substrate, Co-packaged Optics, HBM
== 질문
- 왜 Package 기술이 반도체 성능의 중심이 되었는가?
- 연결 Pitch는 어디까지 작아지고 있는가?
- 새 기판 · 열 · 광 연결은 왜 나오는가?
== 본문
**왜 Package인가.** Transistor 미세화만으로 성능 · 비용을 함께 올리기 어려워지자, 큰 Chip 하나 대신 **여러 Chip(Chiplet)을 한 Package 안에서 잇는 이종 집적(Heterogeneous Integration)**이 커졌습니다. Package가 "담는 것"에서 "시스템을 만드는 것"이 되었습니다. IEEE EPS의 HIR 로드맵이 이 흐름을 정리합니다.

| 흐름 | 무엇 | 바뀌는 것 |
|---|---|---|
| 연결 미세화 | Ball → Bump → Micro Bump → Hybrid Bonding | 단자 밀도가 자릿수로 늘어남 |
| 2.5D · 3D | Interposer(Si · 유기 · 유리) 위 Chiplet, TSV 적층 | 휨 · 열 · 수율 관리가 훨씬 어려움 |
| Fan-out | Wafer · Panel 위에 배선을 다시 만듦 | Substrate 없이 얇게, Panel로 원가 ↓ |
| 새 기판 | 유리 코어 기판 | 평탄도 · 치수 안정 · 미세 배선, 대신 깨짐 · 가공 과제 |
| 열 | 전력 밀도 증가, 적층 | TIM · 방열 구조 · 액체 냉각까지 Package 설계에 |
| 광 연결 | Co-packaged Optics | 전기 신호 길이를 줄이려 광 소자를 Package 안으로 |
| 메모리 적층 | HBM 단수 증가 | 얇은 Die · 적층 접합 · 열 |

**속도에 대한 현실.** 2026년 보도들을 보면 Hybrid Bonding은 Logic 적층에서 수 µm Pitch로 쓰이고 있지만, HBM에서는 Micro Bump를 더 오래 쓰는 쪽으로 늦어지는 흐름도 있습니다. 새 기술은 성능만이 아니라 **수율 · 설비 · 원가**가 맞아야 넘어갑니다.

**기존(Conventional) Package도 함께 바뀝니다.** 더 얇은 Package, 더 미세한 Ball Pitch, 더 작은 수동 부품, 할로겐 프리 · 환경 규제, 자동차 · 고신뢰 요구가 SBA · SS · MK · SMT의 조건을 계속 좁힙니다.
== 오해
- 첨단 Package만 바뀌고 기존 Package는 그대로다 => 얇아지고 미세해지는 흐름은 기존 Package 공정에도 그대로 옵니다.
- 새 기술이 나오면 바로 넘어간다 => 수율 · 원가 · 설비가 맞을 때까지 기존 기술과 함께 갑니다.
== 정리
- 성능의 중심이 Chip에서 Package(이종 집적)로 옮겨 왔다.
- 연결 미세화 · 2.5D/3D · Fan-out · 새 기판 · 열 · 광 연결이 큰 흐름이고, 기존 Package도 얇아지고 미세해진다.
== 확인
- 연결 Pitch가 1/10이 되면 같은 면적의 단자 수는? => 면 배열이면 Pitch의 제곱에 반비례해 약 100배입니다.
- 유리 코어 기판이 주목받는 이유와 과제는? => 평탄도 · 치수 안정 · 미세 배선이 좋지만, 깨짐 · 구멍 가공 · 공정 경험이 과제입니다.

@unit ours
part: 트렌드
t: 우리 공정에 주는 뜻
en: What the trends mean for SBA · SS · MK · SMT
src: 
gb: 
terms: Warpage, Fine Pitch, Thin Package, Traceability
== 질문
- 트렌드는 SBA · SS · MK · SMT에 무엇을 요구하는가?
- 지금부터 준비할 수 있는 것은?
== 본문
| 공정 | 트렌드가 주는 변화 | 준비할 것 |
|---|---|---|
| SBA | Ball 작아짐 · Pitch 미세, 큰 Body, 얇은 Substrate | 안착 정밀도(Cpk), 온도별 휨 관리, Finish · Au 비율 재검토 |
| SS | 얇은 Package, Cu 많은 Street, 새 기판(유리 · 얇은 Core) | 입자 부담 관리, Chipping 분포 관리, 박리 응력 · 흠 관리 |
| MK | EMC 얇아짐, 작은 2D Code, 새 EMC 조성 | 체류 시간 · 내부 열 관리, Spot · 판독 시야 함께, EMC 변경 재확인 |
| SMT | 작은 부품(01005 이하), 미세 Pitch BGA, 동적 휨 | 인쇄 AR · 부피 관리, 설비 σ, HiP 대비 온도별 휨 · Flux |

**공통으로 커지는 것**은 세 가지입니다.

1. **휨**: 얇고 큰 Package일수록, 이종 재료가 많을수록 커집니다. 상온 값보다 온도별 곡선으로 관리합니다.
2. **통계적 정밀도**: 크기가 줄면 허용 공차가 줄어 같은 설비 σ로 ppm이 자릿수로 늡니다. Cpk와 Unit · Ball 기준 ppm으로 관리합니다.
3. **데이터와 추적성**: 원인이 앞 공정에 있는 경우가 늘어, Unit 단위로 공정 조건을 이어 보는 기록이 필요합니다.

이 가이드북의 깊이 보기 그래프들(공차와 ppm, 휨의 L² · 두께비, Tombstone 축소 법칙, 체류 시간과 내부 열)은 모두 이 세 흐름을 숫자로 보는 도구입니다.
== 오해
- 트렌드 대응은 새 설비를 사는 일이다 => 먼저 지금 설비의 σ · 휨 · 데이터 수준을 숫자로 알고, 무엇이 부족한지 정해야 합니다.
== 정리
- 공통 과제 = 휨 · 통계적 정밀도 · 데이터와 추적성.
- 공정마다 "작아지고 얇아질 때 먼저 무너지는 곳"을 미리 숫자로 확인한다.
== 확인
- 부품 폭이 절반이 되면 같은 설비의 위치 불량은 어떻게 되나? => 허용 공차가 절반이 되어 꼬리 확률이 자릿수로 늡니다(SMT 실장 단원 그래프).
- 얇은 Package에서 Laser Marking이 특히 조심할 것은? => 한 자리에 머무는 시간이 만드는 내부 열과 깊이 여유입니다.

@gaps
### Hybrid Bonding은 어디까지 내려가고, 무엇이 수율을 막는가
Bump 없이 Cu–Cu · 절연막을 직접 붙이는 Hybrid Bonding은 피치 10 µm 아래로 가는 길입니다. 다만 표면 평탄도(나노미터 단위), 입자 하나가 만드는 빈 자리, 붙인 뒤 열처리에서 Cu가 늘어나는 양을 어떻게 맞추는지는 아직 공개 자료마다 말이 다릅니다. Bump · Solder 공정의 경험이 어디까지 통하고 어디서 끊기는지가 열린 질문입니다.

### 유리 기판은 유기 기판을 대신할 수 있는가
유리 Core 기판은 평탄하고 CTE를 Si에 가깝게 맞출 수 있어 큰 Package의 휨과 미세 배선에 유리하다고 소개됩니다. 반면 깨짐(취성), 관통 구멍 가공, 금속층 밀착, 다룰 때의 파손 같은 문제가 남아 있습니다. 얼마나 큰 Package부터 이득이 비용을 넘는지 아직 정해진 답이 없습니다.

### 큰 Package의 휨은 어떻게 예측하고 관리하는가
Chiplet을 여러 개 얹으면 Package가 커지고, 휨은 대략 크기의 제곱으로 커집니다. 수지의 점탄성(시간 · 온도에 따라 굳기가 바뀜)과 경화 수축까지 넣은 해석은 무겁고, 재료 값은 공급사마다 측정 조건이 다릅니다. 해석과 실측을 어떤 지표로 맞출지는 공정마다 따로 정하는 형편입니다.

### 가속 시험 결과를 현장 수명으로 옮기는 근거는 충분한가
Coffin–Manson · Norris–Landzberg · Peck 같은 가속 모델의 지수는 옛 재료(SnPb Solder, 옛 EMC)로 맞춘 값이 많습니다. 무연 Solder, 새 EMC, 큰 Package에서 같은 지수를 써도 되는지, 고장 메커니즘이 시험 중에 바뀌지 않는지는 다시 확인해야 할 부분입니다.

### 열은 어디로 빼는가
AI용 Package는 수백 W에서 1 kW를 넘는 열을 냅니다. 열 저항 사슬에서 TIM과 계면이 큰 몫을 차지하는데, 얇게 바를수록 좋지만 휨 때문에 두께가 들쭉날쭉해집니다. 뒷면 전력 공급, Package 안 냉각 통로 같은 새 구조가 조립 공정에 무엇을 요구할지는 아직 그림이 흐립니다.

### 표준 Package 공정 지식은 첨단 Package로 얼마나 이어지는가
Saw · Mold · Ball Mount · SMT 같은 표준 공정의 원리(응력 · 흐름 · 젖음 · 습기)는 첨단 Package에도 그대로 통합니다. 다만 치수와 허용 범위가 한 자릿수 작아지면 지배하는 요인이 바뀝니다(예: 입자 · 표면 상태 · 점탄성). 어떤 경험 법칙이 남고 어떤 것이 깨지는지를 공정별로 정리하는 일이 남아 있습니다.

@terms
- Package | | Chip을 잇고 · 지키고 · 식히는 부품 | Integrated_circuit_packaging
- Interconnect | | Chip과 보드를 잇는 전기 연결 (Wire · Bump · 배선 · Ball) |
- Junction Temperature | T_j | Chip 안 Transistor 접합부의 온도 | Junction_temperature
- CTE | Coefficient of Thermal Expansion | 온도 1 K당 늘어나는 비율 | Thermal_expansion
- MSL | Moisture Sensitivity Level | 습기 민감도 등급, 포장 연 뒤 허용 시간을 정함 | Moisture_sensitivity_level
- Inductance | L | 전류 변화에 맞서는 성질, 전원 흔들림의 원인 | Inductance
- Signal Integrity | SI | 신호가 모양을 지키며 전달되는 정도 | Signal_integrity
- Power Integrity | PI | 전원 전압이 흔들리지 않고 공급되는 정도 | Power_integrity
- Electromigration | EM | 전자 흐름에 금속 원자가 밀려 움직이는 현상 | Electromigration
- Thermal Resistance | θ | 열이 흐를 때의 온도 차 ÷ 열량 (°C/W) | Thermal_conductance_and_resistance
- TIM | Thermal Interface Material | 두 면 사이 틈을 메워 열을 전하는 재료 | Thermal_interface_material
- Thermal Conductivity | k | 재료가 열을 전하는 능력 (W/m·K) | Thermal_conductivity_and_resistivity
- Warpage | | 온도 · 응력으로 판이 휘는 것 |
- Glass Transition | Tg | 수지가 단단한 상태에서 고무 같은 상태로 바뀌는 온도 | Glass_transition
- Young's Modulus | E | 재료가 늘어나는 것에 버티는 정도 | Young's_modulus
- Moisture Diffusion | | 습기가 농도 차로 재료 속으로 퍼지는 것 | Fick's_laws_of_diffusion
- Vapor Pressure | | 물이 증기가 되려는 압력, 온도에 따라 급히 커짐 | Vapor_pressure
- Popcorn Cracking | | Reflow 때 흡습된 물의 증기압으로 Package가 깨지는 것 | Moisture_sensitivity_level
- EMC | Epoxy Molding Compound | Chip을 감싸는 Epoxy + Silica 봉지재 | Epoxy
- Substrate | | Chip과 Ball 사이 배선을 가진 기판 |
- Underfill | | Flip Chip 아래 틈을 채워 접합을 보호하는 수지 |
- Solder | | 녹여 금속을 잇는 합금 | Solder
- Rolled Throughput Yield | RTY | 단계별 수율을 곱한 전체 첫 통과 수율 |
- Traceability | | 제품이 겪은 공정 조건을 이어 볼 수 있는 기록 | Traceability
- Temperature Cycling | TC | 온도를 반복해 바꾸는 신뢰성 시험 | Temperature_cycling
- HAST | Highly Accelerated Stress Test | 고온 · 고습 · 가압 가속 시험 |
- Preconditioning | | 신뢰성 시험 전 흡습 + Reflow로 실장 상태를 만드는 것 |
- Failure Mechanism | | 고장이 일어나는 물리 · 화학적 과정 |
- Heterogeneous Integration | HI | 서로 다른 Chip · 소자를 한 Package 안에서 잇는 것 |
- Chiplet | | 기능별로 나눈 작은 Chip, Package 안에서 다시 이음 | Chiplet
- Interposer | | Chip들 사이를 잇는 중간 배선 기판 (Si · 유기 · 유리) | Interposer
- Through-silicon Via | TSV | Si를 수직으로 뚫어 잇는 연결 | Through-silicon_via
- Hybrid Bonding | | Bump 없이 Cu와 절연막을 직접 붙이는 연결 |
- Fan-out Wafer-level Packaging | FOWLP | Die 바깥까지 배선을 다시 만들어 단자를 펼치는 방식 | Fan-out_wafer-level_packaging
- Glass Core Substrate | | 유리를 코어로 쓰는 Package 기판 |
- Co-packaged Optics | CPO | 광 소자를 Chip과 같은 Package 안에 넣는 것 |
- HBM | High Bandwidth Memory | DRAM Die를 TSV로 쌓은 고대역 메모리 | High_Bandwidth_Memory
- Fine Pitch | | 단자 간격이 아주 좁은 것 |
- Thin Package | | 두께를 줄인 Package |
