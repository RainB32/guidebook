@course
code: SBA
name: Solder Ball Attach
ko: 솔더 볼 부착
one: BGA Package 바닥에 Solder Ball 단자를 붙여, 보드와 이어질 다리를 만드는 공정
gb: sba

@intro
SBA는 Package가 고객 보드에 실장될 때 쓰일 **외부 단자**를 만드는 공정입니다. Substrate 바닥의 Pad 위에 Flux를 묻히고, 지름이 맞춰진 Solder Ball을 하나씩 올린 뒤, Reflow로 녹여 Pad와 금속 접합을 만듭니다.

겉으로는 "볼을 올려 녹이는 일"이지만, 품질은 여러 층이 이어져 정해집니다. Pad와 표면 처리, Ball과 Flux의 상태가 출발점이고, 설비가 얼마나 정확히 올렸는지, Reflow에서 실제 제품이 어떤 온도를 겪었는지가 그 위에 쌓입니다. 이 과정을 거쳐 젖음과 IMC가 생기고, 그 결과가 Ball 높이·위치·강도·신뢰성으로 나타납니다.

이 과정은 그 순서를 따라갑니다. 재료와 구조를 먼저 보고, 설비와 변수, Reflow와 접합 원리, 불량과 검사, 마지막으로 신뢰성과 공정 개발 순서로 읽습니다.

@flow
- Loading · 정렬 | equip | Strip을 올리고 Fiducial로 Ball Map 좌표를 맞춘다
- Flux 도포 | equip | Pin 전사 · Ball Dipping · 인쇄로 Pad에 Flux를 놓는다
- Ball 공급 · 안착 | equip | Mask나 Vacuum Head로 Ball을 Pad 위에 하나씩 올린다
- 안착 검사 | pre | Missing · Extra · 위치 어긋남을 Reflow 전에 거른다
- Reflow | reflow | 녹여서 Pad를 적시고 IMC로 금속 접합을 만든다
- 세정 | flux | Flux 잔사를 지운다 (Flux 종류에 따라)
- 최종 검사 | insp | 높이 · Coplanarity · Void · Shear로 결과를 확인한다

@chain
- Package 구조 · Pad Finish · Ball · Flux
- Flux 전달 · Ball 공급 · 안착
- 실제 Reflow 열 이력 · 분위기
- 젖음 · Pad 용해 · 접합 형상 · IMC
- 품질 특성 · 불량 · 신뢰성

@unit intro
part: 큰 그림
t: SBA 한눈에 보기
en: What SBA does
src: 1.1 1.2 1.3 1.4
gb: atlas
terms: SBA, BGA, Strip, Board Assembly, CTQ
== 질문
- SBA는 Package 공정에서 어디에 있고, 무엇을 만드는가?
- Wire Bond · Flip Chip, SMT와는 무엇이 다른가?
- SBA 품질은 어떤 순서로 정해지는가?
== 본문
SBA가 만드는 것은 Package와 보드를 잇는 **바깥쪽 다리**입니다. Die와 Substrate를 잇는 안쪽 연결(Wire Bond, Flip Chip Bump)과는 위치도 역할도 다릅니다. 또 완성된 BGA를 고객이 자기 보드에 올리는 SMT(Board Assembly)와도 구분해야 합니다. SBA의 Pad는 **Package 쪽**, SMT의 Land는 **보드 쪽**입니다.

공정은 크게 "놓기"와 "붙이기" 두 덩어리입니다.

| 덩어리 | 하는 일 | 주로 생기는 문제 |
|---|---|---|
| 놓기 (Reflow 전) | 정렬 → Flux 도포 → Ball 공급·안착 → 안착 검사 | Missing · Extra · Shift · Dent |
| 붙이기 (Reflow 후) | Reflow → 세정 → 최종 검사 | Non-wetting · 높이 · Bridge · Void · 잔사 |

Flux를 놓는 방법과 Ball을 놓는 방법은 **서로 다른 기술 축**입니다. Pin 전사는 Flux를 Pad에 찍는 방식이고, Vacuum Head는 Ball을 집어 옮기는 방식입니다. "Dipping"이라는 말도 Flux가 Pad에 가는지 Ball에 묻는지에 따라 뜻이 달라집니다.

품질은 한 장비의 설정값 하나로 정해지지 않고, 아래 사슬을 따라 쌓입니다. 불량을 볼 때도 이 사슬의 어느 고리에서 시작됐는지를 먼저 묻는 것이 출발점입니다.

> 구조 · 재료 → 놓기(Flux · Ball) → 실제 열 이력 → 젖음 · IMC → 품질 · 신뢰성
== 오해
- Package 쪽 Pad도 보드 쪽처럼 NSMD가 기본이다 => 여러 제조사 자료는 Package 쪽 SMD, 보드 쪽 NSMD 조합을 보여 줍니다. 다만 절대 규칙이 아니라 제품마다 정합니다.
- Oven Zone 설정 온도가 곧 제품 온도다 => 제품의 실제 온도는 Profiler로 재야 압니다. 설정값은 히터 제어값입니다.
- Non-wetting과 De-wetting은 같은 불량이다 => Non-wetting은 처음부터 안 젖은 것, De-wetting은 젖었다가 물러난 것입니다. 원인 후보가 다릅니다.
== 정리
- SBA는 Package 쪽 외부 단자를 만든다. 안쪽 연결(WB · FC)과 보드 실장(SMT)과는 다른 공정이다.
- 공정은 놓기(Flux · Ball 안착)와 붙이기(Reflow · 세정 · 검사)로 나뉜다.
- 품질은 재료 → 놓기 → 열 이력 → 접합 반응 → 결과의 사슬로 쌓인다.
== 확인
- Flux 도포 방식과 Ball 안착 방식을 나눠 보는 이유는? => 서로 다른 기술 축이라 변수와 고장 원인이 다르기 때문입니다. 예를 들어 Pin 전사는 Flux를 Pad로, Vacuum Head는 Ball을 옮깁니다.
- SBA의 Pad와 SMT의 Land는 각각 어디에 있나? => SBA Pad는 Package Substrate 바닥, SMT Land는 고객 보드(PCB) 위에 있습니다.
- Reflow 뒤 Ball 높이가 낮게 나왔다. 사슬에서 먼저 의심할 고리는? => 한 고리로 단정하지 않습니다. Ball 체적(재료), 안착 상태(놓기), 실제 열 이력, 젖음 면적(접합)을 차례로 나눠 봅니다.

@unit pkg
part: 재료와 구조
t: Substrate · Ball Map · Pad
en: Substrate, ball map and pad geometry
src: 2.1 2.2 2.3
gb: material
figs: SMD · NSMD Pad 단면
terms: Ball Map, Ball Pitch, Coplanarity, Stand-off, SMD, NSMD, Warpage
== 질문
- Ball Map에는 어떤 정보가 들어 있는가?
- SMD와 NSMD는 어떻게 다르고, 왜 중요한가?
- Strip 상태에서 작업하면 무엇을 더 봐야 하는가?
== 본문
**Ball Map**은 Package 바닥 단자의 지도입니다. 좌표, 배열, Pitch, Ball 개수, 설계상 비워 둔 자리(Depopulation), 방향이 들어 있습니다. 검사에서 "Ball이 없다"고 나와도 원래 비운 자리인지부터 지도로 확인합니다.

| 용어 | 뜻 | 왜 보나 |
|---|---|---|
| Ball Pitch | 이웃 Ball 중심 간 거리 | Bridge 여유, 좌표 |
| Ball Diameter | Ball 지름 | Solder 체적, 최종 형상 |
| Ball Height | 기준면에서 Ball 꼭대기까지 | 단자 형상 CTQ |
| Coplanarity | 기준면에 대한 Ball 높이 편차 | 보드 실장 때 닿는지 |

Pad는 두 모양이 있습니다.

- **SMD** (Solder Mask Defined): Solder Resist가 Cu Pad 가장자리를 덮고, 열린 구멍이 젖는 면적을 정합니다.
- **NSMD** (Non-Solder Mask Defined): Cu Pad가 구멍보다 작아, Cu 자체 모양이 젖는 면적을 정합니다.

둘은 젖는 면적과 Ball 형상, 가장자리 응력이 달라집니다. Solder Resist 구멍의 위치 공차가 크면 의도와 달리 일부만 SMD가 되는 경우도 있어, 실제 단면을 확인합니다.

Strip 단위로 작업하면 **위치에 따라 휨(Warpage)과 높이가 다릅니다.** Strip 가장자리와 가운데, 길이·폭 방향, 받침 조건에 따라 Pad와 Tool 사이 간격이 바뀝니다. 그래서 Strip 평균값보다 Unit · Ball 위치까지 담은 지도(Map)로 봅니다.
== 오해
- Ball이 없다고 나오면 Missing 불량이다 => 설계상 비운 자리일 수 있습니다. Ball Map의 Depopulation부터 대조합니다.
- Strip Warpage는 평균 하나로 관리하면 된다 => 위치마다 달라서, Unit · Ball 위치를 담은 Map이 필요합니다.
== 정리
- Ball Map은 단자 지도이며 불량 판정의 기준이 된다.
- SMD는 Solder Resist 구멍이, NSMD는 Cu Pad가 젖는 면적을 정한다.
- Strip 작업에서는 위치별 Warpage · 높이 차이를 Map으로 본다.
== 확인
- SMD에서 젖는 면적을 정하는 것은? => Solder Resist의 열린 구멍(Opening)입니다.
- Coplanarity가 크면 고객 공정에서 어떤 위험이 있나? => 보드 실장 때 일부 Ball이 Land에 닿지 않아 Open이나 HiP 같은 접합 불량으로 이어질 수 있습니다.
- Strip 가장자리 Unit에서만 Missing이 몰린다. 먼저 볼 자료는? => 위치별 Warpage Map과 그 위치의 Pad-Tool 간격입니다.

@unit finish
part: 재료와 구조
t: Pad 표면 처리 (Surface Finish)
en: Surface finish: OSP, ENIG, ENEPIG
src: 2.4
gb: material
terms: Surface Finish, OSP, ENIG, ENEPIG, IMC
== 질문
- 표면 처리는 왜 하는가?
- OSP · ENIG · ENEPIG는 무엇이 다른가?
- 어떤 Finish가 가장 좋은가?
== 본문
Cu Pad는 공기 중에서 금방 산화되어 Solder가 잘 젖지 않습니다. 표면 처리(Surface Finish)는 Reflow 때까지 **Cu를 보호하고, Reflow 때는 비켜 주거나 녹아 들어가** Solder가 Pad와 반응하게 만드는 층입니다. 그래서 Finish 종류가 곧 **어떤 IMC가 생기는지**를 정합니다.

| Finish | 구조 | Reflow 때 일어나는 일 | 볼 것 |
|---|---|---|---|
| OSP | Cu 위 얇은 유기막 | 막이 걷히고 Cu-Sn 반응 | 보관 기간 · 열 노출로 막이 상하는지 |
| ENIG | Ni(P) 위 얇은 Au | Au가 녹아 들어가고 Ni-Sn 반응 | Ni(P) 두께 · P 함량 · P-rich 층 |
| ENEPIG | Ni(P) / Pd / Au | Au · Pd가 녹고 Ni-Sn 반응 | 층 두께, Pd 영향 |
| 전해 Ni/Au | 전기 도금 Ni/Au | ENIG와 비슷하나 만드는 법이 다름 | 두께 산포 |
| Solder-on-Pad | Pad 위 미리 Solder | 선행 Solder와 Ball이 합쳐짐 | 선행 Solder 합금 · 양 |

"어느 Finish가 가장 좋다"는 순위는 없습니다. 같은 Finish도 Drop 시험과 온도 사이클 시험에서 결과가 엇갈린 사례가 있습니다. 시험 방식, Package 구조, 합금, Pad 모양, Reflow · Aging 조건이 바뀌면 순위도 바뀝니다.
== 오해
- Finish에는 정해진 우열 순위가 있다 => 시험 모드와 조건에 따라 바뀝니다. 우리 제품 조건에서 비교해야 합니다.
- Pd가 있으면 Ni-Sn IMC가 생기지 않는다 => ENEPIG도 조건에 따라 Ni-Sn 계열 반응층이 생깁니다.
== 정리
- Finish는 Cu를 지키다가 Reflow 때 비켜 주는 층이며, 생기는 IMC를 정한다.
- OSP는 Cu-Sn, ENIG · ENEPIG는 Ni-Sn 계열 반응이 중심이다.
- Finish 순위는 시험 조건마다 달라, 제품 조건에서 비교한다.
== 확인
- OSP Pad에서 Reflow 뒤 주로 생기는 IMC는? => Cu₆Sn₅입니다. 열을 더 받으면 Cu 쪽에 Cu₃Sn이 더해질 수 있습니다.
- ENIG에서 Au 층의 역할은? => 아래 Ni(P)가 산화되지 않게 지키는 것입니다. Reflow 때 Solder에 녹아 들어갑니다.
- OSP 자재의 보관 이력을 확인하는 이유는? => 유기막이 열 · 시간에 상하면 Cu가 드러나 산화되어 젖음이 나빠질 수 있기 때문입니다.

@unit ball
part: 재료와 구조
t: Solder Ball
en: Solder ball: alloy, size, surface
src: 2.5 2.6 2.7
gb: material
figs: Reflow 전 · 후 Ball 형상
terms: SAC305, β-Sn, Ag₃Sn, Sphericity, CoA
== 질문
- SAC105 · SAC305 · SAC405는 무엇을 뜻하는가?
- Ball 지름이 조금 다르면 체적은 얼마나 다른가?
- Ball 표면 상태는 왜 중요한가?
== 본문
SAC는 Sn-Ag-Cu 합금이고, 숫자는 Ag와 Cu의 무게 비율입니다. SAC305 = Sn 나머지 + Ag 3.0 % + Cu 0.5 %. 굳은 조직은 β-Sn 바탕에 Ag₃Sn · Cu₆Sn₅ 입자가 흩어진 모양이고, 이 조직이 강도와 변형 거동을 정합니다. 다만 Drop(빠른 충격)과 온도 사이클(느린 반복 변형)은 깨지는 방식이 달라, 합금도 한 줄로 순위를 매길 수 없습니다.

**지름보다 체적이 중요합니다.** 구의 체적은 지름의 세제곱에 비례해서, 지름이 1 % 크면 체적은 약 3 % 큽니다. 체적은 Reflow 뒤 높이 · 형상 · Bridge 여유로 바로 이어집니다. 그래서 평균 지름만이 아니라 분포, 최소 · 최대, 구형도(Sphericity) 정의까지 함께 봅니다. [계산식에서 직접 해 보기](#/sba/calc)

Ball 표면은 시간 · 온도 · 습도에 따라 산화막이 자랍니다. 산화막은 녹은 Solder가 Pad에 닿는 것을 막아 젖음을 방해합니다. 다만 색이 변했다고 산화막 종류나 두께를 알 수는 없습니다. 보관 기간도 공급사마다 표현이 달라, 그 제품의 공급사 문서를 따릅니다.

| 입고 · 보관 때 볼 것 |
|---|
| 합금 표기와 CoA (불순물 결과) |
| 지름 · 공차, 구형도 정의 |
| Lot, 제조 · 포장일, 개봉 이력 |
| 밀봉 상태, 권장 온습도 |
| 변색 · 오염 · Ball끼리 붙음 |
== 오해
- 지름이 1 % 다르면 체적도 1 % 다르다 => 약 3 % 다릅니다. 체적은 지름의 세제곱에 비례합니다.
- 변색만 보면 산화 정도를 안다 => 색으로는 산화막 종류 · 두께를 확정할 수 없습니다. 실제 조건에서 젖음성을 확인합니다.
- 합금 표기만 같으면 같은 Ball이다 => 불순물 · 미량 원소 · 공차는 표기만으로 보증되지 않아 CoA를 봅니다.
== 정리
- SAC 숫자는 Ag · Cu 비율이며, 조직(β-Sn + Ag₃Sn · Cu₆Sn₅)이 기계적 응답을 정한다.
- 체적 ∝ 지름³ 이므로 지름 편차는 약 3배 체적 편차가 된다.
- 표면 산화는 젖음을 방해하고, 보관 기준은 공급사 문서를 따른다.
== 확인
- SAC405는 Ag가 몇 %인가? => 4.0 %입니다 (Cu 0.5 %, 나머지 Sn).
- 지름 300 µm Ball이 3 µm 크면 체적은 대략 몇 % 큰가? => 지름 1 % 차이이므로 약 3 % 큽니다.
- Drop과 온도 사이클에서 합금 순위가 다를 수 있는 이유는? => 하중 속도와 파괴 방식이 달라서입니다. 빠른 충격은 계면 취성, 느린 반복은 Solder 피로가 주로 문제 됩니다.

@unit flux
part: 재료와 구조
t: Flux
en: Flux chemistry and residue
src: 2.8
gb: material
terms: Flux, Tack, No-clean, Water-soluble, Activator, ROSE, SIR
== 질문
- Flux는 SBA에서 어떤 두 가지 일을 하는가?
- No-clean과 Water-soluble은 무엇을 기준으로 나눈 이름인가?
- Flux 잔사는 왜 따로 관리하는가?
== 본문
Flux는 SBA에서 **두 때에 다른 일**을 합니다.

1. Reflow 전: 끈적임(Tack)으로 Ball을 Pad 위에 붙잡아 둡니다. 옮기는 동안 Ball이 구르거나 떨어지지 않게 합니다.
2. Reflow 중: 활성제(Activator)가 산화막을 걷어 내고, 다시 산화되지 않게 덮어 녹은 Solder가 Pad를 적시게 돕습니다.

그리고 Reflow 뒤에는 **잔사(Residue)**를 남깁니다. 그래서 Flux는 접합을 돕는 재료이면서, 세정 · 이온 오염 · 절연 저하로 이어질 수 있는 관리 대상입니다.

| 구성 | 하는 일 | 관련 문제 |
|---|---|---|
| Activator (유기산 등) | 산화막 제거 | 잔사 화학, 부식 |
| Resin / Rosin | 표면 보호, 잔사 형성 | 잔사량, 세정성 |
| Solvent | 점도 · 도포 · 휘발 | 사용 가능 시간, 예열 거동 |
| Rheology 조절제 | 흐름 성질 | 퍼짐 · 번짐, 전사 균일성 |
| Halide · 이온 성분 | 활성 강화 | 부식 · 전기화학 위험 |

이름에도 기준이 섞여 있습니다. No-clean · Water-soluble은 **잔사를 어떻게 처리하느냐**, Tacky는 **물성과 형태**를 뜻합니다. 규격(IPC J-STD-004)의 화학 · 활성도 분류와 일대일로 맞지 않습니다.
== 오해
- No-clean Flux는 이온 잔류물이 없다 => "닦지 않아도 되게 설계했다"는 뜻일 뿐, 이온 잔류물이 없다는 보증은 아닙니다.
- Water-soluble이면 잔사가 다 지워진다 => 세정 조건이 맞아야 지워집니다. 세정 뒤 확인이 필요합니다.
- Flux는 많을수록 안전하다 => 많으면 번짐 · 잔사 · Void 위험이 커질 수 있습니다. 양과 Tack을 함께 봅니다.
== 정리
- Flux는 Reflow 전에는 Ball을 붙잡고(Tack), Reflow 중에는 산화막을 걷어 젖음을 돕는다.
- No-clean · Water-soluble은 잔사 처리 방식에 따른 이름이다.
- 잔사는 ROSE · IC · SIR 같은 서로 다른 시험으로 따로 확인한다.
== 확인
- Reflow 전에 Ball이 Pad에서 굴러 떨어진다. Flux에서 볼 항목은? => 전사량, Tack과 Tack 유지 시간(사용 가능 시간), 도포 위치입니다.
- No-clean을 쓰는데 SIR이 낮다. 가능한 설명은? => 잔사 속 이온 성분이 남아 고습 · 전압 조건에서 절연을 떨어뜨렸을 수 있습니다. 양 · 열 이력 · 세정 여부를 확인합니다.
- Activator가 하는 일은? => 금속 표면의 산화막과 반응해 걷어 내는 것입니다.

@unit equip
part: 설비와 변수
t: 설비: Flux 도포와 Ball 안착
en: Equipment: flux application and ball placement
src: 3.1 3.2 3.3 3.4 3.5
gb: equipment
figs: Vacuum Head Ball Mount
terms: Fiducial, Pin Transfer, Ball Dipping, Stencil, Mask, Vacuum Head, Pre-reflow Inspection
== 질문
- Flux는 어떤 방법들로 Pad에 놓는가?
- Ball은 어떤 방법들로 Pad 위에 올리는가?
- Reflow 전 검사는 왜 따로 두는가?
== 본문
**정렬.** Strip을 올리면 제품 ID와 Fiducial을 읽어 Ball Map 좌표를 설비 좌표에 맞춥니다. 정렬 오차는 평균 하나가 아니라 X/Y 치우침, 회전, 배율(Scale) 오차, 반복 정밀도, Device별 잔차로 나눠 봅니다.

**Flux 도포.** 네 가지 방식이 있고, Flux가 가는 곳이 다릅니다.

| 방식 | Flux가 가는 곳 | 주요 변수 | 볼 위험 |
|---|---|---|---|
| Pin 전사 | Pad | Pin 모양 · 담금 깊이 · 누르는 힘 · 청결 | Pin마다 전사량 차이 |
| Ball Dipping | Ball 표면 | 담금 깊이 · 시간 · Head 상태 | Ball마다 묻는 양 차이 |
| Stencil · Screen | Pad | 구멍 · 두께 · Squeegee · 점도 | 번짐 · 양 변화 |
| Dispensing | Pad | Nozzle · 압력 · 시간 | 막힘 · 반복성 |

**Ball 공급 · 안착.** "공급"은 저장통에서 Ball을 꺼내 하나씩 나누는 일, "안착"은 그 Ball을 정렬해 Pad 위에 놓아 주는 일입니다. 한 설비 안에 있어도 고장 원인은 따로 나눠 봅니다.

| 방식 | 원리 | 볼 위험 |
|---|---|---|
| Mask(Template) 채우기 | Mask 구멍에 Ball을 흘려 채움 | 덜 채움, 남은 Ball, Mask 마모 · 오염 |
| Vacuum Head | 흡착 구멍으로 Ball을 집어 옮긴 뒤 놓음 | 흡착 채널 막힘, 구멍별 집기 차이 |
| 정전 Chuck · Pocket | 정전기로 Ball을 붙잡았다 떨어뜨림 | 대전 · 접지 상태 |

**안착 검사.** Reflow에 들어가기 전에 Missing · Extra · Double · 위치 어긋남 · Mask 남은 Ball을 거릅니다. Reflow 뒤에 생긴 위치 이동과 원인이 달라서, **어느 시점에 처음 보였는지**를 꼭 기록합니다.
== 오해
- Ball Dipping은 Pad에 Flux를 찍는 방식이다 => Ball을 Flux에 담가 Ball 표면에 묻히는 방식입니다. Pad에 찍는 것은 Pin 전사입니다.
- 특허에 나온 구조는 양산 성능이 검증된 것이다 => 특허는 구현 가능한 구조를 보여 줄 뿐, 같은 조건의 양산 비교로 검증됐다는 뜻은 아닙니다.
== 정리
- 정렬 오차는 치우침 · 회전 · 배율 · 반복성 · 잔차로 나눠 본다.
- Flux 도포 방식은 Flux가 Pad로 가는지 Ball로 가는지가 다르다.
- 안착 검사는 Reflow 전 불량을 막고, 불량이 처음 보인 시점을 알려 준다.
== 확인
- 같은 Head 좌표에서만 Missing이 반복된다. 먼저 볼 곳은? => 그 자리의 흡착 구멍 · 채널(막힘, 잔여물, 진공 누설)입니다.
- Mask 채우기 방식에서 Extra Ball이 생기는 경로 하나는? => Mask 위에 남은 Ball을 다 치우지 못하고 놓는 경우입니다.
- Flux Dot 지름만으로 전사량을 대신하려면 먼저 확인할 것은? => Dot 높이 · 모양이 일정한지입니다. 모양이 바뀌면 지름이 같아도 양이 다릅니다.

@unit param
part: 설비와 변수
t: 공정 변수와 상호작용
en: Process parameters and interactions
src: 4.1 4.2 4.3 4.4 4.5 4.6
gb: equipment
figs: Smile · Cry 단면
terms: Recipe, Warpage, Shadow Moiré, Z-height, Mask Gap, Interaction
== 질문
- 설비 화면의 설정값과 실제 물리량은 왜 다른가?
- Warpage는 안착에 어떻게 끼어드는가?
- 변수끼리 얽히는 대표 조합은?
== 본문
설비 화면의 값은 **명령**이고, 실제 공정이 겪은 것은 **결과**입니다. Vacuum 설정값만 남기면 Head 끝의 누설이나 오염, 채널별 압력은 알 수 없습니다. Flux 장치의 설정값이 같아도 Pad마다 실제 양이 같다는 보장은 없습니다. 그래서 변수마다 "설정 → 측정할 중간 상태 → 결과"를 나눠 기록합니다.

| 묶음 | 설정 | 재야 할 중간 상태 | 결과 |
|---|---|---|---|
| Substrate | Warpage · Pad 위치 | 국부 높이, Pad-Tool 간격 | Missing · Shift · 높이 |
| Flux | 전사량 · 점도 · Tack | Pad 덮임 · Ball 유지 | Shift · Non-wetting · 잔사 |
| 안착 | 힘 · Z 높이 · 속도 · Vacuum · Mask Gap | 실제 힘 · 변위 · 채널 압력 | Missing · Extra · Dent |
| Ball | 지름 분포 · 구형도 · 산화 | 실제 체적, Mask 맞물림 | 형상 산포, 공급 · 젖음 |

**Warpage**는 Die Attach · Molding 같은 앞 공정과 재료의 열팽창 차이에서 생기고, Strip 위치마다 다릅니다. 상온 휨과 Reflow 온도에서의 휨도 다릅니다. 고온 휨은 Shadow Moiré 같은 방법으로 재며, 설비에 눌려 고정된 상태의 평탄도와 자유 상태의 휨은 따로 봅니다.

변수는 혼자 움직이지 않습니다. 원인을 찾거나 DOE를 짤 때 아래 조합을 가설로 씁니다.

| 조합 | 가운데에서 일어나는 일 | 보이는 결과 |
|---|---|---|
| Flux 양 × Tack | 덮는 면적 · Ball 붙잡는 힘 | 유지 · Shift · Shear |
| Ball 지름 × Mask 구멍 | 통과 · 걸림 여유 | Missing · Extra · Jam |
| Warpage × 안착 간격 | 위치별 실제 Z 간격 | 높이 · Shift · 유지 |
| 안착 힘 × Ball 변형 | 접촉 하중 · Flux 밀려남 | Dent · 높이 · 번짐 |
| Peak × TAL | 녹아 있는 시간 · 반응량 | 젖음 · 형상 · IMC |
| O₂ × Flux 활성 | 산화 억제와 산화막 제거 | 젖음 · 잔사 |
== 오해
- 설정값을 저장하면 공정 조건을 다 남긴 것이다 => 설정값은 명령일 뿐입니다. 실제 힘 · 압력 · 양 같은 중간 상태를 함께 남겨야 원인을 찾을 수 있습니다.
- 상온에서 평평하면 Reflow 중에도 평평하다 => 온도에 따라 휨 모양과 크기가 바뀝니다.
== 정리
- 변수는 설정 → 중간 상태 → 결과로 나눠 기록한다.
- Warpage는 위치 · 온도마다 다르고, 안착 간격과 얽힌다.
- 대표 상호작용(Flux × Tack, 지름 × 구멍, 휨 × 간격 …)은 DOE 가설이 된다.
== 확인
- Z 높이를 너무 낮추면 생길 수 있는 위험은? => Flux가 밀려 번지거나 Ball이 눌려 Dent가 생길 수 있습니다. 실제 힘 · 변위로 확인해야 하는 추정입니다.
- Mask 구멍 마모가 진행될 때 같이 봐야 할 Ball 특성은? => Ball 지름 분포입니다. 큰 Ball은 걸리고, 작은 Ball은 두 개 들어갈 여유가 생길 수 있습니다.
- Strip 가운데와 끝의 Ball 높이가 다르다. 먼저 겹쳐 볼 두 자료는? => Ball 높이 Map과 같은 좌표의 Warpage Map입니다.

@unit reflow
part: 원리
t: Reflow와 열 이력
en: Reflow and thermal history
src: 5.1 5.2 5.3 5.4 5.5
gb: atlas
figs: Reflow Profile 구간
terms: Reflow, Profile, TAL, Peak Temperature, Liquidus, Soak, Thermocouple, N₂ Reflow
== 질문
- Profile의 각 구간은 무엇을 하는가?
- 왜 제품 위에 열전대를 붙여 재는가?
- N₂ 분위기는 무엇을 돕는가?
== 본문
Reflow는 Flux를 깨우고, Solder를 녹여 Pad를 적시고, 다시 굳히는 열 공정입니다. 중요한 것은 **Oven이 몇 도였는가가 아니라 제품이 몇 도를 겪었는가**입니다. 같은 Oven이라도 Strip 두께, Cu 분포, 놓인 위치, 받침 상태에 따라 제품 온도가 달라집니다.

| 구간 | 하는 일 | 대표 지표 |
|---|---|---|
| Preheat | 천천히 올려 열 충격 · 위치별 차이를 줄임 | Ramp-up 속도 |
| Soak | 온도를 고르게 하고 Flux를 활성화 | 정한 온도 범위의 체류 시간 |
| Reflow | Liquidus를 넘겨 녹이고 젖게 함 | Peak, TAL (Liquidus 위 시간) |
| Cooling | 굳히며 조직을 정함 | 냉각 속도 |

SAC305는 약 217~219 °C에서 녹는다고 공급사 자료에 나옵니다. TAL은 이 온도를 넘는 시간입니다. TAL과 Peak가 부족하면 젖음이 덜 되고, 너무 길거나 높으면 IMC가 두꺼워지고 Package가 열 부담을 받습니다. Peak와 TAL만이 아니라 Soak 구간도 젖음에 관여한 사례가 있습니다.

**제품 온도 재기.** 열전대(Thermocouple)는 Ball/Pad 접합부나 그 가장 가까운 자리에 붙입니다. 처음에는 Strip 좌 · 중 · 우, 앞 · 가운데 · 뒤, Ball Array의 가운데 · 가장자리, Cu가 많은 곳 · 적은 곳을 재서 **가장 불리한 자리**를 찾고, 그 자리를 정기 측정에 씁니다.

**N₂ 분위기.** 산소를 줄이면 Solder와 Pad가 덜 산화되어 Flux 부담이 줄고 젖음을 돕습니다. 다만 목표 O₂ 농도는 합금 · Flux · Finish · 설비 누설에 따라 달라 공통 규격이 없습니다.

Package는 고객 보드 실장과 Rework에서 Reflow를 몇 번 더 겪습니다. 반복 Reflow로 Shear · IMC · 조직이 바뀌는 방식은 합금과 Finish마다 다릅니다.
== 오해
- Zone 설정 온도 = 제품 온도 => 제품 위 열전대로 잰 값이 기준입니다.
- 논문에 나온 Profile을 그대로 쓰면 된다 => 특정 시료 · 설비의 기록일 뿐 양산 권장값이 아닙니다.
- O₂ 100 ppm 이하가 업계 공통 규격이다 => 사례에 쓰인 조건일 뿐입니다. Flux · Finish 조합으로 검증합니다.
== 정리
- Profile = Preheat · Soak · Reflow(Peak · TAL) · Cooling, 기준은 제품 실측 온도다.
- 열전대는 접합부 가까이, 처음엔 여러 자리를 재서 가장 불리한 자리를 찾는다.
- N₂는 산화 부담을 줄이지만 목표 O₂는 조합마다 검증한다.
== 확인
- TAL이란? => 제품 온도가 합금의 Liquidus를 넘어 있는 시간입니다.
- Strip 가운데 Unit만 젖음 불량이 난다. Profile에서 볼 것은? => 그 자리의 실측 Peak · TAL입니다. 가운데가 가장 늦게 데워지는 자리인지 확인합니다.
- Cooling 속도는 무엇에 영향을 주나? => 굳는 과정의 조직(β-Sn 결정, 석출물)과 그에 따른 기계적 특성에 영향을 줍니다.

@unit joint
part: 원리
t: 젖음과 IMC
en: Wetting and intermetallics
src: 6.1 6.2 6.3 6.4 6.5 6.6
gb: atlas
figs: IMC 층 구조 (Cu Pad)
terms: Wetting, Contact Angle, IMC, Cu₆Sn₅, Cu₃Sn, Ni₃Sn₄, P-rich Layer, Kirkendall Void, Spalling, Ball Collapse
== 질문
- 녹은 Solder가 Pad를 "적신다"는 것은 무엇이 일어나는 것인가?
- Finish마다 어떤 IMC가 생기는가?
- IMC는 얇을수록, 두꺼울수록 좋은가?
== 본문
**젖음은 반응입니다.** 산화막과 오염이 걷히고 녹은 Solder가 금속에 닿으면, 퍼지면서(Spreading) Pad 금속이 조금 녹아 들어가고(Dissolution), 원소가 섞이며 경계에 IMC(금속간 화합물)가 자랍니다. 물방울이 유리에 퍼지는 것과 달리, 퍼지는 동안 바닥 자체가 바뀝니다.

젖음 정도는 접촉각(θ)으로 나타냅니다. θ가 작을수록 잘 퍼진 것입니다. Young 식은 표면 에너지의 균형을 보여 주지만, IMC가 생기며 계면이 바뀌는 Soldering에서는 **같은 조건끼리 비교하는 지표**로만 씁니다. [계산식](#/sba/calc)

| Finish | 처음 생기는 층 | 열을 더 받으면 |
|---|---|---|
| Cu · OSP | Cu₆Sn₅ (가리비 모양 Scallop) | Cu 쪽에 Cu₃Sn이 더해짐 |
| ENIG · ENEPIG | (Cu,Ni)₆Sn₅ | (Ni,Cu)₃Sn₄, Ni(P) 쪽에 P-rich 층 |
| Au가 많을 때 | Au가 Solder에 녹음 | AuSn₄ 같은 상이 취성 경로가 될 수 있음 |

**IMC는 있어야 하지만, 지나치면 약점이 됩니다.** IMC는 금속 접합이 생겼다는 증거입니다. 그러나 두껍게 자라면 단단하고 잘 깨지는 층이 넓어져, 충격에 약해질 수 있습니다. 같은 평균 두께라도 연속성, 울퉁불퉁함, 작은 기공이 다르면 계면 상태가 다릅니다.

고상 확산이 지배하는 조건에서는 IMC 두께를 x² − x₀² = Kt 꼴로 근사하기도 합니다. 시간의 제곱근에 비례해 느리게 자란다는 뜻입니다. K는 온도 · 재료 · 계면마다 달라 문헌끼리 바로 비교하지 않습니다.

**계면이 상하는 방식**은 여러 가지이고 서로 다른 현상입니다. Kirkendall Void(원소 확산 속도 차이로 생긴 빈자리), IMC Spalling(IMC가 떨어져 나감), Au 취화, P-rich 층 관련 취성 파괴. 파단면이 어디에서 갈렸는지(Bulk Solder · IMC · Ni(P) · Cu Pad)와 양쪽 파단면의 원소를 보고 구분합니다.
== 오해
- IMC는 얇을수록 좋다 => IMC가 있어야 금속 접합입니다. 문제는 지나치게 두껍거나 고르지 않은 것입니다.
- 단면 SEM에 Cu₃Sn이 안 보이면 없다 => Reflow 직후 Cu₃Sn은 매우 얇아 보통 SEM으로 안 보일 수 있습니다.
- Cu₃Sn이 보이면 Kirkendall Void가 반드시 생긴다 => 그렇게 단정하지 않습니다. 불순물 · 도금 구조 등 여러 조건이 관여합니다.
== 정리
- 젖음은 퍼짐 + 용해 + IMC 생성이 함께 일어나는 반응이다.
- Cu · OSP는 Cu₆Sn₅ → Cu₃Sn, Ni 계열은 (Cu,Ni)₆Sn₅ → (Ni,Cu)₃Sn₄ + P-rich 층.
- IMC는 접합의 증거지만, 두께 · 연속성 · 기공에 따라 약점이 된다.
== 확인
- 접촉각이 작다는 것은? => Solder가 Pad 위에 잘 퍼졌다는 뜻입니다.
- Aging 뒤 Shear가 떨어지고 파단면이 IMC에서 갈렸다. 먼저 볼 것은? => IMC 두께 · 형상 변화와 계면 기공(Kirkendall Void 등)입니다. 양쪽 파단면 원소를 같이 봅니다.
- x² − x₀² = Kt 에서 시간을 4배 늘리면 IMC 성장량(x² − x₀²)은? => 4배입니다. 두께 자체는 대략 시간의 제곱근에 비례해 늘어납니다.

@unit pre
part: 불량과 검사
t: Reflow 전 불량
en: Pre-reflow and placement defects
src: 7.1 7.2
gb: defect
figs: Vacuum Head Ball Mount
terms: Missing Ball, Extra Ball, Double Ball, Ball Shift, Jamming, Dent, Root Cause
== 질문
- 현상과 원인은 왜 나눠 적는가?
- Missing Ball은 어느 단계에서 생길 수 있는가?
- 불량 위치가 "어디를 따라가는지"로 무엇을 알 수 있는가?
== 본문
불량을 볼 때는 네 칸을 나눕니다. **현상**(보이는 모습) → **발생 단계**(언제) → **메커니즘**(어떻게) → **근본 원인**(왜). Missing Ball은 현상이고, 공급 부족 · 집기 실패 · 놓기 실패 · Flux Tack 부족 · 이송 충격은 원인 후보입니다. 현상 이름만으로 원인을 정하지 않습니다.

| 현상 | 가를 질문 | 원인 후보 |
|---|---|---|
| Missing | 같은 Head 좌표? 같은 Pad 좌표? 무작위? | 공급 부족, 흡착 구멍 막힘, 놓기 실패, Tack 부족, 이송 |
| Extra · Double | Mask 남은 Ball? 제품 위 떠도는 Ball? 한 Pad에 두 개? | 과공급, 두 개 집기, 구멍 · 지름 불일치, 치우기 실패 |
| Shift | Reflow 전인가 중인가? | 정렬, 휨 · 간격, 진동 · 이송, 비대칭 젖음 |
| Sticking · Jam | 어디서 막히나? | Ball 오염 · 산화, 구멍 모양, 이물, 흡착 구멍 오염 |
| Dent | 입고 때부터? 안착 뒤? | Ball Lot, 과도한 힘, Tool 충돌, 취급 |
| Flux 관련 | 양? 번짐? 시간? | 양 부족 · 과다, 번짐, Tack 저하, 점도 변화 |

**좌표로 원인을 좁힙니다.** 불량이 Head · Nozzle 좌표를 따라가면 설비 쪽, Substrate Pad 좌표를 따라가면 제품 쪽, Strip 위치 · Oven 진행 방향을 따라가면 휨이나 열 쪽이 먼저 의심됩니다. 그래서 불량 Map에는 Strip · Unit · Ball 좌표와 Head · Mask 좌표를 같이 남깁니다.

Extra Ball을 Reflow 전에 못 걸러내면 Solder 양이 많아져 Bridge로 이어질 수 있습니다. 그래서 안착 검사가 중요합니다.
== 오해
- 불량 이름을 보면 원인을 안다 => 한 현상에 원인 후보가 여럿입니다. 경쟁 가설을 두고 갈라 봅니다.
- Flux가 적으면 무조건 Missing, 많으면 안정 => Tack · 사용 시간 · 번짐 · Mask 분리를 같이 봐야 합니다.
== 정리
- 현상 · 발생 단계 · 메커니즘 · 근본 원인을 나눠 적는다.
- 불량이 Head 좌표 · Pad 좌표 · Strip 위치 중 무엇을 따라가는지로 원인을 좁힌다.
- Reflow 전 불량은 안착 검사에서 막고, 처음 보인 시점을 기록한다.
== 확인
- Missing이 모든 Strip에서 같은 Head 구멍 자리에만 난다. 가장 먼저 의심할 것은? => 그 흡착 구멍의 막힘 · 잔여물 · 진공 누설입니다.
- Ball Dent가 입고 때부터 있었는지 확인하는 방법은? => 입고 Ball 샘플을 안착 전에 따로 관찰해, 안착 전 · 후 형상을 비교합니다.
- Shift가 Reflow 전부터인지 확인하려면? => 안착 검사 좌표와 Reflow 뒤 좌표를 같은 Ball끼리 겹쳐 봅니다.

@unit post
part: 불량과 검사
t: Reflow 후 불량
en: Reflow and post-reflow defects
src: 7.3 7.4
gb: defect
figs: Reflow 전 · 후 Ball 형상
terms: Non-wetting, De-wetting, Ball Collapse, Self-alignment, Bridging, Void, Residue
== 질문
- 젖음 불량 세 가지는 어떻게 다른가?
- Ball 높이 · Coplanarity 이상은 무엇과 구분해야 하는가?
- Void와 잔사는 어떤 순서로 확인하는가?
== 본문
**젖음 불량**

- Non-wetting: 처음부터 젖지 않아 금속 접합이 안 생김.
- De-wetting: 한 번 젖었다가 Solder가 물러남. 얇은 흔적이 남는 경우가 많음.
- Partial wetting: 일부만 젖음.

원인 후보는 Pad 산화 · 오염, Flux 활성, 부족한 열 이력, Finish 열화, 합금 궁합입니다. 겉으로 애매하면 단면과 계면 성분으로 실제 젖은 면적과 반응층을 봅니다.

**형상 · 위치**

Ball이 얼마나 주저앉는지(Collapse)는 Ball 체적, Pad 구멍, 젖은 면적, 실제 열 이력, 휨이 함께 정합니다. 높이 · Coplanarity는 3D로 위치별 분포를 남기고, **Package 휨과 Ball 자체 높이 차이를 나눠** 봅니다.

녹은 Solder의 표면 장력은 작은 위치 오차를 스스로 바로잡기도 합니다(Self-alignment). 하지만 비대칭으로 젖거나 많이 어긋나면 다 돌아오지 않습니다. Bridge는 이웃 Ball이 금속으로 이어진 것이라 Pitch · 체적 · 주저앉음 · 위치 오차를 함께 봅니다.

**Void**

Void는 위치와 모양으로 나눕니다. Solder 안 큰 기공, 계면 기공, 얇게 퍼진 Planar Microvoid, 굳으며 생긴 수축 기공. Flux · 용제 휘발, 갇힌 가스, 오염 · 산화, 젖음 중단이 원인 후보입니다. X-ray 한 장으로 원인을 정하지 않고, 필요하면 CT와 단면을 잇습니다. 보드 실장 접합에 쓰는 Void 기준(예: 25 %)을 Package 출하 기준으로 그대로 가져오지 않습니다.

**잔사**

흰 얼룩이 보인다고 부식이 확정되지 않고, 깨끗해 보여도 이온 오염이 없다고 할 수 없습니다. ROSE(총 이온량), IC(어떤 이온이 얼마나), SIR(습도 · 전압에서 절연이 떨어지는지)은 서로 다른 질문에 답합니다.
== 오해
- Ball 높이가 튀면 Ball 문제다 => Package 휨이 섞여 있을 수 있습니다. 휨과 Ball 높이를 나눠 봅니다.
- 표면 장력이 위치 오차를 다 바로잡는다 => 작은 오차만 일부 돌아옵니다.
- 보드 접합의 Void 25 % 기준을 SBA에도 쓴다 => 대상이 다릅니다. Package 기준은 고객 규격 · 제품 기능으로 따로 정합니다.
== 정리
- Non-wetting(처음부터) · De-wetting(물러남) · Partial을 나눈다.
- 높이 · Coplanarity는 3D Map으로 보고 Package 휨과 분리한다.
- Void는 위치 · 모양으로, 잔사는 ROSE · IC · SIR로 각각 다른 질문을 한다.
== 확인
- Pad에 얇은 Solder 막이 남고 Solder가 둥글게 뭉쳐 있다. 어느 젖음 불량에 가까운가? => De-wetting입니다. 한 번 젖었다가 물러난 모습입니다.
- 이웃 두 Ball이 이어졌다. 같이 볼 네 가지는? => Pitch, Ball 체적(지름), 주저앉음 정도, 위치 오차입니다.
- ROSE 값은 정상인데 SIR이 낮다. 다음에 할 일은? => IC로 어떤 이온이 남았는지 확인합니다. ROSE는 총량만 보여 줍니다.

@unit insp
part: 불량과 검사
t: 검사와 분석
en: Inspection, metrology and failure analysis
src: 8.1 8.2 8.3 8.4 8.5 8.6 8.7 8.8
gb: defect
terms: AOI, 3D Metrology, X-ray, CT, Cross-section, SEM, EDS, Ball Shear, Ball Pull, GR&R
== 질문
- 검사 장비마다 보는 물리량은 무엇인가?
- Shear와 Pull은 무엇이 다른가?
- 분석은 어떤 순서로 하는가?
== 본문
검사 장비는 **서로 대신할 수 없습니다.** 각각 다른 물리량을 봅니다.

| 방법 | 보는 것 | 한계 |
|---|---|---|
| 2D AOI | 있음 · 없음, 위치, 투영 크기 · 모양 | 높이 · 체적은 모름, 반사 영향 |
| 3D 측정 | 높이, Coplanarity, 형상 | 기준면 · 고정 · 휨 보정 정의에 따라 값이 바뀜 |
| X-ray · CT | 내부 Void, Bridge, 숨은 구조 | 겹침 · 그림자, 해상도 ↔ 시간 |
| 단면 · SEM · EDS | 젖은 경계, IMC, 기공, 균열, 원소 | 파괴 분석, 시료 준비 영향 |
| Shear · Pull | 접합 강도 분포, 파괴 모드 | 하중 방향이 달라 서로 비교 불가 |
| ROSE · IC · FTIR · SIR | 잔사 양 · 종류 · 영향 | 각각 다른 질문 |

**Shear와 Pull.** Shear는 Tool이 옆에서 밀어 수평으로 떼어 내고, Pull은 Ball을 잡아 위로 당깁니다. 응력 상태가 달라 값을 직접 비교하지 않습니다. 최대 힘만 적지 말고 Tool 높이 · 속도 · 힘-변위 곡선 · **파괴 모드**(Bulk Solder · IMC · 계면 · Pad 들림)를 같이 남깁니다. 같은 힘이라도 IMC에서 깨졌다면 의미가 다릅니다.

**측정 시스템 먼저.** 논문의 µm 정확도가 우리 검사기의 반복성을 대신하지 않습니다. Calibration, 반복성 · 재현성(GR&R), 안정성을 먼저 확인합니다.

**분석 순서**는 비파괴에서 파괴로 갑니다. 원본 이미지와 비파괴 자료를 먼저 보존하고, 목적에 맞는 파괴 분석을 고릅니다.
```text
2D AOI
↓
3D 측정
↓
X-ray 확인
↓
Shear · Pull 샘플링
↓
단면 · SEM · EDS
↓
잔사가 의심되면 FTIR · ROSE · IC · SIR
```
== 오해
- X-ray 하나면 Crack · Cold Joint · Non-wet까지 다 본다 => X-ray로 안 보이는 불량이 많습니다. 목적에 맞게 조합합니다.
- Shear 값이 높으면 접합이 좋다 => 파괴 모드를 같이 봐야 합니다. 계면에서 깨졌다면 값이 높아도 경고입니다.
- 표준 시험법이 있으면 합격 값도 정해져 있다 => 표준은 시험 절차를 정할 뿐, 제품 합격선은 따로 정합니다.
== 정리
- 검사 장비는 보는 물리량이 달라 서로 대신하지 않는다.
- Shear · Pull은 값과 함께 파괴 모드를 기록한다.
- 측정 시스템(GR&R)을 먼저 확인하고, 비파괴 → 파괴 순서로 분석한다.
== 확인
- 2D AOI로 알 수 없는 Ball 특성 하나는? => 높이(또는 체적)입니다.
- Shear 파괴 모드가 Bulk Solder에서 계면으로 바뀌었다. 무엇을 뜻할 수 있나? => 계면(IMC · Ni(P) 등)이 약해졌을 수 있습니다. 단면과 파단면 원소를 확인합니다.
- 단면 분석에서 정상 위치 시료도 같이 만드는 이유는? => 시료 준비 중 생긴 흔적(Artifact)과 진짜 불량을 가르기 위해서입니다.

@unit rel
part: 신뢰성과 개발
t: 신뢰성 시험
en: Reliability and qualification
src: 9.1 9.2 9.3 9.4 9.5 9.6 9.7 9.8
terms: Reliability, Package-level, Board-level, MSL, Preconditioning, Temperature Cycling, Drop Test, ECM, CAF, JEDEC
== 질문
- Package 단위 시험과 보드 단위 시험은 무엇이 다른가?
- 수분 · 열 · 기계 · 전기화학 시험은 각각 무엇을 보는가?
- 표준 번호만으로 합격 기준이 정해지는가?
== 본문
신뢰성 시험은 목적부터 나눕니다. 정해진 기준을 통과하는지(Qualification), 요인이 수명에 주는 영향을 비교하는지(Characterization), 공정이 흔들리는지 감시하는지(Monitoring), 고장 원인을 찾는지(FA).

**어느 수준의 시편인지**가 가장 중요합니다.

| 수준 | 대상 | 대표 스트레스 | 대표 고장 |
|---|---|---|---|
| Package 단위 | Substrate, 내부 구조, Package 쪽 Ball 접합 | 수분 · Reflow, 고온 보관, 고습 · 바이어스 | 박리, 균열, 계면 열화, 부식 |
| 보드 단위 | Package와 PCB 사이 접합, PCB | 온도 사이클, Drop, 굽힘 | Solder 피로, 취성 파괴, Pad Cratering |

보드 단위 Drop · TC 결과는 Package와 PCB를 합친 시스템 결과입니다. SBA가 만든 Package 쪽 접합의 단품 수명으로 바꿔 읽지 않습니다. 고장 위치가 Package 쪽인지 보드 쪽인지를 나눠 봅니다.

| 시험 | 보는 것 |
|---|---|
| MSL · Preconditioning | 흡습 뒤 Reflow에서 박리 · 균열이 생기는지 (분류 · 전처리) |
| 고온 보관 | 확산 · IMC 성장 · 조직 변화 |
| 온도 사이클 | 열팽창 차이로 반복 변형 → Solder 피로 |
| Drop · 굽힘 | 빠른 변형 → 계면 취성 파괴 |
| 고습 · 바이어스 | 이온 이동 · Dendrite (ECM) |

같은 합금이 모든 시험에서 이기지 않습니다. 온도 사이클과 Drop은 변형 속도와 고장 방식이 다르기 때문입니다.

표준(JEDEC · IPC)은 **시험 방법**을 정합니다. 시편 수, 판정 기준, 합격선은 Qualification Plan, 고객 요구, 제품 사양으로 따로 정하고, 표준은 최신 판본을 확인합니다.
== 오해
- 보드 단위 TC 수명이 곧 SBA 접합 수명이다 => 보드와 Package를 합친 결과입니다. 고장 위치를 나눠 읽습니다.
- J-STD-020을 통과하면 장기 신뢰성이 보증된다 => 수분 · Reflow 민감도 분류일 뿐, 장기 수명 보증 시험이 아닙니다.
- 표준 번호를 적으면 합격 기준이 정해진다 => 합격 기준은 Qualification Plan과 고객 규격으로 정합니다.
== 정리
- 시험 목적(Qualification · Characterization · Monitoring · FA)과 시편 수준을 먼저 정한다.
- Package 단위와 보드 단위 결과, 고장 위치를 나눠 읽는다.
- 표준은 시험 방법이고, 합격선은 따로 정한다.
== 확인
- 온도 사이클과 Drop에서 주로 다른 고장 방식은? => 온도 사이클은 느린 반복 변형에 의한 Solder 피로, Drop은 빠른 변형에 의한 계면 취성 파괴가 많습니다.
- ECM이 일어나려면 필요한 세 가지는? => 수분, 이온성 오염, 전압(전기장)입니다.
- CAF와 표면 Dendrite는 어디가 다른가? => CAF는 PCB 내부 절연층을 따라, Dendrite는 표면을 따라 자랍니다.

@unit dev
part: 신뢰성과 개발
t: 공정 개발 진행법
en: Process development, DOE and control plan
src: 4.7 10.1 10.2 10.3 10.4 10.5 11.1 11.2 11.3
gb: report
terms: DOE, Process Window, Screening, Factorial, RSM, Confirmation Run, Control Plan, SPC, Cpk, Reaction Plan
== 질문
- 문제 정의부터 양산 관리까지 어떤 순서로 가는가?
- DOE에서 Response를 하나로 합치면 왜 안 되는가?
- Control Plan에는 무엇이 들어가는가?
== 본문
공정 최적화는 한 특성의 최고점을 찾는 일이 아니라, **여러 품질 특성과 생산성을 함께 만족하는 창(Process Window)**을 찾는 일입니다.

| 단계 | 하는 일 |
|---|---|
| 정의 | 불량 이름, 측정 위치 · 방법 · 단위 · 판정 기준을 고정 |
| 측정 확인 | AOI · 3D · X-ray · Shear · Profile의 반복성(MSA) |
| 기록 | 재료 · Lot · 설비 · 조건을 추적 가능하게 |
| 가설 | 경쟁 가설 2개 이상, 지지 · 반대 증거 |
| Screening DOE | 주효과 후보를 줄임 |
| Factorial · RSM | 상호작용과 여러 응답의 균형 |
| 확인 | 새 Lot · 위치 · 설비 · 시간에서 재현되는지 |
| 관리 | SPC · Control Plan · 이상 시 조치(Reaction Plan) |

**Response는 하나로 합치지 않습니다.** 안착 수율, 형상, 접합 강도, 잔사, 내부 결함, 신뢰성은 서로 다른 특성입니다. 실제로 안착 수율은 그대로인데 Shear · IMC는 바뀐 실험이 있습니다. 하나의 수율로 합치면 이런 변화가 묻힙니다.

**좌표를 남겨야 원인이 갈립니다.** Strip 원점 · 방향, Unit 행렬, Ball 행렬, Head · Mask 구멍 좌표, Oven 진행 방향을 함께 남기면, 불량이 무엇을 따라가는지 비교할 수 있습니다.

**관리 한계는 복사하지 않습니다.** 논문이나 업체 사례의 숫자가 아니라 도면 · 고객 규격 · 사내 Qualification · 공정 능력 연구로 정합니다. Cp · Cpk는 공정이 안정되고 분포 가정이 맞는지 확인한 뒤 해석합니다.

공정 개발의 단계별 점검(Gate)은 아래 "기술 가이드북에서 더 보기"의 10.5 절에 체크 목록으로 있습니다.
== 오해
- 수율 하나로 최적 조건을 고른다 => 여러 응답을 따로 보고 균형을 찾습니다.
- 한 번 좋은 결과가 나오면 끝 => 새 Lot · 위치 · 설비 · 시간에서 재현을 확인해야 합니다.
- 관리 한계는 문헌 값을 쓴다 => 도면 · 고객 규격 · 사내 Qualification으로 정합니다.
== 정리
- 정의 → 측정 확인 → 기록 → 가설 → Screening → 상호작용 → 확인 → 관리 순서로 간다.
- Response는 특성별로 따로 본다.
- 좌표를 남기고, 관리 한계는 제품 근거로 정한다.
== 확인
- Screening DOE의 목적은? => 영향이 클 것 같은 많은 인자 가운데 주효과 후보를 줄이는 것입니다.
- Confirmation Run에서 바꿔 보는 조건의 예는? => 새 재료 Lot, Strip 위치, 다른 설비, 다른 근무 조, Tool 사용 시간입니다.
- Cpk를 계산하기 전에 확인할 것은? => 공정이 안정 상태인지, 분포 가정(정규 등)이 맞는지, 데이터 수집 조건이 일정한지입니다.

@terms
- BGA | Ball Grid Array | Package 바닥에 Solder Ball 단자를 격자로 배열한 Package | Ball_grid_array
- Board Assembly | SMT | 완성된 Package를 고객 보드(PCB)에 실장하는 공정 | Surface-mount_technology
- CTQ | Critical to Quality | 고객 품질에 직결되어 꼭 관리하는 특성 | Critical_to_quality
- Ball Pitch | | 이웃 Ball 중심 사이 거리 |
- Stand-off | | 실장 상태에서 Package와 보드 기준면 사이 높이 |
- Warpage | | Strip · Package가 휜 정도. 온도에 따라 모양과 크기가 바뀜 |
- Surface Finish | | Cu Pad를 보호하고 Solder 반응을 정하는 표면 처리층 |
- Sphericity | | Ball이 구에 얼마나 가까운지 나타내는 값. 공급사마다 정의가 다를 수 있음 | Sphericity
- CoA | Certificate of Analysis | 공급사가 Lot별로 주는 성분 · 특성 성적서 | Certificate_of_analysis
- SAC305 | | Sn-3.0Ag-0.5Cu 무연 Solder 합금. 약 217~219 °C에서 녹음 | Solder
- Ag₃Sn | | SAC 조직 안의 Ag-Sn 금속간 화합물 입자 |
- Flux | | 산화막을 걷어 젖음을 돕고, Reflow 전에는 Ball을 붙잡는 재료 | Flux_(metallurgy)
- Tack | | Flux가 Reflow 전 Ball을 붙잡아 두는 끈적임 |
- No-clean | | 잔사를 세정하지 않도록 설계한 Flux. 이온 잔류물이 없다는 뜻은 아님 | Flux_(metallurgy)
- Water-soluble | | 물 세정으로 잔사를 지우는 Flux |
- Activator | | Flux 안에서 산화막과 반응해 걷어 내는 성분 |
- Fiducial | | 위치를 맞추기 위한 기준 표식 | Fiducial_marker
- Stencil | | 구멍 뚫린 얇은 판. 구멍으로 Flux · Paste를 인쇄 | Stencil
- Pre-reflow Inspection | | Reflow 전에 Ball 있음 · 없음 · 위치를 보는 검사 |
- Recipe | | 설비 조건 묶음 (설정값) |
- Shadow Moiré | | 격자 그림자 무늬로 고온 휨을 재는 방법 | Moiré_pattern
- Z-height | | 안착 때 Tool이 내려가는 높이 |
- Mask Gap | | Mask와 Substrate 사이 간격 |
- Interaction | | 한 변수의 효과가 다른 변수 수준에 따라 달라지는 것 | Interaction_(statistics)
- Reflow | | Solder를 녹였다 굳혀 접합을 만드는 열 공정 | Reflow_soldering
- Profile | | 제품이 시간에 따라 겪는 온도 곡선 |
- Peak Temperature | | 제품 측정점의 최고 온도 |
- Liquidus | | 합금이 완전히 액체가 되는 온도 | Liquidus_and_solidus
- Soak | | Peak 전에 정한 온도 범위에 머무는 구간 |
- Thermocouple | | 두 금속의 열기전력으로 온도를 재는 센서 | Thermocouple
- N₂ Reflow | | 질소를 채워 산소를 줄인 Reflow |
- Wetting | | 녹은 Solder가 금속 표면에 퍼지며 접합하는 것 | Wetting
- Contact Angle | | 액체 가장자리가 바닥과 이루는 각. 작을수록 잘 젖음 | Contact_angle
- Cu₆Sn₅ | | Cu-Sn 계면에 먼저 생기는 대표 IMC |
- Cu₃Sn | | Cu₆Sn₅와 Cu 사이에 열을 더 받으면 생기는 IMC |
- Ni₃Sn₄ | | Ni-Sn 계면에 생기는 대표 IMC |
- P-rich Layer | | Ni(P)에서 Ni가 빠져나가며 P가 남아 생기는 층 |
- Kirkendall Void | | 원소마다 확산 속도가 달라 생긴 빈자리 | Kirkendall_effect
- Spalling | | IMC가 계면에서 떨어져 나가는 현상 | Spallation
- Missing Ball | | 있어야 할 자리에 Ball이 없음 |
- Extra Ball | | 없어야 할 자리에 Ball이 있음 |
- Double Ball | | 한 Pad에 Ball이 두 개 |
- Ball Shift | | Ball 중심이 Pad 중심에서 어긋남 |
- Jamming | | Ball이 공급 · 이송 통로에 걸려 막힘 |
- Dent | | Ball 표면이 눌리거나 찍힌 손상 |
- Root Cause | | 불량을 일으킨 근본 원인 | Root-cause_analysis
- Self-alignment | | 녹은 Solder의 표면 장력이 위치 오차를 줄이는 현상 |
- Bridging | | 이웃 접합이 Solder로 이어짐 |
- Void | | 접합 안의 빈 공간 |
- Residue | | Reflow 뒤 남은 Flux 찌꺼기 |
- AOI | Automated Optical Inspection | 카메라 영상으로 자동 검사 | Automated_optical_inspection
- 3D Metrology | | 높이 · 형상을 3차원으로 재는 측정 |
- X-ray | | 투과 영상으로 내부 Void · Bridge를 보는 검사 | Automated_X-ray_inspection
- CT | Computed Tomography | 여러 각도 X-ray로 3차원 내부를 재구성 | Industrial_computed_tomography
- Cross-section | | 시료를 잘라 단면을 보는 파괴 분석 |
- SEM | Scanning Electron Microscope | 전자빔으로 고배율 형상을 보는 현미경 | Scanning_electron_microscope
- EDS | Energy Dispersive X-ray Spectroscopy | 국부 원소 성분 분석 | Energy-dispersive_X-ray_spectroscopy
- Ball Shear | | Ball을 옆에서 밀어 떼며 접합 강도를 재는 시험 |
- Ball Pull | | Ball을 잡아 당겨 접합 강도를 재는 시험 |
- Reliability | | 정해진 조건과 기간 동안 기능을 유지하는 능력 | Reliability_engineering
- Package-level | | Package 단품 시편으로 하는 시험 |
- Board-level | | Package를 보드에 실장한 시편으로 하는 시험 |
- Temperature Cycling | | 고온 · 저온을 반복해 열피로를 보는 시험 | Temperature_cycling
- Drop Test | | 떨어뜨리는 충격으로 접합 취성을 보는 시험 | Drop_test
- JEDEC | | 반도체 시험 · 규격을 만드는 표준 단체 | JEDEC
- DOE | Design of Experiments | 여러 인자를 계획적으로 바꿔 효과를 가르는 실험 설계 | Design_of_experiments
- Process Window | | 모든 품질 특성을 만족하는 조건 범위 | Process_window
- Screening | | 많은 인자 중 중요한 인자를 가려내는 실험 |
- Factorial | | 인자 수준의 조합을 모두(또는 일부) 시험하는 설계 | Factorial_experiment
- RSM | Response Surface Methodology | 응답 곡면으로 최적 영역을 찾는 방법 | Response_surface_methodology
- Confirmation Run | | 정한 조건이 다른 Lot · 설비에서도 재현되는지 확인 |
- Control Plan | | 관리 항목 · 방법 · 이상 시 조치를 정리한 문서 |
- SPC | Statistical Process Control | 관리도 등으로 공정 변화를 감시 | Statistical_process_control
- Cpk | | 규격 대비 공정 능력 지수 | Process_capability_index
- Reaction Plan | | 이상이 생겼을 때 할 조치 |
