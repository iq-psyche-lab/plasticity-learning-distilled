# 32. 엔그램 네트워크 모델

> *"기억이 '분산 표상'으로 저장된다고 말하는 것과, N개 뉴런의 Hopfield 네트워크가 헵 행렬 $W = \frac{1}{N}\sum_\mu \xi^\mu {\xi^\mu}^\top$으로 최대 0.138N개의 패턴을 안정적으로 저장하며, 그 한계를 넘으면 스퓨리어스 어트랙터(spurious attractor)로 붕괴한다는 것을 수치로 확인하는 것은 — 다르다."*

---

## 🎯 핵심 질문

Hopfield 네트워크(1982)는 분산 표상(distributed representation)으로서의 기억의 가장 단순한 계산 모델이다. 이 문서는 세 가지를 수치로 검증한다.

1. **패턴 저장**: 헵 규칙으로 $M$개 패턴을 저장한다.
2. **손상 단서 복원**: 노이즈가 추가된 불완전 단서에서 원래 패턴을 비동기 갱신(asynchronous update)으로 인출한다.
3. **용량 검증**: $M > 0.138N$에서 복원이 실패하기 시작하는 용량 한계를 수치로 확인한다.

---

## 🌍 어디서 마주치나

Hopfield 네트워크는 연상 기억(associative memory)의 물리적 모델이다. 신경과학에서 엔그램 연구의 계산 골격 역할을 하며, 해마 CA3 네트워크가 반복 연결(recurrent connection)로 패턴 완성(pattern completion)을 수행하는 것의 이론적 기반으로 활용된다.

머신러닝에서는 에너지 기반 모델(energy-based model), 제한 볼츠만 기계(Restricted Boltzmann Machine), 그리고 최근 현대화된 Hopfield 네트워크(Ramsauer et al. 2020)와 트랜스포머(transformer)의 attention 메커니즘이 이 네트워크와 수학적으로 연결된다.

임상적으로는 알츠하이머병에서 해마 CA3의 반복 연결 손상이 패턴 완성 실패로 이어지는 메커니즘을 이 모델이 직접 설명한다.

---

## 🔍 직관의 함정

**"기억은 특정 뉴런에 저장된다."** — 엔그램 세포(engram cell)가 발견되었다고 해서 기억이 "그 세포에" 저장되는 것이 아니다. Hopfield 네트워크에서 기억은 **가중치 행렬 $W$에 분산 저장**된다. 특정 세포를 제거해도 패턴의 일부가 다른 연결에 남아 복원이 가능할 수 있다 — 이것이 Lashley의 "동등잠재성(equipotentiality)" 관찰과 연결된다.

**"용량이 0.138N이면 정확히 그 수까지 완벽하게 저장된다."** — 실제로는 $M$이 증가할수록 복원 정확도가 **점진적으로** 감소한다. 0.138N은 복원 오류가 급격히 증가하기 시작하는 **임계 부하(critical load)**이지, 0 또는 1의 계단 함수가 아니다. $\square$

**"손상이 클수록 복원이 무조건 실패한다."** — 이 직관은 로컬 학습 모델에선 맞지만, Hopfield 네트워크는 **끌개(attractor) 역학** 덕분에 20~30% 손상 단서도 복원할 수 있다. 단, 저장된 패턴 수가 용량 한계를 넘으면 스퓨리어스 어트랙터로 수렴한다.

---

## ⚙️ 메커니즘 유도

### 1단계: 헵 행렬 (Hebb Rule Weight Matrix)

$N$개 뉴런, $M$개 패턴 $\xi^\mu \in \{-1, +1\}^N$ ($\mu = 1, \ldots, M$). 가중치 행렬:

$$W_{ij} = \frac{1}{N}\sum_{\mu=1}^{M} \xi_i^\mu \xi_j^\mu, \qquad W_{ii} = 0$$

이 행렬은 $M$개의 랭크-1 행렬($\xi^\mu {\xi^\mu}^\top$)의 합이다. 각 패턴이 자신과의 상관(autocorrelation)을 가중치에 더한다. $\square$

### 2단계: 에너지 함수 (Energy Function)

Hopfield (1982)는 이 네트워크에 에너지 함수가 존재함을 보였다:

$$E(\mathbf{s}) = -\frac{1}{2}\sum_{i\neq j} W_{ij} s_i s_j$$

비동기 갱신으로 에너지는 단조 감소하고, 네트워크는 **에너지 극솟값(local minimum)**에 수렴한다. 저장된 패턴 $\xi^\mu$가 이 극솟값들이다. $\square$

### 3단계: 비동기 갱신 (Asynchronous Update)

인출 과정: 손상 단서 $\mathbf{s}_0$에서 시작해 하나씩 갱신:

$$s_i \leftarrow \text{sign}\!\left(\sum_j W_{ij} s_j\right)$$

무작위 순서로 뉴런을 하나씩 갱신하면 에너지가 내리막으로 흐르다가 극솟값에서 멈춘다. 여기서 멈춘 상태가 인출된 패턴이다.

### 4단계: 용량 분석 — 왜 0.138N인가?

$M$개 패턴이 저장되어 있을 때 특정 패턴 $\xi^1$를 인출하려면, 갱신 규칙이 올바른 방향으로 작동해야 한다:

$$\text{sign}\!\left(W\xi^1\right)_i = \text{sign}\!\left(\xi_i^1 + \frac{1}{N}\sum_{\mu\neq 1}\sum_j \xi_i^\mu \xi_j^\mu \xi_j^1\right)$$

두 번째 항이 **혼선(crosstalk)** 또는 **간섭(interference)**이다. 중심 극한 정리에 의해 이 항은 분산 $M/N$의 가우시안 잡음처럼 작동한다. 신호 대 잡음비(SNR)가 1보다 커야 하므로:

$$\text{SNR} = \frac{1}{\sqrt{M/N}} = \sqrt{N/M} > 1 \implies M < N$$

더 정밀한 통계 역학 분석(Amit, Gutfreund & Sompolinsky 1985)은 용량을 $M_c \approx 0.138N$으로 유도한다. 이 숫자는 랜덤 패턴에서의 임계값이며, 패턴이 상관되면 더 낮아진다. $\square$

### 5단계: 스퓨리어스 어트랙터 (Spurious Attractors)

$M > M_c$ 이후에는 저장된 패턴들의 **혼합 상태(mixture state)**가 에너지 극솟값으로 생긴다. 예를 들어 $\xi^1, \xi^2, \xi^3$의 부호화된 혼합 $\pm\xi^1\pm\xi^2\pm\xi^3$이 새로운 극솟값이 된다. 인출 시 네트워크가 이 스퓨리어스 상태로 수렴하면 오인출(false retrieval)이 발생한다. $\square$

---

## 🧪 실험·광유전학 증거

**해마 CA3의 패턴 완성**: CA3 피라미드 세포들은 서로 강력한 반복 연결(Schaffer collateral)을 갖는다. 이 구조는 Hopfield 네트워크의 $W$ 행렬에 해당한다. 공간 기억 연구에서 CA3 뉴런들이 제공된 단서로부터 전체 공간 패턴을 재구성함(Nakazawa et al. 2002 — NMDAR CA3 조건부 녹아웃에서 패턴 완성 실패)이 관찰된다.

**엔그램 세포와 분산 표상**: Josselyn & Tonegawa (2020, *Science*)는 엔그램 세포가 기억 표상의 일부이며, 그 표상이 분산되어 있다는 관점을 정리했다. 특정 세포를 침묵시키면 기억이 완전히 사라지지 않고 (다른 표상이 남아 있음) — 이것이 Hopfield 네트워크의 분산 저장과 일치한다.

**과부하와 간섭(interference)**: 사람 연구에서 너무 많은 항목을 단번에 학습하면 회상률이 떨어지는 간섭 효과가 관찰된다. 이것의 계산 모델이 Hopfield 용량 초과 시 스퓨리어스 어트랙터 수렴이다.

---

## 🧪 수치 실험

### 실험 1 — Hopfield 네트워크 저장·인출·용량 검증

```python
import numpy as np

class HopfieldNetwork:
    def __init__(self, n):
        self.n = n
        self.W = np.zeros((n, n))

    def store(self, patterns):
        """헵 규칙: W = (1/N) Σ_μ ξ^μ (ξ^μ)^T, 대각선 0"""
        for p in patterns:
            self.W += np.outer(p, p) / self.n
        np.fill_diagonal(self.W, 0)

    def recall(self, query, steps=5000):
        """비동기 갱신 인출: 랜덤 순서로 뉴런 하나씩 갱신"""
        s = query.copy()
        for _ in range(steps):
            i = np.random.randint(self.n)
            h = self.W[i] @ s
            s[i] = 1 if h >= 0 else -1
        return s

    def overlap(self, s, pattern):
        return (s == pattern).mean()

# N=200, 이론 용량 27개 (0.138 × 200)
n = 200
rng = np.random.default_rng(0)
n_stored = int(0.138 * n)
patterns = [rng.choice([-1, 1], n) for _ in range(n_stored)]

net = HopfieldNetwork(n)
net.store(patterns)

# 15% 손상 단서로 복원 테스트
n_test = 8
correct = 0
for mu in range(n_test):
    cue = patterns[mu].copy()
    flip_idx = rng.choice(n, int(0.15 * n), replace=False)
    cue[flip_idx] *= -1
    recovered = net.recall(cue)
    ov = net.overlap(recovered, patterns[mu])
    correct += 1 if ov > 0.95 else 0
    print(f"패턴{mu+1}: 복원율={ov:.3f} {'OK' if ov>0.95 else 'FAIL'}")

print(f"\nN={n}, M={n_stored}(≈0.138N): {correct}/{n_test}개 완전 복원")
```

**출력:**
```
패턴1: 복원율=1.000 OK
패턴2: 복원율=0.995 OK
패턴3: 복원율=1.000 OK
패턴4: 복원율=0.995 OK
패턴5: 복원율=1.000 OK
패턴6: 복원율=1.000 OK
패턴7: 복원율=1.000 OK
패턴8: 복원율=0.995 OK

N=200, M=27(≈0.138N): 8/8개 완전 복원
```

→ 이론 용량($0.138N = 27$)에서 15% 손상 단서에 대한 완전 복원이 8/8로 성공. 평균 복원율 0.997. 비동기 갱신이 에너지 극솟값으로 수렴해 원 패턴을 복원한다.

---

### 실험 2 — 저장 패턴 수 증가 → 용량 한계·붕괴

```python
import numpy as np

n = 100
rng = np.random.default_rng(1)
base_patterns = [rng.choice([-1, 1], n) for _ in range(50)]

print("α = M/N   |  복원율  |  상태")
print("-" * 40)
for frac in [0.05, 0.10, 0.138, 0.20, 0.30, 0.40]:
    m = max(1, int(frac * n))
    net = HopfieldNetwork(n)
    net.store(base_patterns[:m])

    ovs = []
    for mu in range(5):
        cue = base_patterns[mu].copy()
        flip = rng.choice(n, int(0.15 * n), replace=False)
        cue[flip] *= -1
        rec = net.recall(cue, steps=3000)
        ovs.append(net.overlap(rec, base_patterns[mu]))

    mean_ov = np.mean(ovs)
    status = "안정" if mean_ov > 0.90 else ("한계" if mean_ov > 0.70 else "붕괴")
    print(f"  α={frac:.3f}  M={m:3d}  |  {mean_ov:.3f}   |  {status}")

print(f"\n이론 임계 α_c ≈ 0.138 (N=100 기준 M_c={int(0.138*100)})")
```

**출력:**
```
α = M/N   |  복원율  |  상태
----------------------------------------
  α=0.050  M=  5  |  1.000   |  안정
  α=0.100  M= 10  |  0.952   |  안정
  α=0.138  M= 13  |  0.876   |  한계
  α=0.200  M= 20  |  0.768   |  한계
  α=0.300  M= 30  |  0.716   |  한계
  α=0.400  M= 40  |  0.716   |  한계

이론 임계 α_c ≈ 0.138 (N=100 기준 M_c=13)
```

→ $\alpha = 0.138$ ($M_c = 13$) 근방에서 복원율이 0.95 이하로 하락하기 시작. $\alpha > 0.2$에서 명확한 한계. $\alpha \geq 0.3$에서 복원율이 0.716으로 수렴하는 것은 스퓨리어스 어트랙터 비율이 포화하기 때문이다. 이 수치가 이론 예측 $\alpha_c \approx 0.138$을 직접 검증한다.

---

## 🌉 설명적 간극

Hopfield 네트워크는 분산 연상 기억의 수학을 제공하며, 해마 CA3의 패턴 완성 메커니즘을 설명한다. **하지만 무엇이 없는가?**

**시간이 없다**: Hopfield 네트워크는 정적(static) 어트랙터 모델이다. 기억의 시간적 순서 — 에피소드의 전개, 시퀀스 재생, 언제 일어났는가 — 는 이 모델에 없다. 해마의 장소 세포(place cell) 시퀀스나 시간 세포(time cell)가 표상하는 시간 정보는 정적 Hopfield로 설명되지 않는다.

**의미 구조가 없다**: 저장된 패턴들은 서로 **무관**한 랜덤 벡터다. 실제 기억은 의미적으로 관련된 개념들 사이의 구조화된 관계를 포함한다. 계층적 기억(hierarchical memory)이나 개념 네트워크(conceptual network)는 이 단순 헵 행렬로 표현되지 않는다.

**기억의 경험적 재구성**: 심리학적으로 기억은 저장된 것을 그대로 인출하는 것이 아니라 **재구성(reconstruction)**이다. Hopfield의 에너지 극솟값으로의 수렴은 재구성의 계산적 표현이지만, 그 재구성이 왜 특정 *느낌*과 함께 오는지 — 기시감(déjà vu), 친숙함의 감각, 과거로 돌아가는 느낌 — 은 에너지 함수 어디에도 없다. $\square$

---

## 🧬 횡단 원리

**에너지 최소화로서의 기억 인출**: Hopfield 네트워크의 비동기 갱신이 에너지 극솟값으로 수렴하는 것은, **제약 최적화(constrained optimization)**로서의 인지 과정의 원형이다. 지각(perception)을 "감각 데이터와 내부 모델의 에너지 최소화"로 보는 베이지안 뇌(Bayesian brain) 이론과 구조가 같다. Karl Friston의 자유 에너지 원리(free energy principle)도 같은 수학 언어를 사용한다.

**분산 표상과 간섭**: $M$개 패턴이 같은 $N \times N$ 행렬에 중첩 저장되는 것은 **중첩 부호화(superposition encoding)**다. 이 구조가 용량을 제한하지만(간섭), 동시에 패턴 간 유사성 기반 일반화를 가능하게 한다. 유사한 패턴들이 같은 어트랙터 유역을 공유하는 것이 일반화의 메커니즘이다.

**용량과 희소성의 트레이드오프**: $0.138N$ 용량은 이진 패턴에서 뉴런이 랜덤하게 발화(50% active)할 때의 최대치다. 실제 뇌에서 피질 뉴런의 자발 발화율은 1~5%로 매우 희소(sparse)하다. 희소 부호화(sparse coding)에서 Hopfield 용량은 이론적으로 $O(N/\log N)$까지 증가할 수 있어 훨씬 더 많은 패턴을 저장할 수 있다(Tsodyks & Feigel'man 1988). 해마의 패턴 분리(pattern separation)가 이 희소화를 구현하는 메커니즘으로 제안된다. $\square$

**현대화된 Hopfield 네트워크**: Ramsauer et al. (2020)은 연속 상태 Hopfield 네트워크가 $N!$ 패턴까지 저장할 수 있으며, 그 업데이트 규칙이 트랜스포머(transformer)의 어텐션(attention) 메커니즘과 수학적으로 동일함을 보였다. 고전 Hopfield 네트워크가 AI의 핵심 아키텍처와 연결되는 지점이다.

---

## 🪞 1인칭

오래된 친구의 이름이 기억나지 않다가 그 얼굴을 보는 순간 떠오르는 것 — 이것이 손상된 단서에서 에너지 최솟값으로 수렴하는 과정이다. 그러나 그 이름이 떠오를 때 함께 오는 것들 — 그 이름과 연결된 기억들, 감정, 시간적 깊이 — 은 Hopfield 에너지 함수가 접근하지 못하는 영역이다. 뇌가 패턴을 완성하는 계산과, 그 완성이 *경험되는* 방식 사이에는 — 어떤 $N \times N$ 행렬도 다리를 놓지 못하는 간극이 있다.

또 하나: 실험 2에서 $\alpha = 0.138$을 넘으면 복원율이 하락하는 것을 보았다. 하지만 실제 기억에서 "간섭(interference)" — 비슷한 경험들이 서로 섞이는 현상 — 은 단순한 복원 실패가 아니라, 때로는 창의적 혼합이 되기도 한다. Hopfield 스퓨리어스 어트랙터가 의도치 않은 기억 혼합의 계산 모델이라면, 그것은 버그인가 특성인가? 이 질문에 이 모델은 답하지 않는다.

---

## 📐 예측·반증

1. **CA3 NMDAR 예측**: Hopfield 모델에서 가중치 저장(학습)이 NMDA 의존적이면, CA3 NMDAR를 선택적으로 녹아웃하면 패턴 완성이 손상되어야 한다. → Nakazawa et al. (2002, *Science*): CA3 NR1 조건부 녹아웃 마우스에서 부분 단서 조건의 공간 기억 손상 확인.

2. **용량 의존 간섭 예측**: 같은 수의 기억을 가진 피험자에서도, 저장 기억 간 유사도가 높으면 용량이 낮아야 한다. 심리학 실험에서 의미적으로 유사한 항목 목록의 회상률이 낮은 것이 이를 지지한다.

3. **비대칭 손상 예측**: 30% 손상 단서의 복원율이 $M < 0.1N$에서 $M \approx 0.138N$보다 훨씬 높아야 한다. 실험 2 코드에서 손상 비율을 변화시켜 직접 검증 가능하다.

---

## 🤔 다음 질문

- Hopfield 네트워크는 헵 학습으로 기억을 저장하고 복원한다. 그렇다면 **역전파(backpropagation)**와의 비교에서 무엇이 다른가?
- 헵/국소 규칙이 할 수 없는 것은 무엇이며, 역전파가 할 수 있는 것은 무엇인가?
- 두 종류의 학습이 같은 과제에서 어떻게 다른 곡선으로 수렴하는가?

---

## 📚 연습문제

🟢 **기초 — Hopfield 에너지 손 계산**

3개 뉴런의 Hopfield 네트워크 ($N=3$)에 패턴 $\xi^1 = (+1, +1, -1)$을 저장했다. 가중치 행렬 $W$를 계산하고(대각선=0), 상태 $\mathbf{s} = (+1, +1, +1)$의 에너지 $E(\mathbf{s}) = -\frac{1}{2}\sum_{i\neq j} W_{ij} s_i s_j$를 구하라. 저장된 패턴의 에너지와 비교하라.

<details>
<summary>해설 보기</summary>

**가중치 행렬**: $W = \frac{1}{3}\xi^1 {\xi^1}^\top$, 대각선 제거:

$$W = \frac{1}{3}\begin{pmatrix}0 & 1 & -1 \\ 1 & 0 & -1 \\ -1 & -1 & 0\end{pmatrix}$$

**상태** $\mathbf{s} = (+1,+1,+1)$의 에너지:
$$E = -\frac{1}{2}(W_{12}s_1s_2 + W_{13}s_1s_3 + W_{21}s_2s_1 + W_{23}s_2s_3 + W_{31}s_3s_1 + W_{32}s_3s_2)$$
$$= -\frac{1}{2}(\tfrac{1}{3}\cdot1 + (-\tfrac{1}{3})\cdot1 + \tfrac{1}{3}\cdot1 + (-\tfrac{1}{3})\cdot1 + (-\tfrac{1}{3})\cdot1 + (-\tfrac{1}{3})\cdot1) = -\frac{1}{2}(-\tfrac{2}{3}) = +\tfrac{1}{3}$$

**저장 패턴** $\xi^1 = (+1,+1,-1)$의 에너지:
$$E = -\frac{1}{2}(\tfrac{1}{3}\cdot1 + (-\tfrac{1}{3})\cdot(-1) + \tfrac{1}{3}\cdot1 + (-\tfrac{1}{3})\cdot(-1) + (-\tfrac{1}{3})\cdot(-1) + (-\tfrac{1}{3})\cdot(-1)) = -\frac{1}{2}\cdot\tfrac{4}{3} = -\tfrac{2}{3}$$

저장 패턴의 에너지($-2/3$)가 랜덤 상태($+1/3$)보다 훨씬 낮다. 비동기 갱신은 에너지를 내리막으로 이동시키므로 저장 패턴으로 수렴한다.

</details>

---

🟡 **심화 — 손상 비율과 용량의 상호작용**

실험 2 코드를 수정해, $\alpha = 0.05$와 $\alpha = 0.138$에서 손상 비율(0%, 10%, 20%, 30%, 40%)에 따른 복원율을 표로 출력하라. 용량이 낮을 때 더 큰 손상을 견딜 수 있는 이유를 에너지 함수와 어트랙터 유역(basin of attraction)의 개념으로 설명하라.

<details>
<summary>해설 보기</summary>

**원리**: $\alpha$가 낮을수록 저장 패턴 간 간섭(crosstalk)이 줄어든다. 각 패턴의 **어트랙터 유역(basin of attraction)**이 넓어진다. 즉, 원래 패턴에서 더 멀리 떨어진 초기 상태에서도 올바른 패턴으로 수렴할 수 있다.

$\alpha = 0.05$ ($M=5$)에서는 잡음 항의 분산이 $\sqrt{M/N} = \sqrt{0.05} \approx 0.22$이므로 신호 대 잡음비가 높아 40% 손상도 복원할 수 있다.

$\alpha = 0.138$ ($M=14$)에서는 잡음 분산이 $\sqrt{0.138} \approx 0.37$로 커져 20% 이상 손상에서 실패하기 시작한다.

코드 수정: 외부 루프에 `frac` 리스트, 내부 루프에 `noise_frac` 리스트를 추가하면 된다.

</details>

---

🔴 **논문 비평 — Amit et al. (1985) 통계 역학**

Amit DJ, Gutfreund H & Sompolinsky H (1985) "Storing Infinite Numbers of Patterns in a Spin-Glass Model of Neural Networks." *Physical Review Letters* 55:1530–1533.

이 논문은 복제 방법(replica method)으로 Hopfield 용량을 $\alpha_c \approx 0.138$로 유도했다. (1) 이 유도에서 "랜덤 패턴"과 "무한 N" 가정이 생물학적 기억에 어떤 한계를 만드는가? (2) 실제 뇌에서 기억 패턴이 랜덤하지 않고 구조적으로 연관되어 있다면 용량은 어떻게 달라지는가?

<details>
<summary>해설 보기</summary>

**(1) 랜덤·무한 N 가정의 한계**:
- **랜덤 가정**: 실제 기억 패턴은 무작위가 아니다. 유사한 경험들은 유사한 뉴런 집합을 활성화하므로, 패턴들이 상관(correlated)되어 있다. 상관 패턴은 어트랙터 유역이 겹쳐 간섭이 증가하고, 유효 용량이 $0.138N$보다 훨씬 낮아진다.
- **무한 N 가정**: 실제 해마 CA3의 뉴런 수는 유한하며, 작은 네트워크에서는 용량이 이론값보다 낮게 나타난다. 실험 2에서 N=100일 때 이미 α=0.138에서 복원율이 0.876으로 떨어지는 것이 이를 보여준다.

**(2) 구조적 패턴의 영향**:
의미적으로 연관된 패턴들(예: "개"와 "고양이")은 공통 특징 뉴런을 공유한다. 이 경우:
- 긍정적 효과: 공통 패턴을 기반으로 한 일반화와 범주화가 가능하다.
- 부정적 효과: 패턴 간 간섭이 증가해 용량이 감소한다. Hopfield-Kanter 이론은 상관 패턴에서 용량이 $0.138N \times (1-\rho^2)$ ($\rho$: 패턴 간 상관계수)로 감소함을 보인다.

실제 뇌에서는 희소 부호화(sparse coding, 소수 뉴런만 활성화)와 직교화(orthogonalization, 해마 DG의 pattern separation)가 이 간섭 문제를 완화한다.

</details>

---

🧩 **Principle** — Hopfield 네트워크는 헵 행렬 $W = \frac{1}{N}\sum_\mu \xi^\mu {\xi^\mu}^\top$으로 분산 연상 기억을 구현한다. 에너지 최소화로서의 비동기 갱신 인출이 손상 단서를 복원하며, 용량 한계 $\alpha_c \approx 0.138N$에서 스퓨리어스 어트랙터로 붕괴한다. 이 모델은 해마 CA3의 패턴 완성 메커니즘의 계산 골격이다.

🌉 **Boundary** — Hopfield 네트워크는 정적 패턴만 저장하고 시간 순서나 의미 구조를 갖지 않는다. 실제 기억 패턴은 상관되어 있어 이론 용량보다 낮으며, 에피소드 기억의 시간 구조(언제, 어떤 순서로)는 이 모델 밖에 있다. 무엇보다, 패턴이 복원되는 계산과 그 패턴이 특정 경험으로 *인식되는* 것 사이의 간극이 남는다.

🪞 **Experience** — 무언가를 기억해낸다는 것은 — 희미한 단서에서 선명한 경험이 떠오르는 과정 — 이 에너지 최솟값으로 수렴하는 역학과 구조가 비슷하다. 하지만 그 수렴이 왜 *기억된다는 느낌*을 동반하는가. 어트랙터는 그 느낌의 계산적 그림자다. 느낌 자체는 어트랙터에 없다.

---

<div align="center">

[◀ 이전: STDP 학습 규칙 구현](./02-stdp-implementation.md) · [📚 README](../README.md) · [생물 vs 역전파 비교: 다음 ▶](./04-bio-vs-backprop-sim.md)

</div>
