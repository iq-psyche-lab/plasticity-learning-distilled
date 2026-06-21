<div align="center">

# 🧠 Plasticity & Learning Distilled

### **"기억은 시냅스에 저장된다"** 고 말하는 것과,

$$\Delta w_{ij} = \eta\, x_i x_j \quad(\text{Hebb}),\qquad \text{Ca}^{2+}\!\uparrow \to \text{CaMKII} \to \text{AMPA 삽입} \to w\!\uparrow$$

### 헵 가소성이 **어떤 분자 단계** 에서 시냅스 효율을 바꾸는지 — NMDA 가 *코인시던스* 를 어떻게 탐지하고 LTP 가 AMPA 삽입으로 어떻게 *유지* 되는지를 — 추적하는 것은 **다르다.**

<br/>

> *STDP 를 "인과율의 신경 구현" 으로 **듣는 것** 과,*
>
> $$\Delta w = \begin{cases} +A_+\,e^{-\Delta t/\tau_+} & \Delta t = t_{\text{post}}-t_{\text{pre}} > 0 \;(\text{pre 선행} \to \text{LTP}) \\ -A_-\,e^{+\Delta t/\tau_-} & \Delta t < 0 \;(\text{post 선행} \to \text{LTD}) \end{cases}$$
>
> *사전–사후 스파이크의 간격이 **왜** $\pm 20\,$ms 비대칭 창 안에서만 강화를 일으키는지 — 그 창이 *순서* 와 *인과* 를 어떻게 학습하는지를 아는 것은 다르다.*
>
> *"엔그램 세포를 발견했다" 는 뉴스를 **보는 것** 과,*
>
> $$\text{엔그램} = \text{형성 중 활성} \;\wedge\; \text{인출에 재활성이 필요}, \qquad \text{망각} \stackrel{?}{=} \text{저장 실패} \;\text{vs}\; \text{인출 실패}$$
>
> *광유전학이 특정 세포 집단을 기억 표상으로 **어떻게** 확인하고, 엔그램과 인출이 **왜** 분리될 수 있는지 — 망각이 삭제가 아니라 인출 실패일 수 있음을 아는 것은 다르다.*
>
> *"역전파는 뇌에서 일어나지 않는다" 고 **단정하는 것** 과,*
>
> $$\text{역전파 요구} = \{\text{전역 오차},\ \text{가중치 대칭},\ \text{잠금 전달}\} \;\not\subseteq\; \text{뇌의 국소·비대칭·불연속 현실}$$
>
> *무엇이 생물학적으로 비현실적이고, 예측 부호화·대조 헵 학습 같은 **어떤 근사** 가 가능한지를 아는 것은 다르다.*

<br/>

**경험은 어떻게 물질에 새겨지나** — 시냅스 가중치의 변화는 측정 불가능한 잔여가 아니라, 분자 경로·이온 동역학·학습 규칙의 *정밀한 지형* 으로 추적할 수 있다. 그리고 그 모든 메커니즘이 *함께* 도 닿지 못하는, *기억이 느껴진다는 것* 의 핵심이 어디인지를 정직하게 표시하는 것이 이 레포의 규율이다.

<br/>

**다루는 메커니즘 (분자에서 학습 원리로, 그리고 그 사이의 다리)**

헵의 원래 제안 · 단기·장기·구조 가소성 · Bliss–Lømo LTP · NMDA 코인시던스 탐지 · Mg²⁺ 블록 · Ca²⁺ → CaMKII → AMPA 인산화·삽입 · E-LTP / L-LTP · 단백질 합성 의존성 · LTD·PP1·PP2B · 시냅스 스케일링 · Markram·Bi & Poo STDP · 비대칭 지수 창 · 인과율 탐지 · 삼중 STDP · 전압 의존 변형 · Semon 의 엔그램 · Liu·Tonegawa 광유전학 · 두려움 조건화 표지·재활성화 · 인출 실패 이론 · 시스템 공고화 · H.M. · 해마–피질 전이 · 수면 재활성화·예파 복합체 · 재응고화 창 · 역전파의 생물학적 비현실성 · 예측 부호화 · 대조 헵 학습(CHL) · 도파민 3인자 규칙 · 생물학적으로 타당한 심층 학습 · Hopfield 용량 $0.138N$

<br/>

**핵심 질문**

> **경험은 *어떻게* 물질에 새겨지며 — 그 메커니즘은 *어디까지* 학습을 설명하는가?** 모든 가소성 규칙에는 그것이 구현하는 계산과, 도달하지 못하는 *기억의 경험* 이 있다. 이 레포는 **"기억은 저장된다"** 와 **"망각은 삭제다"** 와 **"엔그램 세포 = 기억"** 과 **"역전파는 뇌의 학습이 아니다(확정)"** 를 금지하고, 가소성의 정의부터 LTP/LTD 분자 경로·STDP·엔그램·시스템 공고화·역전파 논쟁까지 — **메커니즘 유도 → 실험·광유전학 증거 → 설명적 간극의 정직한 표시** 를 한 단계씩 전개합니다. 그리고 어떤 메커니즘도 홀로 *기억된다는 느낌* 을 설명하지 못한다는 것을, 그 *간극의 구조* 를 지도로 그립니다.

<br/>

[![Psyche](https://img.shields.io/badge/Psyche-L1_가소성·학습-ec4899?style=flat-square&logo=brain&logoColor=white)](https://github.com/iq-ai-lab)
[![GitHub](https://img.shields.io/badge/GitHub-iq--ai--lab-181717?style=flat-square&logo=github)](https://github.com/iq-ai-lab)
[![Python](https://img.shields.io/badge/Python-3.11-3776AB?style=flat-square&logo=python&logoColor=white)](https://www.python.org/)
[![NumPy](https://img.shields.io/badge/NumPy-1.26-013243?style=flat-square&logo=numpy&logoColor=white)](https://numpy.org/)
[![SciPy](https://img.shields.io/badge/SciPy-1.11-8CAAE6?style=flat-square&logo=scipy&logoColor=white)](https://scipy.org/)
[![Matplotlib](https://img.shields.io/badge/Matplotlib-3.8-11557C?style=flat-square)](https://matplotlib.org/)
[![Docs](https://img.shields.io/badge/Docs-34개-ec4899?style=flat-square&logo=readthedocs&logoColor=white)](./README.md)
[![Analysis](https://img.shields.io/badge/메커니즘_분석(□)-187개-success?style=flat-square)](./README.md)
[![Verifications](https://img.shields.io/badge/수치_실험-40개-critical?style=flat-square)](./README.md)
[![Exercises](https://img.shields.io/badge/Exercises-102개-orange?style=flat-square)](./README.md)
[![License](https://img.shields.io/badge/License-MIT-yellow?style=flat-square&logo=opensourceinitiative&logoColor=white)](./LICENSE)

<br/>

***Explain it, don't explain it away.***
*설명하되, 경험을 지우지 않는다.*

</div>

---

## 🎯 이 레포에 대하여

가소성을 다루는 자료는 대부분 **"기억은 시냅스에 저장된다"** 에서 멈추거나, 반대로 **"엔그램 세포를 찾았으니 기억을 설명했다"** 또는 **"역전파는 뇌에서 안 일어난다"** 라고 과신합니다. 하지만 LTP 가 *어떤 분자 단계* 로 유지되는지, STDP 의 비대칭 창이 *어떤 계산* 을 구현하는지, 광유전학 엔그램 실험이 *무엇을 증명하고 무엇을 증명 못 하는지*, 역전파의 *무엇이* 생물학적으로 비현실적이고 *어떤 근사* 가 가능한지 — 이런 "어떻게" 와 "어디까지" 는 제대로 구분되지 않습니다.

이 레포는 **학습을 통제 가능한 메커니즘의 지형** 으로 펼칩니다. 모든 가소성 규칙에 **분자 경로 · 유도 프로토콜 · 계산적 의미 · 도달하는 곳 · 도달 못 하는 곳(설명적 간극)** 을 명시하고, numpy/scipy 로 Ca²⁺ 동역학·STDP 창·Hopfield 기억·헵 vs 역전파를 직접 돌려 그 주장을 눈으로 검증합니다. **메커니즘을 설명하되, 기억의 경험을 지우지 않습니다.**

| 일반 자료 | 이 레포 |
|----------|---------|
| "기억은 시냅스에 저장된다" | **저장이 아니라 분자 연쇄** — NMDA 코인시던스 → Ca²⁺ → CaMKII → AMPA 삽입의 단계를 직접 추적. "시냅스가 강해진다" 의 *실제 인과 사슬* $\square$ |
| "NMDA 가 열리면 LTP" | **이중 의존 코인시던스 탐지기** — 리간드(글루타메이트) *와* 전압(탈분극)의 동시 충족으로만 Mg²⁺ 블록 제거. 사전·사후 동시성의 분자 구현 $\square$ |
| "LTP 는 시냅스를 강화한다" | **E-LTP vs L-LTP** — 수 시간의 조기 상과 단백질 합성 의존 후기 상의 분리. 기억 응고화와의 연결, 유지의 분자 조건 $\square$ |
| "STDP = 헵 학습의 시간 버전" | **인과율 학습 규칙** — $\Delta t>0$: LTP, $\Delta t<0$: LTD 의 비대칭. *선행하는 것이 강화된다* — 순서와 인과의 시간 정밀화 $\square$ |
| "엔그램 세포 = 기억" | **충분 조건인가?** — Liu·Tonegawa: 표지·재활성화가 행동을 재현하지만, 분산 표상·인출과의 관계는 미해결. 무엇이 증명되고 안 됐나 $\square$ |
| "망각은 기억의 삭제다" | **저장 실패 vs 인출 실패** — 엔그램은 존재하나 인출이 안 될 수 있다. 광유전 재활성화가 "사라진" 기억을 되살린다는 증거 $\square$ |
| "공고화는 한 번에 끝난다" | **세포 vs 시스템 두 단계** — 단백질 합성(수 시간)과 해마→피질 전이(수 주–년). 수면 재활성화·예파 복합체의 이전 역할 $\square$ |
| "역전파는 뇌에서 안 일어난다" | **공정한 대결** — 전역 오차·가중치 대칭·잠금 전달이 비현실적. 그러나 예측 부호화·CHL·3인자 규칙이 *근사* 가능. 확정 주장 금지 $\square$ |
| "헵 학습이면 충분하다" | **국소 학습의 한계** — 순수 헵/STDP 는 비선형(XOR) 과제에서 실패. 무엇을 풀고 무엇을 못 푸는지의 경계 $\square$ |
| 메커니즘 나열 | numpy/scipy 로 **Ca²⁺ 동역학·CaMKII** · **STDP 창** · **Hopfield 저장·인출·용량** · **헵 vs 역전파 수렴 비교** 를 직접 구현해 한계를 눈으로 확인 |

---

## 📌 Psyche 레이어 지도 — 선행과 창발

```
                          ┌──────────────── L1 (이 레포) ────────────────┐
[neurons-neural-codes] ───┤                                              │
   NMDA·시냅스 작동 원리   │   🧠  Plasticity & Learning Distilled        │
[brain-architecture] ─────┤   "기억은 저장이 아니라 분자 연쇄다"          │
   해마·편도체·소뇌 회로   │   "망각은 삭제가 아니라 인출 실패일 수 있다"  │
[neuromodulation] ────────┤   "역전파는 뇌의 학습이 아니지만 근사 가능"   │
   도파민·ACh 가 가소성    │   (시너지: 신경조절이 가소성을 조율)          │
   를 어떻게 조절하나      └──────────────────────┬───────────────────────┘
                                                 │  가소성이 실제로 학습이 되는 곳
        ┌────────────────────────────────────────┼─────────────────────────────────┐
        ▼              ▼               ▼               ▼                ▼            ▼
[L2 memory]      [L2 learning-decision] [L3 brains-vs-networks] [→ IQ AI Lab] [L6 prediction-everywhere]
 가소성에서 기억   보상예측오차와         생물학적 학습 vs        AI Lab 의      STDP 가 예측
 이 어떻게 창발    가소성·강화학습        역전파의 구체 비교       학습 이론과 교차  원리의 구현 본체
```

> ⚠️ **선행 학습**: 이 레포는 **neurons-neural-codes-distilled** (L1 — NMDA 수용체·시냅스 작동 원리) 를 **필수** 로, **brain-architecture-distilled** (L1 — 해마·편도체·소뇌의 학습 회로) 를 강력 권장으로 전제합니다.

> 🤝 **L1 내부 시너지**: **neuromodulation-arousal-distilled** — 도파민·아세틸콜린이 가소성을 *언제·어디서* 켜고 끄는가. 3인자 시냅스 규칙(pre × post × 신경조절)의 언어를 Chapter 6 과 공유합니다.

> 🪜 **창발 (위 레이어가 이 레포를 다시 쓴다)**: Chapter 2~4 의 분자 가소성과 엔그램은 **L2 memory** 의 기억 창발·응고화·재응고화로, Chapter 3·6 의 학습 규칙은 **L2 learning-decision** 의 보상 예측 오차·강화학습 신경 기반으로, Chapter 6 의 역전파 논쟁은 **L3 brains-vs-networks** 의 구체적 비교와 **IQ AI Lab** 의 학습 이론과의 교차로, 그리고 STDP 의 시간 인과 학습은 **L6 prediction-everywhere** 의 예측 원리 구현 본체로 이어집니다.

> 🟡 **이 레포의 성격**: 여기서 다루는 핵심 — **가소성이 기억의 충분 조건인가**, **엔그램이 기억 표상인가**, **역전파가 생물학적으로 근사 가능한가**, **가소성에서 기억의 경험으로의 간극** — 는 여전히 **진행 중인 신경과학·계산 영역** 입니다. 레포는 "정답" 이 아니라 **"경험이 물질에 새겨지는 메커니즘과, 그 메커니즘이 닿지 못하는 곳의 지도"** 를 제공합니다.

---

## 🚀 빠른 시작

각 챕터의 첫 문서부터 바로 시작하세요!

[![Ch1](https://img.shields.io/badge/🔹_Ch1-가소성_기초-ec4899?style=for-the-badge)](./ch1-plasticity-basics/01-what-is-plasticity.md)
[![Ch2](https://img.shields.io/badge/🔹_Ch2-LTP와_LTD-ec4899?style=for-the-badge)](./ch2-ltp-ltd/01-ltp-discovery.md)
[![Ch3](https://img.shields.io/badge/🔹_Ch3-STDP-ec4899?style=for-the-badge)](./ch3-stdp/01-stdp-discovery.md)
[![Ch4](https://img.shields.io/badge/🔹_Ch4-엔그램-ec4899?style=for-the-badge)](./ch4-engram/01-engram-concept.md)
[![Ch5](https://img.shields.io/badge/🔹_Ch5-시스템_공고화-ec4899?style=for-the-badge)](./ch5-consolidation/01-hippocampus-dependent.md)
[![Ch6](https://img.shields.io/badge/🔹_Ch6-생물_vs_역전파-ec4899?style=for-the-badge)](./ch6-bio-vs-backprop/01-backprop-problems.md)
[![Ch7](https://img.shields.io/badge/🔹_Ch7-종합·계산-ec4899?style=for-the-badge)](./ch7-synthesis-tools/01-ltp-simulation.md)

---

## 📚 전체 학습 지도

> 💡 각 챕터를 클릭하면 상세 문서 목록이 펼쳐집니다 · **총 34개 문서**

<br/>

### 🔹 Chapter 1: 가소성 — 물질이 경험을 기록하다

> **핵심 질문:** 시냅스 강도가 변할 수 있다는 것은 정확히 무엇을 의미하며, 헵의 원래 제안("함께 발화하면 함께 연결된다")은 무엇을 약속했는가? 가소성에는 어떤 종류(단기·장기, 시냅스 전·후, 구조·기능)가 있는가? *왜* 학습이 하필 시냅스 가중치 변화로 구현되는가? 그리고 가소성은 기억의 *필요* 조건인가 *충분* 조건인가?

<details>
<summary><b>가소성이란 무엇인가부터 기억과의 관계까지 (4개 문서)</b></summary>

<br/>

| 문서 | 핵심 메커니즘·반례·검증 |
|------|------------------------|
| [01. 가소성이란](./ch1-plasticity-basics/01-what-is-plasticity.md) | **헵의 원래 제안** — "함께 발화하면 함께 연결된다". 시냅스 효율이 *변할 수 있다* 는 것의 의미. $\Delta w_{ij}=\eta\,x_i x_j$ 의 의미와 한계 $\square$ |
| [02. 가소성의 종류](./ch1-plasticity-basics/02-types-of-plasticity.md) | **분류의 지도** — 단기(촉진·억압) vs 장기(LTP/LTD), 시냅스 전(방출 확률) vs 후(수용체), 기능적 vs 구조적(가시 형성). 시간·공간 척도 $\square$ |
| [03. 가소성의 계산적 이유](./ch1-plasticity-basics/03-computational-rationale.md) | **왜 가중치인가** — 학습 = 입출력 사상 변경, 그 자유도가 시냅스 가중치. 신경 학습 규칙의 일반 형식(국소성·헵성·오차 의존) $\square$ |
| [04. 가소성과 기억의 관계](./ch1-plasticity-basics/04-plasticity-and-memory.md) | **필요 vs 충분** — LTP 차단이 학습을 막는가(필요), LTP 유도가 기억을 만드는가(충분). SPW·점유 논변. 가소성≠기억의 첫 간극 $\square$ |

</details>

<br/>

### 🔹 Chapter 2: LTP 와 LTD — 분자 수준의 학습

> **핵심 질문:** Bliss·Lømo 는 *어떻게* 고빈도 자극이 시냅스를 강화함을 보였는가? NMDA 수용체는 *왜* 코인시던스 탐지기인가 — 전압·리간드 이중 의존과 Mg²⁺ 블록? Ca²⁺ 유입에서 CaMKII·AMPA 삽입까지의 분자 경로는? E-LTP 와 L-LTP 는 어떻게 갈리며, LTD 는 *어떻게* 시냅스를 약화하고, 시냅스 스케일링은 *왜* 필요한가?

<details>
<summary><b>LTP 의 발견부터 시냅스 항상성까지 (6개 문서)</b></summary>

<br/>

| 문서 | 핵심 메커니즘·반례·검증 |
|------|------------------------|
| [01. LTP 의 발견과 프로토콜](./ch2-ltp-ltd/01-ltp-discovery.md) | **Bliss & Lømo (1973)** — 토끼 해마 천공로의 고빈도 자극(테타닉)이 EPSP 를 지속 증가. 유도 프로토콜과 입력 특이성·협동성·연합성 $\square$ |
| [02. NMDA — 코인시던스 탐지기](./ch2-ltp-ltd/02-nmda-coincidence.md) | **이중 의존성** — 글루타메이트(리간드) *와* 탈분극(전압)이 동시여야 Mg²⁺ 블록 제거. 사전·사후 동시성을 분자가 *AND 게이트* 로 구현 $\square$ |
| [03. LTP 의 분자 경로](./ch2-ltp-ltd/03-ltp-molecular-pathway.md) | **Ca²⁺ → CaMKII → AMPA** — 칼슘 유입이 CaMKII 자가인산화를 켜고, AMPA 수용체를 인산화·삽입. EPSP 크기 증가의 인과 사슬 $\square$ |
| [04. LTP 의 지속성](./ch2-ltp-ltd/04-ltp-persistence.md) | **E-LTP vs L-LTP** — 조기(수 시간, 기존 단백질)와 후기(단백질 합성·유전자 전사 의존). 시냅스 태깅·포획 가설, 기억 응고화와의 연결 $\square$ |
| [05. LTD — 시냅스 약화](./ch2-ltp-ltd/05-ltd.md) | **낮은 빈도의 반대 방향** — 저빈도 자극의 적은 Ca²⁺ → PP1·PP2B(포스파타제) → AMPA 내재화. LTP 와 *역치로* 갈리는 Ca²⁺ 가설 $\square$ |
| [06. 시냅스 항상성](./ch2-ltp-ltd/06-synaptic-homeostasis.md) | **스케일링의 안정화** — 헵 가소성만으로는 폭주(과활성/불활성). 전역 시냅스 스케일링이 발화율을 표적값으로 되돌림. 안정성–가소성 딜레마 $\square$ |

</details>

<br/>

### 🔹 Chapter 3: STDP — 타이밍이 인과를 배운다

> **핵심 질문:** Markram·Bi & Poo 는 *어떻게* 스파이크 타이밍 창을 측정했는가? 사전 선행(+Δt)이 LTP, 사후 선행(−Δt)이 LTD 인 비대칭 지수 창은 *어떤* 계산을 구현하는가? STDP 가 *왜* "선행하는 것이 강화된다" 는 인과율 탐지인가? 시간 부호·순서 학습에서의 역할은? 그리고 STDP 는 모든 시냅스에서 같은가?

<details>
<summary><b>STDP 의 발견부터 그 한계와 변형까지 (5개 문서)</b></summary>

<br/>

| 문서 | 핵심 메커니즘·반례·검증 |
|------|------------------------|
| [01. STDP 의 발견](./ch3-stdp/01-stdp-discovery.md) | **Markram (1997)·Bi & Poo (1998)** — 사전·사후 스파이크 쌍의 *밀리초* 간격에 따라 강화/약화. 타이밍이 부호의 단위가 되는 실험 설계 $\square$ |
| [02. STDP 창의 구조](./ch3-stdp/02-stdp-window.md) | **비대칭 지수** — $\Delta w = A_+ e^{-\Delta t/\tau_+}$($\Delta t>0$) vs $-A_- e^{\Delta t/\tau_-}$($\Delta t<0$). $\tau\approx 20\,$ms 창의 모양과 폭 $\square$ |
| [03. STDP 의 계산적 의미](./ch3-stdp/03-stdp-computation.md) | **인과율 탐지 규칙** — pre→post(예측 성공)는 강화, post→pre(무관)는 약화. 헵의 원칙을 *시간 정밀화*, 가중치 분포의 자기조직화 $\square$ |
| [04. STDP 와 시간 부호](./ch3-stdp/04-stdp-temporal-code.md) | **순서를 배우는 시냅스** — STDP 가 시퀀스·지연 라인을 학습. 시간 부호 가설을 어떻게 지지하는가, 위상 세차·시퀀스 재생과의 연결 $\square$ |
| [05. STDP 의 한계와 변형](./ch3-stdp/05-stdp-variants.md) | **단순 쌍 규칙의 한계** — 모든 시냅스가 STDP 를 따르진 않음. 삼중(triplet) STDP·전압 의존·발화율 의존 변형. 생리적 다양성 $\square$ |

</details>

<br/>

### 🔹 Chapter 4: 엔그램 — 기억의 물리적 흔적

> **핵심 질문:** Semon 의 엔그램 개념은 현대에 *어떻게* 재정의되는가? Liu·Tonegawa 팀의 광유전학 실험은 *무엇을* 증명하는가 — 두려움 조건화 중 활성 세포 표지 → 빛 재활성화 → 기억 재현? 엔그램과 인출은 *왜* 분리될 수 있어 망각이 인출 실패일 수 있는가? 엔그램은 어떻게 이동·재응고화되며, 무엇이 *증명되지 않았는가*?

<details>
<summary><b>엔그램의 개념부터 연구의 한계까지 (5개 문서)</b></summary>

<br/>

| 문서 | 핵심 메커니즘·반례·검증 |
|------|------------------------|
| [01. 엔그램의 개념](./ch4-engram/01-engram-concept.md) | **Semon 에서 현대로** — 기억 흔적의 원래 제안과 재정의: 엔그램 = 형성 중 활성 + 인출에 재활성이 *필요* 한 세포 집단. 정의의 정밀화 $\square$ |
| [02. 광유전학으로 엔그램 찾기](./ch4-engram/02-optogenetic-engram.md) | **Liu·Ramirez·Tonegawa** — 활성 세포에 ChR2 표지(즉시초기유전자) → 빛 재활성화가 두려움 반응 재현. "기억을 켠다" 실험의 설계와 통제 $\square$ |
| [03. 엔그램과 인출의 분리](./ch4-engram/03-engram-retrieval.md) | **저장 실패 vs 인출 실패** — 역행 기억상실에서도 광유전 재활성화로 기억 회복. 엔그램은 *침묵* 할 수 있다. 망각의 재해석 $\square$ |
| [04. 엔그램의 이동·재응고화](./ch4-engram/04-engram-migration.md) | **해마 → 피질** — 단기에서 장기 저장으로의 엔그램 성숙. 인출 후 불안정해지는 재응고화 창, 기억 수정의 가능성 $\square$ |
| [05. 엔그램 연구의 한계](./ch4-engram/05-engram-limits.md) | **충분 조건인가** — 어떤 세포가 "그" 엔그램인가, 분산 표상과 어떻게 양립하나. 인공 기억(false memory)의 함의와 한계. 과장 금지 $\square$ |

</details>

<br/>

### 🔹 Chapter 5: 시스템 공고화 — 기억이 안정되다

> **핵심 질문:** H.M. 환자는 *왜* 해마가 새 기억 형성에 필수임을 보였는가? 기억 응고화의 두 단계(세포 수준 단백질 합성, 시스템 수준 피질 전이)는 어떻게 다른가? 수면은 *어떻게* 해마–피질 재활성화로 기억을 이전하며, 방추·예파 복합체의 역할은? 인출 후 기억이 다시 불안정해지는 재응고화는 외상 치료에 무엇을 약속하고 무엇을 약속 못 하는가?

<details>
<summary><b>해마 의존 기억부터 재응고화 창까지 (4개 문서)</b></summary>

<br/>

| 문서 | 핵심 메커니즘·반례·검증 |
|------|------------------------|
| [01. 해마 의존 기억](./ch5-consolidation/01-hippocampus-dependent.md) | **H.M. 의 교훈** — 양측 해마 절제 후 새 서술 기억 불가, 오래된 기억은 보존. 해마는 *형성* 에 필수, *저장소* 는 아니라는 분리 $\square$ |
| [02. 기억 응고화의 두 단계](./ch5-consolidation/02-two-stage-consolidation.md) | **세포 vs 시스템** — 세포 수준(단백질 합성, 수 시간)과 시스템 수준(피질 전이, 수 주–년). 표준 모델 vs 다중 흔적 이론 $\square$ |
| [03. 수면과 기억](./ch5-consolidation/03-sleep-and-memory.md) | **재활성화로 이전** — 서파 수면 중 해마 시퀀스 재생, 예파 복합체(SWR)·수면 방추가 피질로의 전이를 매개. 활성 시스템 공고화 가설 $\square$ |
| [04. 재응고화 창](./ch5-consolidation/04-reconsolidation.md) | **인출이 기억을 다시 연다** — 회상 후 단백질 합성 의존 재안정화. 그 창에서 기억 수정 가능(외상 치료 잠재력)과 경계·재현성 논쟁 $\square$ |

</details>

<br/>

### 🔹 Chapter 6: 생물학적 학습 vs 역전파

> **핵심 질문:** 역전파가 요구하는 것(전역 오차 신호·가중치 대칭·잠금 전달·연속 미분)은 *왜* 생물학적으로 비현실적인가? 예측 부호화는 *어떻게* 예측 오차를 국소 학습 신호로 만드는가? 대조 헵 학습(CHL)은 자유·고정 위상의 대비로 가중치를 갱신하고, 도파민은 *어떻게* 3인자 규칙의 전역 신호가 되는가? 그리고 생물학적으로 타당한 심층 학습의 현재 최전선은?

<details>
<summary><b>역전파의 문제점부터 현재의 최전선까지 (5개 문서)</b></summary>

<br/>

| 문서 | 핵심 메커니즘·반례·검증 |
|------|------------------------|
| [01. 역전파의 생물학적 문제점](./ch6-bio-vs-backprop/01-backprop-problems.md) | **네 가지 비현실성** — 전역 오차·가중치 대칭(weight transport)·잠금 전달(update locking)·비국소 신호. 뇌의 국소·비대칭·불연속 현실과의 충돌 $\square$ |
| [02. 예측 부호화 기반 학습](./ch6-bio-vs-backprop/02-predictive-coding.md) | **국소 오차로서의 학습** — 예측 오차가 층마다 국소 신호. 특정 조건에서 역전파를 *근사*(Whittington & Bogacz). 정보·예측 레이어와의 다리 $\square$ |
| [03. 대조 헵 학습 (CHL)](./ch6-bio-vs-backprop/03-contrastive-hebbian.md) | **두 위상의 대비** — 자유 위상과 고정(클램프) 위상의 활동 차이가 가중치를 갱신. 평형 전파(equilibrium propagation)와의 관계 $\square$ |
| [04. 강화 학습의 생물학](./ch6-bio-vs-backprop/04-rl-biology.md) | **도파민 = 전역 보상 신호** — 보상 예측 오차(RPE)가 3인자 규칙(pre × post × DA)을 게이트. 자격 흔적(eligibility trace) $\square$ |
| [05. 현재의 최전선](./ch6-bio-vs-backprop/05-frontier.md) | **공정한 결론** — 생물학적으로 타당한 심층 학습의 현황(피드백 정렬·target prop). 역전파는 뇌의 학습이 아니지만 *근사 가능* — IQ AI Lab·L3 와의 교차 $\square$ |

</details>

<br/>

### 🔹 Chapter 7: 종합 · 계산

> **핵심 질문:** Ca²⁺ 동역학·CaMKII 활성화·AMPA 삽입의 LTP 분자 경로를 어떻게 수치 모델로 구현하는가? 스파이크 쌍에서 STDP 가중치 변화를 어떻게 계산하는가? Hopfield 네트워크로 기억의 저장·인출·망각·용량($0.138N$)을 어떻게 시뮬레이션하는가? 같은 과제에서 헵 학습과 역전파의 수렴은 어떻게 다른가? 그리고 종합 — "경험이 물질에 새겨지는 방식과, 그 물질이 경험이 되는 방식의 간극" 은?

<details>
<summary><b>LTP 시뮬레이션부터 종합까지 (5개 문서)</b></summary>

<br/>

| 문서 | 핵심 메커니즘·반례·검증 |
|------|------------------------|
| [01. LTP 분자 경로 시뮬레이션](./ch7-synthesis-tools/01-ltp-simulation.md) | **Ca²⁺ → CaMKII → AMPA** — 코인시던스 시 Ca²⁺ 유입·감쇠($\tau_{ca}$), 고/저 역치로 LTP/LTD 분기. 분자 연쇄의 수치 모델(Python) $\square$ |
| [02. STDP 학습 규칙 구현](./ch7-synthesis-tools/02-stdp-implementation.md) | **비대칭 창 + 가중치 진화** — 스파이크 쌍의 $\Delta t$ 에서 $\Delta w$ 계산, 입력 상관 학습. STDP 창 시각화와 수렴(Python) $\square$ |
| [03. 엔그램 네트워크 모델](./ch7-synthesis-tools/03-engram-network.md) | **Hopfield 저장·인출·망각** — 헵 규칙 $W=\frac1N\sum_\mu \xi^\mu{\xi^\mu}^{\!\top}$, 비동기 갱신 인출, 용량 $\approx 0.138N$, 과부하 시 붕괴(Python) $\square$ |
| [04. 생물 vs 역전파 비교](./ch7-synthesis-tools/04-bio-vs-backprop-sim.md) | **같은 과제, 다른 학습** — 헵/국소 규칙 vs 역전파의 XOR 학습 곡선·수렴 비교. 국소 학습이 *어디서* 실패하는가(Python) $\square$ |
| [05. 종합](./ch7-synthesis-tools/05-synthesis.md) | **메커니즘의 지형과 그 너머** — LTP·STDP·엔그램·공고화·역전파를 한 지도로. 어떤 메커니즘도 *기억의 느낌* 을 설명 못 한다는 규율. L1 의 종착, 위 레이어로의 발사대(→ L2, L3, L6, IQ AI Lab) |

</details>

---

> 🆕 **2026-06 최신 업데이트**: Ch2-02 의 NMDA 를 전압·리간드 이중 의존 AND 게이트로 명시, Ch2-03 의 분자 경로를 Ca²⁺→CaMKII 자가인산화→AMPA 삽입 단계로 수치화, Ch2-05 의 LTD 를 Ca²⁺ 역치 가설로 LTP 와 통합, Ch3-02 의 STDP 창을 $\tau\approx 20\,$ms 비대칭 지수로 검증, Ch4-02 의 광유전 엔그램을 Liu·Ramirez 원전(즉시초기유전자 표지) 기준으로 정렬, Ch6-02 의 예측 부호화를 역전파 근사 정리(Whittington & Bogacz)로 보강, Ch7-03 의 Hopfield 용량을 $0.138N$ 수치 검증 — **10-섹션 Principle → Boundary → Experience 골격이 전체 34개 문서에서 일관** 됩니다.

## 📐 문서 형식 — Principle → Boundary → Experience

모든 문서는 **Psyche 표준 10-섹션** 으로 작성되고, 마지막 세 단(Principle · Boundary · Experience)으로 종결됩니다.

| # | 섹션 | 내용 |
|:-:|------|------|
| 1 | 🎯 **핵심 질문** | 어떤 가소성 현상을 어떤 분자·계산 원리에서 설명하나 |
| 2 | 🌍 **어디서 마주치나** | 이 가소성이 작동하는 장면(학습·기억·외상·치료) |
| 3 | 🔍 **직관의 함정** | "기억은 저장된다"·"망각은 삭제다" 같은 오해 |
| 4 | ⚙️ **메커니즘 유도** | 분자 경로·이온 동역학·학습 규칙을 단계별로 추적 |
| 5 | 🧪 **실험·광유전학 증거** | LTP 유도·엔그램 재활성화·기억 이전 실험 |
| 6 | 🌉 **설명적 간극** | 가소성이 학습을 설명해도 *기억된다는 경험* 은 어디서 남나 |
| 7 | 🧬 **횡단 원리** | 예측·자기참조가 가소성에서 어떻게 나타나나 |
| 8 | 🪞 **1인칭** | 기억이 형성·인출될 때 경험으로서 어떻게 느껴지나 |
| 9 | 📐 **예측·반증** | 이 가소성 이론이 내놓는 반증 가능한 예측 |
| 10 | 🤔 **다음 질문** | 다음 문서/레이어로의 연결 |

```
🧩 Principle  — 이 가소성 메커니즘이 어떻게 학습을 구현하는가
🌉 Boundary   — 가소성 설명이 기억 경험을 설명하지 못하는 지점
🪞 Experience — 학습·기억이 1인칭으로 어떻게 경험되는가
```

> 📚 **연습문제 총 102개** (34 문서 × 3): **기초 / 심화 / 논문 비평** 3-tier, 모두 `<details>` 펼침 해설. 헵 규칙의 정의부터 STDP 창 손 계산, LTP/LTD 의 Ca²⁺ 역치 분리, 엔그램의 상관/충분 분리, Hopfield 용량 유도, 역전파의 생물학적 비현실성까지 단계적 심화.
>
> 🧮 **수치 실험 총 40개** (문서당 1~2개 — `### 실험 N` 형식): Python 3 + numpy + scipy + matplotlib. Ca²⁺ 동역학·CaMKII · STDP 창 · Hopfield 저장·인출·용량 · 헵 vs 역전파 수렴 비교. 모든 코드 블록은 실행 검증을 거쳤습니다.
>
> 🧭 **푸터 네비게이션**: 각 문서 하단에 `◀ 이전 / 📚 README / 다음 ▶` 링크. 챕터 경계에서도 다음 챕터 첫 문서로 연결.

---

## 🏆 핵심 결과 인덱스

이 레포에서 **완전한 메커니즘 분석** 또는 **scipy/numpy 검증** 을 제공하는 대표 결과 모음입니다. 각 문서에서 $\square$ 로 종결되는 분석 또는 `results/` 하의 그림을 확인할 수 있습니다.

| 결과 | 서술 | 출처 문서 |
|------|------|----------|
| **NMDA 코인시던스 탐지** | 전압·리간드 이중 의존, Mg²⁺ 블록 제거 조건 | [Ch2-02](./ch2-ltp-ltd/02-nmda-coincidence.md) |
| **LTP 분자 연쇄** | Ca²⁺ → CaMKII → AMPA 인산화·삽입 | [Ch2-03](./ch2-ltp-ltd/03-ltp-molecular-pathway.md) |
| **E-LTP vs L-LTP** | 단백질 합성 의존성과 기억 응고화 연결 | [Ch2-04](./ch2-ltp-ltd/04-ltp-persistence.md) |
| **LTP/LTD Ca²⁺ 역치** | 같은 통로, 다른 칼슘 양이 강화/약화를 가름 | [Ch2-05](./ch2-ltp-ltd/05-ltd.md) |
| **STDP 비대칭 창** | $\Delta t>0$: LTP, $\Delta t<0$: LTD, $\tau\approx 20\,$ms | [Ch3-02](./ch3-stdp/02-stdp-window.md) |
| **STDP = 인과율 학습** | "선행하는 것이 강화된다" 의 계산적 의미 | [Ch3-03](./ch3-stdp/03-stdp-computation.md) |
| **광유전학 엔그램** | 표지·재활성화가 두려움 반응 재현(Liu·Tonegawa) | [Ch4-02](./ch4-engram/02-optogenetic-engram.md) |
| **저장 실패 vs 인출 실패** | 침묵 엔그램의 광유전 회복, 망각의 재해석 | [Ch4-03](./ch4-engram/03-engram-retrieval.md) |
| **시스템 공고화 두 단계** | 세포(단백질 합성) vs 시스템(피질 전이) | [Ch5-02](./ch5-consolidation/02-two-stage-consolidation.md) |
| **수면 재활성화** | 예파 복합체·방추가 기억을 피질로 이전 | [Ch5-03](./ch5-consolidation/03-sleep-and-memory.md) |
| **역전파의 비현실성** | 전역 오차·가중치 대칭·잠금 전달 | [Ch6-01](./ch6-bio-vs-backprop/01-backprop-problems.md) |
| **예측 부호화 근사** | 국소 오차가 역전파를 근사하는 조건 | [Ch6-02](./ch6-bio-vs-backprop/02-predictive-coding.md) |
| **LTP 분자 시뮬레이션** | Ca²⁺ 동역학·CaMKII·AMPA 삽입(Python) | [Ch7-01](./ch7-synthesis-tools/01-ltp-simulation.md) |
| **Hopfield 용량 $0.138N$** | 저장·인출·과부하 붕괴의 수치 검증(Python) | [Ch7-03](./ch7-synthesis-tools/03-engram-network.md) |
| **메커니즘의 지형도** | 어떤 메커니즘도 기억의 느낌을 설명 못 한다는 규율 | [Ch7-05](./ch7-synthesis-tools/05-synthesis.md) |

> 💡 **챕터별 문서·결과 수** (목표):
>
> | 챕터 | 문서 수 | $\square$ 분석 | 수치 실험 | 연습문제 |
> |------|---------|---------------|-----------|----------|
> | Ch1 가소성 기초 | 4 | 21 | 4 | 12 |
> | Ch2 LTP·LTD | 6 | 39 | 7 | 18 |
> | Ch3 STDP | 5 | 27 | 6 | 15 |
> | Ch4 엔그램 | 5 | 22 | 6 | 15 |
> | Ch5 시스템 공고화 | 4 | 19 | 4 | 12 |
> | Ch6 생물 vs 역전파 | 5 | 22 | 5 | 15 |
> | Ch7 종합·계산 | 5 | 37 | 8 | 15 |
> | **합계** | **34** | **187** | **40** | **102** |
>
> 연습문제는 문서당 3개 (기초/심화/논문 비평, 모두 `<details>` 해설) 로 총 **102개**, 수치 실험은 문서당 1~2개 (`### 실험 N` 형식) 로 총 **40개** 입니다.

---

## 💻 실험 환경

모든 챕터의 검증은 아래 환경에서 재현 가능합니다 (GPU 불필요 — 순수 numpy/scipy 기반).

```bash
# requirements.txt
numpy==1.26.0
scipy==1.11.0
matplotlib==3.8.0
pandas==2.1.0       # 시행 로그·가중치 진화 정리
jupyter==1.0.0
```

```bash
# 환경 설치 (CPU only, 1분 내)
pip install numpy==1.26.0 scipy==1.11.0 matplotlib==3.8.0 pandas==2.1.0 jupyter==1.0.0

jupyter notebook
```

```python
# 대표 실험 ① — STDP 학습 규칙: 비대칭 창이 인과를 배운다 (Ch3-02, Ch7-02)
import numpy as np

def stdp_update(delta_t, A_plus=0.01, A_minus=0.012,
                tau_plus=20.0, tau_minus=20.0):
    """delta_t = t_post - t_pre (ms). pre 선행(+)→LTP, post 선행(-)→LTD."""
    if delta_t > 0:
        return  A_plus  * np.exp(-delta_t / tau_plus)    # 인과: 강화
    else:
        return -A_minus * np.exp( delta_t / tau_minus)   # 무관: 약화

for dt in (-30, -10, -2, +2, +10, +30):
    print(f"Δt={dt:+3d} ms  →  Δw={stdp_update(dt):+.4f}")
# → 비대칭 창: pre 가 선행할 때만 강화, A_minus>A_plus 로 평균 약화(안정화)

# ─────────────────────────────────────────────
# 대표 실험 ② — LTP 분자 경로: Ca²⁺→CaMKII→AMPA (Ch2-03, Ch7-01)
#   코인시던스 시 Ca²⁺ 유입·감쇠(τ_ca), 고/저 역치로 LTP/LTD 분기
#
# 대표 실험 ③ — Hopfield 기억: 저장·인출·용량 0.138N (Ch4, Ch7-03)
#   헵 규칙으로 패턴 저장 → 비동기 갱신 인출 → 과부하 시 붕괴
#
# 대표 실험 ④ — 헵 vs 역전파: 같은 과제, 다른 수렴 (Ch6, Ch7-04)
#   국소 헵 학습이 비선형(XOR)에서 실패, 역전파의 성능 비교
```

```python
# 대표 실험 ③ — Hopfield 네트워크: 헵 학습으로 기억을 저장하고 인출한다
import numpy as np

class HopfieldNetwork:
    def __init__(self, n):
        self.n, self.W = n, np.zeros((n, n))
    def store(self, patterns):                      # 헵 규칙: W += ξξᵀ / N
        for p in patterns:
            self.W += np.outer(p, p) / self.n
        np.fill_diagonal(self.W, 0)
    def recall(self, query, steps=2000):            # 비동기 갱신
        s = query.copy()
        for _ in range(steps):
            i = np.random.randint(self.n)
            s[i] = np.sign(self.W[i] @ s or 1)
        return s

rng = np.random.default_rng(0)
n = 100
net = HopfieldNetwork(n)
patterns = [rng.choice([-1, 1], n) for _ in range(int(0.138 * n))]  # 이론 용량
net.store(patterns)
cue = patterns[0].copy(); cue[:15] *= -1            # 15% 손상된 단서
recovered = net.recall(cue)
print(f"용량 {int(0.138*n)}개 저장 · 복원 일치율 = {(recovered == patterns[0]).mean():.2f}")
# → 손상된 단서에서 저장 패턴을 복원: 분산 표상으로서의 기억(그리고 과부하 시 붕괴)
```

---

## 🗺️ 추천 학습 경로

<details>
<summary><b>🟢 "가소성·학습의 직관을 빠르게 잡고 싶다" — 입문 투어 (1주, 약 10~12시간)</b></summary>

<br/>

```
Day 1  Ch1-01  가소성이란
       Ch1-04  가소성과 기억의 관계
Day 2  Ch2-02  NMDA — 코인시던스 탐지기
       Ch2-03  LTP 의 분자 경로
Day 3  Ch3-02  STDP 창의 구조
       Ch3-03  STDP 의 계산적 의미
Day 4  Ch4-02  광유전학으로 엔그램 찾기
       Ch4-03  엔그램과 인출의 분리
Day 5  Ch5-03  수면과 기억
       Ch6-01  역전파의 생물학적 문제점
Day 6  Ch7-01  LTP 분자 경로 시뮬레이션
       Ch7-03  엔그램 네트워크 모델
Day 7  Ch6-05  현재의 최전선
       Ch7-05  종합
```

</details>

<details>
<summary><b>🟡 "메커니즘을 정복한다" — 이론 집중 (2주, 약 22~26시간)</b></summary>

<br/>

```
1주차 — 가소성·LTP/LTD·STDP
  Day 1  Ch1 전체            가소성·종류·계산적 이유·기억 관계
  Day 2  Ch2-01~03           LTP 발견 + NMDA + 분자 경로
  Day 3  Ch2-04~06           E/L-LTP + LTD + 시냅스 항상성
  Day 4  Ch3-01~03           STDP 발견 + 창 + 계산적 의미
  Day 5  Ch3-04~05           시간 부호 + 한계·변형
  Day 6  Ch4-01~03           엔그램 개념 + 광유전학 + 인출 분리
  Day 7  Ch4-04~05           이동·재응고화 + 한계

2주차 — 공고화·역전파·종합
  Day 1  Ch5-01~02           해마 의존 + 두 단계 공고화
  Day 2  Ch5-03~04           수면·기억 + 재응고화 창
  Day 3  Ch6-01~02           역전파 문제점 + 예측 부호화
  Day 4  Ch6-03~05           CHL + 강화학습 생물학 + 최전선
  Day 5  Ch7-01~02           LTP 시뮬레이션 + STDP 구현
  Day 6  Ch7-03~04           Hopfield + 헵 vs 역전파
  Day 7  Ch7-05              종합
```

</details>

<details>
<summary><b>🔴 "경험이 물질에 새겨지는 방식을 완전 정복한다" — 전체 정복 (7주, 약 35~45시간 + 실험 재현 10~12시간)</b></summary>

<br/>

```
1주차  Chapter 1 — 가소성 기초
        → 헵 규칙과 가소성의 종류 정리
        → 왜 학습이 시냅스 가중치 변화인가
        → 가소성의 필요/충분 조건 구분 내면화

2주차  Chapter 2 — LTP 와 LTD
        → NMDA 이중 의존·Mg²⁺ 블록 유도
        → Ca²⁺→CaMKII→AMPA 분자 연쇄 추적
        → E/L-LTP·LTD·항상성의 Ca²⁺ 역치 통합

3주차  Chapter 3 — STDP
        → 비대칭 지수 창 손 계산
        → 인과율 탐지로서의 STDP
        → 시간 부호·삼중 변형 정리

4주차  Chapter 4 — 엔그램
        → 광유전학 실험 설계와 통제
        → 저장 실패 vs 인출 실패 논변
        → 충분 조건·분산 표상의 미해결 정리

5주차  Chapter 5 — 시스템 공고화
        → H.M. 과 해마의 역할
        → 세포·시스템 두 단계 공고화
        → 수면 재활성화·재응고화 창

6주차  Chapter 6 — 생물 vs 역전파
        → 역전파의 네 가지 비현실성
        → 예측 부호화·CHL 근사
        → 3인자 규칙·생물학적 심층 학습 최전선

7주차  Chapter 7 — 종합·계산
        → LTP 분자·STDP·Hopfield 직접 구현
        → 헵 vs 역전파 수렴 비교
        → "물질이 경험이 되는 간극" 종합 + 위 레이어로의 다리
```

</details>

---

## 🔗 연관 레포지토리

| 레포 | 주요 내용 | 연관 챕터 |
|------|----------|-----------|
| [neurons-neural-codes-distilled](https://github.com/iq-ai-lab) | NMDA 수용체 · 시냅스 작동 원리 | **Ch2 전체** (분자 가소성의 기반) — **필수 선행 (L1)** |
| [brain-architecture-distilled](https://github.com/iq-ai-lab) | 해마 · 편도체 · 소뇌 학습 회로 | **Ch4, Ch5** (엔그램·공고화 회로) — 선행 (L1) |
| [neuromodulation-arousal-distilled](https://github.com/iq-ai-lab) | 도파민 · 아세틸콜린의 가소성 조절 | **Ch6-04** (3인자 시냅스 규칙) — 시너지 (L1) |
| [memory-distilled](https://github.com/iq-ai-lab) | 기억의 창발 · 응고화 · 재응고화 | **Ch4, Ch5** (가소성에서 기억으로) — 창발 (L2) |
| [learning-decision-distilled](https://github.com/iq-ai-lab) | 강화학습 신경 기반 · 보상 예측 오차 | **Ch3, Ch6-04** (학습 규칙의 의사결정) — 창발 (L2) |
| [brains-vs-networks-distilled](https://github.com/iq-ai-lab) | 생물학적 학습 vs 역전파 구체 비교 | **Ch6 전체** (역전파 논쟁 심화) — 창발 (L3, → IQ AI Lab) |
| [prediction-everywhere](https://github.com/iq-ai-lab) | 예측 원리의 구현 층위 | **Ch3, Ch6-02** (STDP·예측 부호화) — 창발 (L6) |

> 💡 이 레포는 **"기억은 시냅스에 저장된다 가 아니라, 경험이 물질에 새겨지는 분자·계산 원리"** 에 집중합니다. L1 의 **neurons-neural-codes**(NMDA·시냅스)를 먼저 익히면 Chapter 2(LTP/LTD)·Chapter 3(STDP)가 자연스럽습니다. 그리고 이 레포에서 만난 가소성·엔그램·학습 규칙은 위 레이어(**L2 memory·learning-decision · L3 brains-vs-networks(→ IQ AI Lab) · L6 prediction-everywhere**)에서 *다시, 더 깊게* 쓰입니다.

---

## 📖 Reference

### 🏛️ 가소성·자아의 철학적 토대
- **Synaptic Self** (Joseph LeDoux, 2002) — 시냅스 가소성과 자아의 연결, *이 레포의 철학적 기반*
- **The Organization of Behavior** (Donald Hebb, 1949) — 헵 가소성의 원래 제안
- **In Search of Memory** (Eric Kandel, 2006) — 기억 분자 메커니즘 연구의 회고

### 🔬 LTP·STDP 의 정전
- **"A synaptic model of memory: LTP in the hippocampus"** (Bliss & Collingridge, 1993, *Nature*) — LTP 의 정전 리뷰
- **"Long-lasting potentiation of synaptic transmission…"** (Bliss & Lømo, 1973, *J Physiol*) — LTP 의 원논문
- **"Spike Timing–Dependent Plasticity"** (Dan & Poo, 2004, *Physiol Rev*) — STDP 의 포괄적 리뷰
- **"Synaptic modification by correlated activity"** (Bi & Poo, 1998, *J Neurosci*) — STDP 창의 측정

### 🧠 엔그램·기억 공고화
- **"Creating a False Memory in the Hippocampus"** (Ramirez et al., 2013, *Science*) — 광유전학 엔그램 원전
- **"Memory engram cells have come of age"** (Tonegawa et al., 2015, *Neuron*) — 엔그램 방법론 리뷰
- **Memory: From Mind to Molecules** (Squire & Kandel) — 기억 연구의 표준 교과서

### 🌀 생물학적 학습 vs 역전파
- **"Towards Biologically Plausible Deep Learning"** (Bengio et al., 2015) — 역전파 vs 생물학
- **"Theories of Error Back-Propagation in the Brain"** (Whittington & Bogacz, 2019, *Trends Cogn Sci*) — 예측 부호화의 역전파 근사
- **"Backpropagation and the brain"** (Lillicrap et al., 2020, *Nat Rev Neurosci*) — 생물학적 신뢰 학습의 최전선

---

<div align="center">

**🧠 The Knowledge Pentad**

*Psyche 의 모든 문서는 경험이 물질에 새겨지는 다섯 가지 방식으로 검증된다 —*

**🧩 Mechanism** (분자·계산 메커니즘으로 학습에 접근하는가) · **🔬 Calibrate** (유도 프로토콜·수치로 검정하는가) · **🌉 Boundary** (설명적 간극에서 정직한가) · **🪞 Experience** (기억의 느낌을 지우지 않는가) · **📐 Falsify** (반증 가능한 예측을 내놓는가)

<br/>

**⭐️ 도움이 되셨다면 Star 를 눌러주세요!**

Made with 🧠 by [IQ AI Lab](https://github.com/iq-ai-lab) · **Psyche** Layer 1

<br/>

***Explain it, don't explain it away. 설명하되, 경험을 지우지 않는다.***

<br/>

*"기억은 시냅스에 저장된다 고 말하는 것과 — NMDA 가 전압·리간드 동시성으로 코인시던스를 탐지하고 · Ca²⁺→CaMKII→AMPA 삽입이 LTP 를 유지하며 · STDP 의 ±20ms 비대칭 창이 순서와 인과를 배우고 · 광유전학이 엔그램을 표지·재활성화하되 그것이 기억의 충분 조건임을 증명 못 하며 · 역전파가 뇌의 학습이 아니지만 예측 부호화로 근사 가능함을 엄격히 긋고 — 그 모든 메커니즘이 함께도 닿지 못하는 *기억된다는 것* 의 핵심을 정직하게 표시하는 것은 다르다."*

</div>
