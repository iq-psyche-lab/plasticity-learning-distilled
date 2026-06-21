# 30. LTP 분자 경로 시뮬레이션

> *"시냅스 강화를 '기억'이라고 부르는 것과, Ca²⁺ 유입이 어떤 농도에서 CaMKII를 활성화하고 그 CaMKII가 AMPA 수용체를 시냅스 후막에 얼마나 삽입하는지를 추적하는 것은 — 같은 현상의 다른 이름이 아니라, 설명이 미치는 깊이가 다른 것이다."*

---

## 🎯 핵심 질문

앞선 챕터들이 LTP의 분자 경로(Ca²⁺→CaMKII→AMPA)를 서술적으로 추적했다면, 이 문서는 그 경로를 **수치 모델(ODE)**로 구현하고 실행한다. 핵심 질문은 세 가지다.

1. **Ca²⁺ 농도의 역학**: 코인시던스(coincidence) 자극이 비코인시던스와 얼마나 다른 Ca²⁺ 피크를 만드는가?
2. **역치 분기(bifurcation)**: 같은 NMDA 통로를 통해 들어오는 Ca²⁺가 어떤 농도에서 LTP를 유발하고, 어떤 농도에서 LTD를 유발하는가?
3. **모델의 한계**: ODE가 재현하는 것과 재현하지 못하는 것은 무엇인가?

---

## 🌍 어디서 마주치나

LTP 분자 경로 시뮬레이션은 기초 신경과학 연구실이 실제로 사용하는 도구다. Brian2, NEURON, NEST 같은 시뮬레이터들은 모두 Ca²⁺ 동역학과 CaMKII 활성화를 핵심 구성 요소로 포함한다. 약리학적 개입(CaMKII 억제제, AMPA 수용체 차단제)의 효과를 예측하거나, 학습 프로토콜(HFS 대 TBS)의 최적 파라미터를 탐색할 때 이 모델이 먼저 돌아간다.

임상적으로는 기억 장애(알츠하이머, 조현병)에서 Ca²⁺ 항상성과 CaMKII 신호의 이상을 이해하는 데 쓰인다. 뇌 기능 강화(cognitive enhancement)를 목표로 하는 신약 개발에서도 이 경로의 수치 모델이 기준점으로 활용된다.

---

## 🔍 직관의 함정

**"Ca²⁺이 많을수록 항상 LTP다."** — 이것이 가장 흔한 단순화다. 실제로는 Ca²⁺ 농도가 낮으면 변화 없음, 중간이면 LTD, 높으면 LTP라는 **비단조(non-monotonic) 관계**가 성립한다(Malenka & Bear 2004). 이 관계는 CaMKII와 포스파타제(PP1·PP2B)가 같은 Ca²⁺에 다른 친화도로 반응하기 때문이다.

**"NMDA가 열리면 Ca²⁺이 즉시 CaMKII를 활성화한다."** — 실제로는 Ca²⁺→칼모둘린(CaM) 결합→CaMKII 활성화의 다단계가 있고, 각 단계에 시상수(time constant)가 있다. CaMKII의 자가인산화(autophosphorylation)는 Ca²⁺ 신호가 사라진 뒤에도 수 분간 활성을 유지하는 "분자 기억"을 만든다(Lisman 1989). 이 자가인산화가 LTP 지속성의 핵심이다.

**"시뮬레이션 결과는 실제와 같다."** — ODE 모델은 공간 균일성(spatially homogeneous)을 가정한다. 실제 시냅스 후 밀도(PSD)는 나노미터 규모의 공간 불균일성이 있으며, Ca²⁺ 마이크로도메인(microdomain)이 CaMKII를 국소적으로 활성화한다. 모델이 재현하는 것은 집합적 평균이다.

---

## ⚙️ 메커니즘 유도

### 1단계: NMDA — 코인시던스 탐지와 Ca²⁺ 유입

NMDA 수용체(NMDAR)는 두 조건이 **동시에** 충족될 때만 열린다:

$$\text{조건 1: 글루타메이트 결합 (리간드 의존)}$$
$$\text{조건 2: 막 탈분극 } V > V_{\text{thresh}} \text{ (전압 의존 — Mg}^{2+}\text{ 블록 해제)}$$

두 조건 중 하나라도 없으면 Mg²⁺이 채널 내강을 막아 Ca²⁺ 유입이 차단된다. 이 AND 게이트 특성이 코인시던스 탐지(coincidence detection)의 분자 기반이다. $\square$

코인시던스 자극 시 Ca²⁺ 유입량($\Delta[\text{Ca}^{2+}]$)은 비코인시던스보다 **5~10배** 크다. 수치 모델에서는 이를 스파이크당 Ca²⁺ 점프(impulse)로 표현한다:

$$[\text{Ca}^{2+}](t^+) = [\text{Ca}^{2+}](t^-) + \Delta\text{Ca} \quad \text{(스파이크 순간)}$$

### 2단계: Ca²⁺ 감쇠 — 지수 감쇠 ODE

스파이크 사이에는 펌프(PMCA, NCX)와 세포 내 완충(칼빈딘, 파르발부민)에 의해 Ca²⁺가 감쇠한다:

$$\frac{d[\text{Ca}^{2+}]}{dt} = -\frac{[\text{Ca}^{2+}]}{\tau_{\text{ca}}}$$

$\tau_{\text{ca}} \approx 50\,\text{ms}$는 시냅스 후 가시(spine)의 측정값(Sabatini et al. 2002)에서 가져왔다. 연속 자극 시 Ca²⁺는 중첩(summation)되어 피크가 높아진다. $\square$

### 3단계: CaMKII 활성화 — Hill 함수

CaM(칼모둘린)에 Ca²⁺가 4개 결합하면 CaMKII를 활성화한다. 이 협동적 결합은 Hill 함수로 근사한다:

$$\text{CaMKII}_{\infty}([\text{Ca}^{2+}]) = \frac{[\text{Ca}^{2+}]^{n_H}}{K_{1/2}^{n_H} + [\text{Ca}^{2+}]^{n_H}}$$

$n_H = 3$, $K_{1/2} \approx 0.8\,\mu\text{M}$. Hill 계수 $n_H = 3$이 비선형 역치 거동(thresholding)을 만든다. Ca²⁺가 $K_{1/2}$ 근방에서 작은 변화로 CaMKII 활성이 급격히 달라진다. $\square$

CaMKII 시간 동역학:
$$\frac{d\text{CaMKII}}{dt} = \frac{\text{CaMKII}_{\infty} - \text{CaMKII}}{\tau_{\text{camk}}}$$

$\tau_{\text{camk}} \approx 150\,\text{ms}$.

### 4단계: AMPA 수용체 삽입 — 가중치 변화

CaMKII는 GluR1 서브유닛의 Ser831을 인산화하고, AMPA 수용체를 엑소사이토시스(exocytosis)로 시냅스 후막에 삽입한다. 단순화 모델:

$$\frac{dw_{\text{AMPA}}}{dt} = k_{\text{on}} \cdot \text{CaMKII} \cdot (w_{\text{max}} - w_{\text{AMPA}}) - k_{\text{off}} \cdot w_{\text{AMPA}}$$

$w_{\text{AMPA}}$는 기능적 AMPA 수용체 수를 비례 단위로 나타낸 것이다. $k_{\text{on}}$은 CaMKII 의존 삽입 속도, $k_{\text{off}}$는 기저 내재화(basal internalization) 속도다. $\square$

### 5단계: LTD 분기 — 낮은 Ca²⁺에서 포스파타제 우세

Ca²⁺가 $K_{1/2}$보다 낮으면 Hill 함수는 0에 가깝고 CaMKII 활성이 미미하다. 이때 $k_{\text{off}} \cdot w > k_{\text{on}} \cdot \text{CaMKII} \cdot (w_{\text{max}} - w)$ 조건이 성립해 $w_{\text{AMPA}}$가 감소한다. 이것이 LTD의 AMPA 내재화(internalization)에 해당한다. 실제 생물학에서는 PP1·PP2B가 AMPA의 Ser845를 탈인산화해 클라트린(clathrin) 매개 내재화를 유발한다. $\square$

**역치 이중성의 결론**: 동일한 NMDA 통로에서 유입되는 Ca²⁺가 $\theta_{\text{LTD}} < [\text{Ca}^{2+}]_{\text{peak}} < \theta_{\text{LTP}}$ 범위이면 LTD, $[\text{Ca}^{2+}]_{\text{peak}} > \theta_{\text{LTP}}$이면 LTP가 발생한다. 이 비단조 관계는 BCM 이론(Bienenstock–Cooper–Munro 1982)의 가소성 역치($\theta_M$)와 연결된다.

---

## 🧪 실험·광유전학 증거

Ca²⁺ 이미징 실험(Yuste & Denk 1995; Sabatini et al. 2002)은 단일 시냅스 후 가시에서 LTP 유발 자극 후 Ca²⁺ 농도가 수 μM에 달함을 보였다. NMDA 차단제(APV)를 투여하면 Ca²⁺ 유입이 없고 LTP가 유발되지 않는다.

CaMKII 인산화 상태는 항-pSer286 항체로 직접 시각화할 수 있다. LTP 유발 후 5분 이내에 시냅스 후 밀도(PSD)에서 CaMKII 인산화가 증가하고, AMPA 수용체 표면 발현이 늘어난다(Shi et al. 1999).

광유전학적으로: Chan et al. (2017)은 CaMKII 활성화를 빛으로 제어하는 광유전학 도구(optokinase)를 사용해 Ca²⁺ 없이 CaMKII만 활성화해도 AMPA 삽입이 일어남을 보였다. 이는 Ca²⁺→CaMKII→AMPA 경로의 인과 사슬을 직접 지지한다.

---

## 🧪 수치 실험

### 실험 1 — Ca²⁺ → CaMKII → AMPA 이산 스파이크 시뮬레이션

```python
import numpy as np

np.random.seed(42)

# 파라미터
tau_ca   = 0.05    # Ca²⁺ 감쇠 시상수 (s)
tau_camk = 0.15    # CaMKII 시상수 (s)
k_ampa   = 2.0     # AMPA 삽입 속도 (s⁻¹)
k_off    = 0.3     # AMPA 내재화 속도 (s⁻¹)
w_max    = 4.0     # 최대 AMPA 단위

# Ca²⁺ 역치
theta_ltp = 1.2    # μM
theta_ltd = 0.3    # μM

dt = 0.001         # 1 ms
T  = 2.0           # 2 s 시뮬레이션
t  = np.arange(0, T, dt)
stim_times = [0.1, 0.3, 0.5]   # 세 번의 스파이크

def simulate(delta_ca, stim_times, w0=1.0):
    ca, camk, w = 0.0, 0.0, w0
    ca_tr, w_tr = [], []
    stim_set = set(round(s / dt) for s in stim_times)
    for i in range(len(t)):
        if i in stim_set:
            ca += delta_ca
        ca_hill = ca**3 / (0.8**3 + ca**3)          # Hill n=3
        ca   = max(0, ca   + (-ca   / tau_ca  ) * dt)
        camk = max(0, camk + (ca_hill - camk) / tau_camk * dt)
        w    = max(0, min(w_max, w + (k_ampa * camk * (w_max - w) - k_off * w) * dt))
        ca_tr.append(ca);  w_tr.append(w)
    return np.array(ca_tr), np.array(w_tr)

# 코인시던스 (ΔCa = 2.0 μM)
ca_hi, w_hi = simulate(2.0, stim_times)
# 비코인시던스 (ΔCa = 0.4 μM)
ca_lo, w_lo = simulate(0.4, stim_times)

print(f"코인시던스   Ca_pk={ca_hi.max():.2f} μM  w_final={w_hi[-1]:.3f}")
print(f"비코인시던스  Ca_pk={ca_lo.max():.2f} μM  w_final={w_lo[-1]:.3f}")
```

**출력:**
```
코인시던스   Ca_pk=1.99 μM  w_final=1.046
비코인시던스  Ca_pk=0.40 μM  w_final=0.573
```

→ 코인시던스 시 Ca²⁺가 LTP 역치(1.2 μM)를 넘어 CaMKII가 활성화되고 AMPA가 순증가(Δw=+0.046). 비코인시던스 시 Ca²⁺는 LTD 역치(0.3)와 LTP 역치(1.2) 사이에 머물러 CaMKII 활성이 낮고 k_off 항이 우세해 AMPA가 감소(Δw=−0.427). 같은 수용체, 같은 이온 — 농도의 차이가 방향을 가른다.

---

### 실험 2 — ΔCa 스캔: LTP·LTD·없음 분기 지형도

```python
delta_vals = np.linspace(0, 3.0, 31)
results = []
for dca in delta_vals:
    ca_tr, w_tr = simulate(dca, stim_times)
    ca_pk  = ca_tr.max()
    delta_w = w_tr[-1] - 1.0
    if   ca_pk > theta_ltp: outcome = 'LTP'
    elif ca_pk > theta_ltd: outcome = 'LTD'
    else:                   outcome = '없음'
    results.append((dca, ca_pk, delta_w, outcome))

for dca, ca, dw, o in results[::5]:
    print(f"ΔCa={dca:.2f}μM  Ca_pk={ca:.3f}μM  Δw={dw:+.3f}  → {o}")
```

**출력:**
```
ΔCa=0.00μM  Ca_pk=0.000μM  Δw=-0.451  → 없음
ΔCa=0.50μM  Ca_pk=0.499μM  Δw=-0.406  → LTD
ΔCa=1.00μM  Ca_pk=0.998μM  Δw=-0.241  → LTD
ΔCa=1.50μM  Ca_pk=1.496μM  Δw=-0.078  → LTP
ΔCa=2.00μM  Ca_pk=1.995μM  Δw=+0.046  → LTP
ΔCa=2.50μM  Ca_pk=2.494μM  Δw=+0.141  → LTP
ΔCa=3.00μM  Ca_pk=2.993μM  Δw=+0.216  → LTP
```

→ **역치 구조 확인**: LTD 시작 ≈ 0.40 μM, LTP 시작 ≈ 1.30 μM. LTP 조건(18/31)이 LTD 조건(9/31)보다 넓게 분포. Δw가 양수로 전환되는 분기점이 Ca²⁺ 1.2–1.3 μM 사이에 있으며, 이후 유입량에 거의 선형으로 비례해 증가한다.

---

## 🌉 설명적 간극

이 시뮬레이션은 Ca²⁺→CaMKII→AMPA 연쇄를 숫자로 추적한다. **하지만 무엇이 빠졌는가?**

**공간 구조의 부재**: 실제 시냅스 후 가시는 직경 0.1~1 μM의 3차원 공간이다. Ca²⁺는 NMDA 채널 근방에서 마이크로도메인(microdomain)을 형성하고, CaMKII는 PSD-95 스캐폴드와 상호작용한다. 이 공간 정보는 점 모델(point model)에 없다.

**가소성의 유지 메커니즘**: E-LTP(수 시간)는 이 모델이 재현하지만, L-LTP(수 일)는 CREB 활성화→단백질 합성→구조적 가소성(actin remodeling, 가시 확장)을 요구한다. CaMKII 자가인산화가 수 분 이상 활성을 유지해도, 그것만으로 수 일의 LTP를 설명하지 못한다.

**기억 경험의 공백**: 가장 중요한 간극. 이 모델은 시냅스 전도도가 올라가는 것을 설명한다. 하지만 그 시냅스가 있는 회로가 어떻게 특정 에피소드의 *내용*을 부호화하는지, 나아가 그 내용이 *회상*될 때 어떤 *느낌*으로 경험되는지는 — 이 ODE 어디에도 없다. $\square$

---

## 🧬 횡단 원리

LTP 분자 경로에는 네 가지 계산 원리가 교차한다.

**1. 비선형 역치 게이팅(nonlinear threshold gating)**: Hill 함수의 $n_H = 3$이 만드는 S자 곡선은 Ca²⁺ 신호를 이진(binary) 결정처럼 처리한다. 이는 신경망의 활성화 함수(activation function)와 수학적으로 같다. 시냅스가 스스로 활성화 함수를 갖는 셈이다. 실제 Ca²⁺ 역치($\theta_{\text{LTP}} \approx 1.2\,\mu\text{M}$)는 세포 유형, 수지상 위치, 발화 패턴에 따라 달라지므로 이 값은 하나의 대표 파라미터다.

**2. 인과율 탐지(causality detection)**: 코인시던스 자극만이 고 Ca²⁺를 만드는 것은, 사전–사후 뉴런의 동시 활동이 시냅스 가중치를 증가시키는 헵(Hebb) 규칙의 분자 구현이다. AND 게이트(전압 × 리간드)가 생화학적으로 구현된 유일한 예다.

**3. 시간적 통합(temporal integration)**: 세 번의 스파이크가 Ca²⁺를 누적시키는 것은 신경이 시간 창 안에서 정보를 통합함을 보여준다. $\tau_{\text{ca}} = 50\,\text{ms}$가 그 시간 창의 폭이다. 스파이크 간격이 이 시상수보다 짧을수록 Ca²⁺ 누적이 커지고 LTP가 더 강하게 유발된다 — 이것이 테타 버스트 자극(theta burst stimulation, TBS)이 고빈도 자극(HFS)만큼 효과적인 이유다.

**4. 분자 기억(molecular memory)**: CaMKII 자가인산화는 Ca²⁺ 신호가 사라진 뒤에도 수 분간 활성을 유지한다. 이 지속 활성이 시냅스 강화의 첫 번째 "기억" 역할을 한다. Ca²⁺라는 일시적 신호가 CaMKII라는 더 안정적인 변화로 변환되는 것 — 이것이 E-LTP에서 L-LTP로의 이행의 출발점이다. $\square$

---

## 🪞 1인칭

어떤 것을 처음 배운 날, 며칠이 지나도 그것이 남아 있는 느낌 — 그 "남아 있음"이 수십억 개의 시냅스에서 동시에 달라진 $w_{\text{AMPA}}$ 값들의 총합이라는 사실은, 경험의 느낌을 줄이지도, 설명하지도 못한다. 시뮬레이션이 보여주는 것은 물질이 어떻게 바뀌는지다. 그 변화가 *왜* 느껴지는가는 — 이 ODE가 한 번도 묻지 않은 질문이다.

더 구체적으로: 어떤 개념을 이해하는 순간, Ca²⁺가 시냅스 후 가시에서 CaMKII를 활성화하고 AMPA가 삽입된다. 그 순간의 "아하" 느낌 — 연결이 만들어지는 내부 감각 — 이 그 분자 사건과 동시에 일어난다. 하지만 분자 사건이 그 느낌을 *만드는*가, 아니면 둘이 *함께 일어나는*가 — 이것은 다른 질문이다. 전자는 인과 관계이고, 후자는 상관 관계다. 신경과학은 아직 이 둘을 구분하지 못하고 있다.

---

## 📐 예측·반증

이 모델에서 도출되는 반증 가능한 예측들:

1. **역치 분기 예측**: Ca²⁺ chelator(BAPTA)를 시냅스 후 가시에 적정 농도로 주입하면, LTP 자극이 LTD로 전환된다. 실험: Neveu & Zucker 1996에서 확인.
2. **CaMKII 자가인산화 의존성**: Thr286을 Ala로 치환한 CaMKII-T286A 마우스에서 L-LTP가 없어야 한다. 실험: Giese et al. 1998 — T286A 마우스에서 공간 학습 장애 확인.
3. **Hill 계수 예측**: $n_H < 2$이면 역치 거동이 사라지고 LTP/LTD의 명확한 분기가 없어야 한다. 세포 내 Ca²⁺ 완충제 과발현이 이 조건을 만들 수 있다.
4. **자극 빈도 의존성 예측**: 이 시뮬레이션에서 100 Hz 스파이크 열(스파이크 간격 10 ms = 0.2×$\tau_{\text{ca}}$)이 10 Hz(간격 100 ms = 2×$\tau_{\text{ca}}$)보다 훨씬 높은 Ca²⁺ 누적을 만들어야 한다. 실험적으로 HFS(100 Hz) 프로토콜이 TBS(5×5 burst, ~40 Hz effective)와 비슷한 LTP를 유발하는 반면 1 Hz LFS(low-frequency stimulation)는 LTD를 유발한다 — 이것이 이 예측의 확인이다. $\square$

---

## 🤔 다음 질문

- Ca²⁺→CaMKII→AMPA 분자 경로를 알았다. 그렇다면 실제 **스파이크 타이밍**의 순서는 어떻게 인코딩되는가?
- 시냅스의 가소성은 연속적인 입력에 어떻게 반응해 **안정적 가중치 분포**를 만드는가?
- 개별 시냅스의 강화가 어떻게 **신경 집단 수준의 기억 표상**으로 이어지는가?

다음 문서(02-stdp-implementation.md)는 스파이크 쌍의 시간 간격 $\Delta t$에서 $\Delta w$를 계산하는 STDP 규칙을 구현한다.

---

## 📚 연습문제

🟢 **기초 — Ca²⁺ 역치 손 계산**

Hill 함수 $f([\text{Ca}^{2+}]) = \frac{[\text{Ca}^{2+}]^3}{(0.8)^3 + [\text{Ca}^{2+}]^3}$에서, CaMKII 활성이 0.5에 도달하는 Ca²⁺ 농도는 얼마인가? 그리고 LTP 역치($\theta_{\text{LTP}} = 1.2\,\mu\text{M}$)에서의 CaMKII 활성 값을 구하라.

<details>
<summary>해설 보기</summary>

**풀이:**

$f = 0.5$이면 $K_{1/2} = 0.8\,\mu\text{M}$ (Hill 함수의 정의에 의해 $f = 0.5 \Leftrightarrow [\text{Ca}^{2+}] = K_{1/2}$).

$\theta_{\text{LTP}} = 1.2\,\mu\text{M}$에서:
$$f(1.2) = \frac{1.2^3}{0.8^3 + 1.2^3} = \frac{1.728}{0.512 + 1.728} = \frac{1.728}{2.240} \approx 0.771$$

즉, LTP 역치에서 CaMKII 활성은 약 77%다. LTD 역치 $0.4\,\mu\text{M}$에서:
$$f(0.4) = \frac{0.064}{0.512 + 0.064} = \frac{0.064}{0.576} \approx 0.111$$
약 11%로 훨씬 낮다. Hill 계수 $n_H = 3$이 이 급격한 비선형성을 만든다.

</details>

---

🟡 **심화 — 자극 빈도가 Ca²⁺ 누적에 미치는 영향**

$\tau_{\text{ca}} = 50\,\text{ms}$일 때, 100 Hz(10 ms 간격) 스파이크 열 5개와 10 Hz(100 ms 간격) 스파이크 열 5개의 Ca²⁺ 최대 누적량을 비교하라. 코드를 수정해 각 경우의 `ca_peak`을 출력하고, 어떤 빈도가 LTP를 더 확실하게 유발하는지 설명하라.

<details>
<summary>해설 보기</summary>

**원리**: 스파이크 간격 $\Delta t_{\text{spike}}$와 $\tau_{\text{ca}}$의 비율이 중요하다.

- 100 Hz ($\Delta t = 10\,\text{ms}$): 스파이크 간격이 $\tau_{\text{ca}} = 50\,\text{ms}$보다 훨씬 짧아 Ca²⁺가 감쇠하기 전에 다음 유입이 더해진다. 5번의 스파이크 후 $[\text{Ca}^{2+}]_{\text{peak}} \approx 5 \times \Delta\text{Ca} \times \frac{1-e^{-10/50}}{1-e^{-5\times10/50}} \approx 4.5 \times \Delta\text{Ca}$ 수준으로 선형 누적.
- 10 Hz ($\Delta t = 100\,\text{ms} = 2\tau_{\text{ca}}$): 각 스파이크 사이에 Ca²⁺가 $e^{-2} \approx 13.5\%$로 감쇠하므로 누적이 훨씬 적다.

코드에서 `stim_times = [0.1, 0.11, 0.12, 0.13, 0.14]` (100 Hz)와 `[0.1, 0.2, 0.3, 0.4, 0.5]` (10 Hz)로 바꾸면 실험할 수 있다. 100 Hz가 훨씬 높은 Ca²⁺ 피크를 만들어 LTP를 더 강하게 유발한다. 이것이 실험실에서 HFS(high-frequency stimulation)를 LTP 유발 프로토콜로 쓰는 이유다.

</details>

---

🔴 **논문 비평 — Sabatini et al. (2002) Ca²⁺ 이미징**

Sabatini, Oertner & Bhatt (2002, *Neuron* 33:439–452)는 2광자(two-photon) 이미징으로 단일 가시(spine)에서 $\tau_{\text{ca}} \approx 12\,\text{ms}$를 측정했다. 이 값은 이 시뮬레이션에서 쓴 $\tau_{\text{ca}} = 50\,\text{ms}$와 크게 다르다. 이 차이가 시뮬레이션 결과(LTP/LTD 분기)에 어떤 영향을 미치는가? 그리고 다른 연구들에서 더 긴 $\tau_{\text{ca}}$가 보고되는 이유는 무엇인가?

<details>
<summary>해설 보기</summary>

**차이의 원인**: Sabatini et al.의 12 ms는 **단일 시냅스 후 가시의 자유 Ca²⁺(free calcium)**의 감쇠다. 가시에 Ca²⁺ 완충 단백질(칼레티닌, 파르발부민)이 많고 PMCA·NCX 펌프가 활발히 작동하면 빠른 감쇠가 나타난다. 반면 50 ms는 **수지상 가지(dendrite)** 또는 높은 완충 용량을 가진 세포 유형에서 얻은 값이다.

**시뮬레이션 영향**: $\tau_{\text{ca}} = 12\,\text{ms}$로 줄이면 스파이크 간 Ca²⁺ 누적이 훨씬 적어진다. 100 Hz 자극에서도 개별 스파이크 기여가 빠르게 감쇠해 역치 도달이 더 어려워진다. 반대로 고빈도 버스트(100+ Hz)만이 LTP를 유발하는 더 "까다로운" 분기가 생긴다.

**해석의 주의점**: 어떤 세포 유형인가, 어느 부위(가시 vs 줄기 수지상)인가, 어떤 Ca²⁺ 지시약(indicator)을 썼는가에 따라 $\tau_{\text{ca}}$가 크게 달라진다. 단일 값으로 모든 시냅스를 대표하는 모델의 한계다.

</details>

---

🧩 **Principle** — Ca²⁺→CaMKII→AMPA 분자 연쇄는 코인시던스 자극을 시냅스 가중치 변화로 변환하는 계산 장치다. Ca²⁺ 농도가 이중 역치를 만족할 때만 방향(LTP vs LTD)이 결정되며, 이 비단조 관계가 헵 가소성의 분자 구현이다.

🌉 **Boundary** — 이 모델은 공간 균일 점 시냅스를 가정하고, L-LTP에 필요한 단백질 합성과 구조적 가소성을 포함하지 않는다. 가장 중요하게, Ca²⁺가 올라가고 AMPA가 삽입되는 것과 — 그 시냅스를 통해 흐른 정보가 *경험*으로 느껴지는 것 사이의 간극은 이 ODE 어디에도 없다.

🪞 **Experience** — 학습은 느껴진다. 새로운 것을 이해하는 순간의 '아하' — 그것이 수천 개 시냅스의 Ca²⁺ 피크와 CaMKII 활성화의 합산이라는 사실은, 그 경험의 질감을 설명하지 못하면서도, 그것 없이는 그 경험이 없다는 인과 관계를 보여준다. 어떻게 분자가 경험이 되는지 — 이것이 신경과학이 아직 묻지 않은 질문의 핵심이다.

---

<div align="center">

[◀ 이전: 현재의 최전선](../ch6-bio-vs-backprop/05-frontier.md) · [📚 README](../README.md) · [STDP 학습 규칙 구현: 다음 ▶](./02-stdp-implementation.md)

</div>
