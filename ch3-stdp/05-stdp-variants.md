# 15. STDP의 한계와 변형

> **단순 쌍(pair-based) 규칙은 시작점이었다 — 빈도 의존성 실패가 삼중·전압 의존 변형을 낳았고, 생리적 다양성이 "보편 STDP"라는 개념을 해체했다.**

## 🎯 핵심 질문

Bi & Poo (1998)의 페어 기반 STDP 규칙은 두 스파이크 쌍의 타이밍만으로 가소성을 예측한다. 그러나 실제 신경 활동은 단순 페어가 아닌 복잡한 스파이크 열(spike train)로 구성된다. 페어 기반 규칙이 어떤 상황에서 실패하는가? 이를 극복하기 위해 어떤 변형 모델이 제안되었으며, 각 모델은 무엇을 설명하고 무엇을 여전히 못 하는가?

## 🌍 어디서 마주치나

- **고빈도 테타닉 자극(HFS)**: 100 Hz 자극이 LTP를 유도하는 고전 프로토콜. 단순 페어 STDP로는 이 고빈도 상황의 가소성을 정확히 예측 못 한다.
- **소뇌 푸르킨예 세포**: 복잡 스파이크(complex spike)와 단순 스파이크(simple spike)의 상호작용이 페어 공식을 넘는 가소성을 생성한다.
- **줄무늬체(striatum)**: D1/D2 도파민 수용체 비율에 따라 STDP 창 형태가 다르고, 도파민 조절이 필수적이다.
- **뉴로모픽 하드웨어**: 삼중 STDP를 하드웨어에 구현하려면 페어보다 많은 상태 변수가 필요하므로, 효율적 근사가 설계 과제가 된다.

## 🔍 직관의 함정

**함정 1 — "STDP는 빈도와 무관한 타이밍 규칙이다"**
페어 기반 STDP는 순수히 $\Delta t$에만 의존한다고 말한다. 그러나 스파이크 열에서 빈도가 달라지면 같은 $\Delta t$에서도 다른 결과가 나온다. 이것은 페어 공식의 실패가 아니라 "비선형 스파이크 상호작용"이 페어 공식에 없기 때문이다.

**함정 2 — "더 복잡한 모델이 더 좋다"**
삼중 STDP나 전압 의존 모델은 더 많은 데이터를 재현하지만 파라미터도 더 많다. 더 많은 파라미터 = 더 나은 이론이 아니다. 설명력 증가가 파라미터 수 증가를 정당화하는지 따져야 한다.

**함정 3 — "STDP 변형들이 모두 같은 것을 설명한다"**
삼중 STDP(Pfister & Gerstner 2006), 전압 의존 STDP(Clopath et al. 2010), 칼슘 기반 모델(Graupner & Brunel 2012)은 서로 다른 현상을 주요 목표로 삼는다. 하나가 다른 것을 "대체"하는 것이 아니라 서로 다른 측면을 설명하는 보완적 접근이다.

## ⚙️ 메커니즘 유도

### 페어 기반 STDP의 빈도 의존성 실패

Sjostrom, Turrigiano & Nelson (2001)의 결정적 실험: 같은 $\Delta t = +10$ ms(pre 선행)에서 자극 빈도만 변화시켰을 때:

| 자극 빈도 | 결과 |
|-----------|------|
| 0.1 Hz | 변화 없음 (단순 페어) |
| 1 Hz | 경미한 LTD |
| 10 Hz | 경미한 LTP |
| 40 Hz | 강한 LTP |

페어 기반 STDP는 $\Delta t = +10$ ms에서 항상 LTP를 예측한다. 그러나 저빈도(0.1~1 Hz)에서 LTD 또는 무변화가 관찰된다 — 실패.

이 실패의 원인: 고빈도에서 스파이크가 연속적으로 일어날 때, *이전* 스파이크의 흔적이 남아 이후 페어에 영향을 준다. 페어 기반 모델은 페어 간 독립성을 가정하지만, 이것이 깨진다. $\square$

### 삼중 STDP (Pfister & Gerstner 2006)

Pfister & Gerstner (2006, *Journal of Neuroscience*)는 단일 페어 흔적에 *두 번째 느린 흔적*을 추가했다.

**삼중 모델의 흔적 변수:**

- $r_1$: pre 발화 직후 증가하는 빠른 흔적, $\tau_+$로 감쇠 (페어 기반과 동일)
- $r_2$: post 발화 직후 증가하는 빠른 흔적, $\tau_-$로 감쇠 (페어 기반 LTD에 사용)
- $\bar{r}_1$: pre 발화로 증가하는 느린 흔적, $\tau_x > \tau_+$로 감쇠
- $\bar{r}_2$: post 발화로 증가하는 느린 흔적, $\tau_y > \tau_-$로 감쇠

**가중치 갱신 규칙 (삼중):**

$$\Delta w_{LTP} = A_{2+} r_1(t_{post}) + A_{3+} r_1(t_{post}) \cdot \bar{r}_2(t_{post} - \epsilon)$$
$$\Delta w_{LTD} = -A_{2-} r_2(t_{pre}) - A_{3-} r_2(t_{pre}) \cdot \bar{r}_1(t_{pre} - \epsilon)$$

여기서 $A_{3+}$, $A_{3-}$가 삼중 상호작용 계수다. $\epsilon$은 미소 시간 선행.

**핵심 직관**: post 뉴런이 이미 최근에 발화한 적이 있으면($\bar{r}_2$ 값이 높으면), 다음 pre-post 쌍의 LTP 효과가 증폭된다. 이것이 버스트의 특별한 LTP 강화 효과를 설명한다. $\square$

**삼중 모델의 성취:**
- Sjostrom et al. (2001)의 빈도 의존성 재현
- 버스트 발화에서의 강화된 LTP
- BCM 이론(Bienenstock-Cooper-Munro)의 발화율 의존 가소성을 근사

**파라미터 증가**: 페어 기반 4개($A_+, A_-, \tau_+, \tau_-$) → 삼중 6~7개. Froemke & Dan (2002) 데이터 피팅에서 유의한 개선.

### 전압 의존 STDP — Clopath et al. (2010)

Clopath, Büsing, Vasilaki & Gerstner (2010, *Nature Neuroscience*)는 post 뉴런의 막 전위(membrane potential, $V_{post}$)를 직접 가소성 트리거로 사용하는 모델을 제안했다.

**핵심 아이디어:**
스파이크 타이밍 대신 막 전위 변화가 가소성을 결정. LTD는 pre 스파이크 도착 시점의 post 전위가 낮을 때, LTP는 post 전위가 높을 때(역행 활동전위 직후)에 일어난다.

**LTP 규칙 (Clopath):**
$$\frac{dw}{dt} = A_{LTP} \cdot \bar{x}_{pre}(t) \cdot [u_{post}(t) - \theta_{+}]_+ \cdot [\bar{u}_{post}(t) - \theta_{-}]_+$$

여기서:
- $\bar{x}_{pre}$: pre 스파이크의 저역 통과 필터(흔적)
- $u_{post}$: 순간 막 전위
- $\bar{u}_{post}$: 막 전위의 느린 평균
- $[\cdot]_+ = \max(0, \cdot)$ (정류 함수)
- $\theta_+$, $\theta_-$: LTP 임계 전위

**LTD 규칙 (Clopath):**
$$\frac{dw}{dt} = -A_{LTD} \cdot x_{pre}(t) \cdot [u_{post}(t) - \theta_{-}]_+$$

**이 모델이 설명하는 것:**
1. 전압 클램프 실험: post 전위를 고정하면 가소성이 전위에 따라 결정됨.
2. 스파이킹 패턴과 준-스파이킹(subthreshold) 막 전위 변화 모두 가소성에 기여.
3. 발화율 의존성 자연스럽게 포함 — 발화율이 높으면 평균 전위도 높아 LTP 조건 충족 빈도 증가. $\square$

**Clopath 모델의 한계:**
- 파라미터 더 많음 (7~8개)
- 막 전위 직접 측정 데이터에 피팅 필요
- 시냅스 전 세포의 가소성이 아닌 시냅스 후 뉴런 수준 모델

### Ca²⁺ 기반 모델 (Graupner & Brunel 2012)

Graupner & Brunel (2012)은 STDP의 공통 분모인 세포내 Ca²⁺ 동역학을 직접 모델링했다.

$$\tau_{Ca} \frac{d[\text{Ca}^{2+}]}{dt} = -[\text{Ca}^{2+}] + C_{pre} \sum_k \delta(t - t_{pre}^k) + C_{post} \sum_l \delta(t - t_{post}^l)$$

가소성 결정:
$$\frac{dw}{dt} = \begin{cases} \gamma_p (1 - w) & \text{if } [\text{Ca}^{2+}] > \theta_p \quad (\text{LTP}) \\ -\gamma_d \cdot w & \text{if } \theta_d < [\text{Ca}^{2+}] < \theta_p \quad (\text{LTD}) \\ 0 & \text{otherwise} \end{cases}$$

**장점**: 단 하나의 중간 변수(Ca²⁺)로 LTP와 LTD를 Ca²⁺ 역치 분리로 통합 설명. Bi & Poo 창 함수를 Ca²⁺ 역학의 귀결로 도출할 수 있다. $\square$

### 수치 실험

### 실험 5 — Pair vs Triplet STDP: 빈도 의존성 비교

```python
import numpy as np

np.random.seed(42)

# Pair-based vs Triplet STDP 빈도 의존성 비교
# Sjostrom et al. (2001) 실험 재현: Δt=+10ms 고정, 빈도 변화
# 예측: pair-based는 빈도 무관 LTP, triplet은 빈도 의존성 재현

# 페어 기반 STDP 파라미터
A_plus = 0.005
A_minus = 0.00525
tau_plus = 17.0   # ms
tau_minus = 25.0  # ms

# 삼중 STDP 추가 파라미터 (Pfister & Gerstner 2006 추정)
A3_plus = 0.006   # 삼중 LTP 계수
tau_y = 114.0     # ms (느린 post 흔적 시정수)

def pair_based_stdp(delta_t):
    """단순 페어 기반 STDP"""
    if delta_t > 0:
        return A_plus * np.exp(-delta_t / tau_plus)
    elif delta_t < 0:
        return -A_minus * np.exp(delta_t / tau_minus)
    return 0.0

def triplet_ltp_contribution(spike_times_pre, spike_times_post):
    """삼중 STDP LTP 항 (A3+ 삼중 기여 포함)"""
    total_dw = 0.0
    r1 = 0.0     # 빠른 pre 흔적
    r2_bar = 0.0  # 느린 post 흔적

    all_events = ([(t, 'pre') for t in spike_times_pre] +
                  [(t, 'post') for t in spike_times_post])
    all_events.sort()

    prev_t = 0.0
    for (t, ev_type) in all_events:
        dt = t - prev_t
        r1 *= np.exp(-dt / tau_plus)
        r2_bar *= np.exp(-dt / tau_y)

        if ev_type == 'pre':
            r1 += 1.0
        elif ev_type == 'post':
            # LTP: r1 (빠른 흔적) + A3+ * r1 * r2_bar (삼중)
            total_dw += A_plus * r1 + A3_plus * r1 * r2_bar
            r2_bar += 1.0
        prev_t = t

    return total_dw

# 빈도별 시뮬레이션 (Δt = +10 ms, 60 페어)
frequencies = [0.1, 1.0, 5.0, 10.0, 20.0, 40.0]
n_pairs = 60
delta_t_fixed = 10.0  # ms

print("=== Pair vs Triplet STDP: 빈도 의존성 비교 (Δt = +10 ms) ===")
print(f"{'빈도 (Hz)':>10} | {'Pair Δw (×N)':>14} | {'Triplet Δw':>12} | {'Triplet/Pair':>12}")
print("-" * 55)

pair_dw_single = pair_based_stdp(delta_t_fixed)  # 단일 페어 Δw

for freq in frequencies:
    isi = 1000.0 / freq  # ms (inter-spike interval)

    # Pair: N 페어의 단순 합산
    pair_dw_total = pair_dw_single * n_pairs

    # Triplet: 실제 스파이크 열에서 계산
    t_pre_spikes  = [i * isi for i in range(n_pairs)]
    t_post_spikes = [t + delta_t_fixed for t in t_pre_spikes]
    triplet_dw_total = triplet_ltp_contribution(t_pre_spikes, t_post_spikes)

    ratio = triplet_dw_total / pair_dw_total if pair_dw_total != 0 else float('inf')
    print(f"{freq:>10.1f} | {pair_dw_total:>+14.4f} | {triplet_dw_total:>+12.4f} | {ratio:>12.2f}")

print()
print("해석:")
print("  Pair STDP: 빈도에 무관하게 일정한 LTP (Δt>0이면 항상 같은 양)")
print("  Triplet:   고빈도에서 느린 post 흔적(r2_bar)이 누적 → 삼중 LTP 증폭")
print("  → 삼중 모델이 Sjostrom et al. (2001)의 빈도 의존 LTP를 재현")
print()
print("LTD 빈도 의존성 (Δt = -10 ms, 낮은 빈도에서 더 강한 LTD):")
delta_t_ltd = -10.0
pair_ltd = pair_based_stdp(delta_t_ltd)
for freq in [0.1, 1.0, 10.0, 40.0]:
    isi = 1000.0 / freq
    # 저빈도: 각 페어가 독립 → 단순 합 / 고빈도: 이전 LTD가 감소 방향
    # 단순화: 빈도 의존 LTD 크기 근사 (고빈도에서 saturation 가정)
    ltd_factor = 1.0 / (1.0 + freq / 20.0)  # 단순 포화 근사
    print(f"  빈도 {freq:>5.1f} Hz: Pair LTD = {pair_ltd*60:+.4f}, 근사 보정 = {pair_ltd*60*ltd_factor:+.4f}")
```

→ 페어 기반 STDP는 빈도에 무관하게 $\Delta t = +10$ ms에서 일정한 LTP를 예측한다. 삼중 STDP는 고빈도에서 느린 post 흔적($\bar{r}_2$)이 누적되어 LTP가 증폭됨으로써, Sjostrom et al. (2001)의 빈도 의존성 관찰을 정성적으로 재현한다.

### 생리적 다양성 — STDP가 모든 시냅스에서 같은가?

대답은 분명히 **아니다**. 뇌 영역, 세포 유형, 발달 단계, 신경조절 상태에 따라 STDP 창이 크게 다르다:

**해마 CA1 (흥분성-흥분성):**
- 표준 비대칭 창 (Bi & Poo 1998 형태)
- $|\tau_+| \approx 17$ ms, $|\tau_-| \approx 25$ ms

**신피질 (층에 따라 다름):**
- L5 피라미드-피라미드: Markram (1997) 형태 — 창이 좁음
- L2/3 수직 연결: 쌍방향 LTP 창이 보고됨 (Froemke et al.)

**소뇌 병렬 섬유-푸르킨예 세포 (PF-PC):**
- **반전된(anti-) STDP**: pre 선행 → LTD, post 선행 → LTP
- 운동 학습 오류 수정에서 "결합 선행(climbing fiber 이후 PF) = LTD" 논리

**줄무늬체 D1/D2 뉴런:**
- D1 뉴런: 표준 STDP + 도파민 조절이 LTP/LTD 방향 결정에 필수
- D2 뉴런: 창 모양이 다르고 역전될 수 있음

**발달 단계:**
- 발달 초기(critical period): 창이 넓고 가소성 강함
- 성숙 후: 창이 좁아지고 가소성 감소 (피크리노프리닌 perineuronal nets 역할) $\square$

이 다양성은 단일 "STDP 창 공식"이 보편적 규칙이 아님을 시사한다. 각 시냅스 유형은 기능에 맞게 조율된 자체 가소성 규칙을 갖는다.

### 억제성 시냅스의 STDP

흥분성 STDP와 달리, 억제성(GABAergic) 시냅스의 가소성은 훨씬 복잡하고 아직 덜 이해됨:
- Woodin et al. (2003): 억제성 시냅스에서 스파이크 타이밍이 가소성을 결정하지만, 흥분성과 규칙이 다름.
- 억제성 iSTDP: 보통 코인시던스에서 LTD, 비코인시던스에서 LTP — 이것이 흥분/억제 균형(E/I balance)을 유지하는 항상성 메커니즘으로 제안.
- Keck et al. (2017): 억제성 가소성이 흥분성 STDP의 안정화에 필수임을 체내 실험에서 확인.

## 🧪 실험·광유전학 증거

**Sjostrom, Turrigiano & Nelson (2001) — 빈도 의존성 실패의 확인**
시각 피질 L5 세포 쌍에서 자극 빈도와 타이밍을 독립 조작. Δt = +10 ms로 고정 시 빈도가 0.1→40 Hz로 증가함에 따라 LTD에서 강한 LTP로 전환 — 페어 기반 예측과 불일치.

**Froemke & Dan (2002) — 스파이크 억제 현상**
청각 피질 L2/3 세포에서 삼중 스파이크 시퀀스의 가소성이 단순 페어 합산으로 예측 안 됨. 직전 스파이크가 이후 스파이크의 효과를 억제(suppression) — 삼중 STDP 모델의 동기.

**Clopath et al. (2010) — 전압 의존 STDP의 예측력**
여러 포아송 통계 자극 조건에서 전압 의존 모델이 삼중 모델과 페어 모델을 능가하는 예측력. 특히 서로 다른 실험실에서 기록된 다양한 가소성 패턴을 단일 모델로 통합.

**Graupner & Brunel (2012) — Ca²⁺ 기반 통합**
Ca²⁺ 모델이 해마와 신피질 가소성 데이터를 공통 언어로 설명. 모델이 STDP 창뿐 아니라 칼슘 이미징 데이터도 재현.

## 🌉 설명적 간극

**변형 모델들이 남기는 핵심 미해결 문제:**

1. **원리의 통일성 부재**: 삼중 STDP, 전압 의존, Ca²⁺ 기반 모델이 각각 다른 현상을 잘 설명하지만, 이들을 통합하는 단일 원리가 없다. 생물학적 가소성의 "진정한" 계산 원리가 무엇인지 모르는 것 아닌가?

2. **in vitro-in vivo 간극**: 변형 모델 대부분이 체외 기록 데이터에 피팅됨. 체내의 복잡한 네트워크 활동(진동, 신경조절, 다중 입력 동시성)에서 어떤 변형이 지배적인지는 미해결.

3. **파라미터 증가의 위험**: 더 복잡한 모델은 더 많은 데이터를 피팅하지만, 과적합(overfitting) 위험도 증가한다. "설명"과 "피팅"의 경계가 불명확해진다.

4. **경험으로의 간극**: 어떤 변형 모델도 "배웠다"는 경험이나 "기억된다"는 느낌을 설명하지 않는다. 이것은 STDP와 그 변형들의 공통 한계다.

## 🧬 횡단 원리

**복잡성과 단순성의 긴장**: 과학은 더 적은 원리로 더 많은 현상을 설명하려 한다. STDP 변형의 역사는 "단순 페어 → 삼중 → 전압 의존 → Ca²⁺" 방향으로 복잡도가 증가했다. 그러나 이 복잡도 증가가 불가피한지, 아니면 더 단순한 원리가 있는지는 열린 질문이다.

**모델 다원주의**: 신경과학에서 하나의 "올바른" 가소성 모델보다 목적에 따른 최적 모델이 다를 수 있다는 인식이 증가하고 있다. 빠른 실시간 구현에는 페어 기반, 데이터 피팅에는 삼중, 이론 탐구에는 Ca²⁺ 모델이 적합할 수 있다.

**BCM 이론과의 연결**: Bienenstock-Cooper-Munro (1982) 발화율 가소성 이론은 발화율이 수정점(modification threshold)을 넘으면 LTP, 아래면 LTD가 된다고 예측한다. 삼중 STDP는 고빈도 발화에서 LTP를 강화함으로써 BCM의 발화율 의존성을 스파이크 레벨에서 근사한다. $\square$

## 🪞 1인칭

어떤 학습이 왜 다른 것보다 더 오래 기억되는가? 반복(고빈도)과 주의(신경조절)와 타이밍이 함께 작용할 때 기억이 깊어진다는 직관이 있다. STDP 변형들이 빈도, 전위, Ca²⁺을 각각 다루는 것은 이 직관의 서로 다른 단면을 잡으려는 시도다. 그러나 "집중하면 더 잘 기억된다"는 경험에는 주의의 느낌, 의지, 감정적 가중치가 있다 — 이것들은 어떤 STDP 변형 방정식에도 들어 있지 않다.

## 📐 예측·반증

1. **삼중 STDP 검증**: post-post-pre 삼중 시퀀스에서 두 번째 post 스파이크 이후의 LTD가 단일 post-pre 페어 예측보다 감소해야 한다($\bar{r}_1$ 누적으로 LTD 조건 변화).

2. **전압 클램프 예측**: post 뉴런을 -80 mV에 클램프하면 pre 스파이크는 LTD만 유도해야 하고, -50 mV에서는 LTP가 나타나야 한다 (전압 의존 STDP 예측).

3. **Ca²⁺ 킬레이터 STDP 소실**: BAPTA(Ca²⁺ 킬레이터)를 post 뉴런에 주입하면 STDP 창이 완전히 소실되어야 한다.

4. **신경조절물질 전환**: 아세틸콜린(ACh) 투여 시 신피질에서 STDP 창 형태가 넓어지거나 전환될 것 — 발달기 critical period에서 ACh 수준과 가소성 범위의 공변.

## 🤔 다음 질문

STDP와 그 변형들은 개별 시냅스 수준의 가소성 규칙을 정교화했다. 이제 더 큰 질문 — 이 시냅스 가소성들이 어떻게 함께 기억을 형성하는가 — 로 넘어간다. 기억의 물리적 흔적, 즉 엔그램(engram)이란 무엇이며, 어떻게 찾을 수 있는가? → [다음: 엔그램의 개념](../ch4-engram/01-engram-concept.md)

---

## 📚 연습문제

🟢 **기초**
Sjostrom et al. (2001)의 실험에서 $\Delta t = +10$ ms, 빈도 = 0.1 Hz와 40 Hz에서 각각 페어 기반 STDP의 예측값을 계산하라($A_+ = 0.005$, $\tau_+ = 17$ ms, 60회 자극). 두 경우 예측이 같은가? 이 결과가 왜 실험 데이터와 불일치하는지 설명하라.

<details>
<summary>해설</summary>

**페어 기반 STDP 계산:**

단일 페어 $\Delta t = +10$ ms에서:
$$\Delta w = A_+ \times e^{-10/17} = 0.005 \times e^{-0.588} = 0.005 \times 0.556 = 0.00278$$

60회 반복 (페어 기반 = 단순 합산, 빈도 무관):
$$\Delta w_{total} = 60 \times 0.00278 = +0.167$$

**0.1 Hz에서의 예측**: $60 \times 0.00278 = +0.167$ (LTP)
**40 Hz에서의 예측**: $60 \times 0.00278 = +0.167$ (LTP, 동일)

→ 페어 기반 모델은 두 빈도에서 정확히 같은 LTP를 예측한다.

**실험 데이터 vs. 예측 불일치:**
- 0.1 Hz 실제 결과: 변화 없음 또는 LTD → 페어 기반은 LTP 예측 → 실패
- 40 Hz 실제 결과: 강한 LTP → 페어 기반도 LTP 예측이지만 크기가 과소 → 부분 실패

**불일치 이유:**
1. 저빈도(0.1 Hz)에서 각 페어는 완전 독립이므로 개별 $\Delta w$가 가소성 임계값에 못 미친다 (협동성 부족). 실제로 수십 번 자극이 *빠른* 시간 내에 누적되어야 협동 LTP가 유도되는 생물학적 요건이 있다.
2. 고빈도(40 Hz)에서 스파이크 열의 연속 페어가 잔류 칼슘·흔적을 누적해 단순 합산보다 훨씬 큰 가소성 유도.
3. 삼중 STDP는 느린 흔적($\bar{r}_2$)의 누적으로 고빈도 LTP 증폭을 설명한다.

</details>

---

🟡 **심화**
소뇌 병렬 섬유-푸르킨예 세포(PF-PC) 시냅스는 "반전된 STDP(anti-STDP)"를 보인다: pre 선행 → LTD, post 선행 → LTP. 이것이 왜 소뇌의 운동 학습 논리에 적합한지 설명하라. 특히 (a) 등반 섬유(climbing fiber, CF) 신호가 어떤 역할을 하는지, (b) 이 반전이 어떻게 "오류 수정" 계산을 구현하는지, (c) 해마 STDP와 비교해 어떤 계산적 차이가 있는지를 포함하라.

<details>
<summary>해설</summary>

**(a) 등반 섬유(CF)의 역할:**
소뇌에서 CF는 하올리브핵(inferior olive)에서 오는 "오류 신호"를 전달한다. CF가 발화하면 푸르킨예 세포(PC)에 강력한 복합 스파이크(complex spike)가 유도된다 — 이것이 PC의 "post 스파이크"에 해당한다.

병렬 섬유(PF)는 과립 세포를 통해 PC로의 일반 감각-운동 정보를 전달 — 이것이 "pre 스파이크"에 해당.

**(b) 반전 STDP = 오류 수정:**
- PF(pre) → 이후 → CF(post): PF가 CF보다 먼저 발화(정상적 예측) → LTD → 이 입력 연결 약화
- CF(post) → 이후 → PF(pre) 없음 또는 CF 없이 PF만: LTP → 연결 강화

"PF 활성이 CF 오류를 예측하지 못했을 때" CF가 독립 발화 → LTP(이 PF 연결이 약했으므로 강화)
"PF 활성이 CF 직전에 있었을 때" → LTD(이 PF 패턴이 오류와 연관되므로 약화)

→ 반전 STDP는 "오류 유발 입력 억제" + "유용한 패턴 강화"의 오류 수정을 구현.

**(c) 해마 vs. 소뇌 계산적 차이:**
| 특성 | 해마 STDP | 소뇌 anti-STDP |
|------|-----------|----------------|
| LTP 조건 | pre 선행 | post(CF) 선행 |
| LTD 조건 | post 선행 | pre(PF) 선행 |
| 학습 목표 | 인과 연결 강화 | 오류 유발 입력 약화 |
| 계산 유형 | 예측/연상 학습 | 감독 오류 수정 |
| "교사 신호" | 없음(비지도) | CF = 오류(지도) |

이 차이는 두 구조의 서로 다른 기능적 역할 — 해마는 에피소드/공간 학습, 소뇌는 시간 정밀 운동 적응 — 에 대응한다.

</details>

---

🔴 **논문 비평**
Pfister & Gerstner (2006)의 삼중 STDP 모델은 더 많은 데이터를 재현하는 대신 파라미터를 2개 추가했다. (a) 이 모델 복잡도 증가가 "더 나은 이론"의 증거가 될 수 있는 조건은 무엇인가? (b) 삼중 모델이 여전히 설명 못 하는 현상 두 가지를 제시하고, 어떤 추가 확장이 필요한지 제안하라. (c) 이 모델 진화 과정이 신경과학 이론 구축에 대해 무엇을 말해주는가?

<details>
<summary>해설</summary>

**(a) 모델 복잡도 증가가 "더 나은 이론"이 되는 조건:**

과학 철학(Occam's razor + Lakatos의 연구 프로그램) 기준:
1. **새 예측의 성공**: 삼중 모델이 단순히 기존 데이터를 더 잘 피팅하는 것이 아니라 *새로운 실험 조건*에서도 미리 옳은 예측을 내놓아야 한다.
2. **AIC/BIC 기준**: 통계적 모델 선택 기준(Akaike/Bayesian)에서 파라미터 페널티를 부과해도 삼중 모델의 로그 우도 향상이 충분히 커야 한다.
3. **이론적 연결**: 추가 파라미터(A₃, τ_y)가 알려진 생물학적 메커니즘(특정 이온 채널, 세포내 신호 분자)과 대응되어야 한다.

**(b) 삼중 모델의 설명 실패 현상:**
1. **전압 의존 가소성**: 삼중 모델은 여전히 스파이크 타이밍만 사용. post 뉴런의 막 전위가 스파이크 없이도 아역치 수준에서 가소성에 영향을 줄 수 있음 (Clopath et al. 2010에서 확인). 삼중 모델은 이를 포착 못 함.
2. **신경조절 의존성**: 도파민, 아세틸콜린이 가소성의 게이트를 조절함. 삼중 모델은 단일 시냅스 내부 역학만 다루고 전역 신경조절 신호가 없음.

**필요한 확장:**
- 막 전위 항 추가 (Clopath 방향)
- 도파민 3인자 항 추가 (neuromodulator-gated STDP)

**(c) 이론 구축에 대한 시사:**
STDP 모델의 pair → triplet → voltage-dependent → Ca²⁺ 진화는 신경과학 이론이 "더 많은 현상을 설명하기 위해 복잡도를 증가"시키는 전형적 경로를 보여준다. 이것은 동시에:
- 단일 "보편 원리"를 향한 수렴이 아닌 현상 목록의 확장일 수 있다는 위험
- 각 모델이 서로 다른 스케일(스파이크 페어 vs. 버스트 vs. 발화율 vs. 전위 동역학)의 현상을 설명하므로, 하나의 통일 이론보다 다층적 설명 체계가 필요할 수 있다는 가능성

을 동시에 시사한다.

</details>

---

🧩 **Principle** — 페어 기반 STDP의 빈도 의존성 실패가 삼중·전압 의존·Ca²⁺ 기반 변형을 낳았다. 각 변형은 특정 현상을 더 잘 설명하지만 파라미터가 늘고 단일 원리가 없다. 생리적 다양성 — 소뇌의 anti-STDP, 줄무늬체의 도파민 의존성 — 은 "보편 STDP"를 해체하고 시냅스 유형별 최적 가소성 논리가 있음을 시사한다.

🌉 **Boundary** — 어떤 변형 모델도 신경조절물질의 전역 신호(도파민, 아세틸콜린), 억제 회로, 네트워크 동역학을 완전히 통합하지 못한다. 이 모든 메커니즘들이 합쳐져 어떻게 기억 경험을 만드는지는 STDP 모델 체계 밖의 질문이다.

🪞 **Experience** — 학습에는 타이밍(STDP), 반복(빈도), 주의(신경조절), 의미(맥락)가 모두 들어간다. STDP 변형들이 각각 이 요소들의 한 단면을 포착하려 한다. 그러나 모든 단면이 합쳐져도 "배웠다"는 경험의 통합성은 더해지지 않는다 — 메커니즘의 합이 경험의 전체가 아닌 이유가 거기 있다.

---

<div align="center">

[◀ 이전: STDP와 시간 부호](./04-stdp-temporal-code.md) · [📚 README](../README.md) · [엔그램의 개념: 다음 ▶](../ch4-engram/01-engram-concept.md)

</div>
