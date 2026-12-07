# 쇼핑몰 주문 웹 서비스 설계 초안

**서울 리전(ap-northeast-2)**에서 상품 조회, 주문 생성, 주문 내역 조회를 제공한다. 사용자 수는 성장 단계의 기준이다. 서버 크기는 피크 동시 요청 수, 초당 주문 수, 주문 API의 p95 응답 시간과 DB 연결 수를 측정해 정한다.

## 1단계 · 사용자 1명

**병목과 장애 범위** — 한 EC2에서 웹 앱과 MySQL이 CPU·메모리·디스크를 공유한다. 상품 조회가 디스크를 오래 점유하면 주문 저장도 늦어진다. EC2 한 대가 단일 장애점이므로 재부팅이나 AZ A 장애 시 조회와 주문이 함께 중단된다.

**AWS 구성** — AZ A의 퍼블릭 서브넷에 EC2 한 대를 두고 HTTPS로 요청을 받는다. MySQL은 같은 서버의 로컬 인터페이스에서만 접속을 허용한다. 주문 데이터는 EBS에 저장하고 DB 백업은 서버 밖에 보관한다.

**개선되는 기둥과 부담** — 비용 최적화 측면에서 상시 실행하는 서버를 한 대로 줄인다. EC2·EBS·백업 저장 비용이 들며, 운영자가 OS와 MySQL 패치, 백업 복원과 장애 복구를 직접 맡는다.

```mermaid
flowchart LR
    user["사용자"]
    subgraph vpc["VPC · 서울 리전"]
        subgraph azA["가용 영역 A"]
            subgraph pub["퍼블릭 서브넷 A"]
                subgraph host["EC2 한 대"]
                    web["주문 웹 앱"]
                    db["MySQL"]
                end
            end
            disk["EBS 데이터 볼륨"]
        end
    end
    user -->|HTTPS 상품 조회·주문| web
    web -->|로컬 연결로 읽기·쓰기| db
    db -->|주문 데이터 저장| disk
```

**draw.io 고도화** — 서울 리전 > VPC > AZ A > 퍼블릭 서브넷 안에 EC2와 그 내부의 웹 앱·MySQL을 표시하고, 같은 AZ의 EBS 볼륨을 연결한다.

## 2단계 · 사용자 1,000명

**병목과 장애 범위** — 웹 서버를 분산해도 주문 쓰기는 주 DB로 모인다. 인기 상품에 주문이 집중되면 재고 행의 잠금 대기와 DB 연결 풀 고갈을 확인한다. EC2 또는 AZ 하나가 중단되면 남은 서버가 피크 부하를 감당해야 한다. 주 DB 장애 시 RDS가 대기 DB를 승격하며 앱이 재연결하는 동안 주문이 일시 중단될 수 있다. 서울 리전 전체 장애는 이 설계의 복구 범위를 벗어난다.

**AWS 구성** — 두 AZ의 퍼블릭 서브넷을 사용하는 ALB 하나가 상태 검사를 통과한 EC2로 요청을 분산한다. 프라이빗 앱 서브넷에 웹 서버를 한 대씩 두고 세션과 장바구니는 서버 로컬에 의존하지 않도록 한다. 두 서버 모두 같은 RDS 엔드포인트로 상품과 주문을 읽고 쓴다. RDS for MySQL은 다중 AZ DB 인스턴스 배포를 선택한다. 주 DB가 다른 AZ의 대기 DB로 동기 복제하며, 대기 DB는 장애 조치용으로만 사용한다. 주문 재시도에는 요청 키와 DB 유일 제약을 적용해 중복 주문을 방지한다.

**개선되는 기둥과 부담** — 신뢰성은 AZ 분산과 DB 자동 장애 조치로, 성능 효율성은 웹 요청 분산으로 개선된다. 보안 측면에서는 외부에 ALB만 공개하고 웹과 DB는 프라이빗 서브넷에 둔다. ALB 사용 시간·처리 용량, 두 번째 EC2, RDS 주·대기 인스턴스 및 스토리지 비용이 추가된다. 운영팀은 두 서버의 패치·순차 배포, ALB 상태 검사, DB 장애 조치 후 재연결을 검증해야 한다. 동기 복제에 따른 쓰기 지연은 주문 생성 응답 시간으로 측정한다.

```mermaid
flowchart LR
    user["사용자"]
    subgraph vpc["VPC · 서울 리전"]
        subgraph azA["가용 영역 A"]
            subgraph pubA["퍼블릭 서브넷 A"]
                lbA["ALB 노드 A"]
            end
            subgraph appA["프라이빗 앱 서브넷 A"]
                webA["EC2 웹 서버 A"]
            end
            subgraph dataA["프라이빗 DB 서브넷 A"]
                primary["RDS 주 DB"]
            end
        end
        subgraph azB["가용 영역 B"]
            subgraph pubB["퍼블릭 서브넷 B"]
                lbB["ALB 노드 B"]
            end
            subgraph appB["프라이빗 앱 서브넷 B"]
                webB["EC2 웹 서버 B"]
            end
            subgraph dataB["프라이빗 DB 서브넷 B"]
                standby["RDS 대기 DB"]
            end
        end
    end
    user -->|HTTPS 요청| lbA
    user -->|HTTPS 요청| lbB
    lbA -->|정상 대상으로 전달| webA
    lbA -->|교차 AZ 전달| webB
    lbB -->|정상 대상으로 전달| webB
    lbB -->|교차 AZ 전달| webA
    webA -->|상품·주문 읽기·쓰기| primary
    webB -->|상품·주문 읽기·쓰기| primary
    primary -. 동기 복제 .-> standby
```

**draw.io 고도화** — 서울 리전 > VPC > AZ A·B > 각 AZ의 퍼블릭·프라이빗 앱·프라이빗 DB 서브넷을 그리고, 하나의 ALB에 속한 두 노드, EC2 두 대, RDS 주·대기 DB를 AWS 아이콘으로 배치한다.

[AWS 공식 문서 · RDS 다중 AZ DB 인스턴스 배포](https://docs.aws.amazon.com/AmazonRDS/latest/UserGuide/Concepts.MultiAZSingleStandby.html)
