# 5. LTD — 시냅스 약화

> **시냅스를 강화하는 것만으로는 학습이 완성되지 않는다 — 같은 NMDA 수용체가, 같은 칼슘이, 더 낮은 수준에서 반대 방향의 변화를 일으킨다.**

## 🎯 핵심 질문

LTP는 시냅스를 강화하지만, 시냅스 강화만으로는 선택적 기억이 불가능하다. 중요하지 않은 연결을 약화시키는 메커니즘이 없다면, 뇌는 점점 강화만 되어 포화(saturation) 상태에 이를 것이다. LTD(Long-Term Depression, 장기 약화)는 이 반대 방향을 담당한다. 저빈도 자극(LFS, low-frequency stimulation)이 어떻게 NMDA 수용체를 통해 더 적고 완만한 Ca²⁺ 유입을 만들고, 이것이 어떻게 포스파타제(phosphatase)를 활성화하여 AMPA 수용체를 탈인산화·내재화(endocytosis)로 이어지는가? 그리고 왜 같은 NMDA 채널이 두 반대 결과를 만드는가 — Ca²⁺ 역치 가설과 BCM 이론은 무엇을 말하는가?

## 🌍 어디서 마주치나

LTD는 소뇌에서 운동 학습의 핵심이다. 평행 섬유(parallel fiber)와 클라이밍 파이버(climbing fiber)의 동시 자극이 소뇌 퍼킨제 세포(Purkinje cell)의 평행 섬유-퍼킨제 세포 시냅스를 약화시키는 것이 운동 조정의 분자 기반으로 이해된다. 이것은 "올바른 동작"을 지속하면서 "잘못된 동작"에 해당하는 시냅스 경로를 약화시키는 분자 메커니즘이다.

해마에서 LTD는 불필요한 기억 흔적의 제거, 기억의 정밀화(refinement)에 관여한다고 가정된다. 시각 피질의 발달 과정에서 눈 우위 가소성(ocular dominance plasticity)은 LTP와 LTD의 균형으로 이해된다: 닫힌 눈에 해당하는 시냅스는 LTD로 약화되고, 열린 눈의 시냅스는 LTP로 강화된다.

임상적으로 알츠하이머병에서 아밀로이드 β가 NMDA 수용체 기능과 AMPA 수용체 내재화를 변형시켜 병리적 LTD를 유발한다는 가설이 제기되어 있다.

## 🔍 직관의 함정

**함정 1: "LTD = LTP의 반대"**

LTD와 LTP는 단순히 방향만 반대인 것이 아니다. 유도 프로토콜, 관여하는 효소, 시간 척도, 공간적 규모가 모두 다르다. LTP는 수십 ms~수 분의 짧고 강한 활동에 의해 유도되고, LTD는 수 분에 걸친 약하고 지속적인 활동에 의해 유도된다. 분자적으로도 LTP는 키나제(CaMKII, PKC) 경로를, LTD는 포스파타제(PP1, PP2B) 경로를 우선 활성화한다.

**함정 2: "Ca²⁺가 낮으면 LTD가 자동으로 일어난다"**

낮은 Ca²⁺가 LTD를 유발하는 것이 아니라, "중간 수준"의 Ca²⁺가 LTD를 유발한다. 매우 낮은 Ca²⁺(기저 수준)에서는 아무 변화가 없다. Ca²⁺가 LTD 역치를 넘어 LTP 역치 이하에 있을 때 LTD가 일어난다는 것이 BCM 이론과 Ca²⁺ 가설의 핵심이다.

**함정 3: "LTD = 기억 삭제"**

LTD가 시냅스를 약화시킨다는 것이 그 시냅스에 저장된 기억을 삭제한다는 것과 같지 않다. 기억은 수많은 시냅스의 패턴에 분산 표상되며, 특정 시냅스의 약화가 기억의 어떤 측면을 변화시키는지는 복잡한 회로 수준의 문제다. "LTD = 망각"이라는 단순화는 잘못이다.

## ⚙️ 메커니즘 유도

### 저빈도 자극과 Ca²⁺ 유입 패턴의 차이

LTP를 유도하는 HFS(100 Hz, 1초)와 LTD를 유도하는 LFS(1 Hz, 900번 = 15분)의 차이는 단순히 빈도만이 아니다:

**HFS의 Ca²⁺ 패턴**:
- 100 Hz에서 각 자극 간격은 10 ms
- NMDA는 한번 활성화되면 수 십~수 백 ms 열려 있음
- 연속 자극으로 NMDA 활성화가 겹침(temporal summation)
- 스파인 내 Ca²⁺가 수 μM의 높은 수준으로 급증
- CaMKII 활성화 → LTP

**LFS의 Ca²⁺ 패턴**:
- 1 Hz에서 각 자극 간격은 1000 ms
- 각 자극마다 개별 NMDA 활성화, 다음 자극 전 닫힘
- Ca²⁺가 각 자극마다 적은 양 유입, 자극 사이에 복귀
- 스파인 내 Ca²⁺가 수 백 nM~1 μM의 중간 수준으로 반복적 소폭 상승
- PP2B(칼시뉴린) 우선 활성화 → LTD

$\square$

### PP2B(칼시뉴린, Calcineurin)와 PP1 경로

**PP2B(칼시뉴린, calcineurin)**:
- Ca²⁺-CaM 의존 세린/트레오닌 포스파타제
- CaMKII보다 Ca²⁺-CaM에 대한 친화도가 높음 → 낮은 Ca²⁺에서 먼저 활성화
- 주요 기질: I-1(inhibitor-1)

**PP1과 I-1 경로**:
- 정상 상태: PKA가 I-1을 인산화(I-1-P) → I-1-P가 PP1을 억제
- LTD 유도 시: Ca²⁺₄·CaM → PP2B 활성화 → I-1-P 탈인산화(I-1) → PP1 탈억제(활성화)
- PP1은 AMPA 수용체 GluA1 Ser831(CaMKII 인산화 부위)과 Ser845(PKA 인산화 부위)를 탈인산화

$$\text{저 Ca}^{2+} \to \text{PP2B} \to \text{I-1 탈인산화} \to \text{PP1 활성화} \to \text{GluA1 Ser831/Ser845 탈인산화}$$

GluA1 탈인산화의 결과:
- Ser831 탈인산화: 단위 전도도 감소
- Ser845 탈인산화: 채널 개방 확률 감소 + 내재화 촉진 $\square$

### AMPA 수용체 내재화 (Endocytosis)

탈인산화된 AMPA 수용체는 클라스린(clathrin) 매개 내재화(CME, clathrin-mediated endocytosis) 경로를 통해 시냅스 막에서 제거된다:

1. **AP2(adaptor protein 2)** 가 탈인산화 GluA1의 C-말단을 인식
2. **클라스린 피복 소낭(clathrin-coated vesicle)** 형성
3. 수용체가 막에서 분리되어 내재화
4. 내재화된 수용체는 초기 엔도솜(early endosome)에서:
   - 재순환(recycling): 다시 막으로 삽입 (기저 조건 또는 LTP 유도 시)
   - 분해(degradation): 리소솜으로 → 수용체 수 순감소

LTD가 깊고 지속적일수록 내재화 후 분해 비율이 높아지며, 시냅스 표면 AMPA 수용체 수가 감소한다 → EPSP 크기 감소. $\square$

### Ca²⁺ 역치 가설

동일한 NMDA 채널을 통한 Ca²⁺ 유입이 서로 다른 결과를 낳는다는 Ca²⁺ 역치 가설(Lisman, 1989; Bear & Malenka, 1994):

$$\Delta w([\text{Ca}^{2+}]) = \begin{cases} 0 & [\text{Ca}^{2+}] < \theta_d \quad(\text{무변화 영역}) \\ \text{LTD} & \theta_d \leq [\text{Ca}^{2+}] < \theta_p \quad(\text{포스파타제 우세}) \\ \text{LTP} & [\text{Ca}^{2+}] \geq \theta_p \quad(\text{키나제 우세}) \end{cases}$$

이 분기의 분자 근거:
- $\theta_d$ (LTD 역치): PP2B의 Ca²⁺·CaM 활성화 역치 (~0.3~0.5 μM)
- $\theta_p$ (LTP 역치): CaMKII 자가인산화를 위한 고포화 CaM 역치 (~1~3 μM)
- $\theta_d < \theta_p$이므로 중간 범위에서 포스파타제가 키나제를 압도 → LTD

**중요**: 두 역치는 시냅스 위치, 신경조절물질 상태, 발달 단계에 따라 이동한다. 도파민(D1 수용체)은 PKA를 통해 $\theta_p$를 낮춰 LTP를 더 쉽게 만들고, 엔도카나비노이드(eCB)는 시냅스 전 경로를 통해 글루타메이트 방출을 감소시켜 LTD를 유도한다. $\square$

### BCM 이론 (Bienenstock, Cooper, Munro, 1982)

BCM 이론은 Ca²⁺ 역치 가설을 더 넓은 이론적 틀로 확장한다. 핵심 주장:

**가소성 수정 함수 $\phi$**: 발화율(또는 Ca²⁺ 수준)에 따라 LTD(-) 또는 LTP(+)를 결정:

$$\Delta w = \phi(d) = d(d - \theta_m)$$

여기서 $d$는 시냅스 후 활성(postsynaptic activity, 발화율 또는 Ca²⁺에 비례), $\theta_m$은 수정 역치(modification threshold).

- $d < \theta_m$이면 $\phi < 0$ (LTD)
- $d > \theta_m$이면 $\phi > 0$ (LTP)
- $d = 0$ 또는 $d = \theta_m$이면 $\phi = 0$ (무변화)

**미끄러지는 역치(sliding threshold)**: BCM의 핵심은 $\theta_m$이 고정이 아니라는 것이다. 세포의 최근 활동 이력에 따라 $\theta_m$이 조정된다: 세포가 최근 과활성화되었다면 $\theta_m$이 올라가 LTP가 더 어려워지고 LTD가 더 쉬워진다. 반대로 과소활성화 후에는 $\theta_m$이 낮아져 LTP가 쉬워진다. 이 미끄러지는 역치가 시냅스 항상성(synaptic homeostasis)의 한 형태다(Ch2-06에서 상세). $\square$

---

### 실험 5 — Ca²⁺ 농도 → LTP/LTD 분기 (BCM 곡선)

```python
import numpy as np

np.random.seed(13)

# --- BCM 가소성 수정 함수 ---
def phi_bcm(d, theta_m=1.0):
    """BCM 함수: d*(d - theta_m)"""
    return d * (d - theta_m)

# Ca²⁺ 농도를 d(시냅스 후 활성)에 비례한다고 단순화
# Ca²⁺ → d 변환: d = Ca / Ca_max (정규화)
Ca_LTD_thresh = 0.3   # μM (PP2B 활성화 역치)
Ca_LTP_thresh = 1.5   # μM (CaMKII 고활성화 역치)
Ca_max        = 4.0   # μM (최대 고빈도 자극 시)

Ca_range = np.linspace(0, Ca_max, 400)
d_range  = Ca_range / Ca_LTP_thresh   # 정규화 (LTP 역치를 d=1로)

# theta_m = 1.0 (d 스케일에서 LTP 역치 = Ca²⁺ LTP 역치)
theta_m = 1.0
phi_values = phi_bcm(d_range, theta_m)

# LTD 및 LTP 영역 분류
region = []
for Ca in Ca_range:
    if Ca < Ca_LTD_thresh:
        region.append("무변화")
    elif Ca < Ca_LTP_thresh:
        region.append("LTD")
    else:
        region.append("LTP")

# 핵심 수치 출력
print("=== Ca²⁺ 농도에 따른 LTP/LTD 분기 ===")
print(f"LTD 역치 (θ_d): {Ca_LTD_thresh} μM (PP2B 활성화)")
print(f"LTP 역치 (θ_p): {Ca_LTP_thresh} μM (CaMKII 고활성화)")
print()
print(f"{'[Ca²⁺] (μM)':>14} | {'d (정규화)':>10} | {'phi(BCM)':>10} | {'결과':>8}")
print("-" * 55)
for Ca, d, phi, reg in zip(Ca_range[::20], d_range[::20], phi_values[::20], region[::20]):
    print(f"{Ca:14.2f} | {d:10.3f} | {phi:+10.3f} | {reg:>8}")

# LFS vs HFS 비교
print("\n=== 자극 프로토콜에 따른 Ca²⁺와 결과 ===")
protocols = {
    "LFS (1 Hz, 900 자극)":  (0.5, "중간 Ca²⁺"),
    "약한 HFS (1× 50 Hz)":   (1.0, "낮은-중간 Ca²⁺"),
    "HFS (100 Hz, 1s)":      (2.5, "높은 Ca²⁺"),
    "반복 HFS (3× TBS)":     (3.5, "매우 높은 Ca²⁺"),
}
for label, (Ca, desc) in protocols.items():
    d   = Ca / Ca_LTP_thresh
    phi = phi_bcm(d, theta_m)
    reg = "무변화" if Ca < Ca_LTD_thresh else ("LTD" if Ca < Ca_LTP_thresh else "LTP")
    print(f"  {label:<30}: [Ca²⁺] = {Ca:.1f} μM ({desc}) → {reg} (phi = {phi:+.2f})")

# BCM 미끄러지는 역치 효과
print("\n=== BCM 미끄러지는 역치 효과 ===")
theta_variants = [0.5, 1.0, 1.5, 2.0]   # 역치 이동
Ca_test = 1.2                             # μM (고정 Ca²⁺)
d_test  = Ca_test / Ca_LTP_thresh
print(f"고정 Ca²⁺: {Ca_test} μM (d = {d_test:.2f})")
for theta in theta_variants:
    phi = phi_bcm(d_test, theta)
    state = "LTP" if phi > 0 else ("LTD" if phi < 0 else "무변화")
    print(f"  θ_m = {theta:.1f} → phi = {phi:+.3f} → {state}")
print("→ 같은 Ca²⁺라도 역치에 따라 LTP↔LTD 전환 가능")
```

→ Ca²⁺ <0.3 μM: 무변화. 0.3~1.5 μM: LTD 영역(BCM phi<0). >1.5 μM: LTP 영역(BCM phi>0). 미끄러지는 역치에 따라 동일한 Ca²⁺ 신호의 방향이 달라짐을 수치로 확인.

---

## 🧪 실험·광유전학 증거

**LFS로 유도되는 LTD**: Dudek & Bear(1992)는 해마 CA1 뉴런에서 1 Hz, 900 자극(15분) LFS 후 EPSP 크기가 30~40% 감소하는 LTD를 보였다. 이 LTD는 APV(NMDA 길항제)로 차단된다 — NMDA 수용체가 LTD 유도에도 필요함을 증명한다.

**BAPTA에 의한 LTD 차단**: 세포 내 Ca²⁺ 킬레이터 BAPTA를 시냅스 후 세포에 주입하면 LFS LTD가 차단된다. Ca²⁺ 유입이 LTD에 필요하다는 직접 증거다. 이 결과는 LTD가 NMDA → Ca²⁺ → 포스파타제 경로임을 지지한다.

**포스파타제의 역할**: PP1 억제제(오카다산, okadaic acid) 또는 PP2B 억제제(FK506, cyclosporin A)는 LFS LTD를 차단한다(Mulkey et al., 1993; 1994). 이것은 PP1과 PP2B가 LTD 유도의 필수 효소임을 보여주는 약리적 증거다. $\square$

**AMPA 내재화의 직접 확인**: LTD 유도 후 표면 GluA1의 감소를 SEP-GluA1(pH 감지 형광 단백질) 실험으로 확인했다. 클라스린 경로 차단제(dynasore)는 LTD 유도를 막는다 — 내재화가 LTD의 발현 메커니즘임을 직접 보여준다.

**소뇌 LTD의 독립 메커니즘**: 소뇌의 LTD는 mGluR1(대사형 글루타메이트 수용체 1형)과 IP3를 통한 세포 내 Ca²⁺ 방출이 주된 경로로, 해마의 NMDA 의존 LTD와 다른 분자 기전을 가진다. 이는 LTD가 단일 메커니즘이 아니라 뇌 영역별로 맞춤화된 다양한 형태를 가짐을 보여준다. $\square$

**BCM 이론의 실험 지지**: 시각 피질에서 눈을 지속적으로 닫아두면(시각 자극 박탈) LTD 유도의 역치가 낮아지고 LTP 역치가 높아진다는 예측이 Bear 연구실의 실험으로 확인되었다(Kirkwood et al., 1996). 이것이 BCM의 미끄러지는 역치를 생체 내에서 직접 검증한 결과다.

## 🌉 설명적 간극

**Ca²⁺ 농도의 정확한 역치**: LTD와 LTP를 구분하는 Ca²⁺ 역치(θ_d, θ_p)는 개념적으로 명확하지만, 실제 스파인에서 이 값을 정확히 측정하는 것은 기술적으로 매우 어렵다. 스파인의 부피가 작고(~0.1 fL), Ca²⁺의 급격한 공간적 구배 때문에 "스파인 평균 Ca²⁺"도 국소 미세환경과 다를 수 있다.

**LTD의 포화와 한계치**: LTP가 포화(saturation)되듯이 LTD도 포화된다 — AMPA 수용체가 모두 내재화되면 추가 약화는 불가능하다. 이 최솟값 이하로 시냅스 강도가 줄어들지 않는 것이 LTD의 하한(floor effect)이다. 이 하한이 어떻게 결정되는지는 명확히 밝혀지지 않았다.

**LTD와 망각의 관계**: LTD가 기억 삭제와 같지 않다는 점에서, LTD가 실제로 어떤 행동·인지 과정에 기여하는지는 제한적으로만 이해된다. LTD를 선택적으로 차단하는 실험(약물 또는 유전자 조작)에서 어떤 기억이 어떻게 변화하는가가 완전히 해명되지 않았다.

## 🧬 횡단 원리

**동일 채널, 반대 결과**: NMDA 수용체가 LTP와 LTD 모두의 초기 신호를 전달한다. 이것은 하나의 분자 입력이 양의 방향과 음의 방향 모두를 가능하게 하는 "양방향성"을 구현한다. 이 양방향성은 뇌가 단순히 연결을 증가시키는 것이 아니라, 연결의 상대적 강도를 조정함으로써 의미 있는 패턴을 선택하고 유지할 수 있게 한다.

**역치와 감지 정밀도**: Ca²⁺ 역치에 의한 LTP/LTD 분기는 뇌가 단순히 활동의 유무가 아니라 활동의 *강도와 패턴*을 감지하여 다른 결과를 내는 정밀한 센서 역할을 함을 보여준다. 이 정밀도가 어떻게 유지되고 조율되는지는 신경조절물질(도파민, 아세틸콜린, 노르에피네프린)이 역치를 조정하는 방식과 연결된다.

## 🪞 1인칭

무언가를 의도적으로 잊으려고 해본 적이 있는가? 나쁜 기억, 지우고 싶은 감정 — 그 기억들이 왜 그렇게 잘 지워지지 않는가? LTD는 시냅스를 약화시키지만, "이 기억을 없애달라"는 지시를 실행하지 않는다. 어떤 시냅스가 약화될지는 의식적 의지가 아니라 활동 패턴과 Ca²⁺ 농도가 결정한다. 기억의 지움이 우리의 의지에 그렇게 직접 반응하지 않는 이유 중 하나가 이것이다 — LTD는 목적론적이지 않고, 신호의 물리적 패턴에 반응한다.

## 📐 예측·반증

1. **NMDA 차단 = LFS LTD 없음**: APV를 LFS 전에 적용하면 LTD가 유도되지 않아야 한다. (확인됨 — Dudek & Bear, 1992)

2. **PP2B/PP1 억제 = LTD 없음**: FK506(PP2B 억제)이나 오카다산(PP1 억제) 적용 후 LFS를 주면 LTD가 차단되어야 한다. (확인됨 — Mulkey et al., 1993)

3. **BCM 역치 이동 예측**: 고활동 조건(예: 광유전학으로 세포를 수 시간 지속 활성화) 후에는 LTP 역치가 상승해야 한다 — 즉, 이전에 LTP를 유발하던 자극이 이후에는 LTD를 유발하거나 효과가 없어야 한다.

4. **클라스린 차단 = LTD 발현 실패**: 클라스린 경로를 차단하면 LFS 후 PP1이 활성화되어 GluA1이 탈인산화되더라도 AMPA 수용체가 내재화되지 않아, 포스파타제 수준 이상의 LTD가 차단되어야 한다. $\square$

## 🤔 다음 질문

LTP가 지속되면 시냅스가 과포화되고, LTD만 지속되면 시냅스가 사라진다. 헵 학습 규칙 자체는 폭주(runaway) 문제를 가진다 — 강한 연결은 더 강해지고 약한 연결은 더 약해지는 양성 피드백이 지속되면 결국 모든 시냅스가 최대 또는 최솟값에 도달한다. 뇌는 이 불안정성을 어떻게 해결하는가? 다음 문서(Ch2-06)는 시냅스 항상성(synaptic homeostasis)과 스케일링(scaling) — 헵 가소성의 폭주를 제어하는 안정화 메커니즘 — 을 다룬다.

---

## 📚 연습문제

**🟢 기초**

LFS(1 Hz, 900번)가 LTD를 유도하는 이유를 Ca²⁺ 유입 패턴과 포스파타제 활성화의 관점에서 설명하라. HFS와 LFS의 Ca²⁺ 패턴이 다른 효소를 활성화하는 메커니즘을 PP2B와 CaMKII의 친화도 차이로 연결하라.

<details>
<summary>해설</summary>

**LFS의 Ca²⁺ 패턴**: 1 Hz에서 각 자극은 1초 간격으로 분리되어 있다. NMDA가 각 자극마다 짧게 활성화되고 다음 자극 전에 닫힌다. Ca²⁺는 각 자극마다 소량(수 백 nM) 유입되고 자극 사이에 복귀한다. 900번 반복으로 적은 양의 Ca²⁺가 지속적으로 반복 유입되는 패턴.

**PP2B vs CaMKII 친화도 차이**: PP2B(칼시뉴린)는 Ca²⁺-CaM에 대한 친화도(K_D ~10-50 nM)가 CaMKII(K_D ~100-500 nM)보다 높다. LFS가 만드는 중간 수준의 Ca²⁺에서 CaM이 부분 포화되면, PP2B가 CaMKII보다 먼저 충분히 활성화된다. 활성화된 PP2B는 I-1을 탈인산화하여 PP1을 탈억제한다. PP1이 GluA1 Ser831을 탈인산화하고 AMPA 내재화를 촉진 → LTD.

**대비**: HFS가 만드는 높은 Ca²⁺(수 μM)에서는 CaM이 완전 포화되어 CaMKII도 충분히 활성화된다. CaMKII의 키나제 활성이 포스파타제 작용을 압도 → LTP.

</details>

---

**🟡 심화**

BCM 이론의 미끄러지는 역치(sliding threshold)가 신경 활동의 과거 이력에 따라 이동한다면, 이것이 시냅스 항상성의 한 형태라고 볼 수 있는 이유를 설명하라. 그리고 BCM 역치 이동의 분자 메커니즘으로 제안된 두 가지 가설(수용체 수 변화, NMDA 서브유닛 조성 변화)을 비교하라.

<details>
<summary>해설</summary>

**BCM과 시냅스 항상성**: BCM의 미끄러지는 역치는 세포의 평균 활성이 높아지면 LTP를 더 어렵게 만들고(역치 상승), 낮아지면 LTP를 더 쉽게 만든다(역치 하강). 이 메커니즘은 세포의 발화율을 목표 범위로 되돌리는 음성 피드백 회로를 구현한다: 과활성 → 역치 상승 → LTP 어려워짐 → 활성 감소; 과소활성 → 역치 하강 → LTP 쉬워짐 → 활성 증가. 이것이 시냅스 항상성의 BCM 버전이다.

**두 가지 분자 메커니즘 가설**:

1. **AMPA 수용체 수 변화**: 세포 활성이 높으면 AMPA 수용체가 전반적으로 감소(시냅스 스케일링 다운), 낮으면 증가(스케일링 업). AMPA 수가 바뀌면 각 자극에 대한 기저 탈분극 크기가 변하고, 같은 입력에 대해 Ca²⁺ 유입량이 달라져 LTP/LTD 비율이 변한다.

2. **NMDA 서브유닛 조성 변화**: GluN2B(느린 동역학, 높은 Ca²⁺투과성)에서 GluN2A(빠른 동역학, 낮은 Ca²⁺투과성)로의 전환이 발달 및 경험에 따라 일어난다. GluN2B → GluN2A 전환은 NMDA 활성화당 Ca²⁺ 유입을 줄여 LTP 역치를 높인다. 이것이 BCM 역치 이동의 분자 기반 중 하나로 제안된다.

두 메커니즘은 상호 독립이 아니라 함께 작동할 가능성이 있으며, 어느 것이 주된 경로인지는 조건과 뇌 영역에 따라 다를 수 있다.

</details>

---

**🔴 논문 비평**

Dudek & Bear(1992)의 LFS LTD 실험과 소뇌의 mGluR1 의존 LTD는 모두 "LTD"라고 불리지만 분자 기전이 다르다. 이 두 LTD를 비교하고, "LTD"가 단일 메커니즘의 현상이 아님을 지지하는 다른 사례를 한 가지 더 제시하라. 이런 다양성이 LTD를 치료 표적으로 사용할 때 어떤 함의를 가지는가?

<details>
<summary>해설</summary>

**Dudek & Bear LTD (해마, NMDA 의존)**:
- 유도: LFS(1 Hz, 900 자극)
- 주요 수용체: NMDA
- Ca²⁺ 출처: 세포외 유입(NMDA 채널)
- 주요 효소: PP2B, PP1
- 발현: AMPA Ser831/845 탈인산화, 클라스린 매개 내재화

**소뇌 퍼킨제 세포 LTD (mGluR1 의존)**:
- 유도: 평행 섬유 + 클라이밍 파이버 동시 자극
- 주요 수용체: mGluR1, AMPA
- Ca²⁺ 출처: 세포 내 IP3 매개 방출 + 세포외 유입
- 주요 효소: PKC-α(!) — 키나제가 LTD를 유도
- 발현: GluA2 Ser880 인산화 → AMPA 내재화

흥미롭게도 소뇌 LTD는 포스파타제가 아니라 PKC(키나제)에 의해 유도된다 — 이것이 해마 LTD와의 근본적 차이다.

**추가 사례**: 내인성 칸나비노이드(endocannabinoid) 매개 LTD(eCB-LTD). CB1 수용체를 통해 시냅스 전 말단의 글루타메이트 방출을 감소시키는 시냅스 전 메커니즘으로, 시냅스 후 포스파타제 경로를 사용하지 않는다.

**임상 함의**: LTD가 단일 메커니즘이 아니라면, "LTD를 표적으로 하는 치료"는 특정 형태의 LTD에만 선택적으로 작용해야 한다. 예를 들어 PP2B 억제제는 해마 LTD에 영향을 주지만 소뇌 LTD에는 큰 영향이 없을 수 있다. 알츠하이머병에서 아밀로이드 β 유발 LTD가 어떤 형태인지에 따라 어떤 경로를 표적으로 해야 하는지가 달라진다. 이 다양성을 무시한 일반적 LTD 차단 전략은 예상치 못한 부작용을 낳을 수 있다.

</details>

---

🧩 **Principle** — 저빈도 자극(LFS)이 만드는 중간 수준의 Ca²⁺는 PP2B→PP1 포스파타제 경로를 활성화하여 AMPA 수용체를 탈인산화하고 내재화함으로써 시냅스 강도를 감소시킨다. BCM 이론의 미끄러지는 역치는 Ca²⁺-기반 분기 가설에 동역학적 차원을 더하여, 세포 활동 이력에 따라 LTP/LTD 분기점이 이동하는 적응적 가소성을 설명한다.

🌉 **Boundary** — LTD 메커니즘은 시냅스 수준에서 명확히 기술된다. 그러나 LTD가 어떤 *정보*를 약화시키는지, 또는 어떤 행동·기억에 기여하는지는 회로 수준에서 복잡한 문제로 남는다. 더 나아가 "잊고 싶다"는 1인칭적 의지와 LTD 유도의 활동-Ca²⁺ 관계 사이의 연결은 해명되지 않았다.

🪞 **Experience** — 어떤 기억이 점점 희미해지는 것 — 오래된 얼굴이 흐려지고, 어릴 때 알던 노래가 점점 기억나지 않는 것 — 이 LTD와 관련이 있을까? 아마도 일부는 그럴 것이다. 그러나 "희미해짐"이라는 경험의 질감 — 그것이 완전히 사라진 건지, 아직 어딘가에 있는 건지 모르는 그 불확실성 — 은 Ca²⁺ 농도로 기술되지 않는다.

---

<div align="center">

[◀ 이전: LTP의 지속성](./04-ltp-persistence.md) · [📚 README](../README.md) · [시냅스 항상성: 다음 ▶](./06-synaptic-homeostasis.md)

</div>
