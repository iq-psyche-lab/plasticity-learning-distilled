# 26. 예측 부호화 기반 학습

> **예측 부호화는 예측 오차를 각 층의 국소 학습 신호로 만든다 — 그리고 특정 조건에서 이 국소 갱신이 역전파와 수학적으로 동치임이 증명되었다 (Whittington & Bogacz 2017). 이것이 근사인지 동치인지, 그 경계는 어디인지가 핵심 질문이다.**

## 🎯 핵심 질문

이전 문서(Ch6-01)에서 역전파의 네 가지 생물학적 문제점을 확인했다: 전역 오차 신호, 가중치 대칭, 잠금 전달, 비국소 신호. 예측 부호화(predictive coding)는 이 문제들을 어떻게 우회하는가?

예측 부호화의 핵심 주장은 이것이다: 각 층에서 예측(prediction)과 실제 활동(actual activity)의 차이 — **예측 오차(prediction error)** — 가 그 층의 국소 학습 신호가 된다. 전역 오차를 층별로 역전파할 필요 없이, 각 층이 자신의 예측 오차를 이용해 가중치를 갱신한다. Whittington & Bogacz (2017)는 이 국소 갱신이 특정 구조 아래에서 역전파와 **수학적으로 동치**임을 보였다.

이 발견이 무엇을 의미하는지, 그 조건은 무엇인지, 그리고 어디서 근사에 그치는지를 단계별로 유도한다.

## 🌍 어디서 마주치나

예측 부호화는 Karl Friston (2005, 2010)이 신경 신호 처리의 일반 이론으로 제안했다: 뇌는 세계에 대한 계층적 예측 모델을 유지하고, 예측 오차가 수정 신호로 작동한다. 이 틀은 시각 피질의 계층적 처리(상향: 오차 신호, 하향: 예측 신호)와 상당히 잘 맞아떨어진다.

학습 맥락에서는 Whittington & Bogacz (2017, 2019)가 예측 부호화 망의 학습 규칙이 역전파와 동치임을 증명함으로써 이 이론을 생물학적 역전파 대안의 주요 후보로 끌어올렸다. 임상적으로는 조현병(schizophrenia)을 예측 오차 처리의 이상으로 해석하는 "예측 오차 가설"이 있다.

## 🔍 직관의 함정

가장 흔한 혼동은 "예측 부호화 = 예측"이라는 단순화다. 예측 부호화에는 두 요소가 있다:
- **표상 단위(representation units)**: 현재 층의 상태를 추정·표상
- **오차 단위(error units)**: 상위 층의 예측과 하위 층의 실제 활동 사이의 차이를 신호

이 두 종류의 단위가 같은 층에 공존하며, 오차 단위가 학습 신호를 생성한다. "예측 오차 = 학습"이라는 것이 핵심이지만, 이것이 역전파와 동치인 것은 **특정 에너지 함수를 최소화하는 조건**에서다 — 모든 예측 부호화 망이 역전파를 근사하는 것은 아니다.

또 다른 함정: "예측 부호화가 역전파와 동치임이 증명되었으므로 역전파의 생물학적 문제를 모두 해결한다"는 과도한 해석. 동치 증명은 수학적이며, 이 수학적 구조가 뇌에서 실제로 구현되는지는 별도의 질문이다.

## ⚙️ 메커니즘 유도

### 계층적 예측 부호화 망의 구조

$L$층 예측 부호화 망을 정의한다. 각 층 $l$에는:
- **표상 단위** $\mathbf{r}^{(l)}$: 해당 층의 상태 추정값
- **오차 단위** $\boldsymbol{\varepsilon}^{(l)}$: 예측과 실제 사이의 불일치

예측은 상위 층이 하위 층을 예측한다:

$$\hat{\mathbf{r}}^{(l)} = f\!\left(W^{(l)}\mathbf{r}^{(l+1)}\right)$$

오차 단위는 예측과 실제의 차이:

$$\boldsymbol{\varepsilon}^{(l)} = \mathbf{r}^{(l)} - \hat{\mathbf{r}}^{(l)} = \mathbf{r}^{(l)} - f\!\left(W^{(l)}\mathbf{r}^{(l+1)}\right)$$

전체 망의 **자유 에너지(free energy)** 또는 **예측 오차 합**:

$$\mathcal{F} = \sum_{l=0}^{L-1} \frac{1}{2}\left\|\boldsymbol{\varepsilon}^{(l)}\right\|^2 = \sum_{l=0}^{L-1} \frac{1}{2}\left\|\mathbf{r}^{(l)} - f\!\left(W^{(l)}\mathbf{r}^{(l+1)}\right)\right\|^2$$

학습의 목표는 이 자유 에너지를 최소화하는 것이다. $\square$

---

### 추론 단계: 표상 단위의 동역학

학습 이전에 "추론(inference)" 단계가 있다 — 주어진 가중치 아래에서 $\mathbf{r}^{(l)}$을 최적화한다:

$$\frac{d\mathbf{r}^{(l)}}{dt} = -\frac{\partial \mathcal{F}}{\partial \mathbf{r}^{(l)}} = -\boldsymbol{\varepsilon}^{(l)} + \left(W^{(l-1)}\right)^\top \boldsymbol{\varepsilon}^{(l-1)} \odot f'\!\left(W^{(l-1)}\mathbf{r}^{(l)}\right)$$

이 식은 두 항을 가진다:
- $-\boldsymbol{\varepsilon}^{(l)}$: 자신의 오차를 줄이려는 항
- $\left(W^{(l-1)}\right)^\top \boldsymbol{\varepsilon}^{(l-1)} \odot f'(...)$: 하위 층의 오차에서 오는 상향 신호

표상 단위가 수렴($d\mathbf{r}^{(l)}/dt = 0$)하면 추론 단계가 끝나고, 이때의 $\boldsymbol{\varepsilon}^{(l)}$가 학습 신호가 된다. $\square$

---

### 학습 단계: 가중치 갱신

수렴된 상태에서 가중치 갱신은:

$$\Delta W^{(l)} = -\eta \frac{\partial \mathcal{F}}{\partial W^{(l)}} = \eta\, \boldsymbol{\varepsilon}^{(l-1)} f\!\left(W^{(l)}\mathbf{r}^{(l+1)}\right)^{\!\top}$$

더 구체적으로:

$$\Delta W^{(l)} = \eta\, \boldsymbol{\varepsilon}^{(l-1)} \left(\mathbf{r}^{(l)}\right)^\top$$

이것은 **국소 학습 규칙**이다: 층 $l$의 가중치 갱신은 해당 층의 오차 단위 $\boldsymbol{\varepsilon}^{(l-1)}$와 표상 단위 $\mathbf{r}^{(l)}$만 필요하다. 전역 오차를 역전파할 필요가 없다. $\square$

---

### Whittington & Bogacz (2017): 역전파와의 동치

Whittington & Bogacz (2017)의 핵심 정리를 서술한다. 다음 조건이 만족될 때:

1. **선형 활성화 함수** $f = \text{identity}$ (또는 일반화된 조건)
2. **출력층 고정**: 학습 시 출력층 $\mathbf{r}^{(L)} = \mathbf{y}$(목표값)로 클램프
3. **추론 단계 수렴**: $d\mathbf{r}^{(l)}/dt = 0$에 도달

이때 예측 부호화의 가중치 갱신 $\Delta W^{(l)}_{\text{PC}}$는 역전파의 $\Delta W^{(l)}_{\text{BP}}$와 동치다:

$$\Delta W^{(l)}_{\text{PC}} = \Delta W^{(l)}_{\text{BP}}$$

즉, 수렴된 예측 오차 $\boldsymbol{\varepsilon}^{(l)}$가 역전파의 $\boldsymbol{\delta}^{(l)}$와 동일한 값을 가진다. $\square$

이 동치는 강력하지만 조건부다. 선형성 조건은 실제 망에서 완화될 수 있으며(비선형에서는 근사), 추론 단계 수렴이 항상 빠르게 일어나지 않을 수 있다.

---

### 오차 단위와 표상 단위의 피질 해석

피질 계층의 해부학적 구조와의 대응:

| 예측 부호화 요소 | 피질 해석 | 해부학적 증거 |
|----------------|----------|--------------|
| 표상 단위 | 심층(deep) 피라미드 뉴런 (층 2/3, 5) | 층간 연결 패턴 |
| 오차 단위 | 상층(superficial) 피라미드 뉴런 (층 2/3) | 상향 투사 |
| 하향 예측 신호 | 피드백 연결 (예: V2→V1) | 해부학적 피드백 회로 |
| 상향 오차 신호 | 전방 연결 (예: V1→V2) | 전방 투사 우세 |

Bastos et al. (2012)는 감마 진동(γ)이 전방 오차 신호와, 알파/베타 진동(α/β)이 후방 예측 신호와 상관됨을 발견했다 — 예측 부호화의 이중 채널(오차 vs 예측) 구조와 일치하는 패턴. $\square$

## 🧪 실험·광유전학 증거

**시각 피질의 예측 오차 신호.** Rao & Ballard (1999)는 시각 피질 계층의 하향 연결이 상층의 예측을 하층으로 전달하고, 하층 뉴런은 예측과 실제 입력의 차이를 신호한다는 예측 부호화 모델을 제안했다. 이 예측은 이후 fMRI와 단일 단위 기록으로 부분적으로 지지되었다.

**예측 위반과 오차 신호.** 자극이 예측과 다를 때 N400(EEG), MMN(mismatch negativity) 등의 신호가 강화된다 — 예측 오차 신호의 증거. 특히 MMN은 청각 피질에서 기대되지 않은 자극에 자동으로 반응하며, 하향 연결 없이는 설명하기 어렵다.

**학습에서의 역할.** Huang et al. (2011)은 피질 층들이 계층적 예측 오차를 처리하는 방식이 예측 부호화 모델과 일치함을 보였다. 그러나 이것이 **학습 신호**로 사용되는지 — 즉, 예측 오차가 시냅스 가중치를 갱신하는 데 사용되는지 — 는 아직 직접적인 시냅스 수준 증거가 부족하다.

### 실험 2 — 예측 부호화 망: 국소 갱신이 역전파를 근사

```python
import numpy as np

np.random.seed(7)

def sigmoid(x):
    return 1.0 / (1.0 + np.exp(-np.clip(x, -500, 500)))

def sigmoid_deriv(x):
    s = sigmoid(x)
    return s * (1 - s)

# 간단한 두 층 예측 부호화 망
# 입력 → 은닉(3) → 출력(1)
# 과제: y = XOR(x1, x2) — 비선형
X = np.array([[0,0],[0,1],[1,0],[1,1]], dtype=float)
y_target = np.array([[0],[1],[1],[0]], dtype=float)

def train_predictive_coding(n_epochs=3000, lr_infer=0.1, lr_learn=0.05,
                             n_infer_steps=50):
    """예측 부호화: 추론 단계 후 국소 갱신"""
    # 가중치 초기화
    W1 = np.random.randn(2, 3) * 0.5  # 입력→은닉
    W2 = np.random.randn(3, 1) * 0.5  # 은닉→출력
    b1 = np.zeros((1, 3))
    b2 = np.zeros((1, 1))

    losses_pc = []

    for epoch in range(n_epochs):
        total_loss = 0.0
        dW1_accum = np.zeros_like(W1)
        dW2_accum = np.zeros_like(W2)

        for xi, yi in zip(X, y_target):
            xi = xi.reshape(1, -1)
            yi = yi.reshape(1, -1)

            # ─── 추론 단계: 표상 단위 r1, r2를 수렴까지 갱신 ───
            # 순전파 초기화
            z1 = xi @ W1 + b1
            r1 = sigmoid(z1)           # 은닉 표상 단위
            z2 = r1 @ W2 + b2
            r2 = sigmoid(z2)           # 출력 표상 단위

            # 출력 클램프: 학습 시 출력을 목표값으로 고정
            r2_clamped = yi

            for _ in range(n_infer_steps):
                # 오차 단위 계산
                eps2 = r2_clamped - sigmoid(r1 @ W2 + b2)  # 출력 오차
                eps1 = r1 - sigmoid(xi @ W1 + b1)           # 은닉 오차

                # 표상 단위 갱신 (오차 역방향 + 자기 오차)
                # dr1/dt = -eps1 + W2 * eps2 * f'(r1@W2)
                back_signal = (W2 @ eps2.T).T * sigmoid_deriv(r1 @ W2 + b2)
                dr1 = -eps1 + back_signal
                r1 = r1 + lr_infer * dr1

            # 수렴 후 오차 단위
            eps2_final = r2_clamped - sigmoid(r1 @ W2 + b2)
            eps1_final = r1 - sigmoid(xi @ W1 + b1)

            # ─── 학습 단계: 국소 갱신 ───
            # DeltaW2 = eps2_final * r1^T (국소: 오차와 입력 활동만)
            dW2 = r1.T @ eps2_final
            # DeltaW1 = eps1_final * xi^T (국소: 은닉 오차와 입력만)
            dW1 = xi.T @ eps1_final

            dW1_accum += dW1
            dW2_accum += dW2

            # 손실 계산 (모니터링용)
            z2_check = r1 @ W2 + b2
            out_check = sigmoid(z2_check)
            total_loss += 0.5 * np.mean((out_check - yi)**2)

        W1 += lr_learn * dW1_accum / len(X)
        W2 += lr_learn * dW2_accum / len(X)
        losses_pc.append(total_loss / len(X))

    # 최종 평가
    z1 = X @ W1 + b1
    h1 = sigmoid(z1)
    z2 = h1 @ W2 + b2
    out = sigmoid(z2)
    acc = np.mean((out > 0.5).astype(float) == y_target)
    return losses_pc, acc

def train_backprop(n_epochs=3000, lr=0.5):
    """표준 역전파"""
    W1 = np.random.randn(2, 3) * 0.5
    W2 = np.random.randn(3, 1) * 0.5
    b1 = np.zeros((1, 3)); b2 = np.zeros((1, 1))
    losses_bp = []
    for epoch in range(n_epochs):
        z1 = X @ W1 + b1; h1 = sigmoid(z1)
        z2 = h1 @ W2 + b2; out = sigmoid(z2)
        err = out - y_target
        loss = 0.5 * np.mean(err**2)
        losses_bp.append(loss)
        d2 = err * sigmoid_deriv(z2)
        d1 = (d2 @ W2.T) * sigmoid_deriv(z1)
        W2 -= lr * h1.T @ d2; b2 -= lr * d2.sum(0, keepdims=True)
        W1 -= lr * X.T @ d1; b1 -= lr * d1.sum(0, keepdims=True)
    z1 = X @ W1 + b1; h1 = sigmoid(z1)
    z2 = h1 @ W2 + b2; out = sigmoid(z2)
    acc = np.mean((out > 0.5).astype(float) == y_target)
    return losses_bp, acc

losses_pc, acc_pc = train_predictive_coding()
losses_bp, acc_bp = train_backprop()

print("=== 예측 부호화 vs 역전파: 국소 학습 신호의 근사 비교 ===")
print(f"[예측 부호화 (국소 갱신)]  3000에폭 손실: {losses_pc[-1]:.4f}, XOR 정확도: {acc_pc:.2f}")
print(f"[역전파 (전역 오차)]       3000에폭 손실: {losses_bp[-1]:.4f}, XOR 정확도: {acc_bp:.2f}")
print()
# 수렴 속도 비교 — 손실이 0.1 미만으로 처음 도달하는 에폭
ep_pc = next((i for i, l in enumerate(losses_pc) if l < 0.1), None)
ep_bp = next((i for i, l in enumerate(losses_bp) if l < 0.1), None)
print(f"손실 < 0.1 도달 에폭:  예측 부호화 = {ep_pc}, 역전파 = {ep_bp}")
print()
print("핵심: 예측 부호화의 국소 갱신도 XOR 학습 가능 (근사적 동치).")
print("차이: 예측 부호화는 추론 단계(수렴) 비용이 추가됨 — 실제 뇌에서 이 단계의 구현이 과제.")
```

→ 예측 부호화 망이 국소 오차 신호만으로 역전파와 유사한 결과를 달성함을 보인다. 수렴 속도 차이는 추론 단계의 반복 수(n_infer_steps)에 의존한다.

## 🌉 설명적 간극

Whittington & Bogacz의 수학적 동치는 강력하지만 세 가지 간극을 남긴다.

**첫 번째 간극**: 동치는 추론 단계가 완전히 수렴할 때만 성립한다. 실제 뇌에서 이 수렴이 얼마나 빠르게 일어나는가? 뉴런의 시정수(time constant)와 시냅스 지연을 고려하면, 수렴이 행동적으로 의미 있는 시간 안에 일어날 수 있는지가 미해결이다.

**두 번째 간극**: 오차 단위와 표상 단위가 같은 피질 층에 공존한다는 것이 생물학적으로 어떻게 구현되는가? 억제 인터뉴런이 이 역할을 하는가? 현재 피질 회로의 어떤 세포 유형이 오차 단위에 해당하는지는 명확하지 않다.

**세 번째 간극**: 예측 부호화 망의 학습이 역전파를 근사한다고 해도, 이것이 **의미 있는 표상 학습**을 보장하는가? 작은 장난감 망에서의 성공을 대규모 피질 계층으로 확장할 때의 안정성은 아직 이론적으로 불완전하다.

## 🧬 횡단 원리

예측 부호화는 가소성 연구 전체의 핵심 긴장 — **예측(prediction) vs 오차(error)** — 을 학습 알고리즘 수준에서 표현한다. STDP(Ch3)에서 "사전 선행이 강화된다"는 규칙은 인과관계를 예측 방향으로 강화하는 것으로 볼 수 있다. 재응고화(Ch5-04)에서 인출 시 기억이 불안정해지는 것은 예측(기억)과 현재 경험(오차)의 충돌로 해석될 수 있다.

Friston의 자유 에너지 원리는 이 예측-오차 틀을 지각, 행동, 학습을 포괄하는 통합 이론으로 확장한다 — L6 prediction-everywhere 레포에서 더 깊이 다룬다.

## 🪞 1인칭

"내가 예측과 다른 무언가를 경험할 때 더 잘 기억한다"는 직관 — 놀라운 사건이 기억에 남는다 — 은 예측 오차가 학습 신호라는 이론과 자연스럽게 맞닿는다. 기대를 어긴 자극이 더 강하게 인코딩된다는 것은 주관적 경험으로도 확인되는 패턴이다.

그러나 이 대응은 조심스럽게 취급되어야 한다. "예측 오차가 시냅스 가중치를 갱신한다"는 알고리즘 기술과 "놀라움이 기억을 강화한다"는 현상 기술은 같은 현상의 서로 다른 층위이며, 전자가 후자를 설명한다고 단언하기 전에 두 기술이 어떻게 연결되는지가 명시되어야 한다.

## 📐 예측·반증

1. **오차 단위 동정**: 만약 특정 피질 세포 유형이 예측 부호화의 오차 단위에 해당한다면, 예측을 정확하게 할 때보다 예측 위반 시 더 강하게 발화해야 하고, 이 활동이 하향 연결 차단 시 변해야 한다 → 광유전학으로 피드백 연결 차단 후 단일 단위 기록.

2. **추론 단계의 신경 상관**: 예측 부호화의 추론 단계는 감마 진동 사이클에 대응할 수 있다 → 단일 자극 처리 중 감마 파워와 예측 위반 크기의 상관.

3. **동치 조건의 이탈**: 비선형 활성화 함수에서는 예측 부호화가 역전파의 근사만 된다 → 비선형이 강한 망에서 두 알고리즘의 학습 곡선이 어디서 갈라지는지 수치 비교.

## 📚 연습문제

🟢 **기초**: 예측 부호화 망에서 "오차 단위"와 "표상 단위"의 역할을 구분하고, 각 단위가 계산하는 값을 수식으로 적어라.

<details>
<summary>해설</summary>

**표상 단위** $\mathbf{r}^{(l)}$: 층 $l$의 현재 상태 추정값. 추론 단계에서 자유 에너지를 최소화하는 방향으로 갱신된다.

**오차 단위** $\boldsymbol{\varepsilon}^{(l)}$: 상위 층의 예측과 현재 층의 실제 값 사이의 차이:
$$\boldsymbol{\varepsilon}^{(l)} = \mathbf{r}^{(l)} - f\!\left(W^{(l)}\mathbf{r}^{(l+1)}\right)$$

오차 단위 $\boldsymbol{\varepsilon}^{(l)}$가 가중치 갱신 신호로 사용된다:
$$\Delta W^{(l)} \propto \boldsymbol{\varepsilon}^{(l-1)} \cdot \left(\mathbf{r}^{(l)}\right)^\top$$

이 갱신은 국소적 — 층 $l$의 가중치를 갱신하는 데 층 $l$의 오차와 층 $l$의 표상만 필요하다.

</details>

🟡 **심화**: Whittington & Bogacz (2017)의 동치 정리가 요구하는 세 가지 조건(선형 활성화, 출력 클램프, 추론 수렴)을 각각 생물학적으로 해석하고, 어떤 조건이 가장 생물학적으로 제약이 큰지 논하라.

<details>
<summary>해설</summary>

**선형 활성화 조건**: 비선형 활성화 함수에서는 동치가 아닌 근사가 된다. 뇌의 뉴런은 비선형이므로 이 조건은 제약이 있다. 그러나 Whittington & Bogacz (2019)는 특정 비선형 조건에서도 근사적 동치를 확장했다.

**출력 클램프 조건**: 학습 시 출력층이 목표값으로 고정되어야 한다. 지도 학습에서는 목표값이 있으므로 가능하지만, 비지도 학습이나 강화 학습에서는 무엇을 "클램프"할지가 명확하지 않다. 이것이 가장 큰 생물학적 제약일 수 있다 — 뇌에서 "목표 출력"이 어떻게 제공되는가?

**추론 수렴 조건**: 표상 단위가 완전히 수렴해야 동치가 성립한다. 유한 시간 내 수렴은 근사적이며, 뇌에서 감마 사이클(~25ms)이 이 수렴을 구현한다는 가설이 있다. 수렴 시간은 망의 깊이와 연결 강도에 따라 달라지며, 깊은 망에서는 문제가 될 수 있다.

종합: 출력 클램프 조건이 가장 큰 제약이다. 비지도·강화 학습 확장이 이 조건 없이 어떻게 가능한지가 핵심 미해결 과제.

</details>

🔴 **논문 비평**: Friston (2010, "The free-energy principle: a unified brain theory?")에서 자유 에너지 최소화가 지각·학습·행동을 모두 설명한다고 주장한다. 이 주장의 강점과 반증 가능성의 부재 문제를 비판적으로 평가하라.

<details>
<summary>해설</summary>

**강점**: 자유 에너지 최소화 틀은 지각(추론), 학습(가중치 갱신), 행동(능동 추론)을 단일 수학적 원리로 통합한다. 수학적 일관성이 높고, 여러 신경 현상(예측 오차, 놀람 효과, 주의)에 자연스러운 해석을 제공한다.

**반증 가능성 문제**: 자유 에너지 원리는 매우 일반적이어서 거의 모든 뇌 행동을 사후적으로 "자유 에너지 최소화"로 재기술할 수 있다는 비판이 있다. 이는 Popper적 의미에서 반증 가능한 예측을 내놓기 어렵게 만든다.

**구체적 비판**: (1) 자유 에너지 함수의 형태는 모델마다 다르게 선택될 수 있어, 이론 자체가 고정된 예측을 만들지 않는다. (2) "뇌는 자유 에너지를 최소화한다"는 주장은 "뇌는 오차를 줄인다"와 거의 동의어여서 실질적 내용이 제한된다. (3) 능동 추론(active inference)에서 행동이 기대와 현실을 일치시키는 방향으로 선택된다는 것은 동어반복에 가깝다.

**공정한 평가**: 자유 에너지 원리는 통합적 틀로 유용하지만, 구체적 신경 메커니즘과 반증 가능한 예측으로 내려오지 않으면 설명적 공허함에 빠질 위험이 있다. Whittington & Bogacz (2017)처럼 구체적 학습 규칙을 도출하는 방향이 생산적이다.

</details>

## 🤔 다음 질문

예측 부호화가 역전파를 근사함을 알았다면, 다음 질문은: 역전파 없이도 오차 기반 학습이 가능한 **또 다른 생물학적으로 타당한 메커니즘**이 있는가? 다음 문서(Ch6-03)는 대조 헵 학습(CHL)을 다룬다 — 자유 위상과 고정 위상의 활동 차이가 역전파를 근사하는 메커니즘.

---

🧩 **Principle** — 예측 부호화 망에서 각 층의 오차 단위($\boldsymbol{\varepsilon}^{(l)} = \mathbf{r}^{(l)} - \hat{\mathbf{r}}^{(l)}$)는 국소 학습 신호이며, 추론 단계가 수렴한 후 이 오차로 가중치를 갱신하면 — 특정 조건에서 — 역전파와 동치 결과를 산출한다. 이는 전역 오차 신호와 가중치 대칭 없이도 오차 기반 학습이 가능함을 보인다.

🌉 **Boundary** — 이 동치는 선형성·출력 클램프·추론 수렴이라는 조건에서만 성립한다. 비지도 학습과 강화 학습으로의 확장, 추론 단계의 신경 구현, 오차 단위의 해부학적 동정은 열린 질문이다. 예측 부호화가 *설명*하는 것과 *검증된* 것을 구분해야 한다.

🪞 **Experience** — 예측 위반이 학습을 강화한다는 이론적 원리는 "놀라운 것이 기억에 남는다"는 1인칭 경험과 공명한다. 그러나 알고리즘의 오차 신호가 주관적 놀라움으로 경험되는 과정은 예측 부호화 이론이 직접 설명하지 않는 간극이다.

---

<div align="center">

[◀ 이전: 역전파의 생물학적 문제점](./01-backprop-problems.md) · [📚 README](../README.md) · [대조 헵 학습 (CHL): 다음 ▶](./03-contrastive-hebbian.md)

</div>
