# 12. STDP 창의 구조

> **$\Delta w = A_+ e^{-\Delta t/\tau_+}$ (LTP) vs. $-A_- e^{\Delta t/\tau_-}$ (LTD) — 지수형 비대칭 창 안에 인과와 우연의 경계선이 있다.**

## 🎯 핵심 질문

STDP 창은 정확히 어떤 수학적 함수인가? $\Delta t = t_{post} - t_{pre}$를 변수로 하는 창 함수의 *모양·폭·비대칭*은 무엇을 의미하며, 그 파라미터는 어떤 분자적 사건으로 결정되는가? 그리고 이 창이 시냅스마다, 뇌 영역마다 다르다면, "STDP 창"이라는 개념의 일반성은 어디까지인가?

## 🌍 어디서 마주치나

- **학습 규칙 구현**: 스파이킹 신경망(SNN)에서 가중치 갱신 규칙으로 쓰인다. Intel Loihi, IBM TrueNorth 등 뉴로모픽 칩에서 하드웨어로 구현.
- **감각 피질 가소성**: 청각 피질의 주파수 조율 이동, 시각 피질 수용장 재조직화가 STDP 창 모양으로 설명된다.
- **소뇌 가소성 대비**: 소뇌의 병렬 섬유-푸르킨예 세포 시냅스는 역전된 STDP(anti-STDP) 창을 갖는다 — 운동 학습의 오류 수정에 다른 타이밍 논리가 필요함.
- **신경 보철**: 뇌-기계 인터페이스에서 자극 타이밍을 STDP 창에 맞추면 의도한 시냅스 변화를 유도할 수 있다.

## 🔍 직관의 함정

**함정 1 — LTP와 LTD 창이 대칭적이라는 가정**
많은 교과서 그림이 $\pm$ 대칭 모래시계 모양으로 STDP 창을 그린다. 그러나 실제 데이터(Bi & Poo 1998)는 비대칭이다: LTP 창(τ₊ ≈ 17 ms)이 LTD 창(τ₋ ≈ 25 ms)보다 좁고, 진폭도 $A_+ \neq A_-$이다. 이 비대칭에는 기능적 의미가 있다.

**함정 2 — τ가 Ca²⁺ 시간 상수와 동일하다는 가정**
STDP의 시간 상수 τ₊, τ₋는 단순히 세포내 Ca²⁺ 감쇠 시간 상수가 아니다. Ca²⁺, CaMKII 활성화, AMPA 인산화, 시냅스 포텐셜의 복합 역학이 창의 형태를 만든다.

**함정 3 — 창 함수가 선형적으로 합산된다는 가정**
실제 스파이크 열(spike train)에서 창 함수의 기여는 단순히 모든 페어를 선형으로 더하는 것이 아니다. 시냅스 포화, 탈감작, 다중 스파이크 상호작용이 비선형적으로 개입한다.

## ⚙️ 메커니즘 유도

### 창 함수의 수학적 정의

Bi & Poo (1998) 데이터에 가장 잘 맞는 STDP 창 함수:

$$\Delta w(\Delta t) = \begin{cases} A_+ \, e^{-\Delta t / \tau_+} & \text{if } \Delta t = t_{post} - t_{pre} > 0 \quad (\text{pre 선행, LTP}) \\ -A_- \, e^{+\Delta t / \tau_-} & \text{if } \Delta t < 0 \quad (\text{post 선행, LTD}) \end{cases}$$

**파라미터 표준값 (Bi & Poo 1998 기반):**
- $A_+ \approx 0.005$ (최대 LTP 진폭)
- $A_- \approx 0.00525$ (최대 LTD 진폭, $A_- > A_+$ — 안정화 편향)
- $\tau_+ \approx 17$ ms (LTP 감쇠 시간 상수)
- $\tau_- \approx 25$ ms (LTD 감쇠 시간 상수)

$\Delta t \to 0^+$에서 최대 LTP, $\Delta t \to 0^-$에서 최대 LTD. $\Delta t = 0$ 정확히 동시 발화는 일반적으로 LTP로 처리한다(불연속이 아닌 극한으로). $\square$

### 비대칭의 의미

$A_- > A_+$인 경우 — 임의의 랜덤 스파이크 페어를 모두 합산하면 전체 순 효과는 약화(net LTD) 방향이다. 이는 포아송 랜덤 입력으로 시냅스가 폭주하지 않는 **자동 안정화** 메커니즘이다.

$\tau_- > \tau_+$인 경우 — LTD의 영향 범위가 LTP보다 시간적으로 넓다. 수십 ms까지 "사후 발화 흔적"이 약화에 기여한다. $\square$

### τ의 분자적 기원

STDP 창 시간 상수는 어디서 오는가?

**τ₊의 분자 기반 (LTP 창 폭):**
pre 스파이크 → 시냅스에서 글루타메이트 방출 → AMPA·NMDA 활성화 → NMDA 내 Mg²⁺ 블록 부분 해제 → "잔류 활성화 흔적" 형성. 이 흔적은 다음 post 스파이크(bAP)가 도착할 때까지 수십 ms 동안 시냅스에 남아 코인시던스 탐지를 가능하게 한다. 구체적으로:
- NMDA 채널의 글루타메이트 결합 후 개방 시간 상수 ≈ 10~50 ms
- 이 시간 상수가 τ₊를 규정하는 주요 요소다.

**τ₋의 분자 기반 (LTD 창 폭):**
post 스파이크(bAP) → 수상돌기 탈분극 → 소량 Ca²⁺ 유입(전압 의존성 Ca²⁺ 채널) → Ca²⁺ 잔류 감쇠(τ_Ca ≈ 30~50 ms). 이후 pre 입력이 도달하면 이미 일부 남아 있는 Ca²⁺와 새 NMDA Ca²⁺가 합산되는데, 이 조합이 LTD 유도를 가능하게 하는 낮은 Ca²⁺ 수준을 만든다. 전체 효과적 창 폭은 Ca²⁺ 감쇠 + 세포내 Ca²⁺ 통합 역학 → τ₋ ≈ 25 ms. $\square$

### NMDA 코인시던스와의 분자적 연결

STDP 창은 NMDA 수용체의 시간적 코인시던스 탐지를 확장한 것이다:

1. **pre 선행(Δt > 0, LTP)**:
   - 글루타메이트(pre) 먼저 → NMDA 리간드 결합 완료
   - τ₊(≈17 ms) 이내에 bAP 도착 → 탈분극으로 Mg²⁺ 블록 제거
   - NMDA 개방 + 높은 Ca²⁺(≈5 μM 이상) → CaMKII 과활성 → AMPA 삽입 → LTP

2. **post 선행(Δt < 0, LTD)**:
   - bAP 먼저 → 탈분극 일시적 → Mg²⁺ 블록 제거되었다가 복원
   - τ₋(≈25 ms) 이내에 글루타메이트(pre) 도착 → NMDA 리간드 결합
   - 탈분극 부재 → NMDA 부분 활성화 + 낮은 Ca²⁺(≈1~2 μM) → PP2B 활성 → AMPA 내재화 → LTD

Ca²⁺ 역치 이론(Lisman 1989; Bhatt et al. 2009)에 따르면 높은 Ca²⁺ → LTP, 낮은 Ca²⁺ → LTD이며, STDP 창은 이 분기점을 시간 순서로 제어하는 메커니즘이다. $\square$

### 수치 실험

### 실험 2 — STDP 창 함수 시각화 및 정규화

```python
import numpy as np
import matplotlib
matplotlib.use('Agg')  # 헤드리스 환경

# STDP 창 함수 (Bi & Poo 1998 파라미터)
def stdp_window(delta_t, A_plus=0.005, A_minus=0.00525,
                tau_plus=17.0, tau_minus=25.0):
    """
    delta_t = t_post - t_pre (ms)
    양수: pre 선행 → LTP
    음수: post 선행 → LTD
    """
    if delta_t > 0:
        return A_plus * np.exp(-delta_t / tau_plus)
    elif delta_t < 0:
        return -A_minus * np.exp(delta_t / tau_minus)
    else:
        return 0.0

# Δt 범위에서 창 함수 계산
delta_t_range = np.linspace(-80, 80, 1000)
delta_w_values = np.array([stdp_window(dt) for dt in delta_t_range])

# 핵심 수치 추출
dt_ltp = delta_t_range[delta_t_range > 0]
dw_ltp = delta_w_values[delta_t_range > 0]
dt_ltd = delta_t_range[delta_t_range < 0]
dw_ltd = delta_w_values[delta_t_range < 0]

print("=== STDP 창 함수 분석 (Bi & Poo 1998 파라미터) ===")
print(f"LTP 최대값: Δw = {np.max(dw_ltp):.5f}  (Δt → 0+)")
print(f"LTD 최소값: Δw = {np.min(dw_ltd):.5f}  (Δt → 0-)")
print(f"LTP 파라미터: A₊={0.005}, τ₊={17} ms")
print(f"LTD 파라미터: A₋={0.00525}, τ₋={25} ms")

# 반감기 (창이 최대의 50%로 떨어지는 Δt)
import math
ltp_halflife = 17.0 * math.log(2)  # τ * ln(2)
ltd_halflife = 25.0 * math.log(2)
print(f"\n반감기 (50% 지점):")
print(f"  LTP 반감기: Δt = {ltp_halflife:.1f} ms")
print(f"  LTD 반감기: Δt = {ltd_halflife:.1f} ms")

# 총 면적(적분) — 순 효과 계산
from scipy import integrate
ltp_area = integrate.quad(lambda dt: stdp_window(dt), 0, 200)[0]
ltd_area = integrate.quad(lambda dt: stdp_window(dt), -200, 0)[0]
net_area = ltp_area + ltd_area
print(f"\n창 함수 적분 (순 효과):")
print(f"  LTP 면적 (Δt>0): {ltp_area:.6f}  (강화 기여)")
print(f"  LTD 면적 (Δt<0): {ltd_area:.6f}  (약화 기여)")
print(f"  순 효과 (합): {net_area:.6f}  ({'약화 편향' if net_area < 0 else '강화 편향'})")

# 비대칭 비율
print(f"\n비대칭 분석:")
print(f"  A₋/A₊ = {0.00525/0.005:.2f}  (LTD 진폭이 LTP보다 {(0.00525/0.005-1)*100:.0f}% 큼)")
print(f"  τ₋/τ₊ = {25/17:.2f}  (LTD 창 폭이 LTP보다 {(25/17-1)*100:.0f}% 넓음)")
print(f"\n→ 두 비대칭 모두 랜덤 입력 시 순 LTD 방향 → 자동 안정화")
```

→ LTP 면적 < |LTD 면적|이므로 랜덤 포아송 스파이크 페어에서 시냅스는 평균적으로 약화한다. 이 순 LTD 편향이 무한 강화를 막는 내재적 안정화 메커니즘이다.

### 창의 다양성 — 뇌 영역과 시냅스 유형

Bi & Poo (1998)의 창이 "표준"이지만, 실제로는 놀라운 다양성이 있다:

| 영역/준비 | LTP 창 (Δt > 0) | LTD 창 (Δt < 0) | 비고 |
|-----------|-----------------|-----------------|------|
| 해마 (Bi & Poo 1998) | τ₊ ≈ 17 ms | τ₋ ≈ 25 ms | 표준 창 |
| 신피질 L5 (Markram 1997) | τ₊ ≈ 10 ms | — | LTD 측 측정 불완전 |
| 소뇌 PF-PC (Safo & Bhatt) | LTD (!) | LTP (!) | 부호 반전 |
| 줄무늬체 (Fino & Venance) | 좁음 <10 ms | 넓음 >40 ms | 형태 다름 |
| 시각 피질 L4 | Δt > 0: LTP | Δt < 0: LTP도 가능 | 양방향 LTP 창 |

소뇌 평행 섬유-푸르킨예 세포 시냅스의 "반전된 STDP"는 주목할 만하다: pre 선행이 LTD, post 선행이 LTP. 이는 소뇌의 운동 학습에서 예측 오류(클라이밍 섬유)가 정의되는 방향이 반대이기 때문으로 해석된다. $\square$

### 해석적 도구 — "시냅스 흔적(synaptic trace)" 공식화

창 함수를 계산 구현하는 실용적 방법은 "흔적 변수(trace variable)" 사용이다:

$$\frac{dr_{pre}}{dt} = -\frac{r_{pre}}{\tau_+} + \sum_k \delta(t - t_{pre}^k)$$
$$\frac{dr_{post}}{dt} = -\frac{r_{post}}{\tau_-} + \sum_k \delta(t - t_{post}^k)$$

가중치 갱신:
$$\Delta w = A_+ r_{pre} \cdot \delta(t - t_{post}) - A_- r_{post} \cdot \delta(t - t_{pre})$$

이 공식화는 스파이크 열 전체에서 실시간으로 STDP를 적분하며, pair-based 창의 연속 시간 구현이다. 뒤에 나올 삼중(triplet) STDP 확장과도 호환된다. $\square$

## 🧪 실험·광유전학 증거

**창 모양의 약물 의존성 (Bhatt et al. 2009 등)**
- APV (NMDA 차단): STDP 완전 소실 → 창이 NMDA 의존적
- Nifedipine (L형 VGCC 차단): τ₋ 단축, LTD 구역 축소 → 전압 의존성 Ca²⁺ 채널이 post 선행 LTD에 기여

**체내(in vivo) 창 확인 (Celikel et al. 2004)**
쥐 배럴 피질에서 휘스커 자극의 타이밍을 제어하여 수용장 이동을 관찰. 자극 순서(A→B vs. B→A)에 따라 STDP 예측과 일치하는 방향으로 피질 반응이 변화.

**역행 활동전위 차단 실험**
Letzkus et al. (2006): 수상돌기 bAP 차단(A형 K⁺ 채널 강화)으로 STDP 창이 비정상화. bAP의 수상돌기 전파가 τ₊를 결정하는 중심 요소임을 확인.

## 🌉 설명적 간극

STDP 창 함수는 *두 뉴런 간 단일 시냅스*에서 스파이크 타이밍과 가중치 변화의 관계를 정확하게 기술한다. 그러나 이 기술은 몇 가지 중요한 것을 설명하지 못한다:

1. **다입력 통합**: 실제 뉴런은 수천 개의 입력을 동시에 받는다. 수천 개 페어의 STDP 기여가 어떻게 비선형적으로 합산되는지는 창 함수만으로 예측 불가.

2. **발화율 의존성**: 창 함수는 페어당 정의되나, 고빈도(>30 Hz) 발화 시 연속 페어들이 중첩 상호작용을 일으킨다. 단순 pair-based 공식은 이를 정확히 재현 못 한다 (→ triplet STDP 필요).

3. **기억 경험**: 창 함수가 특정 패턴을 학습한다 해도, "배웠다"는 1인칭 경험은 창 함수 방정식의 범위 밖이다.

## 🧬 횡단 원리

**지수 감쇠와 "흔적"**: 지수 함수는 "과거 사건의 기억"이 시간에 따라 기하급수적으로 사라지는 구조다. STDP 창의 지수 형태는 신경 시스템이 최근 사건에 지수적으로 가중치를 주고 오래된 사건을 감쇠시키는 일반 원리의 표현이다. 이는 강화학습의 "자격 흔적(eligibility trace)"과 수학적으로 동일한 구조다.

**비대칭과 안정성**: 순 LTD 편향($A_- > A_+$ 또는 $\tau_- > \tau_+$)은 시스템이 "기본값으로 약화"하는 메커니즘이다. 시냅스 항상성(Ch2-06)의 스케일링과 함께, STDP의 내재적 약화 편향이 과활성을 억제하는 이중 안전장치를 형성한다.

## 🪞 1인칭

기억의 창은 얼마나 좁은가? STDP 창의 ±20 ms는 인간 지각의 시간 분해능과 비교해 보면 흥미롭다 — 시각 자극의 최소 인지 간격이 30~50 ms, 청각은 2~5 ms. 우리의 "동시"라는 지각 판단이 수십 ms의 통합 창을 가진 것처럼, STDP 창도 뇌가 "인과적 동시성"을 정의하는 시간 창이다. 그러나 STDP 창의 17 ms는 하나의 시냅스의 이야기 — 지각의 시간 창은 수많은 시냅스 상호작용의 창발적 산물이다.

## 📐 예측·반증

1. **온도 의존성 예측**: 지수 시간 상수(τ)는 이온 채널 동역학에 의존하므로 온도 감소 시 τ가 늘어나야 한다(Q₁₀ ≈ 2~3). 검증: 저온(25°C vs. 37°C)에서 창 폭 비교.

2. **CaMKII 억제 시 LTP 창 소실**: CaMKII 억제제(KN-93) 처리 시 $\Delta t > 0$ LTP가 없어지고 $\Delta t < 0$ LTD는 유지되어야 한다.

3. **τ₊ vs. NMDA 개방 시간 상수 일치**: NMDA 글루타메이트 결합 후 탈감수 시간 상수를 독립 측정했을 때 τ₊와 유의하게 일치해야 한다.

4. **pair-based 모델의 빈도 예측 실패**: 10 Hz 이상에서 pair-based 모델은 실제 가소성을 과소 또는 과대 예측해야 한다. Sjostrom et al. (2001)에서 확인됨.

## 🤔 다음 질문

STDP 창의 수학적 구조가 밝혀졌다면 — 이 창이 어떤 *계산*을 수행하는가? "pre가 post보다 먼저 발화하면 강화된다"는 단순 사실을 넘어, 이 타이밍 규칙이 입력 공간에서 어떤 구조를 학습하고, 어떻게 가중치 분포를 자기조직화하는가? → [다음: STDP의 계산적 의미](./03-stdp-computation.md)

---

## 📚 연습문제

🟢 **기초**
$A_+ = 0.005$, $\tau_+ = 17$ ms, $A_- = 0.00525$, $\tau_- = 25$ ms인 STDP 창 함수에서, $\Delta t = +8$ ms와 $\Delta t = -8$ ms일 때 각각 $\Delta w$를 손으로 계산하라(소수 5자리까지). 두 값의 크기를 비교해 비대칭을 확인하라.

<details>
<summary>해설</summary>

**$\Delta t = +8$ ms (pre 선행, LTP 구역):**
$$\Delta w = A_+ \cdot e^{-\Delta t/\tau_+} = 0.005 \times e^{-8/17}$$
$$= 0.005 \times e^{-0.4706} = 0.005 \times 0.6247 = \mathbf{0.003124}$$

**$\Delta t = -8$ ms (post 선행, LTD 구역):**
$$\Delta w = -A_- \cdot e^{+\Delta t/\tau_-} = -0.00525 \times e^{-8/25}$$
$$= -0.00525 \times e^{-0.3200} = -0.00525 \times 0.7261 = \mathbf{-0.003812}$$

**비대칭 비율:**
$$\frac{|\Delta w_{LTD}|}{|\Delta w_{LTP}|} = \frac{0.003812}{0.003124} \approx 1.22$$

즉 같은 8 ms 간격에서 LTD가 LTP보다 약 22% 더 크다. 이는 $A_-/A_+ = 1.05$와 $\tau_-/\tau_+ = 1.47$의 복합 효과다.

</details>

---

🟡 **심화**
창 함수 $\Delta w(\Delta t)$를 $-\infty$에서 $+\infty$까지 적분하면 "균일 랜덤 페어에서의 순 효과"가 된다. $A_+ = A_-$이고 $\tau_+ = \tau_-$인 대칭 창의 순 효과를 계산하라. 그 다음 $A_- = 1.05 A_+$, $\tau_- = 1.47 \tau_+$인 Bi & Poo 파라미터로 순 효과를 비교해 비대칭 의미를 논하라.

<details>
<summary>해설</summary>

**대칭 창($A_+ = A_- = A$, $\tau_+ = \tau_- = \tau$):**
$$\int_{-\infty}^{+\infty} \Delta w(\Delta t)\, d\Delta t = \int_0^\infty A e^{-\Delta t/\tau}\, d\Delta t - \int_{-\infty}^0 A e^{\Delta t/\tau}\, d\Delta t$$
$$= A\tau - A\tau = 0$$
→ 대칭 창에서 랜덤 페어의 순 효과는 정확히 0.

**비대칭 창(Bi & Poo 파라미터):**
$$\int_0^\infty A_+ e^{-\Delta t/\tau_+}\, d\Delta t = A_+ \tau_+ = 0.005 \times 17 = 0.085$$
$$\int_{-\infty}^0 A_- e^{\Delta t/\tau_-}\, d\Delta t = A_- \tau_- = 0.00525 \times 25 = 0.13125$$
$$\text{순 효과} = 0.085 - 0.13125 = -0.04625 \quad (<0, \text{ 순 LTD})$$

→ 비대칭 창은 랜덤 입력에서 순 약화를 만들어 시냅스 폭주를 방지하는 내재적 안정화 메커니즘이다. 이 속성이 없으면 포아송 입력에서 모든 시냅스가 포화 강화된다.

</details>

---

🔴 **논문 비평**
STDP 창 함수를 두 지수함수($e^{-\Delta t/\tau}$)로 표현하는 것이 "선택"임에 주의하라. Froemke & Dan (2002)은 삼중 스파이크 상호작용이 pair-based 지수 예측과 크게 다른 결과를 낸다고 보고했다. 이 결과가 지수 창 함수 모델의 어떤 가정을 위반하는지 설명하고, 삼중 상호작용을 포함하기 위해 창 함수를 어떻게 확장해야 하는지 수학적으로 제안하라.

<details>
<summary>해설</summary>

**위반되는 가정 — 선형 중첩(linearity of superposition):**
지수 창 함수 모델은 스파이크 열에서 모든 pair의 $\Delta w(\Delta t)$가 *독립적으로* 합산된다고 가정한다. 즉:
$$\Delta w_{total} = \sum_{i,j} \Delta w(\Delta t_{ij})$$
이 "pair independence" 가정이 핵심이다.

Froemke & Dan (2002)이 보인 것: 세 스파이크(pre-pre-post 또는 pre-post-post) 상호작용에서, 세 번째 스파이크의 효과가 단순히 pair 합산으로 예측되는 값과 다르다. 특히 **직전 스파이크가 이후 스파이크의 효과를 억제(suppression)**한다.

**확장 제안 — triplet 항 추가:**
$$\Delta w = A_+ r_1 \cdot \delta(t_{post}) + A_{++} r_2 \cdot \delta(t_{post}) - A_- \bar{r}_{post} \cdot \delta(t_{pre})$$
여기서 $r_1$은 pre 흔적, $r_2$는 post 흔적, $\bar{r}_{post}$는 post의 저속 흔적이다.

더 구체적으로, Pfister & Gerstner (2006) 삼중 STDP:
- 느린 post 흔적 $\bar{r}_{post}$(τ_y > τ_+)을 LTP 항에 곱함: LTP = $A_{++} r_1 \bar{r}_{post}$
- 느린 pre 흔적 $\bar{r}_{pre}$(τ_x > τ_-)을 LTD 항에 곱함: LTD = $A_{--} r_{post} \bar{r}_{pre}$

이 확장으로 버스트(burst) 효과와 빈도 의존성을 pair-based 모델보다 정확하게 재현할 수 있다. 그러나 파라미터가 4→6개로 증가하여 피팅 복잡도도 상승한다.

</details>

---

🧩 **Principle** — STDP 창은 $\Delta w = A_+ e^{-\Delta t/\tau_+}$ (LTP)와 $-A_- e^{\Delta t/\tau_-}$ (LTD)의 비대칭 지수 함수다. 창의 폭(τ)은 NMDA 채널 역학과 Ca²⁺ 감쇠 시간에서, 비대칭($A_- > A_+$, $\tau_- > \tau_+$)은 랜덤 입력에서 자동 안정화를 보장하는 설계에서 비롯된다.

🌉 **Boundary** — 지수 창 함수는 두 뉴런 간 *단일 페어* 수준의 기술이다. 수천 입력의 동시 통합, 고빈도 버스트에서의 비선형 중첩, 세포 유형별 창 다양성은 이 공식 하나로 포착되지 않는다.

🪞 **Experience** — τ ≈ 17~25 ms는 인간이 "동시"로 경험하는 창과 비슷한 시간 척도다. 그러나 "동시성의 느낌"이 수많은 STDP 창의 합산 효과인지, 아니면 다른 수준의 처리인지는 해명되지 않았다.

---

<div align="center">

[◀ 이전: STDP의 발견](./01-stdp-discovery.md) · [📚 README](../README.md) · [STDP의 계산적 의미: 다음 ▶](./03-stdp-computation.md)

</div>
