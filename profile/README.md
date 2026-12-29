![불량제로 ZeroDefect. 공장의 폐쇄망 안에서 제품 표면의 결함을 찾는 AI 검사 플랫폼](banner.png)

생산라인에서 들어오는 전기 정류자 표면 사진을 AI가 먼저 모두 검사하고, 사람은 AI가 확정하지 못한 사진만 판정합니다. 검사, 재학습, 운영 관제를 웹 하나에서 처리합니다.

NHN Cloud AI 팩토리 MLOps 과정에서 5명이 함께 만들었습니다.

![OPS 통합 관제 화면](ops.png)

생산라인과 모델, 서버 상태를 한 화면에서 보는 **OPS 통합 관제**입니다. 화면의 숫자는 예시 데이터입니다.

## 저장소

| 저장소 | 내용 |
|---|---|
| [zerodefect](https://github.com/team-zerodefect/zerodefect) | 검사 서비스, 모델 학습 코드, 쿠버네티스 배포 설정. `main`이 2차, [`phase1`](https://github.com/team-zerodefect/zerodefect/tree/phase1)이 1차 프로젝트 |
| platform (비공개) | 쿠버네티스 클러스터를 설치하는 Ansible 코드, 저장소 서버 설정 |

처음 보신다면 [zerodefect의 README](https://github.com/team-zerodefect/zerodefect#readme)부터 읽어 주세요. 구성, 기술을 고른 이유, 장애 시험 결과를 정리했습니다.

## 인프라 구조

![불량제로 인프라 구조도](infra.png)

## 주요 기술

| 영역 | 기술 |
|---|---|
| 클러스터 | Kubernetes, Cilium, Ansible |
| 배포 | Tekton, Argo CD, Kustomize |
| 검사와 모델 | FastAPI, PyTorch, MLflow, RabbitMQ |
| 데이터 | PostgreSQL(CloudNativePG), SeaweedFS |
| 운영 | Prometheus, Grafana, Loki, llama.cpp(Qwen2.5-14B) |

## 팀

| 이름 | 담당 | GitHub |
|---|---|---|
| 조성준 (팀장) | 네트워크 정책과 웹 보안, 알림 관리, 배포 전 검사 | [1230seongjun](https://github.com/1230seongjun) |
| 우성윤 | 클러스터와 서버 구성, 서버 장애 복구 자동화 | [seongyunu6](https://github.com/seongyunu6) |
| 장준환 | 생산라인과 인프라 모니터링, 통합 관제 | [junhwan12](https://github.com/junhwan12) |
| 지연궁 | 비동기 검사, 모델 서버, 재학습 | [wonair1](https://github.com/wonair1) |
| 김찬희 | CI/CD와 배포 설정, DB 구성, 분석 LLM | [cksgml0614](https://github.com/cksgml0614) |
