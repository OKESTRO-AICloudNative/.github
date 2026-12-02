<picture>
  <source media="(prefers-color-scheme: dark)" srcset="assets/logo-dark.svg">
  <img src="assets/logo.svg" width="88" alt="AI Cloud Native 로고: 윗면에 AI 반도체 칩이 박힌 컨테이너. AI 반도체를 컨테이너로 다루는 클라우드 네이티브 SW 스택을 뜻함">
</picture>

# AI반도체 특화 클라우드 네이티브 SW 스택 및 모델 허브 기술 개발

**AI Accelerator–Optimized Cloud-Native Software Stack and Model Hub Initiative**

과학기술정보통신부 · 정보통신기획평가원(IITP) 「AI반도체를 활용한 K-클라우드 기술개발」 사업 · RS-2026-25507506 · 2026.04 – 2029.12

---

국산 AI 반도체(NPU, PIM)를 클라우드에서 쓰려면 컨테이너와 쿠버네티스 위에서 GPU처럼 자연스럽게 할당·배포·관측할 수 있어야 합니다.
지금은 고정된 Device Plugin 방식으로는 자원을 세밀하게 나누기 어렵고, NPU 내부 동작은 블랙박스로 남아 있으며, 하드웨어별로 컴파일된 모델을 유통하고 배포하는 표준도 부족합니다.
이 과제는 AI 반도체가 클라우드 네이티브 환경에서 이질감 없이 동작하도록 **컨테이너화, 마이크로서비스 아키텍처(MSA), 모니터링, CI/CD, 모델 허브**로 구성된 클라우드 네이티브 SW 스택을 개발하고,
AI 반도체에 최적화된 학습·추론 모델을 등록·공유·배포하는 **AI 모델 허브**를 구축해 여러 산업 분야에서 활용할 수 있게 합니다. 연구 결과는 이 조직의 저장소로 공개합니다.

<p align="center"><img src="assets/concept.png" width="860" alt="과제 개요: 하드웨어 인프라의 AI 반도체 위에 Pass-through, 컨테이너 런타임과 커널 레벨 모니터링·Self-Healing의 시스템 소프트웨어 계층, MSA 프레임워크와 서비스 이상 탐지·자동 재할당의 클라우드 네이티브 플랫폼, 개발·테스트·배포·모니터링·재학습과 롤백의 CI/CD 및 AI 서비스 파이프라인, Repository와 Registry로 모델 등록·검색·공유를 관리하는 모델 허브가 쌓이고, Serverless API/Gateway를 거쳐 AI 서비스 클라이언트와 개발자·관리자가 이용"></p>

아래 AI 반도체부터 위 모델 허브까지 한 층씩 쌓은 구조입니다. 컨테이너 런타임과 MSA 프레임워크가 AI 반도체를 직접 다루고, CI/CD 파이프라인과 모델 허브가 그 위에서 모델을 배포·공유하며, AIOps가 각 층을 관측해 이상을 찾고 자동으로 복구합니다.

## 전체 구성

<p align="center"><img src="assets/overview.png" width="860" alt="전체 구성도: 위쪽은 Commit·Build·Test·Stage·Deploy로 이어지는 AI 반도체 워크플로 CI/CD와 롤백 컨트롤러, 모델을 Push·Pull 하는 AI-Chips Sharing Model Hub(Repository Management, Versioning, Metadata, Registration, Search). 가운데는 AI반도체 특화 클라우드 네이티브 SW 스택으로 고속 분산 통신 계층, Kubernetes 제어 평면과 AI-Chips 워크로드 파드의 워커 노드, 고성능 관리와 Self-Healing, 컨테이너 런타임, eBPF 메트릭 모니터링과 패턴 발견·이상 탐지·인과 분석의 AIOps Core Engine. 아래는 Allocator·ListAndWatch·PreStartContainer 등을 갖춘 AI-Chips Device Plugin과 Pass-through로 직접 접근하는 NPU 서버들"></p>

| 영역 | 구성 요소 |
|---|---|
| **CI/CD** | Commit·Build·Test·Stage·Deploy 파이프라인, AI 반도체 워크플로 관리·자동화 도구, 하드웨어 피드백을 반영한 배포 검증, 롤백 컨트롤러 |
| **모델 허브** | 모델 저장소 관리(버전·메타데이터·등록·검색), OCI 아티팩트 기반 모델 Push·Pull, 모델 허브 API |
| **클라우드 네이티브 플랫폼** | 고속 분산 통신 계층, Kubernetes 기반 MSA(제어 평면·AI 반도체 워크로드 파드), 고성능 관리와 Self-Healing, 컨테이너 런타임 |
| **AIOps** | 데이터 수집·실시간 처리, 패턴 발견·이상 탐지·인과 분석, eBPF 기반 메트릭 모니터링 |
| **하드웨어 연계** | AI 반도체 Device Plugin과 동적 자원 할당(DRA), Pass-through 직접 접근, NPU 서버 클러스터 |

## 핵심 기술

| 기술 | 내용 |
|---|---|
| 차세대 DRA 기반 리소스 제어 | 고정된 Device Plugin 방식의 한계를 넘어, 장치 속성을 기준으로 AI 반도체 자원을 동적으로 할당·공유 |
| 비침투형 풀스택 옵저버빌리티 | eBPF로 커널 수정 없이 NPU 드라이버·커널 이벤트를 계측해 블랙박스였던 NPU 내부 동작을 관측 |
| HIL(Hardware-in-the-Loop) 배포 안전장치 | 실제 하드웨어에서 얻은 피드백을 CI/CD에 넣어 배포 전 검증과 자동 롤백으로 배포 신뢰성 확보 |
| 제로카피 분산 추론 프레임워크 | 메모리 공유형 통신과 RDMA로 마이크로서비스 간 데이터 이동 오버헤드를 줄이는 통신 최적화 |
| OCI 기반 모델 생태계 표준화 | 모델 가중치·실행 파일·설정을 OCI 아티팩트로 패키징해 하드웨어에 독립적으로 유통하고 빠르게 배포 |

## 컨소시엄

| 기관 | 역할 |
|---|---|
| **오케스트로** (주관) | 과제 총괄, AI반도체 특화 클라우드 네이티브 전체 아키텍처 설계, NPU 가상화(SR-IOV) 통합과 HIL 기반 지능형 CI/CD 플랫폼 |
| **한국전자기술연구원** (KETI) | AI 반도체 자원 중심 MLOps 지원 MSA 프레임워크와 게이트웨이, 서비스 복원력을 위한 지능형 인프라 제어·자원 관리 |
| **이노뎁** | 도메인 특화 LLM 실증 시나리오와 응용 서비스 데이터셋, NPU 최적화 모델 기반 서비스 실증 평가 |
| **세명소프트** | OCI 아티팩트 표준 기반 AI 모델 패키징·관리 저장소, 대용량 모델 고속 배포를 위한 P2P·스트리밍 전송 |
| **아이컴테크놀러지** | AI 워크로드 분산 추적과 병목 분석 엔진, 실시간 장애 감지와 AIOps 기반 자가 치유 |
| **넷록스** | eBPF 기반 비침투형 NPU 커널·드라이버 관측 프로브, 저부하 모니터링 에이전트와 수집 인터페이스 |
| **한국과학기술원** (KAIST) | 제어·데이터 평면을 나눈 저지연 RPC 엔진, RDMA 기반 원격 가속기 접근과 분산 처리 가속 |
| **한양대학교** | WebAssembly 기반 가속기 지원 컨테이너리스 런타임, Cold Start 예측 기반 적응형 런타임 선택 |
| **한국클라우드컴퓨팅연구조합** | 공개SW R&D 전략과 글로벌 오픈소스 재단(CNCF 등) 기여, K-클라우드 생태계 기술 교육과 성과 확산 |

## 단계별 추진 내용

| 단계 | 기간 | 목표와 주요 내용 |
|---|---|---|
| 1단계 | 2026.04 – 2027.12 | **AI 반도체가 클라우드 네이티브 환경에서 이질감 없이 동작하는 기반 기술 확보와 단일 클러스터 프로토타입 실증** — 동적 자원 할당과 SW 기반 자원 공유, NPU Operator 기반 통합 운영·자동 복구, MSA 프레임워크 컴포넌트 자원 관리, RDMA 기반 원격 통합 프레임워크, WebAssembly 런타임 연계와 적응적 런타임 선택, eBPF 기반 AI 반도체 워크로드 커널 추적, AI 기반 이상 탐지, Tekton·ArgoCD 기반 파이프라인과 GitOps 배포, 모델 최적화·컴파일러 자동 실행 워커, OCI 아티팩트 기반 모델 패키징, LLM 기반 NPU 벤치마크 환경 |
| 2단계 | 2028.01 – 2029.12 | **100노드급 환경에서 가동률 99.9%와 글로벌 표준 호환성 100%를 달성하는 통합 플랫폼 완성** — 대규모 클러스터 통합 스케줄링, AIOps 기반 무중단 자가 복구, SLO 보장 QoS 제어, MSA 프레임워크의 WebAssembly 전주기 지원, 이기종 가속기 적응적 런타임 선택 실증, 멀티 클러스터 실증, 분산 추적 시각화, MSA 서비스 단위 CD 고도화, 자동 모델 변환과 호환성 관리, LLM 실증 평가와 가이드라인 |

## 성능 목표

| 지표 | 목표 | 기준 |
|---|---|---|
| AI반도체 지원 컨테이너 호환성 | 100% 이상 | OCI CRI 규격 대비 |
| AI반도체 지원 컨테이너 성능 | 100% 이상 | 베어메탈 대비 |
| AI 워크로드 예측 정확도 | 99% 이상 | 실제 워크로드 대비 |
| 공유 모델 수 | 1,000개 이상 | 모델 허브 누적 |
| SLO 유지 영향률 | 0.01% 이하 | 장애·복구 중 SLO 변화 |
| 마이크로서비스 통신 지연시간 단축률 | 90% 이상 | gRPC 대비 |
| 샌드박스 감지 가능 시간 감소율 | 91% 이상 | 컨테이너 런타임 단독 대비 |
| 분산 환경 기반 실시간 장애 감지 평균 시간 | 1초 이하 | 이상 발생부터 복구 트리거까지 |
| 모니터링 CPU 오버헤드 | 2% 이하 | 모니터링 에이전트 CPU 사용 비율 |
| AI반도체 지원 모델 기반 LLM 실증 수 | 누적 5건 이상 | |
| K-클라우드 연계 사업 성과물 활용 지원 수 | 누적 5건 이상 | |

## 저장소

연차별 개발 결과물은 매년 이 조직의 저장소로 공개하며, 공개되는 대로 여기에 목록을 정리합니다.

결과물은 **LGPL-3.0**을 바탕으로 공개하고, 네트워크 서비스로 활용하는 경우의 조건은 **AGPL-3.0**으로 보완하는 이중 라이선스 정책을 따릅니다. 유료 서비스로 활용하려면 별도로 협의해 주세요.

## 관련 조직

- [OKESTRO-AICloudRecovery](https://github.com/OKESTRO-AICloudRecovery) — 클라우드 장애극복을 위한 AI 어시스턴트 기반 운영·관리 자동화 기술개발
- [OKESTRO-AIResourcePooling](https://github.com/OKESTRO-AIResourcePooling) — AI반도체 컴퓨팅 자원분해 및 자원풀링 기술 개발

## 사사

이 연구는 2026년도 정부(과학기술정보통신부)의 재원으로 정보통신기획평가원의 지원을 받아 수행되었습니다.
(RS-2026-25507506, AI반도체 특화 클라우드 네이티브 SW 스택 및 모델 허브 기술 개발)

---

**English.** This organization hosts the open-source results of a Korean national R&D project (IITP, 2026.04–2029.12) led by OKESTRO with KETI, Innodep, Semyung Soft, i-Comm Technology, NetLOX, KAIST, Hanyang University and the Korea Cloud Computing Research Association. The project builds a cloud-native software stack for domestic AI accelerators (NPU, PIM): attribute-based dynamic resource allocation (DRA), eBPF-based non-intrusive observability, hardware-in-the-loop CI/CD, zero-copy communication for distributed inference, and an OCI artifact–based model hub for sharing and deploying accelerator-optimized models. Results are released under LGPL-3.0, complemented by AGPL-3.0 terms for network use.
