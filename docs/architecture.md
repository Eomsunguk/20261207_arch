```mermaid
flowchart LR
    user["사용자"]
    dns["Route 53"]
    cdn["CloudFront"]
    bucket["S3 버킷"]

    subgraph vpc["VPC"]
        subgraph publicSubnets["퍼블릭 서브넷 (AZ A·B)"]
            alb["ALB"]
        end
        subgraph privateA["프라이빗 서브넷 (AZ A)"]
            webA["EC2 웹 서버 A"]
            primary["RDS 주 DB"]
        end
        subgraph privateB["프라이빗 서브넷 (AZ B)"]
            webB["EC2 웹 서버 B"]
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
