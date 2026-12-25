@course
code: SS
name: Saw Sorter
ko: Strip Saw · Singulation
one: Mold가 끝난 Strip을 Saw Street를 따라 잘라 낱개 Package로 나누는 공정
gb: ss

@intro
Strip Saw는 여러 Package가 붙어 있는 Strip을 **Saw Street**(자르는 길)를 따라 Diamond Blade로 잘라 낱개로 만듭니다. 잘린 Package는 세정 · 건조 · 검사를 거쳐 Tray에 담깁니다.

칼질처럼 보이지만, 실제로는 수많은 Diamond 입자가 재료를 조금씩 긁고 부수어 떼어 내는 **연삭**에 가깝습니다. 자르는 길에는 EMC, Cu, Solder Resist, 유리섬유 기판이 층층이 겹쳐 있어, 같은 조건이라도 제품 구조에 따라 Chipping · Burr · 박리처럼 다른 불량이 나옵니다.

이 과정은 Blade를 먼저 이해하고, 절삭 조건과 Coolant, 재료별 반응을 본 뒤, 불량 · 치수 · 열, 마지막으로 공정 개발 순서로 갑니다.

@flow
- Strip 공급 · 고정 | intro | Tape 또는 Jig 위에 Strip을 올리고 진공으로 잡는다
- 정렬 | dim | Fiducial로 Saw Street 위치를 맞춘다
- 절단 | recipe | 회전하는 Blade가 Saw Street를 따라 지나간다
- Coolant 분사 | coolant | 열을 빼고 부스러기를 씻어 낸다
- 세정 · 건조 | coolant | 남은 부스러기와 물을 지운다
- 검사 · 분류 | chip | 외관 · 치수를 보고 Tray에 담는다

@chain
- 제품 구조 · 재료
- Blade 사양 · 상태
- 접촉 · 절삭 부하
- 열 · 부스러기 · 물 흐름
- Kerf 형상 · 계면 손상 · 불량

@unit intro
part: 큰 그림
t: Strip Saw 한눈에 보기
en: What strip saw does
src: 1.1 1.2 1.3
gb: concept
terms: Saw Street, Singulation, Kerf, QFN, EMC
== 질문
- Strip Saw는 무엇을 자르는가?
- 같은 Recipe라도 제품마다 결과가 다른 이유는?
- 품질은 어떤 순서로 정해지는가?
== 본문
자르는 대상은 제품에 따라 크게 다릅니다.

| 제품 | Saw Street에 있는 것 | 먼저 떠올릴 불량 |
|---|---|---|
| Leadframe (QFN · DFN) | EMC, Cu Leadframe, 도금층, Tie Bar | Cu Burr, Smear |
| Substrate (BGA · SiP) | EMC, Solder Resist, Cu 배선, 유리섬유 Core | Chipping, SR Peeling, 박리 |
| 특수 구조 | Glass Core, EMI Shield, 접착층 | 구조별로 다름 |

그래서 Saw 조건을 정할 때 제품 이름보다 **Saw Street의 실제 단면**을 먼저 봅니다. 어떤 재료가 어떤 순서로, 얼마나 두껍게 있는지, Cu가 길을 가로질러 이어지는지가 결과를 바꿉니다.

품질은 아래 사슬로 쌓입니다. 불량을 만나면 "어느 고리에서 시작됐나"를 먼저 묻습니다.

> 제품 구조 · 재료 → Blade 사양 · 상태 → 접촉 · 절삭 부하 → 열 · 부스러기 · 물 흐름 → Kerf 형상 · 계면 손상 → 불량
== 오해
- RPM이 같으면 절삭 속도도 같다 => Blade 지름(OD)이 닳아 줄면 같은 RPM에서도 날 끝의 속도(주변 속도)가 낮아집니다.
- Blade 두께 = Kerf 폭 => 실제 Kerf에는 흔들림(Runout) · 휨 · 입자 돌출 · 마모가 더해집니다.
- 한 불량이 줄면 전체 품질이 좋아진 것이다 => 미세 Grit · 낮은 Feed로 Chipping이 줄어도 Burr · Loading · 생산성은 나빠질 수 있습니다.
== 정리
- Saw Street의 재료 · 순서 · 두께가 불량 종류를 정한다.
- 품질은 구조 → Blade → 부하 → 열 · 물 → 형상 · 손상의 사슬로 쌓인다.
- RPM과 주변 속도, Blade 두께와 Kerf는 같은 말이 아니다.
== 확인
- QFN과 BGA Strip을 자를 때 먼저 떠올릴 불량이 다른 이유는? => Saw Street에 있는 재료가 달라서입니다. QFN은 Cu Leadframe 때문에 Burr, BGA는 SR · 유리섬유 때문에 Chipping · Peeling이 먼저 문제 됩니다.
- Saw 조건을 정하기 전에 꼭 볼 자료는? => 제품 도면과 Saw Street의 실제 단면(재료 순서 · 두께 · Cu 연속성)입니다.
- Wafer Dicing의 최적 조건을 Strip Saw에 그대로 쓰면 안 되는 이유는? => 재료 · 지지 방식 · Blade 형상 · Kerf · Coolant 조건이 달라서입니다.

@unit blade
part: Blade
t: Blade 구조와 사양
en: Dicing blade: grit, concentration, bond
src: 2.1 2.2 2.3 2.4 2.6 2.7
gb: material
figs: Blade 끝 · Kerf 개념도
terms: Diamond Grit, PSD, Concentration, Bond, Protrusion, Blade Exposure, Hub Blade, Kerf
== 질문
- Blade는 무엇으로 이루어져 있는가?
- Grit 크기 · 농도 · Bond는 각각 무엇을 바꾸는가?
- 공급사 사양을 비교할 때 무엇을 조심하는가?
== 본문
Dicing Blade는 날이 한 줄로 이어진 칼이 아니라, **Diamond 입자(Grit)를 결합재(Bond)로 붙잡아 둔 고리**입니다. 사포를 원판으로 만든 것에 가깝습니다.

| 부분 | 하는 일 |
|---|---|
| Diamond Grit | 하나하나가 작은 날. 누르고 긁고 부수어 재료를 떼어 냄 |
| Bond (Matrix) | Grit를 붙잡고 하중을 받침 (Resin · Metal · 전주 Ni) |
| 기공 (Chip Space) | 부스러기가 빠져나가고 물이 들어가는 틈 |
| Hub · 장착부 | Blade를 잡아 주는 구조 (Hub형 · Hubless) |

세 가지 사양이 서로 얽혀 성능을 정합니다.

- **Grit 크기 · 분포(PSD):** 크면 한 입자가 깊이 들어가 많이 떼어 내지만, 취성 재료 가장자리에 큰 균열을 남길 수 있습니다. 작으면 매끈하지만 덜 파고들어 비비기만 하면 열과 부하가 늘 수 있습니다. 같은 "호수"라도 분포 꼬리(굵은 입자)가 다르면 결과가 다릅니다.
- **농도(Concentration):** 높으면 날 수가 많아지지만 부스러기 빠질 틈이 줄어듭니다. 공급사마다 정의(wt% · vol% · 기준 부피)가 달라 숫자만으로 비교하지 않습니다.
- **Bond:** 단단하면 입자를 오래 잡지만 무뎌진 입자도 계속 남습니다(Glazing). 약하면 새 입자가 잘 드러나지만 빨리 닳습니다. 다음 단원의 자기연마와 바로 이어집니다.

**두 가지 "Exposure"를 구분합니다.** Diamond Protrusion은 입자 끝이 Bond 표면에서 튀어나온 높이이고, Blade Exposure는 Hub 밖으로 나온 Blade 날 길이입니다. 얇은 Blade는 Kerf를 줄이지만 옆으로 휘기 쉬워 물결 모양 절단이나 비스듬한 절단 위험이 커집니다.
== 오해
- Grit는 작을수록 품질이 좋다 => 덜 파고들어 비비기만 하면 열 · 부하 · Loading이 늘 수 있습니다. 재료와 함께 봅니다.
- 농도 숫자가 같으면 같은 Blade다 => 공급사마다 정의와 기준 부피가 다릅니다.
- Blade 종류에 정해진 우열이 있다 => 제품 적층과 요구 품질에 따라 달라, 같은 조건에서 비교합니다.
== 정리
- Blade = Diamond Grit + Bond + 기공 + Hub. 사포 원판에 가깝다.
- Grit · 농도 · Bond는 서로 얽혀 절삭점 수 · 날 갱신 · 부스러기 배출을 정한다.
- Protrusion(입자 돌출)과 Blade Exposure(날 길이)는 다른 값이다.
== 확인
- 농도를 높였을 때 생길 수 있는 단점은? => 입자 사이 틈이 줄어 부스러기 배출과 물 공급이 나빠질 수 있습니다.
- 공급사에 Grit 사양을 받을 때 같이 받아야 할 것은? => 입도 분포 곡선(PSD, D10 · D50 · D90)과 측정법입니다.
- 얇은 Blade를 쓰면 얻는 것과 잃을 수 있는 것은? => Kerf 손실은 줄지만, 옆 강성이 낮아 휨 · 물결 절단 위험이 커집니다.

@unit wear
part: Blade
t: 자기연마 · 마모 · Dressing
en: Self-sharpening, glazing, loading, dressing
src: 2.5
gb: material
figs: Blade 상태 3가지
terms: Self-sharpening, Glazing, Loading, Pull-out, Dressing, Truing
== 질문
- 자기연마란 무엇이고, 정상 상태는 어떤 균형인가?
- Glazing과 Loading은 어떻게 다른가?
- Dressing과 Truing은 무엇이 다른가?
== 본문
Blade는 쓰는 동안 계속 바뀝니다. 입자 끝이 무뎌지면, 입자 끝이 조금 깨지거나(Micro-fracture) 둘레 Bond가 닳아 새 날이 드러납니다. 이것이 **자기연마(Self-sharpening)**입니다. 건강한 Blade는 **무뎌지는 속도와 새 날이 생기는 속도가 균형**을 이룹니다.

| 상태 | 무슨 일 | 보이는 신호 |
|---|---|---|
| 정상 (균형) | 무뎌짐 = 새 날 생김 | 부하 · 품질이 안정 |
| Glazing | 새 날이 안 생겨 무딘 면이 계속 닿음 | 부하 · 열 증가, Chipping · Burr 증가 |
| Loading | 부스러기 · 수지 · Cu가 표면 틈에 끼임 | 절삭 · 물 흐름 방해, 부하 증가 |
| 과다 Pull-out | 입자가 통째로 빠짐 | 빠른 마모, OD 감소, 수명 저하 |

입자가 빠지는 것(Pull-out) 자체가 자기연마는 아닙니다. 너무 많이 빠지면 오히려 수명이 짧아지는 신호입니다.

**손보는 작업 세 가지**

- **Dressing:** Bond를 조금 깎아 날카로운 입자를 다시 드러냄.
- **Truing:** 날 끝 모양과 회전 정밀도(동심)를 바로잡음.
- **Conditioning:** 절삭면 상태를 안정시키는 넓은 말.

공급사마다 말이 조금씩 달라, 그 작업의 실제 목적을 사양서로 확인합니다.
== 오해
- 입자가 빠지는 것은 자기연마가 잘 되는 것이다 => 과도한 Pull-out은 마모 · 수명 저하 신호입니다.
- Glazing과 Loading은 같은 말이다 => Glazing은 무뎌진 날이 계속 닿는 것, Loading은 부스러기가 끼인 것입니다.
== 정리
- 건강한 Blade = 무뎌짐과 새 날 생김의 균형.
- Glazing(무뎌짐) · Loading(끼임) · 과다 Pull-out(빠짐)은 서로 다른 이상 상태다.
- Dressing은 날 드러내기, Truing은 모양 · 동심 맞추기.
== 확인
- Bond가 너무 단단하면 어떤 상태가 되기 쉬운가? => 무뎌진 입자가 빠지지 않아 Glazing이 되기 쉽습니다.
- 수지가 많은 재료를 자른 뒤 부하가 서서히 오른다. 먼저 의심할 상태는? => Loading(수지 · 부스러기가 Blade 표면 틈에 끼임)입니다.
- 새 Blade를 장착하고 Runout이 크게 나온다. 필요한 작업은? => 장착 상태 점검 뒤 Truing(모양 · 동심 맞추기)입니다.

@unit recipe
part: 절삭 조건
t: 절삭 조건: 속도 · 이송 · 깊이 · 방향
en: Sawing parameters
src: 3.1 3.2 3.3 3.4 3.5 3.6
gb: equipment
terms: RPM, Peripheral Speed, Feed, Feed per Revolution, MRR, Cut Depth, Up-cut, Down-cut, Spindle Current
== 질문
- RPM 말고 주변 속도를 함께 봐야 하는 이유는?
- Feed를 바꾸면 무엇이 바뀌는가?
- Spindle 전류로 절삭력을 알 수 있는가?
== 본문
**주변 속도.** Blade 바깥 둘레의 속도 v = πDn/60 입니다. 지름 50.8 mm Blade를 25,000 rpm으로 돌리면 약 66.5 m/s입니다. Blade가 닳아 지름이 줄면 같은 RPM에서도 이 속도가 떨어집니다. 그래서 RPM과 함께 OD · 주변 속도를 기록합니다. [계산식](#/ss/calc)

**회전당 이송.** f_rev = 60·V_f/n 은 Blade가 한 바퀴 도는 동안 Strip이 움직인 거리입니다. 입자 하나가 실제로 떼어 내는 두께와는 다릅니다(실제 닿는 입자 수 · 돌출 분포를 모르면 환산할 수 없음). Feed를 올리면 생산성과 입자당 부담이 함께 커지고, 너무 낮추면 비비기만 해 Glazing과 생산성 저하가 생길 수 있습니다.

**재료 제거율.** MRR = Kerf 폭 × 깊이 × Feed. 단위 시간에 떼어 내는 부피입니다. 다층 제품에서는 층마다 절삭 에너지가 달라, 평균값이라는 점을 기억합니다.

**Spindle 전류**는 부하의 간접 지표입니다. 그 안에는 공회전 손실, 베어링, 공기 · 물 저항이 섞여 있습니다. RPM별 · Coolant 켬/끔별 **공회전 기준선**을 먼저 재고, 그 위에 얹히는 변화를 봅니다. 전류를 바로 힘이나 온도로 바꾸지 않습니다.

**절삭 방향.** Up-cut · Down-cut은 Blade 회전과 이송 방향의 관계인데, 설비마다 좌표와 보는 방향이 달라 이름만 적으면 헷갈립니다. 회전 방향(작업자 쪽에서 본), 이송 방향, 제품 윗면 방향, 들어가는 쪽 · 나가는 쪽, 노즐 방향을 함께 적습니다.

| 올리면 | 기대 | 주의 | 같이 볼 것 |
|---|---|---|---|
| RPM · 주변 속도 | 접촉 빈도 증가 | 부하 · 진동 · 열 변화 | 실제 OD, 전류 기준선 |
| Feed | 생산성 · MRR 증가 | 입자당 부하, Burr · Chipping | f_rev, 전류, 마모 |
| Cut Depth | 한 번에 자름 | 휨, 물 · 부스러기 배출 부담 | Kerf 바닥, 지지 |
| 방향 바꿈 | 부스러기 경로 변화 | 한쪽 가장자리 손상 | 좌우 불량 Map |
== 오해
- 전류가 오르면 절삭력이 오른 것이다 => 물 저항 · 베어링 · 온도도 전류를 바꿉니다. 같은 조건의 공회전 기준선과 비교합니다.
- Down-cut이 항상 낫다 => 조건마다 결과가 달라, 제품 방향을 포함한 DOE로 확인합니다.
- f_rev는 입자 하나가 떼어 내는 두께다 => Strip 이동 거리일 뿐입니다.
== 정리
- RPM과 함께 OD · 주변 속도, Feed와 함께 f_rev를 기록한다.
- 전류는 공회전 기준선 위의 변화로 읽는다.
- 절삭 방향은 이름 대신 회전 · 이송 · 제품 방향을 모두 적는다.
== 확인
- OD 56 mm, 30,000 rpm일 때 주변 속도는? => π × 0.056 × 30000 / 60 ≈ 88 m/s입니다.
- Feed 50 mm/s, 30,000 rpm일 때 회전당 이송은? => 60 × 50 / 30000 = 0.1 mm/rev입니다.
- Coolant 유량만 늘렸는데 Spindle 전류가 올랐다. 가능한 설명은? => 물 저항(Drag)이 늘어서일 수 있습니다. 절삭 부하가 늘었다고 단정하지 않습니다.

@unit coolant
part: 절삭 조건
t: Coolant와 노즐
en: Coolant, nozzles and micro-jet
src: 4.1 4.2 4.3 4.4 4.5 4.6
gb: equipment
terms: Coolant, Flow Rate, Nozzle, Micro-jet, Filter, Heat Balance
== 질문
- Coolant는 열 빼기 말고 무엇을 하는가?
- 유량 · 압력 · 분사 속도는 어떻게 다른가?
- Coolant 상태는 어떻게 확인하는가?
== 본문
Coolant는 냉각수 이상입니다. 네 가지 일을 합니다.

1. **열 빼기:** 접촉점에서 생긴 열을 옮김.
2. **부스러기 빼기:** EMC · Cu · 기판 가루를 Kerf와 Blade에서 씻어 냄.
3. **Blade 지키기:** Loading과 부스러기 재부착을 막음.
4. **접촉 환경:** 윤활 · 젖음을 바꿈.

**세 값을 구분합니다.** 유량(Q, L/min)은 얼마나 흐르는지, 압력(P)은 밀어주는 힘, 분사 속도(v)는 노즐 끝에서의 빠르기입니다. 같은 압력이라도 노즐 구멍, 필터 막힘, 배관 손실에 따라 유량이 다르고, 같은 유량이라도 구멍이 작으면 속도가 빨라집니다. 그래서 **압력만으로 냉각 능력을 말하지 않습니다.** 단순 노즐에서는 Q = A·v, v ≈ C_d·√(2ΔP/ρ) 로 근사합니다.

**노즐**의 목적은 압력을 최대로 올리는 게 아니라, 필요한 자리에 **반복해서 같은 양**을 보내고 Blade 양쪽 힘을 맞추는 것입니다. 너무 센 집중 분사는 Blade 진동, Tape 손상, 부스러기 이동을 부를 수 있습니다. "Micro-jet"은 업계 공통 정의가 없어, 쓸 때는 노즐 지름 · 유량 · 압력 · 거리 · 각도 · 목적을 같이 적습니다.

물이 Kerf 입구에 닿아도 **바닥까지 닿는 것은 아닙니다.** 깊게 자를수록 좁은 틈과 Blade 회전 때문에 바닥 공급이 어렵습니다. 표면이 젖었는지보다 Kerf 바닥 잔류물, 열 흔적, Blade Loading을 봅니다.

**확인 순서:** 노즐별 실제 유량(받아서 무게로) → 노즐 직전 압력 · 온도 → 좌우 차이 → RPM 바꿨을 때 분포 변화 → 절삭수와 Spindle 냉각수 회로 구분 → 필터 차압 · 막힘 이력.
== 오해
- 압력이 같으면 냉각도 같다 => 노즐 · 필터 · 배관 상태에 따라 유량과 속도가 다릅니다.
- 세게 뿌릴수록 좋다 => 진동 · Tape 손상 · 부스러기 이동 위험이 있습니다.
- 총 유량을 보면 Blade에 간 물을 안다 => 회로와 노즐별로 나눠 재야 압니다.
== 정리
- Coolant = 열 빼기 + 부스러기 빼기 + Blade 지키기 + 접촉 환경.
- 유량 · 압력 · 분사 속도는 다른 값이다. 노즐별 실측이 우선이다.
- Kerf 바닥까지의 공급은 결과(잔류물 · 열 흔적 · Loading)로 확인한다.
== 확인
- 같은 압력인데 한쪽 노즐 유량이 적다. 먼저 볼 곳은? => 그 노즐의 막힘, 필터 차압, 배관 손실입니다.
- 냉각수 입 · 출구 온도 차이로 알 수 있는 것과 없는 것은? => 물이 가져간 전체 열량은 근사할 수 있지만, 접촉점의 순간 최고 온도는 알 수 없습니다.
- Coolant DOE의 응답에 넣을 것은? => Burr, Chipping, 변색 · Whitening, Tape 손상, Kerf 청결도입니다.

@unit material
part: 재료
t: 재료마다 다른 절삭 반응
en: Package material effects
src: 5.1 5.2 5.3 5.4 5.5
gb: material
terms: EMC, Silica Filler, Tg, Cu Burr, Glass Epoxy, Solder Resist, Cohesive Failure, Adhesive Failure
== 질문
- EMC · Cu · 유리섬유 기판은 각각 어떻게 잘리는가?
- Filler를 볼 때 wt%와 vol%를 구분하는 이유는?
- Cu Burr를 Recipe만으로 풀 수 없는 경우는?
== 본문
Saw Street의 재료는 잘리는 방식이 다 다릅니다.

| 재료 | 잘리는 방식 | 대표 위험 |
|---|---|---|
| EMC + Silica Filler | 수지는 변형 · 절삭, Filler는 깨지거나 빠짐 | Chipping, 거친 면, Whitening |
| Cu · Cu 합금 | 늘어나며 밀림(연성 변형) | Burr, Smear, 전기적 이어짐 |
| Sn 도금 | 얇은 금속층이 말리거나 번짐 | Smear, Burr 같은 돌출 |
| 유리섬유 Core | 섬유는 끊기고 수지는 깨짐, 방향 따라 다름 | 거친 가장자리, 국부 박리 |
| Solder Resist | 막 자체가 찢어지거나 계면에서 떨어짐 | SR Crack · Peeling, Cu 노출 |
| Tape · 접착층 | 점탄성 변형 | 찢어짐, 잔사, 지지 상실 |

**EMC**는 Epoxy 수지와 Silica Filler의 복합재입니다. 밀도가 달라 같은 wt%라도 부피 비율(vol%)이 다르므로 둘을 구분합니다. Filler가 크면 균열이 잘 시작되지만, 균열이 입자를 돌아가며 전파가 어려워지기도 해서 "Filler 크면 Chipping 증가"처럼 한 방향으로 단정하지 않습니다. 경화 정도와 Tg도 수지의 변형 · 파괴를 바꿉니다.

**Cu**는 깨지지 않고 늘어납니다. 입자가 완전히 끊지 못하면 Cu가 Kerf 밖으로 밀려 Burr가 됩니다. Cu 두께, 경도, 그리고 **Saw Street를 가로질러 이어지는 Cu 다리(Bridge)**가 크게 작용합니다. 그래서 Burr 대책에는 Recipe뿐 아니라 Cu 연결 면적 · 모양을 줄이는 **설계 변경**도 들어갑니다.

**계면**(EMC/기판, SR/Cu, Core/Prepreg 등)은 절삭 응력과 열에서 균열 길이 되기 쉽습니다. 계면 접착은 재료 Lot, 표면 처리, 경화, 수분 · 열 이력과 함께 봅니다.
== 오해
- Filler가 크면 무조건 Chipping이 많다 => 균열 시작은 쉬워지지만 전파는 어려워질 수도 있습니다.
- 같은 Package 이름이면 같은 Saw 조건을 쓴다 => Saw Street 실제 단면이 다르면 조건도 다시 봅니다.
- Cu Burr는 Recipe로 다 잡는다 => Saw Street를 가로지르는 Cu 다리 같은 구조 요인은 설계로 풀어야 할 수 있습니다.
== 정리
- 취성(EMC · 유리) · 연성(Cu) · 점탄성(Tape)마다 잘리는 방식과 불량이 다르다.
- EMC Filler는 wt% · vol% · 크기 · 모양 · 경화를 함께 본다.
- Cu Burr는 Cu 두께 · 연속성 · 모양 같은 구조 요인이 크다.
== 확인
- Saw 조건을 바꾸기 전에 확보할 재료 정보 묶음은? => 도면, Saw Street 적층과 실제 단면, 층별 두께, Cu 연속성 Map, EMC Filler · Tg, SR 두께 · 경화, 재료 Lot입니다.
- Cu가 "깨지지 않고 밀린다"는 것이 Burr와 어떻게 이어지나? => 끊기지 않은 Cu가 Kerf 가장자리 밖으로 밀려 돌출되면 Burr가 됩니다.
- 유리섬유 기판에서 자르는 방향에 따라 가장자리가 달라지는 이유는? => 섬유 방향에 따라 섬유가 끊기는 방식과 수지가 깨지는 방식이 달라지기 때문입니다.

@unit chip
part: 불량
t: Chipping과 Cu Burr
en: Chipping, Cu burr and smearing
src: 6.1 6.2
gb: defect
terms: Chipping, Cu Burr, Smear, Runout, Competing Hypotheses
== 질문
- Chipping은 어떤 경로로 생기는가?
- 원인 가설은 어떻게 갈라 보는가?
- Cu Burr와 Smear는 무엇이 다른가?
== 본문
**Chipping**은 Saw 가장자리가 부서져 떨어진 것입니다. 입자가 누르는 자리에서 미세 균열이 시작되고, 그 균열이 표면이나 이웃 계면으로 퍼져 조각이 떨어집니다. 겉모습이 같아도 Filler 빠짐, 수지 파괴, 유리섬유 끊김, 층간 박리는 서로 다른 일입니다.

원인은 경쟁 가설 네 개로 놓고 갈라 봅니다.

| 가설 | 이러면 지지 | 이러면 약해짐 | 가르는 시험 |
|---|---|---|---|
| 절삭 부하가 큼 | 전류 높음, Feed · 깊이와 같이 변함, Blade 수명 끝에 악화 | 특정 재료 Lot에서만 | RPM · Feed · 깊이 DOE, 새 · 쓴 Blade 비교 |
| Blade 날 · PSD 문제 | Blade Lot마다 차이, 한쪽 면에 몰림 | Blade 바꿔도 같은 모양 | PSD · 날 관찰, Runout |
| 재료 · 계면이 약함 | 재료 Lot · Filler · 경화와 같이 감 | 재료 바꿔도 공정과만 같이 감 | 재료 Lot Block, 단면, SEM |
| 냉각 · 부스러기 | 노즐 불균형, Loading, Kerf 바닥 잔류물 | Coolant 바꿔도 그대로 | 노즐 유량 Map, 필터 |

개선은 Trade-off를 봅니다. Feed를 낮추면 Chipping은 줄 수 있지만 열 · 생산성이 나빠질 수 있고, 더 공격적인 Blade는 부하는 줄여도 거친 손상 · 마모가 늘 수 있습니다.

**Cu Burr**는 절단 경계에서 Cu가 변형되어 튀어나온 것, **Smear**는 Cu가 절단면이나 옆 표면에 얇게 번진 것입니다. Burr가 이웃 기능 영역에 닿거나 전기적으로 이어지면 외관 문제가 아니라 기능 불량입니다. 크기(길이 · 높이 · 면적)를 3D로 재고, 단면 · SEM/EDS로 정말 Kerf에서 밀려 나온 Cu인지 확인합니다.

Burr 대책 후보: Blade 날카로움과 절삭 맞물림, Feed · 깊이, Coolant · 부스러기 배출, 그리고 Saw Street 안 Cu 다리를 줄이거나 끊는 설계 변경.
== 오해
- Chipping이 보이면 Blade 문제다 => 재료 · 계면, 냉각, 부하 가설과 함께 갈라 봅니다.
- Burr는 세정으로 떼면 된다 => 지나친 후세정은 Burr를 다른 곳으로 옮기거나 Tape · Package를 상하게 할 수 있습니다.
== 정리
- Chipping = 미세 균열 시작 → 퍼짐 → 탈락. 겉모습이 같아도 메커니즘은 여럿이다.
- 원인은 부하 · Blade · 재료 · 냉각의 경쟁 가설로 갈라 본다.
- Burr(돌출)와 Smear(번짐)를 구분하고, 기능 영역과의 거리를 기록한다.
== 확인
- Chipping이 Blade 교체 뒤에도 같은 위치 · 모양으로 남는다. 어느 가설이 약해지나? => Blade 날 · PSD 가설이 약해집니다. 재료 · 계면이나 지지 쪽을 봅니다.
- Chipping이 특정 EMC Lot에서만 늘었다. 확인할 것은? => 그 Lot의 Filler · 경화 상태, 단면의 계면 균열입니다.
- Burr가 특정 Lead · Tab 위치에만 몰린다. 먼저 볼 것은? => 그 위치의 Cu 형상 · 두께 · Saw Street 연속성입니다.

@unit delam
part: 불량
t: 박리 · SR Peeling · Whitening
en: Delamination, SR peeling and whitening
src: 6.3 6.4 6.5
gb: defect
terms: Delamination, C-SAM, SR Peeling, Whitening, Fracture Path
== 질문
- 박리를 보면 무엇부터 정하는가?
- Saw 때문인지, 원래 있던 것인지 어떻게 가르는가?
- Whitening은 왜 원인이 아니라 "현상 이름"인가?
== 본문
**박리(Delamination)**는 어느 계면이 떨어졌는지부터 정합니다. EMC/Leadframe, EMC/기판, Cu/절연층, 절연층/Core, 접착층, 또는 기판 내부 파괴. 계면마다 원인이 다릅니다.

Blade 옆 힘, Strip 굽힘, 진동, 시작 · 정지 순간, 지지 상태가 계면을 벌리거나 미끄러뜨리는 힘을 줍니다. 절삭열과 열팽창 차이도 보탭니다. 개념적으로는 균열을 미는 힘(G)이 그 계면이 버티는 힘(G_c)을 넘으면 퍼집니다(G ≥ G_c).

**가장 강한 판별: Saw 전 · 후 C-SAM 비교.** Saw 전부터 같은 자리에 있었으면 Saw가 원인이 아닙니다(Mold · 수분 이력 쪽). Saw 뒤 절삭선 근처, 들어가는 쪽 · 나가는 쪽, 한쪽 면에 몰리면 Saw 응력 쪽입니다. Strip을 180° 돌려 잘라 보면(방향 바꿈) 설비 쪽인지 제품 쪽인지 갈립니다.

**SR Peeling**도 갈라 봅니다. SR 막 자체가 찢어졌는지(Cohesive), SR/Cu 계면에서 떨어졌는지, SR/기판 계면인지, 사실은 기판 층간 박리가 SR처럼 보이는지. Tape Test 같은 접착 시험은 기준 접착력을 보여 주지만, Saw의 빠른 옆 힘을 그대로 재현하지 않습니다. Saw Recipe로 접착 부족을 메우거나, 표면 처리로 Blade 옆 힘 문제를 풀려 하지 않습니다.

**Whitening**은 하얗고 탁하게 보이는 **겉모습**입니다. 그 아래 원인은 여러 가지입니다.

1. 표면 거칠기 · 긁힘 증가로 빛이 흩어짐
2. 수지 안 미세 균열 · 기공
3. Filler · 유리섬유 드러남
4. 계면 미세 박리
5. 물 · 세정액이 마른 잔사
6. 열변색과는 다른 색 변화

같은 조명 · 배율로 기록하고, Saw 직후 · 세정 후 · 건조 후를 비교합니다. 세정으로 사라져도 모두 잔사였다고 단정하지 않고, 단면 손상 여부를 함께 봅니다.
== 오해
- Saw 뒤 박리가 보이면 Saw가 원인이다 => Saw 전 C-SAM과 비교해야 압니다.
- Whitening = 박리 또는 열손상 => 겉모습일 뿐, 거칠기 · 잔사 · 균열 등 원인이 여럿입니다.
- 세정으로 지워지면 잔사였다 => 형태 · 성분 · 단면 손상을 함께 확인합니다.
== 정리
- 박리는 어느 계면인지부터, Saw 전 · 후 비교로 원인을 가른다.
- SR Peeling은 막 내부 · SR/Cu · SR/기판 · 기판 층간을 나눈다.
- Whitening은 현상 이름이며, 원인 확인 전에는 단정하지 않는다.
== 확인
- 박리가 Saw 전 C-SAM에서도 같은 자리에 있었다. 무엇을 뜻하나? => Saw 이전 공정(Mold · 수분 · Lamination)에서 생긴 것으로, Saw 응력 가설이 약해집니다.
- SR Peeling이 Strip을 180° 돌려 잘라도 같은 쪽(설비 기준)에 생긴다. 어느 쪽을 보나? => 설비 쪽(Blade 옆 힘 · 방향 · 노즐 · 지지)입니다.
- Whitening 부위가 세정 뒤 일부만 남았다. 남은 부분에 할 분석은? => 3D 거칠기, 고배율 관찰, 필요하면 단면 · SEM/EDS입니다.

@unit dim
part: 불량
t: Kerf와 치수
en: Kerf and dimensional variation
src: 6.6
gb: equipment
figs: Blade 끝 · Kerf 개념도
terms: Kerf, Kerf Position, Runout, MSA, Cpk
== 질문
- 치수 품질은 어떤 네 가지로 나누는가?
- Kerf 폭이 Blade 두께와 다른 이유는?
- 치수 변동의 원인은 어떤 순서로 가르는가?
== 본문
치수는 네 가지를 따로 봅니다.

| 항목 | 뜻 |
|---|---|
| Kerf 폭 | 실제로 떼어 낸 폭 |
| Kerf 위치 | Saw Street 기준선과 절단 중심의 차이 |
| Kerf 모양 | 곧음, 옆면 기울기, 수직도, 위 · 아래 폭 차이 |
| Package 치수 | 잘린 뒤 바깥 치수 |

Kerf 폭에는 Blade 두께에 **흔들림(Runout), 장착 오차, 휨, 진동, 마모, 경로 정렬, Strip 휨, 깊이**가 더해집니다. 측정 방법(Burr · Chip을 포함해 재는지)도 값을 바꿉니다.

**원인 가르는 순서**

1. 측정 시스템부터: 게이지 · 위치 · 정의 고정, MSA.
2. 같은 Blade의 무부하 Runout과 장착 후 Runout을 따로 잼.
3. Kerf 폭과 Kerf 위치를 별개 응답으로.
4. 새 Blade와 쓴 Blade의 시간 · 거리별 변화 비교.
5. Strip 평탄도, 진공 지지, Z 기준, 깊이를 분리.
6. 경로 · Fiducial · Index 오차를 기계적 Kerf 변화와 구분.

Cp · Cpk는 공정이 안정되고 측정이 믿을 만할 때 씁니다. 시간에 따라 흘러가거나(Drift) 섞인 분포에서는 Cpk 하나로 대표하지 않습니다.
== 오해
- Kerf 폭 = Blade 두께 => Runout · 휨 · 마모 · 측정 정의가 더해집니다.
- Kerf 폭과 위치는 같이 관리하면 된다 => 원인이 달라 따로 봅니다 (폭은 Blade · 장착, 위치는 정렬 · Index).
== 정리
- 치수 = Kerf 폭 · 위치 · 모양 · Package 치수.
- 측정 시스템 → Runout → 폭 · 위치 분리 → Blade 수명 → 지지 → 경로 순서로 가른다.
- Drift가 있으면 Cpk 하나로 대표하지 않는다.
== 확인
- Blade 수명에 따라 Kerf 폭이 서서히 줄어든다. 가장 먼저 의심할 것은? => Blade 마모(두께 · 날 모양 변화)입니다.
- Strip 전체에서 절단 위치가 한 방향으로 치우쳤다. 먼저 볼 것은? => Fiducial 인식 · Index · Stage 보정(정렬 쪽)입니다.
- Kerf를 재기 전에 MSA를 먼저 하는 이유는? => 측정 반복성이 나쁘면 공정 변화와 측정 오차를 가를 수 없기 때문입니다.

@unit heat
part: 원리
t: 절삭 열
en: Cutting thermal analysis
src: 7.1 7.2 7.3 7.4 7.5 7.6
gb: atlas
terms: Specific Cutting Energy, Heat Partition, Peclet Number, Thermal Diffusivity, IR Camera
== 질문
- 절삭 열은 어디서 생기는가?
- Spindle 동력으로 무엇을 계산할 수 있는가?
- 절삭 온도는 어떻게 재고, 무엇을 조심하는가?
== 본문
열은 입자와 재료가 닿는 방식에서 생깁니다. **미끄러짐 · 비빔**, **눌러 밀기(소성 변형)**, **깨뜨려 떼기**, Blade 옆면 접촉과 부스러기 재접촉. 떼어 낸 양이 적어도 비비기와 옆면 접촉이 많으면 열이 많이 납니다. Strip에서는 Blade가 EMC · Cu · SR · 유리섬유를 차례로 만나 접촉 방식이 계속 바뀝니다.

**비절삭 에너지(SCE).** 같은 조건에서 공회전 동력을 빼 순 절삭 동력을 구하고, 재료 제거율로 나누면 "1 mm³ 떼는 데 든 에너지"가 됩니다.

> P_net ≈ P(절삭 중) − P(공회전),  u_c = P_net / MRR

SCE는 재료 고유 상수가 아니라 Recipe · Blade · 재료 · Coolant에 따라 바뀌는 **공정 지표**입니다. 비빔이 늘면(Glazing) SCE가 올라가므로 Blade 상태 감시에도 쓸 수 있습니다. 다층 제품에서는 층별 평균값입니다. [계산식](#/ss/calc)

**열 나눔(Heat Partition).** 생긴 열은 제품 · Blade · Coolant · 부스러기로 나뉩니다. 비율은 재료 열 성질 · 접촉 시간 · 속도에 따라 다르고, Package 층별 비율은 공개 자료로 정해지지 않았습니다. 연삭(Grinding) 모델 값을 그대로 쓰지 않습니다.

**Peclet 수** Pe ≈ U·L/α 는 "움직여서 옮겨지는 열"과 "퍼져서 옮겨지는 열"의 비입니다. 어떤 속도(이송 · Blade · 물)와 길이를 넣느냐에 따라 다른 문제를 계산하게 되니, 먼저 무엇을 볼지 정합니다.

**온도 재기**

| 방법 | 장점 | 한계 |
|---|---|---|
| IR 카메라 | 비접촉, 분포 | 물 · 반사 · 방사율 · 가림, 순간 최고값 놓침 |
| 묻은 열전대 | 특정 위치 | 절삭을 방해, 위치 오차 |
| 냉각수 입 · 출구 ΔT | 전체 열량 | 접촉점 온도 아님 |
| Spindle 동력 | 연속 감시 | 부하 지표일 뿐 |

접촉 온도의 직접 측정값이 없을 때는 절대 온도 기준을 임의로 정하지 않습니다.
== 오해
- SCE는 재료 물성값이다 => 조건에 따라 바뀌는 공정 지표입니다.
- 냉각수 온도 차이 = 절삭점 온도 => 물이 가져간 평균 열량일 뿐입니다.
- 연삭 문헌의 열 나눔 비율을 쓰면 된다 => 다층 Package와 조건이 달라 그대로 쓰지 않습니다.
== 정리
- 열은 비빔 · 소성 변형 · 파괴 · 옆면 접촉에서 생긴다.
- SCE = 순 절삭 동력 / 제거율, 공회전 기준선이 전제다.
- 온도 측정은 방법마다 한계가 있어, 간접 지표와 불량을 함께 본다.
== 확인
- 순 절삭 동력 120 W, MRR 40 mm³/s면 SCE는? => 120 / 40 = 3 J/mm³입니다.
- Blade가 무뎌지면 SCE는 어떻게 될 가능성이 큰가? => 비비기가 늘어 같은 양을 떼는 데 에너지가 더 들어 올라갈 가능성이 큽니다.
- IR 카메라로 절삭점 온도를 재기 어려운 이유 두 가지는? => 물이 시야를 가리고, Blade 반사와 방사율 불확실성 때문입니다. 순간 최고값도 놓치기 쉽습니다.

@unit dev
part: 공정 개발
t: 공정 개발 진행법
en: Process development, DOE and control plan
src: 8.1 8.2 8.3 8.4 9.1 9.2 9.3
gb: report
terms: DOE, Blocking, Response, Control Plan, Reaction Plan, Baseline, Defect Map
== 질문
- 문제 정의부터 양산 관리까지 어떤 순서인가?
- Saw DOE에서 꼭 챙길 인자와 응답은?
- 증상별로 무엇부터 재는가?
== 본문
순서는 다른 공정과 같습니다. **정의 → 구조 확인 → 측정 시스템 → 기준선 → 경쟁 가설 → 원인 가르는 DOE → 재현 확인 → Control Plan.**

**DOE에서 챙길 것**

- RPM과 Feed는 서로 얽히므로, 실제 주변 속도와 f_rev를 계산해 분석합니다.
- 재료 Lot과 Blade Lot은 Block이나 무작위화로 다룹니다.
- 유량과 압력은 하나로 바꿔 쓸 수 있는 변수가 아닙니다.
- 응답은 하나로 합치지 않습니다: Chipping, Burr, 박리 · Peeling, Whitening, 치수, 설비 신호(Runout · 전류), 유체(유량 · 필터), 생산성(절단 시간 · Blade 수명).

**증상별로 먼저 할 일**

| 증상 | 먼저 가를 것 | 먼저 잴 것 |
|---|---|---|
| EMC Chipping | 재료 Lot · 방향 · 입구/출구 | 최대 Chip, 위치 Map, Blade 날 · Runout, 전류 |
| Cu Burr | 특정 Cu 다리 · Lead에 몰리나 | Burr 높이 · 길이, Cu 형상, Blade 마모 |
| 내부 박리 | Saw 전부터 있었나 | Saw 전 · 후 C-SAM, 단면, 수분 이력 |
| SR Peeling | 막 내부인가 계면인가 | 위치, Cu 노출, 접착 시험, 단면 |
| Whitening | 세정 전후 차이 | 고정 조명 사진, 3D 거칠기, SEM/EDS |
| Kerf 폭 변화 | Blade 수명과 같이 가나 | OD · 두께, Runout, 시계열 |
| Kerf 위치 이동 | 전체인가 개별 경로인가 | Fiducial, Index, Stage 보정 |
| 전류 상승 | 공회전 기준선도 변했나 | RPM · Coolant 기준선, 동력 |

**불량 Map 좌표:** Package 모서리와 Strip 원점 기준 x-y, Blade 입구 · 출구, 좌우 면, 행 · 열, 자르는 순서, Strip 방향. 여기에 Blade 수명 · 재료 Lot · Coolant 상태를 이으면 단순 불량률보다 원인이 잘 보입니다.

관리 한계는 문헌에서 가져오지 않고 도면 · 고객 규격 · 사내 Qualification으로 정합니다. 단계별 점검 목록은 아래 "기술 가이드북에서 더 보기"와 가이드북 부록 B에 있습니다.
== 오해
- 한 응답(예: Chipping)만 최적화하면 된다 => Burr · 치수 · 수명 · 생산성까지 함께 봅니다.
- 유량과 압력 중 하나만 바꿔 보면 된다 => 둘은 다른 변수입니다.
== 정리
- 정의 → 구조 → 측정 → 기준선 → 가설 → DOE → 재현 → 관리.
- 주변 속도 · f_rev로 분석하고, 재료 · Blade Lot은 Block으로 다룬다.
- 불량 Map에 좌표 · Blade 수명 · Lot · Coolant 상태를 잇는다.
== 확인
- DOE에서 재료 Lot을 Block으로 두는 이유는? => Lot 차이가 조건 효과와 섞여 잘못 판단되는 것을 막기 위해서입니다.
- 새 조건의 재현 확인(Confirmation)에서 바꿔 볼 것은? => 새 재료 Lot, Blade 수명 단계(새 · 중간 · 끝), 다른 설비, 다른 근무 조입니다.
- 전류 상승을 보고 먼저 할 일은? => 같은 RPM · Coolant 상태의 공회전 기준선이 함께 변했는지 확인합니다.

@terms
- Saw Street | | Strip에서 Package 사이를 자르는 길 |
- Singulation | | Strip을 낱개 Package로 나누는 일 | Die_singulation
- QFN | Quad Flat No-lead | Leadframe 바닥에 단자가 드러난 납작한 Package | Flat_no-leads_package
- EMC | Epoxy Molding Compound | Chip을 감싸는 Epoxy 수지 + Silica Filler 복합재 | Epoxy
- Diamond Grit | | Blade 테두리에 박힌 Diamond 입자. 하나하나가 작은 날 | Diamond_tool
- Bond | Matrix | Grit를 붙잡는 결합재 (Resin · Metal · 전주 Ni) |
- Hub Blade | | Hub(지지 원판)와 일체인 Blade |
- Self-sharpening | | 무뎌진 날이 깨지거나 Bond가 닳아 새 날이 드러나는 현상 |
- Pull-out | | Grit가 통째로 빠지는 것 |
- RPM | | Spindle 분당 회전수 | Revolutions_per_minute
- Peripheral Speed | | Blade 바깥 둘레의 선속도 v = πDn/60 | Speeds_and_feeds
- Feed | | Strip이 Blade 쪽으로 움직이는 속도 | Speeds_and_feeds
- Feed per Revolution | | Blade 한 바퀴 동안 Strip이 움직인 거리 | Speeds_and_feeds
- Cut Depth | | Blade가 파고드는 깊이 |
- Up-cut | | Blade 회전과 이송이 맞서는 방향의 절삭 (설비 정의 확인) | Milling_(machining)
- Down-cut | | Blade 회전과 이송이 같은 방향의 절삭 (설비 정의 확인) | Milling_(machining)
- Spindle Current | | Spindle 모터 전류. 절삭 부하의 간접 지표 |
- Coolant | | 절삭 중 뿌리는 물. 열 · 부스러기를 빼냄 | Cutting_fluid
- Flow Rate | | 단위 시간에 흐르는 물의 부피 | Volumetric_flow_rate
- Nozzle | | 물을 분사하는 끝 | Nozzle
- Micro-jet | | 가늘고 센 분사. 업계 공통 정의 없음 |
- Filter | | 순환수의 부스러기를 거르는 장치 | Filtration
- Heat Balance | | 냉각수가 가져간 열량 = ρ·Q·c_p·ΔT |
- Silica Filler | | EMC 안의 실리카 입자 | Silicon_dioxide
- Tg | Glass Transition Temperature | 수지가 단단한 상태에서 무른 상태로 바뀌는 온도 | Glass_transition
- Cu Burr | | 절단 경계에서 Cu가 밀려 튀어나온 것 | Burr_(edge)
- Glass Epoxy | | 유리섬유 + Epoxy 기판 재료 (FR-4 등) | FR-4
- Solder Resist | Solder Mask | 기판 위 절연 보호막 | Solder_mask
- Chipping | | Saw 가장자리가 부서져 떨어진 것 |
- Smear | | 금속이 절단면이나 옆 표면에 얇게 번진 것 |
- Competing Hypotheses | | 한 현상을 설명하는 여러 원인 가설을 함께 두고 갈라 보는 방법 | Analysis_of_competing_hypotheses
- Delamination | | 층과 층 사이가 떨어진 것 | Delamination
- SR Peeling | | Solder Resist가 찢어지거나 떨어진 것 |
- Fracture Path | | 균열이 지나간 경로 (어느 재료 · 계면인지) |
- Kerf Position | | Saw Street 기준선과 절단 중심의 차이 |
- MSA | Measurement System Analysis | 측정 시스템의 반복성 · 재현성 평가 | Measurement_system_analysis
- Cpk | | 규격 대비 공정 능력 지수 | Process_capability_index
- Specific Cutting Energy | SCE | 1 mm³ 떼는 데 든 순 절삭 에너지 |
- Heat Partition | | 생긴 열이 제품 · Blade · 물 · 부스러기로 나뉘는 비율 |
- Peclet Number | | 이동에 의한 열 수송과 확산의 비 Pe = UL/α | Péclet_number
- Thermal Diffusivity | | 열이 퍼지는 빠르기 α = k/(ρc_p) | Thermal_diffusivity
- IR Camera | | 적외선으로 온도 분포를 보는 카메라 | Thermography
- DOE | Design of Experiments | 여러 인자를 계획적으로 바꿔 효과를 가르는 실험 설계 | Design_of_experiments
- Blocking | | 통제할 수 없는 차이(Lot 등)를 묶어 효과에서 떼어 내는 실험 설계 | Blocking_(statistics)
- Response | | 실험에서 재는 결과값 |
- Control Plan | | 관리 항목 · 방법 · 이상 시 조치를 정리한 문서 |
- Reaction Plan | | 이상이 생겼을 때 할 조치 |
- Baseline | | 비교의 기준이 되는 정상 상태 값 |
- Defect Map | | 불량 위치를 좌표로 그린 지도 |
