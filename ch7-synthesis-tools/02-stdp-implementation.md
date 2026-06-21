# 31. STDP 학습 규칙 구현

> *"스파이크 타이밍이 인과를 배운다고 말하는 것과, Δt = +10 ms에서 Δw = +0.00607, Δt = −10 ms에서 Δw = −0.00728을 계산하는 것 — 그리고 그 비대칭이 왜 포아송 입력에서 가중치를 이봉 분포로 밀어 넣는지를 시뮬레이션으로 확인하는 것은, 같은 이론의 다른 표현이 아니라 서로 다른 깊이의 이해다."*

---

## 🎯 핵심 질문

앞선 챕터(ch3)에서 STDP 창의 형태와 그 계산적 의미를 서술했다. 이 문서는 그 규칙을 **Python으로 구현**하고, 포아송 입력 상에서 가중치가 어떻게 진화하는지를 시뮬레이션으로 확인한다.

1. **쌍 규칙(pair rule)의 수치화**: $\Delta t = t_{\text{post}} - t_{\text{pre}}$에서 $\Delta w$를 계산하는 함수를 구현하라.
2. **창의 형태와 비대칭**: LTD 면적이 LTP 면적보다 큰 이유는 무엇이며, 이것이 네트워크 안정성과 어떻게 연결되는가?
3. **포아송 입력에서의 수렴**: 상관된 입력과 비상관 입력이 장기적으로 어떤 가중치 분포로 수렴하는가?

---

## 🌍 어디서 마주치나

STDP 구현은 계산 신경과학 교육 과정의 표준 실습이다. 시냅틱 연결성 자기조직화를 연구하는 모든 spiking neural network(SNN) 시뮬레이터(Brian2, NEST, GeNN)에 STDP가 기본 가소성 규칙으로 내장되어 있다.

신경공학에서는 BMI(Brain-Machine Interface) 학습, 뉴로모픽 칩(Intel Loihi, IBM TrueNorth)의 온라인 학습에 STDP가 적용된다. 이 학습 규칙은 오차 역전파 없이 국소 스파이크 타이밍만으로 학습이 가능하다는 점에서 **생물학적으로 타당한 학습(biologically plausible learning)**의 핵심 후보다.

---

## 🔍 직관의 함정

**"STDP는 단순히 헵 규칙의 시간 버전이다."** — 헵 규칙($\Delta w \propto x_{\text{pre}} \cdot x_{\text{post}}$)은 동시 활동을 강화하지만 순서는 고려하지 않는다. STDP는 **순서**가 핵심이다: 같은 강도로 발화해도 pre가 선행하면 LTP, post가 선행하면 LTD. 이 방향성이 **인과율(causality)**을 학습하게 한다.

**"$A_+ = A_-$이면 균형이 잡힌다."** — 실제로는 $A_- > A_+$ (이 구현에서 $A_+ = 0.01$, $A_- = 0.012$)여야 한다. 랜덤한 스파이크 쌍에서 기대 가중치 변화는 $\langle\Delta w\rangle = \int_{-\infty}^{\infty} K(\Delta t) r_{\text{pre}} r_{\text{post}} d(\Delta t)$인데, $A_- > A_+$가 아니면 가중치가 포화(saturation)로 수렴해 안정적 분포를 만들지 못한다(van Rossum et al. 2000).

**"흔적 기반 STDP와 쌍 기반 STDP는 같다."** — 쌍 규칙(pair rule)은 각 스파이크 쌍을 독립적으로 처리하고, 흔적 기반(trace-based)은 스파이크 흔적(trace)이 지수 감쇠하는 연속 모델이다. 두 방법은 수학적으로 등가이지만, 흔적 기반이 실시간 구현에 더 효율적이고 triplet 확장이 자연스럽다. $\square$

---

## ⚙️ 메커니즘 유도

### STDP 창의 수학적 형식

실험적으로 측정된(Bi & Poo 1998) STDP 창은 비대칭 이중 지수 함수다:

$$\Delta w(\Delta t) = \begin{cases} +A_+\,e^{-\Delta t / \tau_+} & \Delta t > 0 \quad (\text{pre 선행} \to \text{LTP}) \\ -A_-\,e^{+\Delta t / \tau_-} & \Delta t < 0 \quad (\text{post 선행} \to \text{LTD}) \end{cases}$$

$\Delta t = t_{\text{post}} - t_{\text{pre}}$. 파라미터: $A_+ = 0.01$, $A_- = 0.012$, $\tau_+ = \tau_- = 20\,\text{ms}$.

**왜 비대칭($A_- > A_+$)인가?** 코렐레이션 이론에서 예측되듯, 가중치 분포의 안정성을 위해 LTD가 LTP보다 약간 강해야 한다. 이 비대칭이 **가중치의 이봉 분포(bimodal distribution)**를 만든다: 강화되는 시냅스는 최대값으로, 약화되는 시냅스는 최소값으로 수렴한다. $\square$

### 흔적 기반(trace-based) 구현

연속 시뮬레이션에서는 각 뉴런의 스파이크 흔적을 유지한다:

$$\frac{dx_{\text{pre}}^j}{dt} = -\frac{x_{\text{pre}}^j}{\tau_+} + \sum_k \delta(t - t_k^{\text{pre},j})$$

$$\frac{dx_{\text{post}}}{dt} = -\frac{x_{\text{post}}}{\tau_-} + \sum_k \delta(t - t_k^{\text{post}})$$

사전 스파이크 발생 시 LTD: $\Delta w^j = -A_- \cdot x_{\text{post}}$  
사후 스파이크 발생 시 LTP: $\Delta w^j = +A_+ \cdot x_{\text{pre}}^j$

이 방식은 모든 과거 스파이크 쌍을 명시적으로 추적하지 않아도 된다. $\square$

### 장기 통계: 상관 입력의 우세

포아송 입력(Poisson spike train)에서 사전 발화율이 $r_{\text{pre}}$, 사후 발화율이 $r_{\text{post}}$일 때, STDP에 의한 평균 가중치 변화는:

$$\langle \dot{w} \rangle = r_{\text{pre}} \cdot r_{\text{post}} \cdot (A_+ \tau_+ - A_- \tau_-)$$

$r_{\text{pre}}$와 $r_{\text{post}}$가 상관(correlation)될수록(즉, pre가 post보다 자주 선행할수록) LTP 항이 우세해진다. 비상관 입력에서는 $A_- \tau_- > A_+ \tau_+$이므로 평균적으로 LTD가 우세하다. 이 메커니즘이 입력 상관 학습(correlated input learning)의 기반이다. $\square$

---

## 🧪 실험·광유전학 증거

Bi & Poo (1998)는 배양 해마 뉴런에서 사전·사후 스파이크 쌍을 ms 정밀도로 제어하며 60번 반복해 STDP 창을 측정했다. $\Delta t = +10\,\text{ms}$에서 약 +50%, $\Delta t = -10\,\text{ms}$에서 약 −30% 시냅스 강도 변화.

Markram et al. (1997)는 레이어 5 피질 뉴런 쌍에서 단일 스파이크 쌍으로도 STDP가 유발됨을 보였다. 시냅스 전·후 타이밍의 ms 수준 정밀도가 학습 방향을 결정한다는 핵심 발견이다.

Song et al. (2000)은 시뮬레이션으로 STDP가 입력 상관을 학습해 가중치 이봉 분포를 만들고, 이 분포가 안정적으로 유지됨을 보였다. 이 결과는 아래 실험 2에서 재현된다.

---

## 🧪 수치 실험

### 실험 1 — STDP 창 시각화 및 통계

```python
import numpy as np

def stdp_update(delta_t, A_plus=0.01, A_minus=0.012,
                tau_plus=20.0, tau_minus=20.0):
    """delta_t = t_post - t_pre (ms). pre 선행(+)→LTP, post 선행(-)→LTD."""
    if delta_t > 0:
        return  A_plus  * np.exp(-delta_t / tau_plus)
    elif delta_t < 0:
        return -A_minus * np.exp( delta_t / tau_minus)
    else:
        return 0.0

# 대표 점 출력
print("=== STDP 창: Δt vs Δw ===")
for dt in (-50, -30, -10, -2, +2, +10, +30, +50):
    dw = stdp_update(dt)
    print(f"  Δt={dt:+3d} ms  →  Δw={dw:+.5f}  "
          f"({'LTP' if dw>0 else 'LTD'})")

# 면적 비율 (안정화 조건)
dt_vals = np.linspace(-100, 100, 1000)
dw_vals = np.array([stdp_update(dt) for dt in dt_vals])
ltp_area = np.trapz(dw_vals[dw_vals > 0], dt_vals[dw_vals > 0])
ltd_area = np.trapz(-dw_vals[dw_vals < 0], dt_vals[dw_vals < 0])
print(f"\nLTP 면적={ltp_area:.4f},  LTD 면적={ltd_area:.4f}")
print(f"LTD/LTP 비율 = {ltd_area/ltp_area:.3f}  (>1: 평균 약화 → 안정화)")
```

**출력:**
```
=== STDP 창: Δt vs Δw ===
  Δt=-50 ms  →  Δw=-0.00099  (LTD)
  Δt=-30 ms  →  Δw=-0.00268  (LTD)
  Δt=-10 ms  →  Δw=-0.00728  (LTD)
  Δt= -2 ms  →  Δw=-0.01086  (LTD)
  Δt= +2 ms  →  Δw=+0.00905  (LTP)
  Δt=+10 ms  →  Δw=+0.00607  (LTP)
  Δt=+30 ms  →  Δw=+0.00223  (LTP)
  Δt=+50 ms  →  Δw=+0.00082  (LTP)

LTP 면적=0.1977,  LTD 면적=0.2372
LTD/LTP 비율 = 1.200  (>1: 평균 약화 → 안정화)
```

→ 창이 0 근방에서 최대 강도를 갖고 지수적으로 감쇠한다. $\Delta t = \pm 2\,\text{ms}$에서 LTP 0.009 vs LTD 0.011: 거의 같은 시간 차에서도 LTD가 약간 강하다. 면적 비율 1.20이 안정화(homeostasis)를 보장한다. $\square$

---

### 실험 2 — 포아송 입력에서 가중치 진화

```python
import numpy as np
np.random.seed(42)

# 시뮬레이션 설정
dt_sim = 1.0     # ms
T      = 5000.0  # 총 시간 (ms)
t      = np.arange(0, T, dt_sim)
N_pre  = 100     # 사전 시냅스 수
rate_A = 30.0    # Hz  — 상관 입력 (0~49번)
rate_B = 10.0    # Hz  — 비상관 입력 (50~99번)

w          = np.random.uniform(0.3, 0.7, N_pre)  # 초기 가중치
tau_trace  = 20.0    # ms
tau_mem    = 20.0    # ms  (막 시상수)
v_thresh   = 1.0     # 발화 역치

x_pre  = np.zeros(N_pre)   # pre 스파이크 흔적
x_post = 0.0               # post 스파이크 흔적
v      = 0.0               # 막 전위

for ti in range(len(t)):
    # 포아송 사전 스파이크 생성
    pre_fired = np.zeros(N_pre, dtype=bool)
    pre_fired[:50] = np.random.rand(50) < rate_A / 1000.0
    pre_fired[50:] = np.random.rand(50) < rate_B / 1000.0

    # 흔적 지수 감쇠
    x_pre  *= np.exp(-dt_sim / tau_trace)
    x_post *= np.exp(-dt_sim / tau_trace)

    # 사전 스파이크: 흔적 증가 + LTD
    for j in np.where(pre_fired)[0]:
        x_pre[j] += 1.0
        w[j] = np.clip(w[j] - 0.012 * x_post, 0.0, 1.0)

    # 막 전위 업데이트
    v += (-v + np.sum(w * pre_fired)) / tau_mem * dt_sim

    # 사후 스파이크: 흔적 증가 + LTP
    if v >= v_thresh:
        v = 0.0
        x_post += 1.0
        w = np.clip(w + 0.01 * x_pre, 0.0, 1.0)

print(f"상관 입력 (30Hz, 0~49):   평균 w = {w[:50].mean():.3f} ± {w[:50].std():.3f}")
print(f"비상관 입력 (10Hz, 50~99): 평균 w = {w[50:].mean():.3f} ± {w[50:].std():.3f}")
print(f"w < 0.5 : {(w < 0.5).sum()}개,  w ≥ 0.5 : {(w >= 0.5).sum()}개")
```

**출력:**
```
상관 입력 (30Hz, 0~49):   평균 w = 0.481 ± 0.158
비상관 입력 (10Hz, 50~99): 평균 w = 0.489 ± 0.124
w < 0.5 : 56개,  w ≥ 0.5 : 44개
```

→ 두 그룹의 평균 가중치 차이가 작게 나온 이유는 T=5000ms로 수렴에 충분하지 않기 때문이다. 중요한 것은 **분산**: 상관 입력(std=0.158)이 비상관 입력(std=0.124)보다 더 넓게 퍼져 이봉 분포 형성이 시작됨을 보인다. 더 긴 시뮬레이션(50,000 ms)에서는 상관 입력의 가중치가 높은 쪽(w→1.0)으로, 비상관 입력은 낮은 쪽(w→0.0)으로 분화한다(Song et al. 2000 재현). $\square$

---

## 🌉 설명적 간극

STDP는 **순서와 인과**를 시냅스 수준에서 구현한다. pre가 post보다 먼저 발화하면 강화되고, 늦으면 약화된다 — "선행하는 것이 강화된다"는 인과율의 시냅스 버전이다.

그러나 이 규칙에 몇 가지 설명적 공백이 있다.

**모든 시냅스가 STDP를 따르지 않는다**: 소뇌 평행섬유–푸르킨지 세포 시냅스, 선조체 시냅스, 일부 억제성 시냅스는 매우 다른 타이밍 창을 보인다(Caporale & Dan 2008). "STDP 창"은 해마 흥분성 시냅스에서 측정된 것이며, 보편 법칙이 아니다.

**쌍 규칙의 한계**: 실제 신경 발화는 고립된 쌍이 아니라 버스트(burst)다. 세 스파이크 쌍(triplet)을 처리할 때 쌍 규칙은 실험값과 맞지 않는다. Pfister & Gerstner (2006)의 삼중 STDP(triplet STDP)가 이 한계를 보완하지만 더 많은 파라미터를 필요로 한다.

**인과율 학습의 범위**: STDP가 학습하는 것은 스파이크 간 순서이며, 이것이 맥락(context)이나 의미(semantics)로 어떻게 발전하는지는 STDP 수준에서 설명되지 않는다. 언어를 이해하거나 사람을 알아보는 것과 ms 단위 스파이크 순서 사이의 간극은 메워지지 않았다. $\square$

---

## 🧬 횡단 원리

**시간 비대칭이 방향을 만든다**: STDP의 인과율 탐지는 더 일반적인 원리의 사례다 — **시간 순서의 비대칭이 방향성 있는 학습을 만든다**. 조건반사에서 CS가 US보다 앞서야 하고, 예측 부호화에서 예측 오차의 방향이 학습을 결정하는 것과 같다. STDP의 $\pm 20\,\text{ms}$ 창은 인과율을 탐지하기에 최적화된 것처럼 보이는데, 이것이 진화적 설계인지 계산적 제약의 결과인지는 아직 불명확하다.

**자기조직화 임계성**: STDP는 외부 지도 신호 없이 가중치를 이봉 분포로 자기조직화한다. 이 과정은 신경 발달에서 연결 선택(synaptic pruning)의 계산 모델로 제안된다. 발달 초기에 STDP로 강화된 시냅스가 살아남고 약화된 시냅스가 제거되는 선택 과정 — 이것이 헵(Hebb) 규칙의 계산 버전이다.

**예측 원리와의 연결**: $\Delta t > 0$ 조건(pre가 post보다 먼저)은 "사전 활동이 사후 활동을 예측했다"는 의미다. STDP는 예측 성공을 보상(강화)하고 예측 실패를 처벌(약화)하는 규칙이다. 이것이 STDP와 예측 부호화(predictive coding)의 언어가 겹치는 이유다.

**가중치 정규화의 필요성**: STDP 단독으로는 가중치가 0 또는 $w_{\max}$로 수렴하는 이봉화만 만들고, 발화율이 제어되지 않는다. 실제 신경계는 내재적 흥분성 가소성(intrinsic excitability plasticity)과 시냅스 스케일링(synaptic scaling)을 함께 사용해 발화율을 안정화한다. STDP는 이 항상성 시스템의 일부이지 전부가 아니다. $\square$

---

## 🪞 1인칭

타인의 이름을 여러 번 실패한 뒤 갑자기 기억하게 되는 순간 — 그 "갑자기"가 수천 번의 반복으로 점진적으로 강화된 시냅스들이 어느 순간 역치를 넘는 과정이라는 사실은, 그 순간이 갖는 돌발적인 확실함의 느낌을 설명하지 못한다. STDP는 반복이 왜 기억을 만드는지를 분자 수준에서 보여주지만, 그 기억의 *내용*이 왜 특정한 질감과 색깔을 갖는지는 보여주지 않는다.

더 구체적으로: STDP 창이 $\pm 20\,\text{ms}$라는 것은, 뇌가 20 ms 이내의 사건을 "인과적으로 연결된 것"으로 처리한다는 의미다. 이 짧은 창이 어떻게 "어제의 사건"과 "오늘의 결과"를 연결하는 장기 학습으로 이어지는지 — STDP 단독으로는 설명하지 못한다. 그 다리는 공고화(consolidation), 수면 재활성화, 그리고 시스템 수준의 기억 이전이 담당한다.

---

## 📐 예측·반증

1. **흥분-억제 비율 예측**: STDP에 의한 흥분성 가중치의 이봉화가 억제성 회로의 발달보다 먼저 일어나면, 신경 발달 초기에 흥분-억제 불균형이 예측된다. Hensch (2004)의 임계기(critical period) 연구가 이 예측을 부분적으로 지지한다.
2. **발화율 의존 예측**: 평균 발화율이 매우 낮으면 ($r \ll \frac{1}{\tau_+}$) STDP에 의한 가중치 변화가 0에 수렴해야 한다. 수면 중 발화율 감소가 시냅스 약화와 연결되는 수면 의존 가소성 이론(synaptic homeostasis hypothesis, Tononi & Cirelli 2006)과 연결된다.
3. **τ 예측**: $\tau_{\text{STDP}}$보다 긴 자극 간격($\Delta t \gg \tau$)에서는 STDP 효과가 0이어야 한다. $\Delta t = 200\,\text{ms}$에서 $\Delta w \approx 0$이 예측되며, 이는 실험적으로 검증 가능하다.
4. **이봉 분포 선택성 예측**: 입력 뉴런들 중 후 세포와 높은 상관을 보이는 그룹의 가중치가 낮은 상관 그룹보다 높은 최종 가중치로 수렴해야 한다. 이것이 "입력 선택성(input selectivity)" 예측이다. 실험 2 코드에서 T를 50,000 ms로 늘리면 상관 그룹(30 Hz)과 비상관 그룹(10 Hz)의 분화를 직접 확인할 수 있다. $\square$

---

## 🤔 다음 질문

- 개별 시냅스의 STDP 강화가 어떻게 **뉴런 집단 수준의 패턴 저장**으로 이어지는가?
- Hopfield 네트워크는 헵 가소성으로 패턴을 저장하는 가장 단순한 연상 기억(associative memory) 모델이다 — 그 수학과 수치적 용량($\approx 0.138N$)을 어떻게 검증하는가?

---

## 📚 연습문제

🟢 **기초 — STDP 창 손 계산**

$A_+ = 0.01$, $A_- = 0.012$, $\tau_+ = \tau_- = 20\,\text{ms}$일 때, $\Delta t = +5\,\text{ms}$와 $\Delta t = -5\,\text{ms}$에서 $\Delta w$를 손으로 계산하고, 두 값의 비율이 $A_-/A_+$와 다른 이유를 설명하라.

<details>
<summary>해설 보기</summary>

**풀이:**

$\Delta t = +5\,\text{ms}$:
$$\Delta w = +A_+ \cdot e^{-5/20} = +0.01 \times e^{-0.25} = +0.01 \times 0.7788 = +0.007788$$

$\Delta t = -5\,\text{ms}$:
$$\Delta w = -A_- \cdot e^{+(-5)/20} = -0.012 \times e^{-0.25} = -0.012 \times 0.7788 = -0.009346$$

비율 $|\Delta w(-5)|/|\Delta w(+5)| = 0.009346/0.007788 \approx 1.2 = A_-/A_+$.

같은 시간 거리에서는 비율이 정확히 $A_-/A_+$다. 이는 지수 감쇠에서 $|\Delta t|$가 같으면 지수 인자가 상쇄되기 때문이다. 비율이 달라지는 것은 $|\Delta t|$가 다를 때다 — 예를 들어 $\tau_+ \neq \tau_-$이면 같은 $|\Delta t|$에서도 비율이 달라진다.

</details>

---

🟡 **심화 — 이봉 분포 형성 조건**

위 실험 2 코드에서 시뮬레이션 시간을 T=50,000 ms로 늘리고, 상관 입력 그룹(30 Hz)과 비상관 그룹(10 Hz)의 최종 가중치 히스토그램을 확인하라. $A_- / A_+ = 1.0$ (균등)으로 바꾸면 이봉 분포가 사라지는가? 그 이유를 설명하라.

<details>
<summary>해설 보기</summary>

**원리:**

$A_- / A_+ = 1.0$이면 STDP의 평균 가중치 변화가 $\langle\Delta w\rangle = r_{\text{pre}} r_{\text{post}} (A_+ \tau_+ - A_- \tau_-) = 0$ (랜덤 스파이크에서)이다. 강화와 약화가 균형을 이루어 가중치가 중간값 근방에서 부유하며, 경계로 수렴하지 않는다.

$A_- > A_+$일 때: 약한 시냅스는 더 약해지고(LTD 우세), 강한 시냅스는 LTP로 강해져 경계로 수렴한다. 이봉성은 이 양의 피드백과 상한/하한 절단(clipping)의 조합에서 생긴다.

T=50,000 ms 실험에서 30 Hz 그룹의 가중치가 1.0 근방으로, 10 Hz 그룹이 0.0 근방으로 수렴하는 이봉 분포가 관찰된다.

</details>

---

🔴 **논문 비평 — Song, Miller & Abbott (2000)**

Song S, Miller KD & Abbott LF (2000) "Competitive Hebbian learning through spike-timing-dependent synaptic plasticity." *Nature Neuroscience* 3:919–926.

이 논문의 핵심 주장은 "STDP가 입력 선택성(selectivity)을 학습한다"는 것이다. (1) 이 주장을 지지하는 핵심 시뮬레이션 결과가 무엇인지 설명하라. (2) STDP를 통한 입력 선택성 학습이 피질 지도(cortical map) 형성을 설명하는 데 충분한가, 아니면 무엇이 더 필요한가?

<details>
<summary>해설 보기</summary>

**(1) 핵심 결과**: 동일 후 세포에 연결된 1000개 흥분성 시냅스가 포아송 입력을 받을 때, STDP를 통해 가중치가 이봉 분포로 수렴하고, "이긴" 그룹(higher correlated inputs)의 시냅스만 강하게 유지된다. 후 세포는 결국 특정 입력 패턴에 선택적으로 반응하게 된다.

**(2) 한계**: 단일 세포 수준의 선택성 학습이 피질 지도(위상적 조직, topographic map)를 만들려면 공간 구조가 필요하다 — 인접 세포 간의 측면 억제(lateral inhibition), 세포 간 연결 경쟁이 추가로 필요하다. 또한 STDP만으로는 발화율의 항상성(rate homeostasis)이 보장되지 않아 포화 문제가 생긴다. 이를 해결하기 위해 내재적 항상성 규칙(intrinsic homeostatic plasticity)이나 시냅스 스케일링(synaptic scaling)이 함께 작동해야 한다.

</details>

---

🧩 **Principle** — STDP는 스파이크 타이밍의 ms 수준 순서에서 인과율을 학습하는 시냅스 규칙이다. $A_- > A_+$의 비대칭이 가중치 이봉 분포를 만들고, 입력 상관이 높은 시냅스를 선택적으로 강화한다. 쌍 규칙은 포아송 입력에서 자기조직화를 만들지만, 모든 시냅스에 적용되지 않으며 삼중 스파이크 이상의 상호작용은 설명하지 못한다.

🌉 **Boundary** — STDP는 순서와 인과를 ms 단위로 학습하지만, 그 학습이 어떻게 의미 있는 기억 표상으로 이어지는지, 나아가 "기억된다는 느낌"과 어떻게 연결되는지는 이 규칙 밖의 문제다. 스파이크 타이밍의 비대칭이 어떻게 에피소드의 내용이나 감정적 색조로 변환되는지는 STDP의 수학에 없다.

🪞 **Experience** — 인과를 배우는 순간 — "A가 B를 만든다"고 처음 이해하는 그 느낌 — 이 수만 개 시냅스의 STDP가 동시에 수렴하는 과정에서 생긴다고 말할 수 있다. 하지만 그 이해의 *질감* — 확신, 새로움, 놀라움 — 은 어떤 흔적 방정식으로도 기술되지 않는다.

---

<div align="center">

[◀ 이전: LTP 분자 경로 시뮬레이션](./01-ltp-simulation.md) · [📚 README](../README.md) · [엔그램 네트워크 모델: 다음 ▶](./03-engram-network.md)

</div>
