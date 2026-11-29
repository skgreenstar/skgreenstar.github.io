# ML Platform Engineering

모델을 학습시키는 단계부터 운영 환경에서 변경을 검증하는 과정까지. **어떤 문제가 생기고, 무엇을 확인해야 하는지**를 순서대로 정리합니다.

## 1주차 · ML 시스템의 기반

**[1주차 학습 정리 · ML Lifecycle에서 Kubernetes CI/CD까지](/ml-platform/study-week-01)**  
CH1~3 핵심 개념을 연결하고 GitLab CI/CD 배포 예제를 추가로 살펴봅니다.

### [01. 모델을 만들고 나서 시작되는 일들](/ml-platform/week-01)
ML Lifecycle, 재현성, 시계열 검증과 학습·서빙 일치성.

### [02. 모델 학습에 CI/CD만 적용하면 충분할까?](/ml-platform/week-02)
MLOps, CI/CD/CT, 데이터 계약과 릴리스 게이트.

### [03. ML 플랫폼을 설계할 때 먼저 정할 것들](/ml-platform/week-03)
플랫폼 책임 경계, 컨테이너와 Kubernetes, 학습 아티팩트 서빙.

## 2주차 · 실험 추적에서 모델 운영까지

**[2주차 학습 정리 · MLflow·Feast·KFP와 결과 검증](/ml-platform/study-week-02)**  
CH4~5를 환경 → 모델 → 피처 → 파이프라인 → 결과 검증 순서로 연결합니다.

### [04. 실행 환경 · Kubernetes에서 도구를 연결하기](/ml-platform/week02-environment)
PC·Pod·Service의 실행 위치, 메타데이터·아티팩트·저장 경로.

### [05. MLflow · 학습에서 모델 등록과 재로딩까지](/ml-platform/mlflow-model-lifecycle)
실험 추적·EDA·후보 비교·고정 버전 등록과 실제 kind 실행 기록.

### [06. Feast · 같은 정의로 과거와 최신 피처 조회하기](/ml-platform/model-pipeline)
피처 계약, Point-in-time join, apply와 materialize의 차이.

### [07. KFP · 피처 조회부터 배치 추론까지 연결하기](/ml-platform/kfp-batch-inference)
컴포넌트·DAG·파라미터·Dataset과 단계별 검증.

### [08. 결과 검증 · 성공한 실행을 재현 가능한 결과로 만들기](/ml-platform/week02-verification)
결과 스키마·입력 해시·모델 버전·예측 비교와 추적성.

## 심화 · 운영과 평가

선택한 모델과 파이프라인을 서비스로 이어가려면 준비 상태·자원 제약·서빙 방식·평가 기준을 함께 살펴봐야 합니다. 아래 글은 이 운영 과정을 주제별로 확장합니다.

### [컨테이너가 실행 중이면 서비스도 정상일까?](/ml-platform/week-04)
Probe·배포 전략·롤백의 개념과 실제 관찰.

### [리소스 설정은 성능과 안정성을 어떻게 바꿀까?](/ml-platform/week-05)
Requests/Limits·CPU throttling·메모리 OOM·QoS.

### [KServe와 vLLM으로 모델을 어떻게 운영할까?](/ml-platform/week-06)
모델 서빙과 GPU·토큰 생성의 개념 확장.

### [MAPE는 낮은데 R²는 왜 낮을까?](/ml-platform/industrial-evaluation)
산업 AI 회귀 지표, 기준 모델, 시계열·운전 구간별 평가.

### [RAG와 Agent의 품질은 어떻게 평가할까?](/ml-platform/evaluation-and-operations)
Retrieval·Generation·Agent 평가, LLM-as-a-Judge, 배포 승인 기준.


## 3주차 · AI 추론 서비스 확장과 트래픽 진단

**[3주차 학습 정리 · CH6~7](/ml-platform/study-week-03)**  
모델을 제공하는 것에서 한 걸음 더 나아가, CPU·대기 병목과 Ready 엔드포인트를 분리하여 확장과 트래픽 경로를 분석합니다.

### [09. 추론이 느려질 때 Pod부터 늘려야 할까?](/ml-platform/week03-autoscaling)
HPA·CPU requests·부하 특성·콜드 스타트의 관계와 재현 실험.

### [10. 요청은 어느 Pod까지 도달하는가?](/ml-platform/week03-traffic)
Service·DNS·EndpointSlice·Ingress/Gateway API와 Readiness 장애 분석.

### [11. BentoML 모델 서빙](/ml-platform/week03-bentoml-serving)
추론 API 정의, 모델 패키징, MLflow 모델 아티팩트와 Kubernetes 연결 설계.

### [12. 데이터와 모델 드리프트](/ml-platform/week03-model-serving-drift)
Data Drift·Prediction Drift·Concept Drift·Model Drift를 구분하고 Evidently 기반 모니터링을 설계한다.

## 4주차 · Node 배치와 상태 저장

**[4주차 학습 정리 · CH8~9](/ml-platform/study-week-04)**  
Node 선정과 Pod 배치부터 데이터 수명·상태 저장·복구까지 연결합니다.

### [13 · Scheduler·Node 선택](/ml-platform/week04-scheduler)
Node 조건, Filter/Score, required/preferred, Taint와 자원 단편화.

### [14 · Pod 배치·Topology](/ml-platform/week04-pod-placement)
Pod Affinity/Anti-Affinity, zone 분산, maxSkew와 업데이트 정책.

### [15 · Pending 진단](/ml-platform/week04-pending-diagnosis)
PodScheduled, FailedScheduling, VolumeBinding, Kubelet·CSI 장애.

### [16 · PV·PVC·StorageClass](/ml-platform/week04-persistent-storage)
접근 모드, Binding, ReclaimPolicy와 데이터 수명.

### [17 · StatefulSet](/ml-platform/week04-stateful-workloads)
Pod identity, Headless Service, volumeClaimTemplates와 데이터 보존.

### [18 · 디스크 복구·임시 볼륨](/ml-platform/week04-volume-recovery)
Retain·Delete, PV 재연결, emptyDir와 Generic Ephemeral Volume.

## 5주차 · CH10~11 백그라운드 작업과 GitOps

**[5주차 학습 정리 · Job에서 GitOps까지](/ml-platform/study-week-05)**  
작업의 성공, 모델 품질 검증, 운영 배포 승인 사이의 책임을 구분합니다.

### [19 · Job과 CronJob의 실행 보장](/ml-platform/week05-job-cronjob)
일회성·정기 작업의 완료 조건, 재시도, 중복 실행과 품질 게이트.

### [20 · Queue와 Worker의 멱등성](/ml-platform/week05-queue-worker)
Redis Queue, Worker 장애, 재전달, 상태 추적과 멱등 키.

### [21 · GitOps와 모델 승격](/ml-platform/week05-gitops)
Git의 선언 상태, MLflow Registry, 고정 모델 버전과 배포 승인.

### [22 · 구성과 Secret의 운영 경계](/ml-platform/week05-config-secrets)
Namespace·ConfigMap·Secret, RBAC, 환경 분리와 배포 실수 예방.

### [23 · 실습: Job 재시도와 멱등성](/ml-platform/week05-idempotency-lab)
DB 저장 직후 장애·재시도를 실제 프로세스로 재현하고, 중복 저장 2건과 멱등 처리 1건을 비교.

### [24 · 실습: Worker 장애와 작업 복구](/ml-platform/week05-queue-recovery-lab)
작업 제거 시 유실과 Lease·ACK 기반 재처리를 로컬 프로세스로 비교.

## 6주차 · CH12~13 RAG와 프롬프트 운영

**[6주차 학습 정리 · RAG 챗봇에서 프롬프트 운영까지](/ml-platform/study-week-06)**  
검색·생성·트레이싱을 연결하고, vLLM 서빙 설계와 프롬프트 승격·롤백을 실습합니다.

### [25 · RAG 검색·색인](/ml-platform/week06-rag-retrieval)
문서 리비전과 후보 색인, 키워드·벡터·관계 검색의 역할.

### [26 · 응답 경로·트레이싱](/ml-platform/week06-rag-tracing)
검색 후보, 모델 입력, 답변 인용을 한 요청에서 대조.

### [27 · vLLM·EKS 서빙](/ml-platform/week06-vllm-serving)
TTFT, 토큰 생성 시간, GPU 대기열을 이용한 병목 진단.

### [28 · 프롬프트 평가·승격](/ml-platform/week06-prompt-release)
CH13 프롬프트 버전, 회귀 평가, 복제본별 운영 반영 확인.

### [29 · 실습 · 검색 성공과 컨텍스트 실패](/ml-platform/week06-context-lab)
순위는 그대로 두고 입력 예산만 바꿔 근거 누락을 재현.

### [30 · 실습 · 인용 검사와 롤백](/ml-platform/week06-prompt-lab)
고정 응답 생성 대역으로 인용 실패, 답변 보류, 승격·롤백을 재현.

### [31 · RAG 권한과 가드레일](/ml-platform/week06-rag-guardrails)
검색 권한, 입력·출력 검증, 테넌트 격리와 인용 검사 실습.

### [32 · 어텐션과 트랜스포머 구조](/ml-platform/week06-transformer-attention)
Q·K·V, causal mask와 디코더 블록부터 Prefill·Decode와 KV cache까지.
