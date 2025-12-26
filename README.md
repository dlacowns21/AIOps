# AI-Powered AIOps

### Kubernetes 기반 지능형 인프라 운영 자동화 시스템

> **AI(AIOps)를 활용해 인프라 상태를 스스로 판단하고,  
> Kubernetes 리소스를 자동 제어하는 운영 자동화 시스템 구현 프로젝트**

본 프로젝트는 단순 모니터링이나 임계치 기반 오토스케일링을 넘어,  
**AI 모델이 메트릭 패턴을 학습 → 이상 여부를 판단 → 실제 인프라 조치까지 수행하는  
AIOps(Artificial Intelligence for IT Operations) 구조를 실증적으로 구현**하는 것을 목표로 합니다.

<br/>

## 프로젝트 개요

- **주제**: AI 기반 인프라 운영 자동화 (AIOps)
-  **핵심 개념**: Observe → Decide → Act
- **주요 기술**
  - Kubernetes
  - Prometheus
  - Spring Boot Actuator
  - Python (Isolation Forest)
  - Kubernetes API 기반 자동 스케일링
> 본 시스템은 Prometheus 메트릭을 기반으로 AI가 이상 여부를 판단하고,<br>
> Kubernetes Deployment를 직접 제어하여 Pod Scale In/Out을 자동 수행합니다.

<br/>

## 프로젝트 목표

- Kubernetes 환경에서 **실제 동작하는 AIOps 구조 구현**
- CPU 메트릭 기반 **AI 이상 탐지 모델 적용**
- AI 판단 결과를 **Kubernetes Control Plane과 직접 연동**
- 운영자 개입 없는 **Scale Out / Scale In 자동화 시연**

<br/>

## 전체 시스템 아키텍처

![AIOps Kubernetes Architecture](./images/system-architecture.png)

### 아키텍처 설명

1. **Client**
   - `load-test.sh` 스크립트를 통해 Spring Boot 애플리케이션에 부하 발생

2. **Spring Boot Pod (Worker Node)**
   - `/api/hello`, `/api/heavy` 엔드포인트 제공
   - `/actuator/prometheus`를 통해 CPU 메트릭 노출

3. **Prometheus Pod**
   - Spring Boot Pod의 메트릭을 주기적으로 Scrape
   - 시계열 데이터 저장
   - PromQL을 통해 외부 질의 제공

4. **AI Detector Pod**
   - Prometheus API를 통해 CPU/Memory 메트릭 조회
   - Isolation Forest 기반 이상 탐지 수행
   - 이상 상태 판단 시 Kubernetes API 호출

5. **Kubernetes Control Plane**
   - kube-apiserver: 스케일 명령 수신
   - kube-controller-manager: Pod 생성 / 종료 관리

<br/>

## AIOps 동작 흐름 (Observe → Decide → Act)

### 1. Observe – 관찰

- Spring Boot 애플리케이션이 CPU 사용률을 메트릭으로 노출
- Prometheus가 5초 주기로 메트릭 수집
- 실시간 시계열 데이터 축적

### 2. Decide – 판단 (AI 이상 탐지)

- AI Detector Pod가 PromQL로 최근 CPU 메트릭 조회
- Isolation Forest 모델을 통해 정상/이상 여부 판단
- 단발성 스파이크 방지를 위해 **연속 감지 횟수 기준 적용**

### 3. Act – 조치 (자동 운영)

- 이상 상태가 연속으로 감지되면:
  - 고부하 → Pod Scale Out
  - 저부하 → Pod Scale In
- Kubernetes API에 Deployment Patch 요청
- Control Plane이 원하는 상태(desired state)를 맞추도록 동작

<br/>

## AI 모델 설계 – Isolation Forest

![Isolation Forest Workflow](./images/isolation-forest-flow.png)

### 모델 선택 이유

- 사전 라벨링 없이 이상 탐지 가능
- 정상 패턴을 기준으로 **이상치를 빠르게 고립**
- 인프라 메트릭(시계열 수치)에 적합

### 학습 단계

- 정상 CPU 사용률 범위: **0.1 ~ 0.3**
- 정상 샘플 50개 수집
- 여러 개의 랜덤 트리(Random Tree)를 생성하여 분할 기준 학습

### 예측 단계

- 새로운 CPU 값 입력
- 각 트리에서 해당 값이 **얼마나 빠르게 분리되는지 계산**
- 평균 경로 길이 기반으로 이상 점수 산출

### 이상 점수 판단 기준

- `decision_function()` 결과
  - **Score < 0 → 이상**
  - **Score > 0 → 정상**
- 값이 작을수록 강한 이상 패턴

<br/>

## ⚙️ 실제 운영 제어 로직

```text
1. CPU > 0.3 ?
   └─ Yes → high_cpu_count 증가
2. CPU < 0.15 ?
   └─ Yes → low_cpu_count 증가

- 동일 상태 3회 연속 감지 시
  → Scale Out / Scale In 수행
- 1~2회 감지 시
  → 대기 후 재확인 (오탐 방지)
```

<br/>

## 📊 시연 시나리오
> 아래 시나리오는 실제 데모 환경에서 수행한 자동 스케일링 흐름입니다.
### 1. 초기 상태
- CPU 사용률: **5 ~ 10%**
- Pod 개수: **1개 유지**

### 2. 부하 발생
- `/api/heavy` 엔드포인트 반복 호출
- CPU 사용률 **60% 이상 상승**

### 3. AI 이상 감지
- Isolation Forest 기반 이상 패턴 감지
- 연속 이상 감지 충족
- Pod 수 자동 증가 (**Scale Out**)

### 4. 부하 종료
- 부하 테스트 중단
- CPU 사용률 정상 범위 복귀

### 5. 자동 복구
- 저부하 상태 연속 감지
- Pod 수 자동 감소 (**Scale In**)

<br/>

## 보안 및 운영 설계

- **RBAC 최소 권한 원칙 적용**
  - Deployment: `get`, `patch`
  - Pod: `get`, `list`, `delete`
- AI Detector Pod는 **특정 네임스페이스 내 리소스만 제어**
- ServiceAccount 기반 **Kubernetes API 인증** 사용

<br/>

## 프로젝트 구조

```bash
AIOps/
├── spring-app/
├── anomaly-detector/
├── k8s-manifests/
│   ├── spring-app.yaml
│   ├── prometheus.yaml
│   ├── anomaly-detector.yaml
│   └── rbac.yaml
├── load-test.sh
└── images/
    ├── system-architecture.png
    └── isolation-forest-flow.jpeg
```

<br/>

## 프로젝트 인사이트

- HPA는 **임계값 기반 반응형 제어**
- AIOps는 **패턴 학습 기반 선제적 판단**
- Kubernetes는 **선언적(desired state) 운영 모델**
- AI는 운영자를 대체하는 존재가 아니라 **운영자의 판단을 자동화하는 도구**