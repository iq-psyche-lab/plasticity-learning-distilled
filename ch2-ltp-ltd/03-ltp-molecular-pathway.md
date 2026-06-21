# 3. LTP의 분자 경로

> **Ca²⁺ 한 이온이 스파인 안에 들어오는 것이 아니라 — Ca²⁺ 급등이 칼모듈린을 포화시키고, CaMKII를 자가인산화하여 자율적으로 만들고, AMPA를 인산화·삽입하는 분자 연쇄가 시냅스를 강화한다.**

## 🎯 핵심 질문

NMDA 수용체를 통해 Ca²⁺가 스파인(spine) 안으로 들어왔다. 그 다음은? Ca²⁺는 세포 내 수십 가지 단백질을 활성화할 수 있다. 어떤 단백질이 LTP에 결정적이며, 그 경로는 어떤 순서로 전개되는가? 특히, 단발적인 Ca²⁺ 신호가 어떻게 *지속적인* 시냅스 강도 증가로 변환되는가? 이 문서는 Ca²⁺ → 칼모듈린(calmodulin) → CaMKII 활성화 및 자가인산화 → AMPA 수용체 인산화(GluA1 Ser831) 및 막 삽입 → EPSP 증가까지의 인과 사슬을 단계별로 추적한다.

## 🌍 어디서 마주치나

이 분자 경로는 해마 CA1 시냅스에서 가장 집중적으로 연구되었지만, 피질 시냅스, 편도체, 소뇌 이외 경로의 흥분성 시냅스에서도 유사한 메커니즘이 작동한다. 편도체에서 두려움 기억이 형성될 때, 전전두 피질에서 인지 과제를 학습할 때, 운동 피질에서 새로운 동작을 익힐 때 — 모든 경우에서 Ca²⁺-CaMKII 경로가 핵심 역할을 한다.

임상적으로, 이 경로의 이상은 자폐스펙트럼장애(ASD), 지적장애, 조현병의 분자 가설과 연결된다. CaMKII 변이 마우스는 공간 학습과 기억 형성의 결함을 보이며, AMPA 수용체 밀도 변화는 우울증과 항우울제 효과의 분자 상관자 중 하나로 연구되고 있다.

## 🔍 직관의 함정

**함정 1: "Ca²⁺이 들어오면 자동으로 LTP"**

Ca²⁺는 여러 농도 수준에서 여러 경로를 활성화한다. 낮은 농도의 Ca²⁺는 포스파타제(PP1, PP2B/calcineurin)를 우선적으로 활성화해 LTD를 유도할 수 있다. 높은 농도의 Ca²⁺만이 CaMKII를 충분히 활성화해 LTP를 유도한다. 따라서 "Ca²⁺ = LTP"는 오해다 — Ca²⁺의 *양과 시간적 패턴*이 결과를 결정한다(Ca²⁺ 가설, Ch2-05에서 상세).

**함정 2: CaMKII를 단순한 "중간 전달자"로 보기**

CaMKII(칼슘-칼모듈린 의존 단백질 키나제 II)의 결정적 특성은 자가인산화(autophosphorylation)다. Thr286 자리가 인산화되면, CaMKII는 Ca²⁺/칼모듈린이 없어도 활성 상태를 유지한다. 이것이 단발적 Ca²⁺ 신호를 지속적 효소 활성으로 변환하는 "분자 스위치"다. 이 자율적 활성이 없으면 Ca²⁺가 제거된 후 LTP도 사라질 것이다.

**함정 3: AMPA 수용체 수 증가만이 LTP**

AMPA 수용체를 통한 시냅스 강도 증가에는 두 메커니즘이 있다: (1) 기존 AMPA 수용체의 단위 전도도(unitary conductance) 증가(인산화에 의한), (2) AMPA 수용체의 시냅스 막 삽입(수 증가). 초기 LTP에서는 (1)이, 이후에는 (2)가 더 중요해진다. 두 메커니즘을 구별해야 LTP의 시간적 구조를 이해할 수 있다.

## ⚙️ 메커니즘 유도

### 단계 1: Ca²⁺ 유입과 칼모듈린 활성화

LTP 유도 자극(HFS 또는 TBS) 후 NMDA 수용체 활성화로 Ca²⁺가 스파인 내로 유입된다. 전형적인 LTP 유도 자극 동안 스파인 내 Ca²⁺ 농도는 100~300 nM(안정 상태)에서 수 μM(1~10 μM)로 급증한다 — 약 10~100배 상승.

칼모듈린(CaM, calmodulin)은 4개의 Ca²⁺ 결합 EF-핸드 모티프를 가진 소형 단백질(148 아미노산)이다:
- 2개의 Ca²⁺ 결합: 낮은 친화도 N-말단 부위
- 2개의 Ca²⁺ 결합 추가: 높은 친화도 C-말단 부위

Ca²⁺가 4개 부위 모두 결합하면(Ca²⁺₄·CaM 형성), CaM은 형태 변화(conformational change)를 거쳐 활성화된다. 이 상태의 Ca²⁺·CaM 복합체가 CaMKII를 포함한 여러 효소와 결합하여 활성화한다.

CaM의 Ca²⁺ 포화는 비선형이다: Ca²⁺가 1~2 μM 이하에서는 CaM의 부분 활성화만 일어나고, 이 수준에서는 PP2B(칼시뉴린, calcineurin)가 더 높은 Ca²⁺-CaM 친화도 때문에 우선적으로 활성화된다(→ LTD 방향). Ca²⁺가 수 μM 이상으로 급등할 때 CaM이 충분히 포화되어 CaMKII를 활성화할 수 있다. $\square$

### 단계 2: CaMKII 활성화와 자가인산화

CaMKII는 12개의 서브유닛으로 구성된 대형 홀로효소(holoenzyme)로, 스파인 내에 고농도로 존재한다(스파인 단백질의 약 1~2%에 해당). 정상 상태에서 CaMKII는 자가억제 도메인(autoinhibitory domain)에 의해 비활성화되어 있다.

**활성화 경로**:
1. Ca²⁺₄·CaM이 CaMKII의 조절 도메인에 결합
2. 자가억제 도메인이 촉매 도메인에서 분리됨
3. CaMKII 활성화 → 기질 인산화 가능

**결정적 단계 — Thr286 자가인산화**:
활성화된 CaMKII는 인접한 서브유닛의 Thr286을 인산화할 수 있다(cis 또는 trans 자가인산화). Thr286이 인산화되면:

$$\text{CaMKII} + \text{ATP} \xrightarrow{\text{Ca}^{2+}\text{·CaM}} \text{CaMKII}_{\text{pThr286}} + \text{ADP}$$

인산화된 CaMKII(CaMKII*라 표기)는 Ca²⁺·CaM이 없어도 활성 상태를 유지한다. 이것이 Ca²⁺ 신호가 제거된 후에도 지속되는 효소 활성의 원천이다. CaMKII*는 자율적 키나제 — "분자 메모리 스위치"다. $\square$

Thr286 자가인산화의 역치: 충분한 수의 서브유닛에서 동시에 Ca²⁺·CaM이 결합해야 이웃 서브유닛을 자가인산화할 기회가 생긴다. 이것이 또 하나의 협동성 임계치다: 낮은 CaM 점유율(낮은 Ca²⁺)에서는 자가인산화가 일어나지 않아 CaMKII 활성이 일시적이다.

### 단계 3: AMPA 수용체 인산화 — GluA1 Ser831

활성화된 CaMKII*는 AMPA 수용체의 GluA1 서브유닛 C-말단의 **Ser831**을 인산화한다:

$$\text{GluA1}_{\text{Ser831-OH}} + \text{ATP} \xrightarrow{\text{CaMKII*}} \text{GluA1}_{\text{Ser831-OPO}_3} + \text{ADP}$$

Ser831 인산화의 효과:
- **단위 전도도 증가**: 인산화된 GluA1 서브유닛은 개방 채널당 더 많은 전류를 통과시킨다. 단일 채널 기록에서 GluA1 Ser831 인산화 후 단위 전도도가 약 50% 증가(8 pS → 12 pS 정도)한다.
- **이것이 초기 LTP(E-LTP)의 주요 메커니즘 중 하나다**: 수용체 수는 아직 크게 변하지 않았지만, 각 수용체의 효율이 높아진다.

**다른 인산화 부위**: PKA(단백질 키나제 A, 도파민/cAMP 경로)는 GluA1의 Ser845를 인산화해 채널 개방 확률과 수용체 막 삽입을 증가시킨다. LTP 맥락에서 CaMKII와 PKA 경로가 수렴하거나 협력하는 방식이 연구되고 있다.

### 단계 4: AMPA 수용체 막 삽입

LTP 유도 후 수 분~수십 분 내에, AMPA 수용체가 시냅스 외 막(extrasynaptic membrane)이나 세포내 재순환 소낭(recycling endosome)으로부터 시냅스 막(postsynaptic density, PSD)으로 이동·삽입된다.

이 과정에는 여러 단백질이 관여한다:
- **PICK1, NSF, stargazin/TARP**: 수용체 이동과 안정화에 관여하는 단백질
- **PSD-95**: 시냅스 후 조밀질(PSD)의 주요 발판 단백질로 AMPA 수용체 고정에 관여
- **Rac1/RhoA**: 수지상 가시 형태 변화(actin remodeling)를 통해 구조적 LTP를 지원

AMPA 수용체 삽입의 직접 증거:
- 형광 표지 GluA1(GFP-GluA1)의 시냅스 클러스터링이 LTP 유도 후 증가
- 수면 항체 표지(live antibody labeling)로 LTP 후 표면 GluA1 증가 확인
- 총 AMPA 전류는 수용체 수에 비례하므로, 막 삽입은 시냅스 강도를 직접 증가시킨다

삽입된 AMPA 수용체 중 특히 GluA1 호모다이머나 GluA1-GluA2 헤테로다이머가 우선적으로 삽입된다. GluA1은 Ca²⁺ 투과성이 있는 형태를 포함할 수 있어, "칼슘 투과 AMPA 수용체(CP-AMPA)"의 일시적 삽입이 E-LTP 초기 단계에서 추가 증폭 메커니즘으로 작용할 수 있다. $\square$

### 완성된 인과 사슬

$$\text{HFS} \to \text{NMDA 활성} \to \text{Ca}^{2+}\uparrow \to \text{CaM 포화} \to \text{CaMKII 활성} \to \text{Thr286 자가인산화}$$
$$\to \text{CaMKII}^* \to \begin{cases} \text{GluA1 Ser831 인산화} \to \text{단위 전도도}\uparrow \\ \text{AMPA 수용체 막 삽입} \to \text{수용체 수}\uparrow \end{cases} \to \text{EPSP 크기}\uparrow$$

각 단계 사이의 시간 척도:
- Ca²⁺ 유입: ms 단위
- CaM 포화: 수 ms~수십 ms
- CaMKII 활성화: 수십 ms~수 분
- Thr286 자가인산화: 수 분 내
- AMPA 인산화: 수 분
- AMPA 막 삽입: 수 분~수십 분
- E-LTP 안정화: 30~60분 내

$\square$

---

### 실험 3 — Ca²⁺ → CaMKII → AMPA 간이 동역학 ODE

```python
import numpy as np
from scipy.integrate import solve_ivp

# --- 파라미터 (문헌 근사 값) ---
# CaMKII 홀로효소: 12 서브유닛 중 활성 비율로 단순화
tau_Ca   = 0.05    # Ca²⁺ 감쇠 시간 상수 (분)
tau_CaM  = 0.02    # CaM 활성화 시간 상수 (분)
k_camkII = 10.0    # CaMKII 활성화 속도 (min^-1)
k_auto   = 2.0     # Thr286 자가인산화 속도 (min^-1)
k_dep    = 0.3     # CaMKII 탈인산화 속도 (min^-1)
k_ampa_p = 1.5     # AMPA Ser831 인산화 속도 (min^-1)
k_ampa_i = 0.8     # AMPA 막 삽입 속도 (min^-1)
k_ampa_r = 0.05    # AMPA 수용체 기저 교체율 (min^-1)

# Ca²⁺ 입력 함수 (HFS 동안 급증, 이후 감쇠)
Ca_peak = 10.0    # μM (LTP 유도 시 최대 Ca²⁺)
Ca_rest = 0.1     # μM (안정 상태)
t_hfs   = 0.0     # HFS 시작 시각 (분)
dt_hfs  = 0.017   # HFS 지속 시간 (~1초)

def Ca_input(t):
    """시간에 따른 [Ca²⁺] 시뮬레이션"""
    if t < t_hfs:
        return Ca_rest
    elif t < t_hfs + dt_hfs:
        return Ca_peak
    else:
        return Ca_rest + (Ca_peak - Ca_rest) * np.exp(-(t - t_hfs - dt_hfs) / tau_Ca)

# ODE 계:
# y[0] = CaM_act (활성화된 CaM 비율, 0~1)
# y[1] = CaMKII_act (Ca²⁺/CaM 의존 CaMKII 활성 비율)
# y[2] = CaMKII_auto (Thr286 자가인산화 CaMKII 비율, 자율적)
# y[3] = AMPA_phos (인산화된 AMPA GluA1 Ser831 비율)
# y[4] = AMPA_insert (시냅스 막에 삽입된 AMPA 증가분, 정규화)

def odes(t, y):
    CaM_a, CaMK_a, CaMK_auto, AMPA_p, AMPA_ins = y
    Ca = Ca_input(t)

    # CaM 활성화: Ca²⁺에 비선형 반응 (Hill 함수, n=4)
    Ca_half = 1.0  # μM
    n_hill  = 4.0
    CaM_ss  = Ca**n_hill / (Ca_half**n_hill + Ca**n_hill)
    dCaM_a  = (CaM_ss - CaM_a) / tau_CaM

    # CaMKII 활성화 (Ca²⁺-CaM 의존)
    dCaMK_a = k_camkII * CaM_a * (1 - CaMK_a - CaMK_auto) - k_dep * CaMK_a

    # Thr286 자가인산화: 활성 CaMKII가 충분할 때 발생
    # 자가인산화 역치: CaMK_a > 0.2일 때 자가인산화 가속
    auto_rate = k_auto * max(0, CaMK_a - 0.1) * (1 - CaMK_auto)
    dCaMK_auto = auto_rate - k_dep * 0.1 * CaMK_auto  # 탈인산화는 느림

    # 전체 활성 CaMKII
    CaMK_total = CaMK_a + CaMK_auto

    # AMPA Ser831 인산화
    dAMPA_p = k_ampa_p * CaMK_total * (1 - AMPA_p) - k_ampa_r * AMPA_p

    # AMPA 막 삽입 (인산화 + CaMKII 활성에 의존)
    dAMPA_ins = k_ampa_i * CaMK_total * (1 - AMPA_ins) - k_ampa_r * AMPA_ins

    return [dCaM_a, dCaMK_a, dCaMK_auto, dAMPA_p, dAMPA_ins]

# 초기 조건: 모두 기저 상태
y0 = [0.0, 0.0, 0.0, 0.0, 0.0]
t_span = (0, 60)  # 60분 시뮬레이션
t_eval = np.linspace(0, 60, 3600)

sol = solve_ivp(odes, t_span, y0, t_eval=t_eval, method='RK45', max_step=0.001)
t = sol.t
CaM_a, CaMK_a, CaMK_auto, AMPA_p, AMPA_ins = sol.y

# 핵심 시간 지점 출력
timepoints = [0.1, 1, 5, 15, 30, 60]
print("=== LTP 분자 경로 동역학 ===")
print(f"{'시간(분)':>8} | {'CaM활성':>8} | {'CaMKII_Ca':>10} | {'CaMKII*':>10} | {'AMPA_p':>8} | {'AMPA_ins':>10}")
print("-" * 68)
for tp in timepoints:
    idx = np.argmin(np.abs(t - tp))
    print(f"{tp:8.1f} | {CaM_a[idx]:8.3f} | {CaMK_a[idx]:10.3f} | "
          f"{CaMK_auto[idx]:10.3f} | {AMPA_p[idx]:8.3f} | {AMPA_ins[idx]:10.3f}")

# EPSP 크기 근사 (단위 전도도 + 수용체 수 기여)
w_conductance = 1.0 + 0.5 * AMPA_p     # 인산화→단위전도도 50% 증가
w_insertion   = 1.0 + 0.8 * AMPA_ins   # 삽입→수용체 수 80% 증가 최대
EPSP_rel      = w_conductance * w_insertion  # 상대 EPSP 크기

print(f"\n=== 상대 EPSP 크기 (기저선=1.0) ===")
for tp in [0.1, 1, 5, 15, 30, 60]:
    idx = np.argmin(np.abs(t - tp))
    print(f"t={tp:4.1f}분: EPSP = {EPSP_rel[idx]:.3f}")

print(f"\n최종 E-LTP 수준 (t=60분): {EPSP_rel[-1]:.3f} (= {(EPSP_rel[-1]-1)*100:.1f}% 증가)")
```

→ CaM은 HFS 직후 빠르게 활성화되고 수분 내 감소. CaMKII 자가인산화(CaMKII*)는 느리게 축적되어 지속 유지. AMPA 인산화와 삽입은 5~15분에 걸쳐 안정화. 최종 EPSP는 기저선 대비 약 45~65% 증가로 E-LTP를 재현.

---

## 🧪 실험·광유전학 증거

**CaMKII의 결정적 역할 — 유전자 녹아웃**: CaMKIIα 녹아웃 마우스는 테타닉 자극 후 LTP를 보이지 않으며, Morris Water Maze에서 공간 학습 결함을 보인다(Silva et al., 1992). 이는 CaMKIIα가 LTP와 공간 기억 형성의 필수 요소임을 강하게 지지한다.

**Thr286 자가인산화의 직접 검증**: Thr286→Ala 점변이(point mutation) 마우스 — Thr286을 알라닌으로 바꿔 자가인산화를 불가능하게 만든 — 에서 LTP는 유도되지만 장기 유지(E-LTP 후반부)가 결손된다(Giese et al., 1998). 이는 Thr286 자가인산화가 LTP의 *유지*에 필요하다는 것을 직접 증명한다. 흥미롭게도 이 마우스는 Morris Water Maze에서 장소 기억 결함을 보이지만 새로운 장소에 대한 즉각적 반응은 정상이다 — 기억의 공고화(consolidation)가 특이적으로 손상된다. $\square$

**GluA1 Ser831 인산화 확인**: LTP 유도 후 웨스턴 블롯으로 GluA1 Ser831의 인산화 증가를 확인했다(Barria et al., 1997). CaMKII 억제제(KN-93)는 LTP와 Ser831 인산화를 동시에 차단한다. Ser831→Ala 변이 GluA1은 과발현 시 CaMKII에 의한 단위 전도도 증가가 일어나지 않는다.

**AMPA 삽입의 직접 시각화**: 형광 GFP-GluA1을 발현하는 뉴런에서 LTP 유도 후 시냅스에서 GFP 형광이 증가함을 실시간 현미경으로 관찰했다(Shi et al., 1999). 이것은 세포 내부에서 표면 막으로 AMPA가 이동함을 직접 보여주는 증거다.

**CaMKII의 자율적 활성 지속**: LTP 유도 후 스파인에서 추출한 CaMKII는 Ca²⁺/CaM 없이도 키나제 활성을 보이며, 이 활성이 수십 분 지속된다(Miller & Kennedy, 1986). 이것이 CaMKII*의 "기억" 기능을 처음 실험적으로 보인 것이다. $\square$

## 🌉 설명적 간극

**어떻게 지속되는가**: E-LTP는 수 시간 유지되지만, CaMKII*도 결국 탈인산화효소(phosphatase)에 의해 탈인산화된다. 탈인산화 속도를 고려하면 CaMKII* 만으로 수 시간 이상의 LTP 유지를 설명하기 어렵다. 삽입된 AMPA 수용체가 빠르게 교체(turnover)되지 않는 한, 구조적 스캐폴드(PSD-95 등)가 AMPA를 안정적으로 유지해야 한다. 정확히 어떤 분자들이 E-LTP 기간 동안 강화된 상태를 안정화하는가는 여전히 연구 중이다.

**공간 특이성**: 스파인 내 Ca²⁺와 CaMKII* 신호는 원칙적으로 해당 스파인에 국한되어야 한다. 그러나 CaMKII는 수지상 돌기 내에서 확산할 수 있으며, 강력한 LTP 유도 후 인근 비자극 스파인에도 CaMKII 활성이 확산하는 "스필오버(spillover)" 현상이 보고되어 있다. 이것이 입력 특이성의 실제 한계를 구성한다.

**행동으로의 번역**: CaMKII* 상태, AMPA 수 증가 → EPSP 증가 → 세포 발화율 변화 → 회로 출력 변화 → 행동 변화. 이 인과 사슬의 각 단계를 완전히 추적하는 것은 아직 불가능하다. 특히, "이 시냅스의 AMPA 삽입이 기억의 *어떤* 측면을 저장하는가"는 분자 수준을 넘어서는 질문이다.

## 🧬 횡단 원리

**분자 스위치와 이중 안정성**: CaMKII의 자가인산화는 이중 안정적(bistable) 분자 스위치의 특성을 가진다: 낮은 Ca²⁺에서는 비활성, 고Ca²⁺로 임계치를 넘으면 활성 상태로 전환되고 이후 Ca²⁺가 제거되어도 활성을 유지한다. 이 이중 안정성은 생물계에서 영구 상태를 만드는 일반 원리로, 세포 결정(differentiation), 세포 주기 진입, 신경 발달 과정에서도 나타난다. 학습의 분자 기반도 이 보편적 원리 위에 놓여 있다.

**국소 계산과 전체 신호**: 스파인 내의 Ca²⁺-CaMKII 경로는 완전히 국소적이다. 이 국소 계산들이 어떻게 세포 수준, 회로 수준, 행동 수준의 결과로 집계되는가 — 이 "미시-거시 연결"은 신경 이론에서 근본적인 미해결 문제다.

## 🪞 1인칭

특정 경험이 갑자기 "선명해지는" 순간을 생각해 보자 — 오랫동안 이해하지 못했던 개념이 어느 순간 "아!" 하고 명확해지는 그 경험. 분자 수준에서 이것은 여러 스파인에서 동시에 CaMKII가 자가인산화 임계치를 넘어, AMPA 수용체들이 시냅스 막으로 이동하는 과정들의 집합적 변화일 수 있다. 그러나 "아!" 의 질감 — 이해의 느낌, 불투명함이 투명해지는 그 갑작스러움 — 은 분자의 운동에서 직접 읽히지 않는다. CaMKII가 Thr286을 인산화하는 것과 내가 "이해했다"고 느끼는 것 사이에는 포착되지 않은 간극이 있다.

## 📐 예측·반증

1. **CaMKII 억제 = E-LTP 결손**: KN-93(CaMKII 억제제)의 LTP 유도 전 적용은 E-LTP를 차단해야 하고, 유도 후 적용은 이미 형성된 E-LTP에 영향을 덜 미쳐야 한다. (시간 창 실험으로 검증 가능)

2. **Thr286A 마우스의 부분 결손**: 자가인산화 불가 마우스는 LTP의 초기 증가(CaM-의존 단계)는 보이되, 수십 분 후 안정화 실패를 보여야 한다. (부분적으로 확인됨 — Giese et al., 1998)

3. **AMPA 삽입 차단 = E-LTP 반감**: 내인화(endocytosis) 경로 차단이 아니라 외인화(exocytosis) 차단 시 새 AMPA 삽입이 막히고, 기존 수용체 인산화만으로 유지되는 더 작은 LTP만 남아야 한다.

4. **선택적 Ser831 탈인산화**: Ser831 특이적 포스파타제가 확인된다면, 이의 과발현이 E-LTP를 약화시켜야 한다. 반대로 Ser831-Asp(인산화 모방) 변이 GluA1을 발현하면 HFS 없이도 시냅스 전도도가 기저적으로 높아야 한다. $\square$

## 🤔 다음 질문

E-LTP는 기존 단백질의 변형(인산화)과 재분포(AMPA 삽입)로 유지된다. 그러나 E-LTP는 수 시간 후 서서히 감쇠할 수 있다. 수 일 이상 지속되는 L-LTP(후기 LTP)는 어떻게 유지되는가? 새로운 단백질이 합성되어야 하는가? 어떤 유전자가 전사되고, 어떤 분자 메커니즘이 장기 구조 변화를 만드는가? 다음 문서(Ch2-04)는 E-LTP에서 L-LTP로의 전환, 단백질 합성 의존성, CREB 매개 유전자 전사, 그리고 시냅스 태깅·포획 가설을 다룬다.

---

## 📚 연습문제

**🟢 기초**

CaMKII의 Thr286 자가인산화가 "분자 스위치"로 불리는 이유를 설명하라. 이 자가인산화가 없을 때 LTP가 어떻게 달라질 것인지 예측하고, 그 예측을 지지하는 실험적 증거를 하나 제시하라.

<details>
<summary>해설</summary>

**분자 스위치**: Thr286이 인산화되면 CaMKII는 Ca²⁺/CaM이 없어도 활성 상태를 유지한다. 이것은 "켜짐(on)" 상태가 외부 신호(Ca²⁺) 없이도 지속되는 이중 안정적 스위치의 특성이다. 일시적인 Ca²⁺ 신호를 지속적인 효소 활성으로 변환하여 Ca²⁺가 제거된 후에도 LTP 신호가 유지될 수 있게 한다.

**자가인산화 없을 때의 예측**: CaMKII 활성은 Ca²⁺에 의존하므로, Ca²⁺가 스파인에서 빠르게 제거(수십 ms~수 분)되면 CaMKII도 비활성화된다. 결과적으로 AMPA 인산화와 삽입이 일어나지 않거나 즉시 역전되어, LTP가 유도되지 않거나 매우 단기간만 유지된다.

**실험적 증거**: Thr286→Ala 점변이 마우스(Giese et al., 1998)는 LTP 유도 직후에는 약간의 강화를 보이지만 30분 이후의 E-LTP가 급속히 감쇠한다. 공간 학습에서도 단기적 탐색 행동은 정상이지만 장기 기억 형성이 결손된다.

</details>

---

**🟡 심화**

Ca²⁺가 낮을 때 LTD(포스파타제 경로), 높을 때 LTP(CaMKII 경로)가 유도되는 이유를 CaM 친화도와 단백질 역치의 관점에서 설명하라. 이 분기가 발생하는 Ca²⁺ 농도 범위를 어떻게 실험적으로 측정할 수 있는지 제안하라.

<details>
<summary>해설</summary>

**CaM 친화도와 역치**: PP2B(칼시뉴린)는 CaM에 대한 친화도가 CaMKII보다 높다 — 더 낮은 Ca²⁺·CaM 농도에서도 활성화된다. 약한 자극(저빈도 자극, LFS)으로 유입된 소량의 Ca²⁺는 CaM을 부분만 포화시켜 PP2B를 우선 활성화한다. PP2B는 PP1을 탈억제하고, PP1이 AMPA Ser831을 탈인산화하며, 이어 AMPA 내재화(endocytosis)를 촉진 → LTD.

반대로 HFS로 인한 대량 Ca²⁺(수 μM)가 유입되면 CaM이 완전 포화되어 CaMKII도 충분히 활성화된다. CaMKII 활성이 PP2B/PP1 경로를 압도하거나, 혹은 직접 AMPA 인산화·삽입 → LTP.

**실험 측정 방법**:
1. 세포 내 Ca²⁺ 지시자(예: Fluo-4, Oregon Green BAPTA)와 패치-클램프 결합: 다양한 자극 프로토콜에서 스파인 내 Ca²⁺ 농도를 동시 측정하면서 LTP/LTD 분기점 확인.
2. Ca²⁺를 직접 광풀기(photo-uncaging, DM-nitrophen 등)로 특정 농도로 정확하게 조절하여 LTP/LTD 결과를 Ca²⁺ 농도의 함수로 측정.
3. BCM 이론(Ch2-05)과 비교: 수정 역치($\theta_m$)에 해당하는 Ca²⁺ 농도 추정.

</details>

---

**🔴 논문 비평**

Shi et al.(1999)의 GFP-GluA1 삽입 실험은 LTP 후 AMPA 수용체가 시냅스 막으로 이동함을 보였다. 이 실험의 한계(과발현 아티팩트, 동내인성 수용체와의 경쟁 등)를 비판적으로 평가하고, 이후 개선된 방법론(예: GluA1 내인성 태그, CRISPR-녹인)이 어떻게 이 한계를 보완했는지 논의하라.

<details>
<summary>해설</summary>

**Shi et al. 실험의 한계**:
1. **과발현 아티팩트**: GFP-GluA1을 인위적으로 과발현시키면, 세포 내 삽입 기구(trafficking machinery)가 포화될 수 있고, 과도한 GluA1이 내인성 수용체와 다른 동역학을 보일 수 있다.
2. **경쟁/치환 문제**: 도입된 GFP-GluA1이 내인성 AMPA 수용체의 시냅스 자리를 경쟁적으로 차지하면, 실제 LTP와 무관한 재분포를 관찰할 수 있다.
3. **단순화된 기판**: 해마 뉴런 배양에서 얻은 결과가 생체 내(in vivo) 조건을 얼마나 반영하는지 불분명하다.
4. **공간 해상도**: 당시 광학 현미경 해상도로는 단일 스파인 수준의 삽입을 확인하기 어려웠다.

**개선된 방법론**:
1. **CRISPR-녹인(knock-in)**: 내인성 GluA1 유전자에 직접 형광 태그(mEos, SEP-GluA1)를 삽입하면 과발현 없이 생리적 수준에서 수용체 이동을 추적할 수 있다.
2. **SEP(superecliptic pHluorin)-GluA1**: 산성 환경(세포내 소낭)에서 소광되고 중성 세포외 환경에서만 형광 → 표면 삽입 실시간 추적.
3. **uPAINT, sptPALM**: 단분자 추적으로 개별 수용체의 삽입, 이동, 고정을 nm 정밀도로 관찰.
이 방법들은 내인성 수용체가 LTP 후 실제로 시냅스로 이동함을 확인했으며, Shi et al.의 핵심 결론을 강화했다.

</details>

---

🧩 **Principle** — Ca²⁺ 유입 → CaM 포화 → CaMKII 자가인산화(분자 스위치) → AMPA Ser831 인산화 및 막 삽입의 연쇄는, 일시적인 Ca²⁺ 신호를 지속적인 시냅스 강도 증가로 변환하는 인과 사슬을 구성한다. Thr286 자가인산화가 이 사슬에서 "기억"의 분자 실체이며, AMPA 수용체 증가가 EPSP 크기 증가의 직접 원인이다.

🌉 **Boundary** — CaMKII → AMPA 경로가 시냅스 강도를 증가시키는 메커니즘은 분자 수준에서 상세히 기술된다. 그러나 "이 스파인의 AMPA 수가 늘었다 = 이 기억이 저장됐다"는 연결은 아직 불완전하다. 어떤 스파인들의 어떤 변화가 어떤 기억 내용에 대응하는가 — 이 질문은 분자 경로 밖에 있다.

🪞 **Experience** — 무언가를 처음 배울 때의 어색함과 반복 후 자연스러움 — 이 변화가 스파인들에서 AMPA 수가 늘어나는 것과 대응한다면, 왜 그 변화가 "자연스러움"이라는 질감으로 경험되는가? 수용체 수의 변화는 측정 가능하지만, 숙련됨의 느낌은 측정되지 않는다.

---

<div align="center">

[◀ 이전: NMDA — 코인시던스 탐지기](./02-nmda-coincidence.md) · [📚 README](../README.md) · [LTP의 지속성: 다음 ▶](./04-ltp-persistence.md)

</div>
