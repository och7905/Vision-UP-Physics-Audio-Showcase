# Product <!-- impeccable:product-schema 1 -->

## Platform
`web` (HTML / Marp 기반 인터랙티브 12슬라이드 브라우저 프레젠테이션)

## Target Audience
- **심사위원 및 평가위원**: 기존 PAVAS(VLM 텍스트 추측 + QN + 2스칼라) 대비 근거 기반 물리 수식·다변수 물리 텐서·질량 물리 엔진 어댑터 구조의 학술적 타당성, 정량 수치+시연 이원 검증, 단일 워크스테이션 기반 자원 효율성 평가
- **지도교수 및 연구 멘토**: 수식별 음향 생성 역할·기여·선행연구 근거(*Image2Mass*, *MINC*, *FiLM*, *DiT*, *PAVAS*), 은닉 충실도 `0.5` 설정 논리, Windows Server(`RTX PRO 6000 96GB`) 기반 `데이터 축소 10% 학습 모델` 검증 결과 확인
- **동료 연구자 및 청중**: 전처리 파이프라인 시각화(SVG 플로우차트)와 충돌 사운드 비교 시연을 통한 직관적 이해

## Product Purpose & Value Proposition
- **목적**: Vision-UP 프로젝트 최종 발표 — 근거 기반 물리 사운드 생성 시스템의 구조·수식·실험 결과·시연 입증
- **핵심 메시지**:
  - 확률적 VLM 추측·QN·2스칼라 구조를 폐지하고 **물리 수식($m=\alpha\rho_{\text{eff}}V$, $E_k=\frac{1}{2}mv^2$)·다변수 물리 텐서·질량 물리 엔진 어댑터**로 고도화
  - H100 2~8장(160~640GB) 클러스터 대비 **단일 RTX PRO 6000 Blackwell 96GB(Windows Server)** 환경에서 **데이터 축소 10%를 학습한 모델** 완료 및 **모바일 등 경량 실사용 환경 확장성** 입증
- **주요 성공 기준 (Success Criteria)**:
  1. **논리 일관성**: [문제 정의(VLM·QN·2스칼라 한계) → 패러다임 비교 → 로드맵 및 H100 대비 서버 환경 비교 → 전처리 시각화 → 데이터 축소 10% 학습 모델·QN 제거·경량화 → 수식별 음향 역할·근거 → 정량(MAPE 8.7% · 원본 유사도 30.4→36.2, 52.6→57.4 · Bass Energy/APCC/FAD) + 3단 시연 이원 검증 → 모바일 확장 결론]
  2. **용어 및 표현 통일**: `'한계/미비점'`, `'근거 기반 예측/정량 산출'`, `'재구현 모델'` 표현 일관 적용 (단정적·모호한 기존 표현 전면 순화)
  3. **디자인 통일성**: Vantage 다크 테마 + 네온 그린(`--color-accent`) 핵심 수치/수식 강조 + 얇은 테두리 카드 + 푸터 바 12슬라이드 일관 적용

## Operating Context & Constraints
- 브라우저에서 즉시 실행 가능한 HTML([index.html](file:///c:/Users/iseui/Desktop/오창현/Vision-UP_PPT_ver2/index.html)) 및 Marp([slides.marp.md](file:///c:/Users/iseui/Desktop/오창현/Vision-UP_PPT_ver2/slides.marp.md)) 기반 16:9 가로 프레젠테이션 및 PDF 인쇄 최적화
- Slide 11 드래그앤드롭/파일 선택 로컬 비디오 시연 플레이어 내장
