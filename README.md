# 물리 수식·다변수 텐서 기반 PAVAS 오디오 생성 고도화
> **VLM 텍스트 추측 및 QN을 대체하는 근거 기반 물리 추출 전처리와 질량 물리 엔진 어댑터 파이프라인**  
> **Vision-Up 최종 발표 / 2026**

---

## 📌 프로젝트 개요 (Overview)

본 연구는 기존 **PAVAS(VLM 텍스트 추측 + QN 기반 + 2개 스칼라 변수 주입)** 구조의 한계와 미비점을 극복하고, **물리 수식·다변수 물리 텐서·질량 물리 엔진 어댑터(Mass Physics Engine Adapter)** 기반으로 고도화한 **근거 있는 물리 사운드 생성 시스템**입니다.

- **확률적 추측에서 근거 기반 예측으로 전환**: Qwen2.5-VL의 감각적·확률적 텍스트 추측(Guesswork)을 배제하고, 3D 기하 체적($V$), 광학 유효 밀도($\rho_{\text{eff}}$), 안정적 내부 충실도($\alpha$, 은닉 충실도 `0.5`) 기반 물리 수식($m = \alpha \cdot \rho_{\text{eff}} \cdot V$, $E_k = \frac{1}{2}mv^2$)으로 정량 산출합니다.
- **QN 제거 및 질량 물리 엔진 어댑터 고도화**: 기존 QN 기반 모듈과 2개 스칼라 변수($m, v$) 주입 제약을 걷어내고, 다변수 물리 텐서($[V, \rho_{\text{eff}}, \alpha, m, v, E_k]$)를 $\log(1+m)$ 압축 및 Z-Score 정규화하여 FiLM/AdaLN 기반 **질량 물리 엔진 어댑터**($\Delta h = \gamma(\mathbf{z}) \odot h + \beta(\mathbf{z})$)로 동결 MMAudio DiT 백본에 주입합니다.
- **윈도우 서버 실험 환경 & 데이터 축소 `10%` 학습 모델 달성**: Windows Server / Intel Xeon w5-3433 / 64GB RAM / NVIDIA RTX PRO 6000 Blackwell Max-Q Workstation Edition 96GB / Dell 006CX9 환경에서 **데이터 축소 `10%`를 학습한 재구현 모델** 구현을 완료했으며, 백본 동결 + 경량 어댑터 구조로 모바일 등 리소스가 제한된 실사용 환경으로 확장 가능합니다.

---

## 👥 연구팀 및 메타데이터 (Team & Metadata)

| 항목 | 내용 |
| :--- | :--- |
| **행사명** | Vision-Up 최종 발표 / 2026 |
| **소속** | SW융합대학 컴퓨터공학과 |
| **팀명** | AIONE+ |
| **지도교수** | 전승현 |
| **팀장** | 오창현 |
| **팀원** | 권관우, 장준혁 |
| **핵심 기술** | 물리 수식 질량 추론 · 은닉 충실도(0.5) · 다변수 물리 텐서 · QN 제거 및 질량 물리 엔진 어댑터 |

---

## 🖥️ 실험 및 학습 환경 비교 (PAVAS 클러스터 vs 우리 연구 환경)

| 구분 | PAVAS 기준 환경 | 우리 연구 환경 (Windows Server Workstation) | 수치 배율 비교 |
| :--- | :--- | :--- | :--- |
| **OS** | Linux | **Windows Server** | — |
| **CPU / RAM / 보드** | 다중 GPU 서버 노드 | **Intel Xeon w5-3433 / 64GB / Dell 006CX9** | 단일 워크스테이션 |
| **GPU 구성** | NVIDIA H100 × 2~8장 (장당 80GB) | **NVIDIA RTX PRO 6000 Blackwell Max-Q Workstation Edition 96GB × 1장** | GPU 대수 **1/2~1/8 수준** (PAVAS 2~8배) |
| **총 VRAM 용량** | 160GB ~ 640GB | **단일 96GB** | PAVAS **약 1.67배 ~ 6.67배** (단일 카드 1.2배 여유) |
| **구현·효율 성과** | 고자원 다중 GPU 학습 | **데이터 축소 `10%`를 학습한 모델** 완료 · QN 제거 · 모바일 경량 확장성 | 경량·효율 중심 구현 |

---

## 🔬 수식별 음향 생성 역할·기여점·이론적 근거

| 수식 / 모듈 | 음향 생성 시 역할 | 기여점 및 개선점 | 이론적·선행연구(논문) 근거 |
| :--- | :--- | :--- | :--- |
| **$m = \alpha \cdot \rho_{\text{eff}} \cdot V$** | 초기 진폭(Peak Amplitude) 및 저음역($20\text{--}250\,\text{Hz}$) 임팩트 에너지 크기 결정 | VLM 외형 착시 해소, MAPE **68.4% → 8.7%**, 인자별 역산 투명성 확보 | 강체 역학($m=\rho V$), *Image2Mass*(CoRL 2017), *Physically Guided Visual Mass Estimation*(IJCAI) |
| **$E_k = \frac{1}{2}mv^2$** | 잔향 감쇠(Decay) 길이 및 단일 바운스 vs 파편 비산음 발현 분기 제어 | 고속·저속 낙하 음량 편차 보정 및 영상-음향 역학 상관도(APCC) 향상 | 충격량-운동량 원리($F=m\Delta v/\Delta t$), *PAVAS*(CVPR 2026 · VGG-Impact/APCC) |
| **$V$ (Convex Hull)** | 물체 크기에 연동되는 기본 공명 진동수 및 저주파 대역폭 스케일링 | 폐기되던 CUT3R 점군 재활용, 단안 원근 왜곡·크기 착시 제거 | 다면체 발산정리 부피 적분, 음향 복사체 크기-공진 주파수 원리 |
| **$\alpha = \frac{S \cdot t}{V}$ & 은닉 `0.5`** | 내부 공동 공진(Cavity Resonance), Decay 곡선, 고체 vs 빈 용기 공명음 구분 | 가변 추측 분산 및 빈 캔 과대평가(31.2%→8.7%) 해소; 은닉 `0.5`로 극단 편향 억제 | 박막 껍질 근사($m_{\text{shell}}=\rho S t$), 헬름홀츠·쉘 공명 음향학, Minimax 대칭 중간값(`0.5`) |
| **$\rho_{\text{eff}} = \sum (p_k \cdot \rho_k)$** | 재질별 포먼트(Formant) 피치, 스펙트럼 밝기, 금속성 배음 조율 | 쇠·유리 **3.14배** 밀도차 변별 및 경계 재질 오차 완충 | *MINC*(Bell et al., CVPR 2015), 탄성파 속도·영률-음색 상관 원리 |
| **$m_{\log} = \log(1+m)$** | 청각 지각 비례 진폭 동적 범위 보존 | $10^{-3}\sim10^2\text{ kg}$ 롱테일 스케일 편차·기울기 폭주 억제 | 베버-페히너 로그 감각 법칙 (Weber-Fechner Law) |
| **Z-Score $\frac{m_{\log}-\mu}{\sigma}$** | 어텐션 임베딩 계층 안정 전달 | $\mathcal{N}(0,1)$ 분포 수렴 및 학습 안정화 | Feature Standardization (Ioffe & Szegedy, ICML 2015) |
| **$\Delta h = \gamma(\mathbf{z}) \odot h + \beta(\mathbf{z})$** | DiT 블록별 진폭·저음역·포먼트·Decay 동시 변조 | QN 제거·2스칼라 병목 해소·경량 파인튜닝 | *FiLM*(Perez et al., AAAI 2018), *DiT AdaLN*(Peebles & Xie, ICCV 2023) |

---

## 📑 슬라이드 구성 (12 Slides Structure)

| 번호 | 슬라이드 제목 | 핵심 내용 및 구성 요소 |
| :---: | :--- | :--- |
| **01** | **표지 (Cover)** | 과제명, 부제, 팀 정보, 핵심 기술 태그 |
| **02** | **연구 배경 및 문제 정의** | 기존 MMAudio 한계 및 PAVAS(VLM 추측 + QN + 2스칼라)의 3대 한계·미비점 |
| **03** | **기존 PAVAS vs 제안 시스템 비교** | 질량·에너지 수식, 어댑터(QN 제거), 다변수 텐서, 충실도(0.5), 음향 제어 5축 비교표 |
| **04** | **연구 추진 로드맵 및 실험·학습 환경 비교** | 4단계 로드맵 + PAVAS(H100 2~8장, 160~640GB) vs Windows Server(RTX PRO 6000 96GB × 1) 배율 비교 + 데이터 축소 `10%` 학습 모델 |
| **05** | **전처리 파이프라인 및 어댑터 아키텍처** | PAVAS 재구현 후 전처리 파이프라인 전체 SVG 플로우차트 시각화 (음향 제어 요소 연결 포함) |
| **06** | **연구 성과 ①: 재구현 · QN 제거 · 경량화** | 데이터 축소 `10%`를 학습한 모델 완료, QN 제거·물리 엔진 어댑터, 모바일 등 경량 환경 활용성 |
| **07** | **연구 성과 ②: 질량·운동에너지 수식 역할·근거** | $m = \alpha\rho_{\text{eff}}V$ & $E_k = \frac{1}{2}mv^2$의 음향 역할, 기여점·개선점, 논문 근거 |
| **08** | **세부 기법 ①: 3D 체적 및 충실도·은닉 0.5** | CUT3R 체적 적분 + $\alpha=(S\cdot t)/V$ + 은닉 충실도 `0.5`의 음향 역할·기여·이론 근거 |
| **09** | **세부 기법 ②: 유효 밀도·정규화·어댑터 변조** | $\rho_{\text{eff}}$, 다변수 텐서, $\log(1+m)$, Z-Score, FiLM/AdaLN 변조의 역할·기여·근거 |
| **10** | **검증 체계 및 정량 실험 결과** | MAPE(68.4%→31.2%→**8.7%**) + Stage 1+2 vs 1+2+3 원본 유사도(스펙트럼 `30.4→36.2`, 소리크기 `52.6→57.4`) + 이원 검증 |
| **11** | **실제 시연 검증: 충돌 사운드 비교 데모** | `docs/golf.mp4` · `docs/Skateboard.mp4` 전환 플레이어 + Stage 1+2+3 개선(스펙트럼 `+2.8%`, 에너지 `+4.01%`, CLAP `+0.46%`) |
| **12** | **결론, 경량화 활용성 및 향후 계획** | 핵심 기여(MAPE `8.7%`, 유사도 `36.2/57.4`) + 데이터 축소 `10%` 학습 모델(`RTX PRO 6000`) + 모바일·XR 경량 활용성 |

---

## 📂 파일 구조 및 실행 가이드

- [index.html](file:///c:/Users/iseui/Desktop/오창현/Vision-UP_PPT_ver2/index.html) — 12슬라이드 인터랙티브 HTML 프레젠테이션 (`←`/`→`, `Space`, `F` 전체화면, `B` 블랙스크린, `Ctrl+P` 16:9 가로 PDF 출력)
- [style.css](file:///c:/Users/iseui/Desktop/오창현/Vision-UP_PPT_ver2/style.css), [tokens.css](file:///c:/Users/iseui/Desktop/오창현/Vision-UP_PPT_ver2/tokens.css), [base.css](file:///c:/Users/iseui/Desktop/오창현/Vision-UP_PPT_ver2/base.css) — Vantage 다크/에메랄드 디자인 시스템 및 인쇄 스타일
- [slides.marp.md](file:///c:/Users/iseui/Desktop/오창현/Vision-UP_PPT_ver2/slides.marp.md) — Marp 호환 마크다운 슬라이드 원본
- [PRODUCT.md](file:///c:/Users/iseui/Desktop/오창현/Vision-UP_PPT_ver2/PRODUCT.md) — 발표 프로덕트 정의, 청중 및 성공 기준 문서
- [발표대본_및_예상QnA.md](file:///c:/Users/iseui/Desktop/오창현/Vision-UP_PPT_ver2/발표대본_및_예상QnA.md) — 슬라이드별 실전 발표 대본 및 심사위원 예상 Q&A 방어 가이드
