# 각잡고 | Gakjapgo (Protractor)

웹캠 기반 자세·집중 상태 피드백과 화상 스터디룸을 결합한 학습 관리 서비스입니다. 순공 시간 기록, 랭킹, 친구, DM, 알림 등을 통해 일상적인 학습 활동을 지원합니다.

| 프로젝트 정보 | 내용 |
|---|---|
| 개발 기간 | 2026.07–2026.08 (약 4.5주) |
| 팀 구성 | 6인 팀 프로젝트 |
| 개인 역할 | 백엔드·인프라, 담당 기능의 프론트엔드 연동 |
| 운영 성과 | 온라인 배포 후 5일간 약 60명 가입 |

> 이 저장소는 김재원의 개인 포트폴리오를 위해 원본 팀 GitLab 저장소를 공개 가능한 형태로 정리한 스냅샷입니다. 팀 전체의 개발 결과가 포함되어 있으며, 원본 커밋 및 MR 이력은 이관되지 않았습니다. 아래에서 개인 담당 영역과 팀원 작업을 구분합니다.

## 서비스 구성

- **학습:** 웹캠 기반 자세 피드백, 순공 시간 측정·기록, 학습 리포트
- **화상 스터디룸:** 참가자와 함께 학습하는 WebRTC 세션
- **커뮤니티:** 친구 요청·수락, DM, 학습 시간 랭킹, 알림 설정

## 기술 및 아키텍처

| 영역 | 기술 |
|---|---|
| Frontend | React, TypeScript, Vite, Zustand |
| Backend | Java 21, Spring Boot 3.3, Spring Security, JPA, STOMP |
| Data | MySQL, Redis |
| Media / AI | OpenVidu, WebRTC, MediaPipe, ONNX Runtime Web |
| Deployment | AWS Lightsail, Docker Compose, Nginx, Jenkins |
| Monitoring / external | Datadog, AWS S3, Google·Kakao OAuth |

```mermaid
flowchart LR
    C["Browser / React"] -->|HTTPS / WSS| N["Nginx"]
    subgraph H["AWS Lightsail · Docker Compose"]
        N --> B["Spring Boot API / STOMP"]
        N --> F["Frontend"]
        N --> O["OpenVidu"]
        B --> M[("MySQL")]
        B --> R[("Redis")]
        B --> O
        J["Jenkins"] -->|Build / Deploy| B
        J -->|Build / Deploy| F
    end
    C <-->|WebRTC media| O
    B --> X["OAuth / S3"]
```

테스트·운영 환경은 도메인과 데이터 저장 영역을 분리하고 공통 인프라를 공유하도록 구성했습니다. 상세 흐름과 배포 구성은 [인프라 아키텍처](infra/ARCHITECTURE.md)를 참고할 수 있습니다.

## 개인 담당 영역

| 영역 | 구현 및 설계 범위 | 코드 |
|---|---|---|
| 친구 | 친구 요청·수락, 관계 상태 조회 및 응답 계약 | [Friendship](backend/src/main/java/com/protractor/backend/domain/friendship/) |
| DM | 대화방·메시지 저장, 친구 관계 검증, 커밋 후 실시간 전달 | [DM](backend/src/main/java/com/protractor/backend/domain/dm/) · [이벤트 리스너](backend/src/main/java/com/protractor/backend/global/websocket/RealtimeEventListener.java) |
| 랭킹 | 기간별 DB 집계, Redis 스냅샷 및 갱신·복구 | [Ranking](backend/src/main/java/com/protractor/backend/domain/ranking/) |
| 알림 설정 | 회원별 알림 설정 조회·변경 | [설정 서비스](backend/src/main/java/com/protractor/backend/domain/notification/service/MemberNotificationSettingsService.java) |
| 프론트엔드 | 친구·DM·랭킹·알림 관련 화면과 API 연동 | [친구·DM 화면](frontend/src/components/friend/) · [API](frontend/src/api/) |
| 인프라 | 테스트·운영 환경 구성, 배포 파이프라인, 프록시 및 운영 문서 | [인프라](infra/) · [Jenkins](infra/jenkins/) |

자세 분석 AI, 스터디룸 주요 업무 기능, 알림 본체 및 공통 UI는 팀원 담당 영역입니다. Datadog 초기 정의와 브라우저 RUM 연동은 팀원 작업이며, 저는 운영 Compose 구성에 반영했습니다.

## 주요 설계 및 문제 해결

| 문제 | 선택한 방식 |
|---|---|
| 메시지 저장 실패 후에도 실시간 이벤트가 먼저 전달될 가능성 | DB를 정본으로 두고 트랜잭션 커밋 이후 STOMP 이벤트 전송 |
| 날짜 경계에서 랭킹이 비거나 매 요청마다 집계해야 하는 문제 | 이전 확정 기간을 1·7·30일 단위로 집계하고 Redis에 스냅샷 저장 |
| 마이크 권한 거부 사용자의 영상이 상대에게 보이지 않는 문제 | 브라우저·WebRTC·서버 로그를 비교해 원인을 확인하고 권한별 발행 폴백을 프론트 담당자와 협의 |
| HTTPS 전환 후 화상 접속 실패 | TLS 종단 위치를 정리하고 OpenVidu의 토큰 스킴과 프록시 경로를 일치시킴 |

각 판단의 배경, 검증 근거, 개선 과제는 [개인 기술 경험](docs/portfolio-notes.md)에 정리했습니다.

## 코드 열람 및 재현

- [Backend](backend/) · [Frontend](frontend/) · [AI](ai/)
- [랭킹 집계 구간 테스트](backend/src/test/java/com/protractor/backend/domain/ranking/RankingWindowTest.java)
- [인프라 구성](infra/README.md) · [운영 런북](infra/RUNBOOK.md) · [셋업 안내](infra/SETUP.md)
- [빌드·배포·시연 자료](exec/README.md)

이 저장소는 코드 검토용 공개본입니다. 원본 운영 DB 덤프, 실제 인증정보, TLS 인증서 및 외부 서비스 접근 권한은 제공하지 않습니다. 배포 자료의 환경별 값은 자신의 환경에 맞게 설정해야 하며, 공개본만으로 원본 운영 환경을 그대로 재현할 수 있다고 보장하지 않습니다.
