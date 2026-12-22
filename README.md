# Kubernetes 보안 하드닝

> 개인 프로젝트 | 진행 예정

쿠버네티스 클러스터를 직접 구축하고, 보안 점검 → 하드닝 → 이미지 스캔 → 런타임 탐지까지 단계별로 보안을 적용하는 프로젝트입니다.

## 단계

| 단계 | 내용 | 상태 |
|---|---|---|
| 1 | 클러스터 직접 구축 | 예정 |
| 2 | kube-bench로 보안 설정 점검 | 예정 |
| 3 | RBAC · NetworkPolicy · Pod Security 적용 | 예정 |
| 4 | Trivy로 컨테이너 이미지 취약점 스캔 | 예정 |
| 5 | Falco로 런타임 이상 행위 탐지 | 예정 |

## 기술

Kubernetes · Docker · kube-bench · Trivy · Falco
