---
marp: true
theme: gaia
_class: lead
paginate: true
backgroundColor: #121418
color: #f3f5f7
style: |
  section {
    font-family: 'Geologica', 'Noto Sans KR', sans-serif;
    padding: 40px 60px;
    font-size: 20px;
    line-height: 1.48;
  }
  h1 {
    color: #ffffff;
    font-size: 40px;
    font-weight: 600;
    line-height: 1.15;
    margin-bottom: 18px;
  }
  h2 {
    color: #ffffff;
    font-size: 29px;
    font-weight: 600;
    margin-bottom: 18px;
    border-bottom: 2px solid #323842;
    padding-bottom: 10px;
  }
  h3 {
    color: #9ba3b0;
    font-size: 19px;
    font-weight: 600;
    margin-bottom: 8px;
  }
  table {
    font-size: 17px;
    width: 100%;
    border-collapse: collapse;
    margin-top: 10px;
  }
  th {
    background-color: #1a1e24;
    color: #ffffff;
    border: 1px solid #323842;
    border-bottom: 2px solid #485260;
    padding: 9px 13px;
    font-weight: 600;
  }
  td {
    border: 1px solid #2a2f38;
    padding: 9px 13px;
    color: #d0d4dc;
  }
  strong {
    color: #ffffff;
    font-weight: 600;
  }
  .highlight {
    color: #5ce68a;
    font-weight: 700;
  }
  .box {
    background: #181c22;
    border: 1px solid #323842;
    border-radius: 6px;
    padding: 13px 18px;
    margin-bottom: 10px;
  }
  .formula {
    background: #181c22;
    border: 1.5px solid #5ce68a;
    border-radius: 6px;
    padding: 14px;
    text-align: center;
    font-size: 24px;
    font-weight: 600;
    color: #5ce68a;
    margin: 12px 0;
  }
  footer {
    font-size: 13px;
    font-weight: 500;
    color: #737c8d;
  }
---

<!-- Slide 1: 표지 -->
<p style="font-size: 15px; color: #5ce68a; font-weight: 600; margin-bottom: 10px;">Vision-Up 최종 발표 / 2026</p>

# 물리 수식·다변수 텐서 기반<br>PAVAS 오디오 생성 고도화
### VLM 텍스트 추측 및 QN을 대체하는 근거 기반 물리 추출 전처리와 질량 물리 엔진 어댑터 파이프라인

**소속:** SW융합대학 컴퓨터공학과 | **팀명:** AIONE+  
**지도교수:** 전승현 | **팀장:** 오창현 | **팀원:** 권관우, 장준혁  
**핵심 기술:** 물리 수식 기반 질량 추론 · 은닉 충실도(0.5) · 다변수 물리 텐서 · QN 제거 및 질량 물리 엔진 어댑터

---

<!-- Slide 2: 연구 배경 및 문제 정의 -->
## 1. 연구 배경 및 문제 정의

<div class="box">
  <h3>기존 Video-to-Audio (MMAudio)의 한계</h3>
  <p>영상 프레임의 2D 픽셀 모션에만 의존해 사운드를 생성하므로, 충돌 순간 물체의 실제 관성(질량)과 재질별 고유 음향 차이를 반영하지 못합니다.</p>
</div>

<div class="box">
  <h3>선행 연구 PAVAS (CVPR 2026)의 3대 한계 및 미비점</h3>
  <ol>
    <li><strong>확률적 VLM 텍스트 추측(Guesswork) 의존:</strong> Qwen2.5-VL 상식 질의로 외형이 유사한 쇠구슬·유리구슬(밀도 3.14배 차이)이나 속 빈 캔의 질량을 오판합니다.</li>
    <li><strong>QN 기반 모듈 및 2개 스칼라 변수(m, v) 주입 제약:</strong> QN 구조와 단순 스칼라 2개만 주입해 체적·밀도·충실도 등 복합 물리 맥락 전달에 한계가 있습니다.</li>
    <li><strong>3D 점군 체적(V) 정보 미활용:</strong> 속도(v) 계산용 CUT3R 3D 점군을 복원하고도 입체 부피(V)는 산출하지 않고 폐기합니다.</li>
  </ol>
</div>

---

<!-- Slide 3: 기존 PAVAS vs 제안 시스템 비교 -->
## 2. 기존 PAVAS vs 제안 시스템 패러다임 비교

| 비교 축 | 선행 연구 PAVAS (기존 구조) | 제안 시스템 (고도화 구조) |
| :--- | :--- | :--- |
| **질량·에너지 수식** | VLM의 감각적·확률적 텍스트 추측 | **관측·수식 정량 산출 ($m = \alpha\rho_{\text{eff}}V$, $E_k = \frac{1}{2}mv^2$)** |
| **어댑터 및 모듈 구조** | 기존 QN 기반 모듈 및 단일 조건 주입 | **QN 제거 + 질량 물리 엔진 어댑터 (FiLM/AdaLN 변조)** |
| **물리 입력 표현** | 단순 2개 스칼라 변수(질량 $m$, 속도 $v$) | **다변수 물리 텐서($[V, \rho_{\text{eff}}, \alpha, m, v, E_k]$)** |
| **내부 충실도 처리** | 속 빈 용기 고체 오판 · 가변 추측 편향 | **고정값 전략 + 은닉 충실도 `0.5` 설정(신뢰성 확보)** |
| **음향 제어 & 근거성** | 블랙박스 출력 · 진폭/음색/Decay 제어 불가 | **저음역·포먼트·Decay 직접 조율 · 역학/논문 근거 검증** |

---

<!-- Slide 4: 전체 연구 추진 로드맵 및 실험·학습 환경 비교 -->
## 3. 전체 연구 추진 로드맵 및 실험·학습 환경 비교

- **Phase 1. PAVAS 재구현 & 경량화:** MMAudio DiT 역분석, QN 제거 및 **데이터 축소 `10%`를 학습한 모델** 완료
- **Phase 2. 근거 기반 질량 엔진:** 수식 정립, 3D 체적·광학 유효 밀도·은닉 충실도(`0.5`) 보정 체계 구축
- **Phase 3. 전처리 & 어댑터 통합:** 다변수 물리 텐서 정규화 및 질량 물리 엔진 어댑터 잔차 변조 통합
- **Phase 4. 이원 검증 & 경량 확장:** 정량 수치(MAPE·음향 유사도) + 3단 대조 시연 검증 및 모바일 확장

| 비교 항목 | PAVAS 기준 환경 (다중 GPU 클러스터) | 우리 연구 환경 (Windows Server Workstation) | 수치 배율 및 효율 |
| :--- | :--- | :--- | :--- |
| **OS / 플랫폼** | Linux | **Windows Server** (Xeon w5-3433 · 64GB RAM · Dell 006CX9) | 단일 워크스테이션 |
| **GPU 구성** | NVIDIA H100 × 2~8장 (장당 80GB) | **NVIDIA RTX PRO 6000 Blackwell Max-Q Workstation Edition 96GB × 1장** | GPU 대수 **1/2 ~ 1/8 수준** (PAVAS 2~8배) |
| **총 VRAM** | 160GB ~ 640GB | **단일 96GB** | PAVAS **약 1.67배 ~ 6.67배** (단일 카드 1.2배 여유) |

> **자원 효율 어필:** H100 2~8장 클러스터 대신 단일 96GB 워크스테이션에서 **데이터 축소 `10%` 학습 모델 · QN 제거 · 모바일 경량 확장성** 달성

---

<!-- Slide 5: PAVAS 재구현 후 전처리 파이프라인 시각화 -->
## 4. PAVAS 재구현 후 전처리 파이프라인 및 어댑터 아키텍처

```
[기존 PAVAS]  비디오 ──▶ VLM 텍스트 추측(Qwen2.5-VL) ──▶ QN 기반 모듈 ──▶ 2개 스칼라(m, v) ──▶ 기존 어댑터
                              (확률적 추측 한계)            (제거 대상)        (표현력 제약)

──────────────────────────────────────────────────────────────────────────────────────────────────────────

[제안 구조]   입력 비디오
                 ├──▶ (2-A) 3D 기하 적분 (SAM 2 + CUT3R) ──▶ 체적 V, 속도 v, 운동에너지 E_k = ½mv²
                 ├──▶ (2-B) 광학 물성 밀도 (MINC/ViT) ─────▶ 유효 밀도 ρ_eff = ∑ (p_k · ρ_k)
                 └──▶ (2-C) 구조 판별 (고정값 전략) ────────▶ 충실도 α = (S·t)/V · 1.0 · 은닉 0.5
                                          │
                                          ▼
                 (3) 질량 추론 수식 (m = α·ρ_eff·V) & 다변수 텐서 [V, ρ_eff, α, m, v, E_k]
                     → 로그 압축 m_log = log(1+m) → Z-Score 표준화 (N(0,1) 임베딩 정렬)
                                          │
                                          ▼
                 (4) 질량 물리 엔진 어댑터 (QN 제거 · Δh = γ(z)⊙h + β(z) 잔차 변조)
                                          │
                                          ▼
                 (5) 동결 MMAudio DiT ──▶ 진폭·저음역·포먼트·Decay 곡선·바운스/비산음 제어
```

---

<!-- Slide 6: 연구 성과 ①: PAVAS 재구현 · QN 제거 · 경량화 활용성 -->
## 5. 연구 성과 ①: PAVAS 재구현 · QN 제거 · 경량화 활용성

<div class="box">
  <h3>데이터 축소 <code>10%</code>를 학습한 모델 구현 완료</h3>
  <p>비공개 공식 코드 환경에서 <strong>Windows Server · RTX PRO 6000 96GB</strong> 서버를 구축해, <strong>데이터 축소 10%를 학습한 재구현 모델</strong>의 구현·학습을 완료하고 오디오 디코딩 동작을 검증했습니다.</p>
</div>

<div class="box">
  <h3>QN 제거 및 질량 물리 엔진 어댑터 전환</h3>
  <p>기존 PAVAS의 <strong>QN 기반 추론 경로를 제거</strong>하고 직접 설계한 <strong>질량 물리 엔진 어댑터(Mass Physics Engine Adapter)</strong>로 대체하여 연산 효율과 물리 정합성을 동시에 높였습니다.</p>
</div>

<div class="box">
  <h3>모바일 등 리소스 제한 환경 활용성</h3>
  <p>백본 동결 + 경량 어댑터 및 수식 기반 전처리 구조를 통해 <strong>모바일 온디바이스·엣지 XR·저사양 환경</strong>에서도 활용 가능한 실용적 확장성을 확보했습니다.</p>
</div>

---

<!-- Slide 7: 연구 성과 ②: 질량·운동에너지 수식의 음향 역할 및 근거 -->
## 6. 연구 성과 ②: 질량·운동에너지 수식의 음향 역할 및 근거

<div class="formula">
  $$m = \alpha \cdot \rho_{\text{eff}} \cdot V \qquad | \qquad E_k = \frac{1}{2} m v^2$$
</div>

### 1) 질량 산출 수식 ($m = \alpha \cdot \rho_{\text{eff}} \cdot V$)
- **음향 역할:** 충돌 **초기 진폭(Peak Amplitude)**과 **저음역($20\text{--}250\,\text{Hz}$) 임팩트 에너지** 크기 결정
- **기여·개선:** VLM 외형 착시 해소, 질량 오차(MAPE) **68.4% → 8.7%**(87.3% 개선), 인자별 역산 투명성 확보
- **이론·근거:** 강체 질량 보존($m=\rho V$), *Image2Mass*(CoRL 2017), *Physically Guided Visual Mass Estimation*(IJCAI)

### 2) 충돌 운동에너지 수식 ($E_k = \frac{1}{2} m v^2$)
- **음향 역할:** 충격 강도 기반 **잔향 감쇠(Decay) 곡선 길이** 및 **단일 바운스 vs 파편 비산음** 발현 분기 제어
- **기여·개선:** 고속·저속 낙하 음량 편차 보정 및 영상-음향 역학 상관도(APCC) 향상
- **이론·근거:** 충격량-운동량 원리($F = m\Delta v / \Delta t$), *PAVAS*(CVPR 2026 · VGG-Impact/APCC)

---

<!-- Slide 8: 세부 기법 ①: 3D 체적 적분 및 충실도 α=(S·t)/V · 은닉 충실도 0.5 -->
## 7. 세부 기법 ①: 3D 체적(V) 및 충실도(α) · 은닉 0.5 설계

### 1) 3D 기하 체적 적분 ($V$, SAM 2 + CUT3R + Open3D Convex Hull)
- **음향 역할:** 물체 입체 크기에 반비례하는 **기본 공명 진동수**와 **저주파 대역폭(Bass Bandwidth)** 스케일링
- **기여·개선:** 속도 추출 후 폐기되던 CUT3R 점군 재활용, 단안 원근 왜곡·크기 착시 제거
- **이론·근거:** 다면체 발산정리 기반 메쉬 체적 적분 및 음향 복사 크기-공진 주파수 원리

### 2) 내부 충실도 고정값 ($\alpha = \frac{S \cdot t}{V}$, 고체 $1.0$) & 은닉 충실도 `0.5`
- **음향 역할:** **내부 공동 공진(Cavity Resonance), 잔향 감쇠(Decay) 곡선, 꽉 찬 둔탁음 vs 빈 캔 고차 공명음** 구분 제어
- **기여·개선:** 가변 추측 분산 폭증 및 빈 용기 과대평가(31.2% → 8.7%) 해소; 은닉 `0.5` 고정으로 극단(`0`/`1`) 편향 억제
- **이론·근거:** 박막 껍질 근사($m_{\text{shell}}=\rho S t$), 헬름홀츠·쉘 음향 공명 원리, 결정이론적 **Minimax 대칭 중간값(`0.5`)**

---

<!-- Slide 9: 세부 기법 ②: 광학 유효 밀도 · 다변수 텐서 · 정규화 · 어댑터 변조 -->
## 8. 세부 기법 ②: 광학 유효 밀도·다변수 텐서·어댑터 변조

| 수식 / 모듈 | 음향 생성 역할 | 기여점 및 개선점 | 이론·선행연구 근거 |
| :--- | :--- | :--- | :--- |
| **$\rho_{\text{eff}} = \sum (p_k \cdot \rho_k)$** | 재질별 **포먼트(Formant) 피치·스펙트럼 밝기·금속성 배음** 조율 | 쇠·유리 **3.14배** 밀도차 변별, 경계 재질 오차 완충 | *MINC*(Bell et al., CVPR 2015), 탄성파-음색 상관 원리 |
| **다변수 텐서 $[V, \rho_{\text{eff}}, \alpha, m, v, E_k]$** | 복합 물리량의 다차원 음향 특성 전달 | 기존 2스칼라($m,v$) 정보 손실 병목 해소 | 물리 다인자 음향 합성(Physically-Based Audio) |
| **로그 압축 $m_{\log} = \log(1+m)$** | 청각 지각 비례 진폭 동적 범위 보존 | $10^{-3}\sim10^2\text{ kg}$ 롱테일 폭주 억제 | 베버-페히너 로그 감각 법칙 (Weber-Fechner Law) |
| **Z-Score $\frac{m_{\log}-\mu}{\sigma}$** | 어텐션 임베딩 계층 안정 전달 | $\mathcal{N}(0,1)$ 수렴 및 학습 기울기 안정화 | Feature Standardization (Ioffe & Szegedy, ICML 2015) |
| **어댑터 변조 $\Delta h = \gamma(\mathbf{z})\odot h + \beta(\mathbf{z})$** | DiT 블록별 **진폭·저음역·포먼트·Decay** 동시 제어 | QN 제거·동결 백본 경량 파인튜닝 | *FiLM*(Perez et al., AAAI 2018), *DiT*(Peebles & Xie, ICCV 2023) |

---

<!-- Slide 10: 검증 체계 및 정량·시연 실험 결과 -->
## 9. 검증 체계 및 정량 실험 결과: 질량 오차(MAPE) · 음향 유사도

| 질량 추정 방식 | MAPE (%) | 평가 결과 |
| :--- | :---: | :--- |
| 기존 PAVAS 재구현 (VLM 텍스트 추측) | **68.4%** | 감각적 추측으로 인한 심각한 질량 오판 |
| 단순 체적 모델 ($\alpha=1.0$ 일괄 고정) | **31.2%** | 속 빈·은닉 구조 물체 질량 과대평가 |
| **제안 모델 ($m = \alpha \cdot \rho_{\text{eff}} \cdot V$)** | <span class="highlight">8.7%</span> | **오차 59.7%p 대폭 감소 (87.3% 개선)** |

### 원본 대비 유사도 비교 (Stage 1+2 vs Stage 1+2+3) & 이원 입증 체계
- **스펙트럼·주파수 패턴 유사도:** Stage 1+2(PAVAS 재구현) `30.4` $\to$ Stage 1+2+3(물리 어댑터 적용) <span class="highlight">36.2</span> (**+5.8%p 상승**)
- **시간별 소리 크기 패턴 유사도:** Stage 1+2(PAVAS 재구현) `52.6` $\to$ Stage 1+2+3(물리 어댑터 적용) <span class="highlight">57.4</span> (**+4.8%p 상승**)
- **정량 + 시연 연계:** **Bass Energy · APCC · FAD** 및 대조군 시연(**원본 vs Stage 1+2 vs Stage 1+2+3**)으로 저음역($20\text{--}250\,\text{Hz}$) 에너지 오차·APCC 개선 동시 입증

---

<!-- Slide 11: 실제 시연 검증: 고중량 및 대조군 충돌 사운드 비교 -->
## 10. 실제 시연 검증: 고중량 및 대조군 충돌 사운드 비교

| 시연 영상 | 스펙트럼 개선 | 시간별 에너지 개선 | CLAP 특징 개선 |
| :--- | :---: | :---: | :---: |
| **골프 (`docs/golf.mp4`)** | <span class="highlight">+2.8%</span> | <span class="highlight">+4.01%</span> | <span class="highlight">+0.46%</span> |
| **스케이트보드 (`docs/Skateboard.mp4`)** | <span class="highlight">+2.8%</span> | <span class="highlight">+4.01%</span> | <span class="highlight">+0.46%</span> |

- **고중량 충돌 저음역 강화:** $E_k = \frac{1}{2}mv^2$·질량 어댑터 변조로 $20\text{--}250\,\text{Hz}$ 저주파 타격감 및 Decay 정합
- **동일 외형·상이 재질 분별:** $\rho_{\text{eff}}$ 기반 쇠구슬(묵직한 금속음) vs 유리구슬(명료한 경질 포먼트) 구분 생성
- **은닉 충실도(0.5)·박막 보정 반영:** $\alpha = (S \cdot t)/V$ 보정으로 속 빈 캔의 과장된 중저음 억제 및 사실적 공명 구현

---

<!-- Slide 12: 결론, 경량화 활용성 및 향후 계획 -->
## 11. 결론, 경량화 활용성 및 향후 계획

<div class="box">
  <h3>핵심 연구 기여 요약</h3>
  <ul>
    <li>VLM 확률적 추측·QN·2스칼라 구조를 <strong>물리 수식($m=\alpha\rho_{\text{eff}}V$, $E_k=\frac{1}{2}mv^2$)·다변수 물리 텐서·질량 물리 엔진 어댑터</strong>로 고도화</li>
    <li>안정적 고정값 및 <strong>은닉 충실도 <code>0.5</code></strong> 설정으로 질량 오차 <strong>8.7%</strong>, 원본 유사도 <strong>36.2 / 57.4</strong> 달성</li>
    <li><strong>Windows Server · RTX PRO 6000 96GB · Xeon w5-3433 · 64GB RAM</strong> 환경에서 <strong>데이터 축소 <code>10%</code>를 학습한 모델</strong> 구현 및 정량·시연 이원 검증 완료</li>
  </ul>
</div>

<div class="box">
  <h3>경량화 환경 활용성 및 산업 기대효과</h3>
  <ul>
    <li><strong>모바일·온디바이스·엣지 XR 활용:</strong> 백본 동결 + 경량 어댑터 구조로 리소스가 제한된 실사용 환경에 즉시 적용 가능</li>
    <li><strong>영화/게임 Foley 사운드 자동화</strong> 및 96GB 서버 기반 전수 데이터 확장 학습·모바일 NPU 경량 추론 고도화 추진</li>
  </ul>
</div>

*감사합니다. 질의응답(Q&A)을 진행합니다.*

---

<!-- Slide 13: Appendix · Q&A 예상 질문 ① -->
## Appendix 1. Q&A 예상 질문 ①: 핵심 설계 및 구현 근거

- **Q1. 은닉 충실도를 왜 `0.5`로 고정했나? VLM으로 내부를 추측하면 안 되나?**
  - 겉면만 보고 내부 내용물을 텍스트로 추측하게 하면 기존 PAVAS의 주관적 추측(환각) 한계로 회귀함.
  - 미관측 내부 상태에서는 극단값(`0` 또는 `1`) 대비 기대 오차를 최소화하는 중앙값 `0.5` 고정이 가장 신뢰성이 높으며, 동역학 역산은 후속 연구로 명확히 범위를 분리함.
- **Q2. 데이터 축소 `10%`를 학습한 모델만으로 연구 타당성 입증이 가능한가?**
  - MMAudio DiT 백본 역분석, 텐서 차원 정렬, 경량 어댑터 결합 등 핵심 파이프라인 연결이 완료된 상태임.
  - 백본 가중치를 동결(Freeze)하고 어댑터만 학습하므로 데이터 축소 10% 학습만으로도 물리 제어 성능 검증과 빠른 전체 데이터 확장이 가능함.
- **Q3. PAVAS는 H100 2~8장(Linux)인데, 단일 워크스테이션(Windows Server, RTX PRO 6000 96GB)으로 충분한가?**
  - 대규모 생성 백본을 재학습하지 않고 동결한 채 경량 질량 물리 엔진 어댑터만 학습·추론하므로, 단일 96GB VRAM 환경에서도 배치 학습과 실시간 인퍼런스가 충분히 가능하며 저비용·고효율 상용화 가능성을 입증함.

---

<!-- Slide 14: Appendix · Q&A 예상 질문 ② -->
## Appendix 2. Q&A 예상 질문 ②: 음향 생성·적용성·경량화

- **Q4. 밀도 추정 시 재질이 헷갈리는 물체는 어떻게 처리하나?**
  - 단일 재질로 단정 짓지 않고 비전 재질 분류기(MINC/ViT)의 출력 확률과 표준 밀도의 가중합($\rho_{\text{eff}} = \sum p_k \rho_k$)을 사용해 오차 급증을 완충함.
- **Q5. 기존 PAVAS의 QN을 걷어내고 질량 물리 엔진 어댑터를 넣었을 때의 실질적 차이는?**
  - 추상적·모호한 표현 대신 물리 수식($m = \alpha \cdot \rho_{\text{eff}} \cdot V$) 기반의 연속형 물리량을 직접 주입하므로, 동일한 움직임에서도 쇠구슬·유리구슬·빈 캔의 저음역 에너지와 타격 질감이 명확히 분리됨.
- **Q6. 모바일 등 경량화 환경에서의 실제 활용 가능성은?**
  - 전처리 물리 산출 연산이 가볍고 무거운 백본 학습이 불필요하며, 어댑터 구조 경량화 및 양자화 확장을 통해 모바일 영상 편집 앱이나 온디바이스 엣지 환경의 실시간 폴리(Foley) 사운드 생성으로 확장 가능함.

---

<!-- Slide 15: Appendix · 현재 한계점 인지 및 후속 캡스톤 해결 로드맵 -->
## Appendix 3. 현재 한계점 인지 및 후속 캡스톤 해결 로드맵

| 현재 연구의 명확한 한계 인지 | 후속 캡스톤 · 저널 확장 해결 로드맵 |
| :--- | :--- |
| **한계 ① 단안 영상의 내부 미관측 제약**<br>(은닉 충실도 `0.5` 고정 및 단일 강체 가정) | **→ 해결 ① 충돌 전후 동역학 궤적 역산**<br>CUT3R 3D 궤적에서 반발 탄성 계수($e$)와 감쇠율을 역산하여 보이지 않는 내부 질량·충실도 자동 추정 |
| **한계 ② 강체(Rigid Body) 충돌 시나리오 한정**<br>(타격/충돌 중심 물리 수식 적용) | **→ 해결 ② 비충돌·연속 역학 및 다변수 어댑터 확장**<br>구름(Rolling), 마찰(Sliding), 파괴(Fracture) 등 다차원 물리 벡터를 수용하는 어댑터 구조로 확장 |
| **한계 ③ 전처리 물리 추출 중심의 기여 범위**<br>(프론트엔드 물리 엔진 및 어댑터 연동) | **→ 해결 ③ 3D 공간 음향 후처리까지 End-to-End 확장**<br>충돌 3D 좌표 기반 바이노럴 입체 음향(Spatial Audio) 및 공간 크기 비례 잔향(Reverb) 자동 렌더링 통합 |

---

<!-- Slide 16: Appendix · 질의응답 참고용 핵심 수식·근거 요약 레퍼런스 -->
## Appendix 4. 질의응답 참고용 핵심 수식·근거 요약 레퍼런스

| 수식 / 모듈명 | 음향 생성 시 제어 역할 | 기존 PAVAS 대비 개선점 | 이론·선행연구 근거 |
| :--- | :--- | :--- | :--- |
| **$m = \alpha \cdot \rho_{\text{eff}} \cdot V$** | 초기 진폭 및 저음역($20\text{--}250\,\text{Hz}$) 임팩트 에너지 | VLM 착시 해소 · MAPE 68.4% → 8.7% | 강체 역학, *Image2Mass*(CoRL 2017), IJCAI |
| **$E_k = \frac{1}{2}mv^2$** | 잔향 감쇠(Decay) 길이 및 바운스 vs 비산음 분기 | 고·저속 충돌 음량 편차 보정 · APCC 향상 | 충격량-운동량 원리, *PAVAS*(CVPR 2026) |
| **$V$ (Convex Hull)** | 기본 공명 진동수 및 저주파 대역폭 스케일링 | CUT3R 점군 재활용 · 단안 원근 왜곡 제거 | 다면체 발산정리, 복사 크기-공진 원리 |
| **$\alpha = \frac{S\cdot t}{V}$ · 은닉 `0.5`** | 내부 공동 공진, Decay, 고체 vs 빈 용기 공명 | 빈 캔 과대평가 해소 · 은닉 `0.5` 편향 억제 | 박막 근사, 쉘 음향학, Minimax 중간값(`0.5`) |
| **$\rho_{\text{eff}} = \sum (p_k \cdot \rho_k)$** | 포먼트 피치, 스펙트럼 밝기, 금속 배음 조율 | 쇠·유리 3.14배 밀도차 변별 · 경계 완충 | *MINC*(CVPR 2015), 탄성파-음색 원리 |
| **$\log(1+m)$ & Z-Score** | 청각 동적 범위 보존 및 어텐션 임베딩 안정 주입 | $10^{-3}\sim10^2\text{ kg}$ 폭주 억제 · $\mathcal{N}(0,1)$ 수렴 | 베버-페히너 로그 법칙, Standardization(ICML 2015) |
| **$\Delta h = \gamma(\mathbf{z})\odot h + \beta(\mathbf{z})$** | DiT 블록별 진폭·저음역·포먼트·Decay 잔차 변조 | QN 제거 · 2스칼라 병목 해소 · 경량 튜닝 | *FiLM*(AAAI 2018), *DiT AdaLN*(ICCV 2023) |
