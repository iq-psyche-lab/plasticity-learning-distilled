# 29. 현재의 최전선

> **"역전파는 뇌에서 작동하지 않는다"고 단정하는 것과, 피드백 정렬·목표 전파·국소 손실 함수가 가중치 수송 문제를 어떻게 우회하는지를 알고, 그 어떤 근사도 역전파의 표상 학습 성능에 아직 도달하지 못했음을 아는 것은 — 다르다. 이것이 현재의 공정한 지형이다.**

## 🎯 핵심 질문

Chapter 6의 네 문서를 거쳐 왔다: 역전파의 네 가지 생물학적 문제점(Ch6-01), 예측 부호화의 국소 학습 신호(Ch6-02), 대조 헵 학습의 두 위상 대비(Ch6-03), 도파민 3인자 규칙(Ch6-04). 이제 마지막 질문이다:

현재 생물학적으로 타당한 심층 학습의 최전선은 어디인가? 피드백 정렬(Lillicrap 2016), 목표 전파(target propagation), 국소 학습(local learning)이 가중치 수송 문제를 어떻게 우회하는가? 이 접근들이 실제로 성공적인가, 어디서 실패하는가? 그리고 "역전파는 뇌의 학습이 아니지만 근사 가능하다"는 주장을 공정하게 평가하면 무엇이 남는가?

## 🌍 어디서 마주치나

이 최전선 연구는 세 공동체가 교차하는 지점에 있다:

1. **계산 신경과학**: 뇌의 학습 알고리즘을 수학적으로 모델링하는 연구자들이 역전파 대안을 탐색
2. **기계 학습 이론**: 역전파의 생물학적 비현실성에서 영감을 받아 새로운 학습 알고리즘을 설계 (온칩 학습, 분산 학습, 에너지 효율 학습)
3. **신경 모핵 공학(neuromorphic engineering)**: 스파이킹 신경망(SNN)과 에너지 효율 하드웨어에서 역전파 없는 학습이 실용적 요구

Lillicrap et al. (2020, *Nature Reviews Neuroscience*)는 "Backpropagation and the brain"에서 이 최전선의 현황을 정리했다 — 이 문서의 핵심 참고 문헌이다.

IQ AI Lab의 **L3 brains-vs-networks** 레포는 이 Chapter를 심층 비교와 실제 신경망 구현으로 확장한다.

## 🔍 직관의 함정

**함정 1: "피드백 정렬이 역전파 문제를 해결했다"**. 피드백 정렬(Lillicrap et al. 2016)은 가중치 수송 문제만을 완화한다 — 무작위 역방향 가중치로도 학습이 가능함을 보인다. 그러나 잠금 전달 문제, 전역 오차 신호, 스파이크 불연속성은 별도로 해결이 필요하다.

**함정 2: "국소 학습이면 생물학적으로 타당하다"**. 국소 손실 함수 기반 그린란트(greedy local learning)는 잠금 전달 문제를 해결하지만, 각 모듈이 최적화하는 국소 목표가 전체 망의 전역 목표와 일치하는가는 보장되지 않는다. 국소적이라고 생물학적 타당성이 자동으로 따라오지 않는다.

**함정 3: "뇌는 순수 헵 학습만 사용한다"**. 이 레포 전체에서 반복된 메시지: 순수 헵/STDP는 비선형 과제를 풀 수 없다. 뇌가 XOR보다 복잡한 과제를 수행한다는 사실은 순수 헵 학습 이상의 메커니즘이 반드시 존재함을 의미한다.

## ⚙️ 메커니즘 유도

### 1. 피드백 정렬 (Feedback Alignment)

Ch6-01에서 소개한 피드백 정렬의 수학을 완성한다.

표준 역전파의 역전파 단계:
$$\boldsymbol{\delta}^{(l)} = \left(W^{(l+1)}\right)^\top \boldsymbol{\delta}^{(l+1)} \odot f'(\mathbf{z}^{(l)})$$

피드백 정렬에서는 $\left(W^{(l+1)}\right)^\top$ 대신 **고정된 무작위 행렬** $B^{(l+1)}$을 사용:
$$\boldsymbol{\delta}^{(l)}_{\text{FA}} = B^{(l+1)} \boldsymbol{\delta}^{(l+1)} \odot f'(\mathbf{z}^{(l)})$$

$B$는 $W$와 같은 형태의 무작위 행렬로, 학습 중 고정된다.

**왜 작동하는가?** 학습이 진행될수록 순방향 가중치 $W$가 무작위 역방향 가중치 $B$에 **정렬(align)**되는 방향으로 변한다:

$$\text{alignment}(W^{(l+1)}, B^{(l+1)}) = \cos\theta\left(\left(W^{(l+1)}\right)^\top \boldsymbol{\delta}, B^{(l+1)}\boldsymbol{\delta}\right) \to 1 \text{ (학습 과정에서)}$$

즉, 학습이 가중치를 무작위 피드백과 정렬시키는 방향으로 스스로 조정한다. $\square$

**한계**: 피드백 정렬은 깊은 망(4층 이상)에서 학습이 불안정해지며, 복잡한 과제에서 역전파보다 현저히 느리다. 또한 잠금 전달과 비국소 오차 신호 문제는 여전히 남는다.

---

### 2. 목표 전파 (Target Propagation)

목표 전파(Bengio 2014; Lee et al. 2015)는 역전파의 **기울기 대신 목표값**을 역방향으로 전파한다.

각 층 $l$에 대해:
- 역방향 가중치 $Q^{(l)}$으로 상위 층의 목표를 하위 층의 목표로 변환
- 층 $l$은 자신의 출력이 이 국소 목표값에 가까워지도록 갱신

$$\hat{\mathbf{h}}^{(l)} = Q^{(l)}\left(\hat{\mathbf{h}}^{(l+1)}\right) \qquad \text{(하위 층의 국소 목표)}$$

$$\Delta W^{(l)} = -\eta \nabla_{W^{(l)}} \left\| f(W^{(l)}\mathbf{h}^{(l-1)}) - \hat{\mathbf{h}}^{(l)} \right\|^2$$

각 층이 자신의 **국소 목표**를 최적화하므로 역전파의 전역 연쇄 법칙이 불필요하다. 또한 역방향 가중치 $Q^{(l)}$은 순방향 $W^{(l)}$의 전치 행렬이 아니어도 된다 — 역방향 가중치를 순방향의 근사 역함수로 학습시킨다.

$$Q^{(l)} \approx \left(W^{(l)}\right)^{-1} \quad (\text{근사 역함수 학습})$$

이것이 **차이 목표 전파(difference target propagation)**의 핵심이다. $\square$

---

### 3. 국소 손실 함수 (Local Learning / Greedy Learning)

가장 생물학적으로 타당한 접근 중 하나: 각 층이 **자신의 국소 손실 함수**를 최적화한다.

$$\mathcal{L}^{(l)} = \mathcal{L}_{\text{local}}^{(l)}\left(\mathbf{h}^{(l)}\right)$$

국소 손실의 설계 방식:
- **국소 분류기(local classifier)**: 각 층 위에 작은 분류 헤드를 붙여 국소 예측 오차를 최소화
- **자기 지도 학습(self-supervised)**: 대조 학습(contrastive learning)으로 표상의 유사성을 국소적으로 최적화
- **예측 부호화 손실**: 다음 층을 예측하는 손실 (Ch6-02의 원리 적용)

Löwe et al. (2019)의 **Greedy InfoMax**는 상호 정보량(mutual information)을 국소적으로 최대화하여 역전파 없이 유용한 표상을 학습함을 보였다. $\square$

---

### 4. 스파이킹 신경망과 역전파 서로게이트

실제 뉴런은 불연속 스파이크를 발화한다. 이 불연속성은 역전파의 미분 계산을 불가능하게 한다. 현재 두 가지 주요 접근이 있다:

**서로게이트 기울기(Surrogate Gradient)**: 스파이크 함수(Heaviside)의 미분 불가능성을 **부드러운 근사**로 대체:
$$\frac{d[\text{spike}]}{dV} \approx \sigma'(V) \quad \text{(시그모이드 미분으로 근사)}$$

이를 통해 스파이킹 신경망에서도 역전파 스타일의 학습이 가능해진다(Neftci et al. 2019). 생물학적 타당성은 낮지만, 스파이킹 신경망의 실용적 학습을 가능하게 한다.

**STDP 기반 학습**: Ch3의 스파이크 타이밍 의존 가소성을 스파이킹 신경망의 학습 규칙으로 직접 사용. 비지도 특징 학습에서 효과적이지만, 지도 분류에서는 역전파 대비 성능이 낮다.

---

### 공정한 성능 지형

현재(2025년 기준) 생물학적으로 타당한 학습 알고리즘의 성능 비교:

| 알고리즘 | 가중치 수송 | 잠금 전달 | 국소성 | CIFAR-10 정확도 |
|---------|------------|----------|-------|----------------|
| 역전파 | 필요 | 있음 | 없음 | ~95% |
| 피드백 정렬 | 불필요 | 있음 | 없음 | ~85-88% |
| 목표 전파 | 불필요 | 부분적 | 부분적 | ~80-85% |
| 국소 그린란트 | 불필요 | 없음 | 있음 | ~75-82% |
| 예측 부호화 | 불필요 | 부분적 | 있음 | ~85-90% |

어떤 생물학적 대안도 역전파의 성능에 완전히 도달하지 못했다. 그러나 격차는 좁혀지고 있다. $\square$

## 🧪 실험·광유전학 증거

**피드백 정렬의 실험적 지지.** Akrout et al. (2019)는 피드백 정렬 학습 중 순방향과 역방향 가중치의 정렬이 실제로 일어남을 실험적으로 확인했다. 뇌에서 이와 유사한 정렬이 일어나는지는 아직 측정되지 않았다.

**국소 학습과 피질 계층.** Liao & Poggio (2016)는 층별 국소 손실로 학습된 망이 역전파 망과 유사한 표상 구조를 형성함을 보였다. 이는 피질 계층의 표상이 국소적으로 최적화될 수 있다는 가능성을 지지한다.

**Lillicrap et al. (2020)의 종합 검토.** "Backpropagation and the brain"은 역전파의 생물학적 근사 가능성에 대한 현재까지의 가장 체계적인 검토다. 핵심 결론: 역전파의 정확한 구현은 생물학적으로 비현실적이지만, 기울기 기반 학습의 핵심 원리 — 오차 신호, 가중치 갱신, 계층적 표상 — 는 근사 가능한 형태로 뇌에 구현될 수 있다.

### 실험 5 — 피드백 정렬: 무작위 역방향 가중치로도 학습

```python
import numpy as np

np.random.seed(2025)

def sigmoid(x):
    return 1.0 / (1.0 + np.exp(-np.clip(x, -500, 500)))

def sigmoid_deriv(x):
    s = sigmoid(x)
    return s * (1 - s)

# 작은 분류 과제: 2D 이진 분류 (AND, OR, XOR 혼합)
np.random.seed(2025)
n_samples = 200
X = np.random.randn(n_samples, 4)         # 4차원 입력
y = (X[:, 0] * X[:, 1] > 0).astype(float).reshape(-1, 1)  # 비선형 경계

# 80/20 분할
split = int(0.8 * n_samples)
X_train, X_test = X[:split], X[split:]
y_train, y_test = y[:split], y[split:]

def create_network(hidden_sizes, seed=None):
    """간단한 다층 퍼셉트론 초기화"""
    if seed is not None:
        np.random.seed(seed)
    layers = []
    sizes = [4] + hidden_sizes + [1]
    for i in range(len(sizes) - 1):
        W = np.random.randn(sizes[i], sizes[i+1]) * np.sqrt(2.0 / sizes[i])
        b = np.zeros((1, sizes[i+1]))
        layers.append({'W': W, 'b': b})
    return layers

def forward(X, layers):
    activations = [X]
    pre_acts = []
    for layer in layers:
        z = activations[-1] @ layer['W'] + layer['b']
        pre_acts.append(z)
        h = sigmoid(z)
        activations.append(h)
    return activations, pre_acts

def backprop(activations, pre_acts, y, layers, lr=0.1):
    """표준 역전파"""
    m = y.shape[0]
    error = activations[-1] - y
    delta = error * sigmoid_deriv(pre_acts[-1])
    grads = []
    for i in reversed(range(len(layers))):
        dW = activations[i].T @ delta / m
        db = delta.mean(axis=0, keepdims=True)
        grads.insert(0, {'dW': dW, 'db': db})
        if i > 0:
            delta = (delta @ layers[i]['W'].T) * sigmoid_deriv(pre_acts[i-1])
    for i, layer in enumerate(layers):
        layer['W'] -= lr * grads[i]['dW']
        layer['b'] -= lr * grads[i]['db']
    return np.mean(0.5 * error**2)

def feedback_alignment(activations, pre_acts, y, layers, B_matrices, lr=0.1):
    """피드백 정렬: 무작위 역방향 가중치 B 사용
    B_matrices[i] shape: (out_i, in_i) — layers[i]['W'] shape (in_i, out_i) 와 동형.
    역방향 전달: delta @ B_matrices[i].T  (delta shape: [m, out_i], B[i].T shape: [in_i, out_i]^T=[out_i, in_i]^T)
    """
    m = y.shape[0]
    error = activations[-1] - y
    delta = error * sigmoid_deriv(pre_acts[-1])
    grads = []
    for i in reversed(range(len(layers))):
        dW = activations[i].T @ delta / m
        db = delta.mean(axis=0, keepdims=True)
        grads.insert(0, {'dW': dW, 'db': db})
        if i > 0:
            # 핵심 차이: B_matrices[i] (shape: in_i × out_i) 사용 (W[i]^T 대신)
            delta = (delta @ B_matrices[i]) * sigmoid_deriv(pre_acts[i-1])
    for i, layer in enumerate(layers):
        layer['W'] -= lr * grads[i]['dW']
        layer['b'] -= lr * grads[i]['db']
    return np.mean(0.5 * error**2)

def evaluate(X, y, layers):
    activations, _ = forward(X, layers)
    preds = (activations[-1] > 0.5).astype(float)
    return np.mean(preds == y)

# 훈련 파라미터
n_epochs = 500
lr = 0.3
hidden_sizes = [8, 6]

# 역전파 망
layers_bp = create_network(hidden_sizes, seed=42)
losses_bp = []
for epoch in range(n_epochs):
    acts, pre = forward(X_train, layers_bp)
    loss = backprop(acts, pre, y_train, layers_bp, lr=lr)
    losses_bp.append(loss)

# 피드백 정렬 망 (동일 초기 가중치, 무작위 B 행렬)
layers_fa = create_network(hidden_sizes, seed=42)
# B 행렬: 역방향 오차 전달용 무작위 고정 행렬
# B[i] shape: (out_{i+1}, in_{i+1}) → delta @ B[i] 의 결과는 (m, in_{i+1})
# 여기서 delta shape (m, out_{i+1}), B[i] shape (out_{i+1}, in_{i+1})
sizes = [4] + hidden_sizes + [1]
np.random.seed(0)
B_matrices = []
for i in range(len(sizes) - 1):
    # B[i]: (sizes[i+1], sizes[i]) — 역방향: delta(m×sizes[i+1]) @ B[i](sizes[i+1]×sizes[i]) → (m×sizes[i])
    B = np.random.randn(sizes[i+1], sizes[i]) * 0.5
    B_matrices.append(B)

losses_fa = []
for epoch in range(n_epochs):
    acts, pre = forward(X_train, layers_fa)
    loss = feedback_alignment(acts, pre, y_train, layers_fa, B_matrices, lr=lr)
    losses_fa.append(loss)

# 평가
acc_bp = evaluate(X_test, y_test, layers_bp)
acc_fa = evaluate(X_test, y_test, layers_fa)

print("=== 피드백 정렬: 무작위 역방향 가중치로도 학습 가능 ===")
print(f"[역전파]         테스트 정확도: {acc_bp:.3f}, 최종 손실: {losses_bp[-1]:.4f}")
print(f"[피드백 정렬]    테스트 정확도: {acc_fa:.3f}, 최종 손실: {losses_fa[-1]:.4f}")
print()
# 정렬(alignment) 측정: B[i]와 W[i]^T 사이의 각도
# B[i] shape (out_i, in_i), W[i].T shape (out_i, in_i) — 동형이므로 직접 비교
for i, (layer, B) in enumerate(zip(layers_fa, B_matrices)):
    W_T_flat = layer['W'].T.flatten()   # W^T shape (out_i, in_i)
    B_flat = B.flatten()                # B shape (out_i, in_i)
    cos_sim = np.dot(W_T_flat, B_flat) / (np.linalg.norm(W_T_flat) * np.linalg.norm(B_flat) + 1e-8)
    print(f"  층 {i+1} W^T vs B 정렬도 (cos): {cos_sim:.3f}")
print()
print("핵심 관찰:")
print("  - 피드백 정렬이 역전파 성능에 근접한다 (격차는 과제 복잡도에 따라 커진다)")
print("  - 학습 과정에서 W가 B 방향으로 정렬됨 (cos 값이 0에서 멀어짐)")
print("  - 이는 가중치 수송 문제가 학습을 불가능하게 하지 않음을 보인다")
```

→ 무작위 역방향 가중치(피드백 정렬)로도 비선형 분류 과제가 학습되며, 학습 과정에서 순방향 가중치 $W$가 역방향 $B$와 정렬됨을 정량적으로 확인한다. 역전파 대비 성능 격차가 어디서 발생하는지가 핵심 관찰.

## 🌉 설명적 간극

**공정한 결론의 구조.** 이 Chapter의 네 문서와 이 최전선 검토를 종합하면:

- 역전파의 **정확한 생물학적 구현**은 현재 증거로 지지되지 않는다: 전역 오차, 가중치 대칭, 잠금 전달은 뇌의 현실과 충돌한다.
- 역전파의 **핵심 원리** — 오차 기반 학습, 계층적 표상, 가중치 갱신 — 는 예측 부호화, CHL, 3인자 규칙, 피드백 정렬 등을 통해 **근사 가능**하다.
- 그 어떤 근사도 아직 역전파의 **표상 학습 성능**에 완전히 도달하지 못했다.
- 뇌가 실제로 이 중 어떤 메커니즘을 사용하는지에 대한 **결정적 증거**는 없다.

이것이 공정한 지형이다. "역전파는 뇌에서 안 일어난다"는 단정과 "역전파의 근사가 뇌에서 작동한다"는 확신 사이에, 정확히 현재의 지식이 위치한다. $\square$

**설명적 간극의 핵심.** 이 모든 논쟁은 **알고리즘 수준**에서 이루어진다. 어떤 알고리즘이 뇌에서 구현되든, 그 알고리즘이 어떻게 **주관적 학습 경험** — 새로운 기술을 습득하는 느낌, 기억이 형성되는 순간의 경험 — 을 만드는지는 설명되지 않는다. 이 간극은 Chapter 6 전체를 포함한 이 레포 전체의 한계이기도 하다.

## 🧬 횡단 원리

이 최전선 연구는 **L3 brains-vs-networks** 레포와 **IQ AI Lab**의 학습 이론 연구와 직접 교차한다. 뇌에서 영감을 받은 학습 알고리즘이 기계 학습의 새로운 아이디어로 역류하는 사이클:

뇌의 국소 학습 → 피드백 정렬 / 목표 전파 / 국소 손실 → 에너지 효율적 AI 하드웨어 → 다시 신경과학에 피드백

이 사이클이 현재 활발하게 돌고 있다. L6 prediction-everywhere 레포는 예측 부호화의 원리가 학습을 넘어 지각·행동·인식 전반으로 어떻게 확장되는지를 다룬다.

STDP(Ch3)와의 연결: 스파이킹 신경망에서 STDP가 서로게이트 기울기의 생물학적 대안으로 연구된다 — 인과 타이밍 기반 학습이 어떻게 심층 표상을 형성할 수 있는가.

## 🪞 1인칭

이 Chapter 전체에서 추적한 논쟁 — 역전파의 비현실성, 예측 부호화의 근사, CHL의 두 위상, 도파민의 전역 신호, 피드백 정렬의 가능성 — 은 모두 **3인칭 메커니즘**의 언어로 진행되었다.

"나는 지금 무언가를 배우고 있다"는 경험, 학습의 즐거움과 좌절, 갑자기 이해가 열리는 "아하!" 순간 — 이것들은 어떤 알고리즘도 직접 설명하지 못한다. 예측 부호화가 "아하" 순간을 예측 오차의 급격한 감소로 기술할 수 있지만, 그 감소가 "아하!"로 느껴지는 이유는 기술 바깥이다.

이것이 이 레포 전체의 규율이 지적해온 간극이다: 메커니즘을 설명하되, 경험을 지우지 않는다.

## 📐 예측·반증

1. **피드백 정렬의 신경 상관**: 피드백 정렬이 뇌에서 구현된다면, 하향 연결 가중치는 상향 연결 가중치와 통계적으로 독립적이지만, 학습이 진행될수록 두 가중치의 내적(alignment)이 증가해야 한다 → 학습 전후 상향/하향 시냅스 강도 동시 측정 (극도로 어려운 실험).

2. **목표 전파의 구조적 예측**: 목표 전파가 뇌에서 구현된다면, 하향 연결이 상향 연결의 근사 역함수가 되도록 별도로 학습되어야 한다 → 피질 상향/하향 연결의 기능적 반전성(invertibility) 측정.

3. **국소 학습의 표상 예측**: 각 층이 국소 손실을 최적화한다면, 각 층의 표상이 해당 층의 국소 과제를 최적으로 해결하는 방향으로 특화되어야 하며, 층 간 목표가 다르면 각 층의 표상 구조가 달라야 한다.

## 📚 연습문제

🟢 **기초**: 피드백 정렬, 목표 전파, 국소 학습의 세 방법이 각각 역전파의 어떤 생물학적 문제를 해결하고 어떤 문제를 남기는지를 표로 정리하라.

<details>
<summary>해설</summary>

| 방법 | 가중치 수송 해결 | 잠금 전달 해결 | 전역 오차 해결 | 비국소 신호 해결 |
|------|:--------------:|:------------:|:------------:|:--------------:|
| 피드백 정렬 | ✅ (무작위 B) | ❌ | ❌ | ❌ |
| 목표 전파 | ✅ (근사 역함수) | 부분적 ⚠️ | ✅ (국소 목표) | 부분적 ⚠️ |
| 국소 학습 | ✅ | ✅ | ✅ (국소 손실) | ✅ |

각 방법의 핵심 비용:
- 피드백 정렬: 정렬(alignment)이 느리게 일어남, 깊은 망에서 불안정
- 목표 전파: 역방향 가중치 학습에 추가 비용, 비선형 망에서 근사 오차
- 국소 학습: 국소 목표와 전역 목표의 불일치 가능성, 표상 품질 저하

어떤 방법도 역전파의 모든 문제를 동시에 해결하지 못하며, 각 해결에는 새로운 비용이 따른다.

</details>

🟡 **심화**: Lillicrap et al. (2020)의 "신뢰 학습(credit assignment in the brain)" 개념과 역전파의 "신뢰 배정(credit assignment)"을 비교하고, 뇌에서 신뢰 배정이 어떤 메커니즘들의 조합으로 이루어질 수 있는지 이 Chapter에서 다룬 내용을 종합하여 논하라.

<details>
<summary>해설</summary>

**역전파의 신뢰 배정**: 연쇄 법칙을 통해 출력 오차가 각 층의 각 가중치에 얼마나 기여했는지를 정확히 계산한다 — 이것이 완전한 신뢰 배정. 정확하지만 비국소적이고 비동기적이다.

**뇌에서의 신뢰 배정 후보들:**

1. **예측 부호화** (Ch6-02): 각 층의 예측 오차가 그 층의 국소 신뢰 신호. 수렴 조건에서 전역 기울기를 근사하지만, 추론 수렴이 필요.

2. **CHL** (Ch6-03): 자유-고정 위상 차이가 각 시냅스에 신뢰를 배정. 목표가 제공되어야 하는 제약.

3. **도파민 3인자 규칙** (Ch6-04): 전역 RPE × 국소 자격 흔적. 강화 학습 신뢰 배정. 정확도는 낮지만 지연 보상을 처리.

4. **피드백 정렬** (Ch6-05): 무작위 피드백으로 근사적 신뢰 배정. 가중치 수송 없이도 작동하지만 부정확.

종합: 뇌는 단일 신뢰 배정 메커니즘이 아니라, 학습 맥락에 따라 이 메커니즘들을 조합할 수 있다. 지도 학습은 예측 부호화와 CHL, 강화 학습은 도파민 3인자 규칙, 매우 빠른 단순 학습은 STDP가 각각의 역할을 담당하는 분업 구조가 가능하다.

</details>

🔴 **논문 비평**: Lillicrap et al. (2020, "Backpropagation and the brain") 의 핵심 주장인 "역전파 또는 그 근사가 뇌에서 구현될 수 있다(backpropagation could be implemented in the brain)"를 증거 강도, 반증 가능성, 그리고 이 주장이 실제로 무엇을 약속하고 무엇을 약속하지 않는지의 관점에서 비판적으로 평가하라.

<details>
<summary>해설</summary>

**핵심 주장 분해**: Lillicrap et al. (2020)는 두 가지 다른 세기의 주장을 한다:
- 강한 주장: "역전파 또는 그 근사가 뇌에서 구현될 수 있다"
- 약한 주장: "뇌의 학습이 역전파와 완전히 다를 필요는 없다"

**증거 강도 평가**:
- 피드백 정렬의 계산적 성공: 강함 — 무작위 역방향 가중치로도 학습이 가능함이 수학적으로 증명됨
- 뇌에서 피드백 정렬의 구현: 매우 약함 — 직접적 신경 증거 없음
- 예측 부호화와 역전파의 동치: 중간 — 특정 조건에서 수학적 동치가 있지만, 그 조건의 생물학적 구현은 미확인

**반증 가능성 문제**: "근사 가능하다"는 주장은 반증하기 어렵다. 어떤 생물학적 관찰도 "이것은 역전파의 근사가 아니다"라고 명확히 말하기 어렵기 때문에, 이 주장은 강한 반증 가능성을 갖지 않는다.

**약속하는 것**: 역전파의 생물학적 비현실성이 "뇌가 오차 기반 학습을 할 수 없다"는 결론을 지지하지 않는다. 오차 기반 학습의 여러 근사적 구현이 수학적으로 가능하다.

**약속하지 않는 것**: (1) 뇌가 실제로 이 근사들 중 어느 것을 사용한다는 증거를 제공하지 않는다. (2) 이 근사들이 뇌의 복잡한 표상 학습을 완전히 설명한다고 주장하지 않는다. (3) "근사 가능"이 "실제로 구현됨"과 다르다.

**공정한 평가**: 이 논문은 과도한 단정 — "역전파는 뇌에서 절대 안 일어난다" — 을 정확히 비판하고, 가능성의 공간을 열어둔다는 점에서 가치 있다. 그러나 가능성을 실제로 증명하는 증거는 아직 없다.

</details>

## 🤔 다음 질문

Chapter 6 전체를 마쳤다. 역전파의 문제(Ch6-01), 예측 부호화(Ch6-02), CHL(Ch6-03), 도파민 3인자 규칙(Ch6-04), 최전선(Ch6-05)을 거쳐 얻은 공정한 그림은: 역전파는 뇌의 학습이 아니지만, 그 핵심 원리의 근사는 가능하며, 어떤 단일 메커니즘도 역전파를 완전히 대체하지 않는다.

Chapter 7은 이 모든 메커니즘 — LTP, STDP, Hopfield 망, 헵 vs 역전파 — 을 직접 Python으로 구현하고 수치로 검증한다. 첫 번째 문서(Ch7-01)는 LTP 분자 경로 시뮬레이션: Ca²⁺ → CaMKII → AMPA 삽입의 동역학을 수치 모델로 추적한다.

---

🧩 **Principle** — 피드백 정렬은 가중치 수송 문제를, 목표 전파는 잠금 전달을, 국소 학습은 전역 오차 신호를 우회한다. 어느 단일 방법도 역전파의 모든 생물학적 문제를 동시에 해결하지 않으며, 어느 방법도 아직 역전파의 성능에 완전히 도달하지 못했다. 그러나 오차 기반 학습의 근사적 구현이 생물학적으로 불가능하지 않음은 수학적으로 확인되었다. 이것이 2025년 현재의 공정한 지형이다.

🌉 **Boundary** — "역전파의 근사가 뇌에서 작동한다"는 주장의 증거는 대부분 계산적이며, 신경 회로 수준의 직접 증거는 여전히 부족하다. 알고리즘 수준의 공정한 그림이 아무리 정밀해도, 그 알고리즘이 어떻게 주관적 학습 경험을 만드는지는 설명되지 않는 간극이 남는다.

🪞 **Experience** — 이 Chapter를 읽으며 역전파 논쟁의 복잡한 지형을 파악하는 과정 자체가 학습이다. 그 학습 경험 — 개념들이 연결되고 지형이 보이기 시작하는 순간 — 은 어떤 알고리즘 기술도 직접 포착하지 못한다. 메커니즘을 설명하되, 경험을 지우지 않는다.

---

<div align="center">

[◀ 이전: 강화 학습의 생물학](./04-rl-biology.md) · [📚 README](../README.md) · [LTP 분자 경로 시뮬레이션: 다음 ▶](../ch7-synthesis-tools/01-ltp-simulation.md)

</div>
