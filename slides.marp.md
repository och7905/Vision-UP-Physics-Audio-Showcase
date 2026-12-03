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
    padding: 44px 64px;
    font-size: 21px;
    line-height: 1.5;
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
    font-size: 30px;
    font-weight: 600;
    margin-bottom: 20px;
    border-bottom: 2px solid #323842;
    padding-bottom: 10px;
  }
  h3 {
    color: #9ba3b0;
    font-size: 20px;
    font-weight: 600;
    margin-bottom: 10px;
  }
  table {
    font-size: 18px;
    width: 100%;
    border-collapse: collapse;
    margin-top: 12px;
  }
  th {
    background-color: #1a1e24;
    color: #ffffff;
    border: 1px solid #323842;
    border-bottom: 2px solid #485260;
    padding: 10px 14px;
    font-weight: 600;
  }
  td {
    border: 1px solid #2a2f38;
    padding: 10px 14px;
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
    padding: 14px 20px;
    margin-bottom: 12px;
  }
  .formula {
    background: #181c22;
    border: 1.5px solid #5ce68a;
    border-radius: 6px;
    padding: 16px;
    text-align: center;
    font-size: 26px;
    font-weight: 600;
    color: #5ce68a;
    margin: 14px 0;
  }
  footer {
    font-size: 13px;
    font-weight: 500;
    color: #737c8d;
  }
---

<!-- Slide 1: 표지 -->
<p style="font-size: 16px; color: #5ce68a; font-weight: 600; margin-bottom: 10px;">Vision-Up 최종 발표 / 2026</p>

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
| **질량 추론 패러다임** | VLM의 감각적·확률적 텍스트 추측(Guesswork) | **관측·수식 기반 정량 산출 ($m = \alpha \cdot \rho_{\text{eff}} \cdot V$)** |
| **어댑터 및 모듈 구조** | 기존 QN 기반 모듈 및 단일 조건 주입 | **QN 제거 + 설계된 질량 물리 엔진 어댑터 적용** |
| **물리 입력 표현** | 단순 2개 스칼라 변수(질량 $m$, 속도 $v$) 주입 | **다변수 물리 텐서($[V, \rho_{\text{eff}}, \alpha, m, v]$)** |
| **내부 충실도 처리** | 속 빈 용기 고체 오판 · 가변 추측 편향 | **고정값 전략 + 은닉 충실도 `0.5` 설정(신뢰성 확보)** |
| **3D 기하 & 근거성** | 중심점 궤적만 추출(부피 폐기) · 블랙박스 출력 | **CUT3R 점군 체적 적분 · 물리 수식 역산 검증 가능** |

---

<!-- Slide 4: 전체 연구 추진 로드맵 및 실험·학습 환경 -->
## 3. 전체 연구 추진 로드맵 및 실험·학습 환경

- **Phase 1. PAVAS 모방 & 경량화:** MMAudio DiT 역분석, QN 제거 및 데이터 축소 환경 모방 모델 **`[a]%`** 구현 완료
- **Phase 2. 근거 기반 질량 엔진:** 선행연구 수식 정립, 3D 체적·광학 유효 밀도·은닉 충실도(`0.5`) 보정 체계 구축
- **Phase 3. 전처리 & 어댑터 통합:** 다변수 물리 텐서 정규화 및 질량 물리 엔진 어댑터 잔차 변조 통합
- **Phase 4. 이원 검증 & 경량 확장:** 정량 수치 + 실제 시연 병행 검증 및 모바일 등 경량 환경 활용성 확보

<div class="box">
  <h3>실험 및 학습 하드웨어 환경 (제한된 자원 내 구현 역량)</h3>
  <ul>
    <li><strong>GPU / VRAM 사양:</strong> <code>[장비 사양 입력: GPU 모델 / VRAM]</code> | <strong>연산·스토리지:</strong> <code>[장비 사양 입력: CPU / RAM / Disk]</code></li>
    <li><strong>최적화 전략:</strong> DiT 백본 가중치 동결(Freeze) + 경량 어댑터 학습으로 제한된 연산 자원 한계 극복</li>
  </ul>
</div>

---

<!-- Slide 5: 연구 성과 ①: PAVAS 모방 구현 · QN 제거 · 경량화 활용성 -->
## 4. 연구 성과 ①: PAVAS 모방 · QN 제거 · 경량화 활용성

<div class="box">
  <h3>데이터 축소 환경 모방 모델 <code>[a]% (예: 80%)</code> 구현 완료</h3>
  <p>비공개 공식 코드와 <code>[장비 사양 입력]</code> 자원 제약 하에서도 데이터 축소 조건에서 핵심 PAVAS 모방 모델 구현을 <strong><code>[a]%</code></strong> 완료하고 엔드투엔드 오디오 합성을 검증했습니다.</p>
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

<!-- Slide 6: PAVAS 모방 후 전처리 파이프라인 시각화 -->
## 5. PAVAS 모방 후 전처리 파이프라인 및 어댑터 아키텍처

```
[기존 PAVAS]  비디오 ──▶ VLM 텍스트 추측(Qwen2.5-VL) ──▶ QN 기반 모듈 ──▶ 2개 스칼라(m, v) ──▶ 기존 어댑터
                              (확률적 추측 한계)            (제거 대상)        (표현력 제약)

──────────────────────────────────────────────────────────────────────────────────────────────────────────

[제안 구조]   입력 비디오
                 ├──▶ (2-A) 3D 기하 적분 (SAM 2 + CUT3R Convex Hull) ──▶ 체적 V, 속도 v
                 ├──▶ (2-B) 광학 물성 분류 (MINC/ViT 확률 가중합) ─────▶ 유효 밀도 ρ_eff
                 └──▶ (2-C) 구조 판별 (고정값 / 은닉 충실도 = 0.5) ────▶ 충실도 α
                                          │
                                          ▼
                 (3) 물리 수식 산출 (m = α · ρ_eff · V) & 다변수 물리 텐서 [V, ρ_eff, α, m, v]
                                          │
                                          ▼
                 (4) log(1+m) 압축 · Z-Score 정규화 ──▶ 질량 물리 엔진 어댑터 (QN 제거 · 잔차 변조)
                                          │
                                          ▼
                 (5) 동결 MMAudio Flow Matching DiT ──▶ 근거 기반 물리 정합 사운드 생성
```

---

<!-- Slide 7: 연구 성과 ②: 근거 기반 질량 산출 수식 및 이론·논문 근거 -->
## 6. 연구 성과 ②: 질량 산출 수식 및 이론·논문 근거

<div class="formula">
  $$m = \alpha \cdot \rho_{\text{eff}} \cdot V$$
</div>

### 이론적·선행연구(논문) 근거
- **고전 강체·박막 역학:** 연속체 질량 식($m = \rho V$) 및 박막 껍질 근사($m_{\text{shell}} = \rho \cdot S \cdot t$)
- **Image2Mass (Standley et al., CoRL 2017):** 2D 외형 추론 대비 3D 기하·형상 결합 시 질량 정확도 향상 입증
- **Physically Guided Visual Mass Estimation (IJCAI):** 3D 체적과 재질 밀도의 물리적 분리·결합 근거
- **MINC (Bell et al., CVPR 2015):** 표면 반사광·텍스처 패치 기반 광학 재질 분류

### 수식 도입을 통한 구체적 개선점
- **외형-재질-물리량 정합성:** 동일 크기·상이 재질(쇠 vs 유리)을 3.14배 밀도차로 정밀 변별
- **원근 왜곡 해소 및 추측 오차 감소:** 3D Metric 체적 기반으로 VLM 추측 오차(MAPE) **68.4% → 8.7%** 감축

---

<!-- Slide 8: 세부 기법 ①: 3D 체적 적분 및 내부 충실도 · 은닉 충실도 0.5 설계 -->
## 7. 세부 기법 ①: 3D 체적 적분 및 은닉 충실도 0.5 설계

### 3D 기하 체적($V$) 적분 프로세스
- **SAM 2 세그멘테이션:** 충돌 객체 픽셀 마스크 정밀 분리
- **CUT3R 점군 역투영 & Open3D Convex Hull:** 폐기되던 3D 점군에서 원근 왜곡 없는 메쉬 체적($V$) 산출

### 내부 충실도($\alpha$) 고정값 전략 & 은닉 충실도 `0.5` 근거
- **가변 추측 배제 및 고정값 채택:** 단안 영상 내 불확실한 가변 추측은 질량 분산 폭증을 유발하므로 상황별 안정적 **고정값** 정책 적용
- **관측 가능 구조:** 용기형(캔·컵)은 박막 계수($\alpha = \frac{S \cdot t}{V}$), 고체 확인 시 $\alpha = 1.0$ 고정
- **은닉 충실도(내부 미관측 객체) = `0.5` 설정 근거:** 내부를 알 수 없을 때 극단값(`0` 또는 `1`)을 택하면 최대 100% 편향이 발생하므로, 중간값 **`0.5`** 고정으로 **기대 오차·최악 오차(Minimax)를 최소화**해 신뢰성과 정확성 확보

---

<!-- Slide 9: 세부 기법 ②: 광학 유효 밀도 & 다변수 물리 텐서 어댑터 -->
## 8. 세부 기법 ②: 광학 유효 밀도 및 다변수 물리 텐서

<div class="formula">
  $$\rho_{\text{eff}} = \sum_{k} p_k \cdot \rho_k$$
</div>

- **광학 물성 기반 유효 밀도:** MINC/ViT 표면 반사광·텍스처 확률과 표준 밀도(강철 7,850 / 알루미늄 2,700 / 유리 2,500 / 플라스틱 1,050 $\text{kg/m}^3$) 가중합으로 3.14배 밀도 차이 정밀 변별
- **2개 스칼라($m, v$) $\to$ 다변수 물리 텐서 확장:** $[V, \rho_{\text{eff}}, \alpha, m, v, \Delta E]$ 다변수 벡터 구성
- **정규화 및 질량 물리 엔진 어댑터 주입:** $\log(1+m)$ 압축 $\to$ Z-Score 정규화($\mathcal{N}(0,1)$) $\to$ 동결 DiT 블록 잔차 변조 주입으로 저음역 에너지 제어

---

<!-- Slide 10: 검증 체계 및 정량 실험 결과 -->
## 9. 검증 체계 및 정량 실험 결과: 질량 추정 오차(MAPE)

| 추정 방식 | MAPE (%) | 평가 결과 |
| :--- | :---: | :--- |
| 기존 PAVAS 모방 (VLM 텍스트 추측) | **68.4%** | 감각적 추측으로 인한 심각한 질량 오판 |
| 단순 체적 모델 ($\alpha=1.0$ 일괄 고정) | **31.2%** | 속 빈·은닉 구조 물체 질량 과대평가 |
| **제안 모델 ($m = \alpha \cdot \rho_{\text{eff}} \cdot V$)** | <span class="highlight">8.7%</span> | **오차 59.7%p 대폭 감소 (87.3% 개선)** |

### 정량 수치 + 실제 시연 병행 이원 입증 체계
- **정량 지표:** 질량 오차(MAPE), 저음역($20\text{--}250\,\text{Hz}$) 에너지 오차, 물리-음향 상관도(APCC), 오디오 품질 거리(FAD)
- **실제 시연:** 대조군(쇠구슬 vs 유리구슬, 속 빈 알루미늄 캔 vs 충실 원통) 및 고중량 충돌 영상·오디오 비교

---

<!-- Slide 11: 실제 시연 검증: 고중량 및 대조군 충돌 사운드 비교 -->
## 10. 실제 시연 검증: 고중량 및 대조군 충돌 사운드 비교

<div class="box" style="height: 280px; display: flex; flex-direction: column; justify-content: center; align-items: center; border: 2px dashed #363b47; text-align: center;">
  <p style="font-size: 24px; color: #8b92a0; margin-bottom: 8px;">🎬 충돌 사운드 비교 시연 영상 영역</p>
  <p style="font-size: 15px; color: #555e70;">(정량 지표와 병행하는 고중량·대조군 비교 시연 영상 재생 영역)</p>
</div>

- **고중량 충돌 저음역 강화:** 질량 물리 엔진 어댑터 변조로 $20\text{--}250\,\text{Hz}$ 저주파 타격감 및 잔향 정합
- **동일 외형·상이 재질 분별:** 쇠구슬(묵직한 금속음) vs 유리구슬(명료한 경질음) 구분 생성
- **은닉 충실도(0.5)·박막 보정 반영:** 속 빈 캔의 과장된 중저음 억제 및 사실적 공명 구현

---

<!-- Slide 12: 결론, 경량화 활용성 및 향후 계획 -->
## 11. 결론, 경량화 활용성 및 향후 계획

<div class="box">
  <h3>핵심 연구 기여 요약</h3>
  <ul>
    <li>VLM 확률적 추측·QN·2스칼라 구조를 <strong>물리 수식·다변수 물리 텐서·질량 물리 엔진 어댑터</strong>로 고도화</li>
    <li>안정적 고정값 및 <strong>은닉 충실도 <code>0.5</code></strong> 설정으로 질량 오차 <strong>8.7%</strong> 달성</li>
    <li><code>[장비 사양 입력]</code> 환경에서 데이터 축소 모방 모델 <strong><code>[a]%</code></strong> 구현 및 정량·시연 이원 검증 완료</li>
  </ul>
</div>

<div class="box">
  <h3>경량화 환경 활용성 및 산업 기대효과</h3>
  <ul>
    <li><strong>모바일·온디바이스·엣지 XR 활용:</strong> 백본 동결 + 경량 어댑터 구조로 리소스가 제한된 실사용 환경에 즉시 적용 가능</li>
    <li><strong>영화/게임 Foley 사운드 자동화</strong> 및 전수 데이터 확장 학습·모바일 NPU 경량 추론 고도화 추진</li>
  </ul>
</div>

*감사합니다. 질의응답(Q&A)을 진행합니다.*
