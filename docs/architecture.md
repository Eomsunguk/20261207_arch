# Amazon EKS 참조 아키텍처

## 사용자 요청 경로

```mermaid
flowchart LR
    user["사용자"]
    dns["Route 53"]
    cdn["CloudFront"]
    bucket["S3 버킷"]

    subgraph vpc["VPC"]
        subgraph publicSubnets["퍼블릭 서브넷 (AZ A·B)"]
            alb["인터넷 공개 ALB"]
        end
        subgraph privateA["프라이빗 서브넷 (AZ A)"]
            subgraph nodeA["EKS 워커 노드 A (EC2)"]
                webA["웹 Pod A"]
            end
            primary["RDS 주 DB"]
        end
        subgraph privateB["프라이빗 서브넷 (AZ B)"]
            subgraph nodeB["EKS 워커 노드 B (EC2)"]
                webB["웹 Pod B"]
            end
            standby["RDS 대기 DB"]
        end
    end

    user -->|DNS 조회| dns
    user -->|정적 파일 요청| cdn
    cdn -->|캐시 미스 시 정적 파일 조회| bucket
    user -->|HTTPS 요청| alb
    alb -->|HTTPS 요청 전달| webA
    alb -->|HTTPS 요청 전달| webB
    webA -->|읽기·쓰기| primary
    webB -->|읽기·쓰기| primary
    primary -. 동기 복제 .-> standby
```

## Kubernetes 리소스 구성

```mermaid
flowchart LR
    ing["Ingress"] -->|백엔드 지정| svc["web Service (ClusterIP)"]
    ing -->|라우팅 규칙 제공| ctrl["AWS Load Balancer Controller"]
    ctrl -->|리스너 규칙과 대상 그룹 구성| alb["ALB"]
    svc -->|라벨로 선택| pods["웹 Pod A·B"]
    deploy["웹 Deployment"] -->|ReplicaSet을 통해 복제본 2개 유지| pods
```

웹 Pod는 가용 영역 기준으로 분산해 두 프라이빗 서브넷에 하나씩 배치합니다. ALB는 IP 대상 모드로 구성합니다. 컨트롤러가 Service에 연결된 Pod IP를 대상 그룹에 등록하면 ALB가 준비된 Pod로 HTTPS 요청을 직접 전달합니다.
