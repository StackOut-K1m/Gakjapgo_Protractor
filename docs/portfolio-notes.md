# 개인 기술 경험

[프로젝트 README로 돌아가기](../README.md)

6인 팀 프로젝트에서 백엔드 일부와 인프라를 담당한 기록입니다. 공개 스냅샷에서 직접 열람할 수 있는 코드와 당시 개발·운영 과정에서 확인한 사실을 구분합니다.

## 1. DM: 저장과 실시간 전송의 경계

**문제.** 메시지를 빠르게 전달하는 것과 메시지를 확정하는 것은 다른 문제입니다. DB 저장이 롤백됐는데 상대방 화면에는 메시지가 먼저 도착하면 두 사용자의 상태가 어긋날 수 있습니다.

**결정.** 메시지는 DB에 저장하고 트랜잭션이 커밋된 뒤에만 개인 STOMP 큐로 전송했습니다. REST 조회를 상태 복구 수단으로 두고 WebSocket은 즉시 전달 계층으로 분리했습니다. 친구 관계를 대화 권한의 기준으로 사용하고, 회원 ID를 정렬하여 한 쌍의 대화방을 같은 키로 식별했습니다. DB 유니크 제약도 적용했습니다.

**코드 근거**
- [DmService](../backend/src/main/java/com/protractor/backend/domain/dm/service/DmService.java)
- [DmRoom](../backend/src/main/java/com/protractor/backend/domain/dm/entity/DmRoom.java)
- [RealtimeEventListener](../backend/src/main/java/com/protractor/backend/global/websocket/RealtimeEventListener.java)
- [DM 스키마 변경 SQL](../backend/db/migrations/20260803_07_dm_and_post_attachments.sql)
- [프론트 대화 훅](../frontend/src/hooks/useDmConversation.ts)

**다시 개발한다면.** 커밋 직후 이벤트 전달에 실패하는 상황과 동시 대화방 생성에 대한 통합 테스트를 추가하고, 재시도나 전달 보장이 필요한 범위를 분리하겠습니다. 메시지 브로커의 확장과 구독 단위 권한 검증도 검토 대상입니다.

## 2. 랭킹: 확정 기간과 재생성 가능한 캐시

**문제.** 실시간 집계는 요청마다 DB 집계 비용이 발생하고, 달력의 주·월 경계로 기간을 잡으면 새 주·월 첫날에 집계 구간이 비는 문제가 있었습니다.

**결정.** 랭킹을 어제·최근 7일·최근 30일의 확정 기록으로 정의했습니다. DB에서 집계하고 Redis ZSET에 결과를 저장합니다. 임시 키를 완성한 후 교체해 작성 중인 순위 목록이 노출되지 않도록 했고, 기동 시 누락된 스냅샷을 복구하며 매일 오전 6시에 갱신하도록 구성했습니다.

**검증 근거.** 공개본에는 구간이 비지 않는지, 기간이 1·7·30일인지, 당일 기록이 제외되는지 등을 검사하는 테스트 코드가 남아 있습니다. 현재 공개본의 테스트 재실행 결과나 부하 측정 성과를 주장하지 않습니다.

- [RankingWindow](../backend/src/main/java/com/protractor/backend/domain/ranking/RankingWindow.java)
- [DB 집계](../backend/src/main/java/com/protractor/backend/domain/ranking/repository/RankingQueryRepository.java)
- [Redis 저장](../backend/src/main/java/com/protractor/backend/domain/ranking/repository/RankingRedisRepository.java)
- [갱신 스케줄러](../backend/src/main/java/com/protractor/backend/domain/ranking/service/RankingSnapshotScheduler.java)
- [RankingWindowTest](../backend/src/test/java/com/protractor/backend/domain/ranking/RankingWindowTest.java)

**다시 개발한다면.** 시각을 주입할 수 있도록 Clock을 도입하여 월요일·매월 1일·자정 전후의 경계를 고정된 날짜로 재현하고, Redis 교체 중 조회와 캐시 유실 복구도 통합 테스트하겠습니다.

## 3. 화상 발행 오류: 여러 계층의 증거로 원인 좁히기

**상황.** 배포 직전 마이크 권한을 허용하지 않은 사용자의 영상이 상대방에게 보이지 않았습니다.

**진단.** 브라우저의 WebRTC 통계에서 송신 RTP가 형성되지 않은 점, 브라우저 콘솔의 권한 오류, 서버에서 세션은 생성되었으나 발행 스트림은 존재하지 않는 점을 교차 확인했습니다. 이를 통해 서버나 네트워크보다 클라이언트의 미디어 획득 과정에 원인이 있음을 판단했습니다.

**협업 및 결과.** 권한 조합에 따라 발행 가능한 미디어 트랙을 분리하는 방향을 프론트엔드 담당자에게 공유했습니다. 구현은 프론트엔드 팀원이 담당했으며, 공개 코드에는 오디오 또는 비디오를 비활성화한 발행 폴백이 남아 있습니다.

- [OpenVidu 클라이언트 훅](../frontend/src/hooks/useOpenVidu.ts)
- [OpenVidu 서버 연동](../backend/src/main/java/com/protractor/backend/global/openvidu/OpenViduService.java)

**AI 활용.** 구현 초안과 검증용 코드를 만드는 데 AI 도구를 활용했지만, 가설 설정과 실제 오류 재현 및 로그 해석은 제가 수행했습니다. 당시 진단 자료를 이 공개본에 모두 보존하지는 못했습니다.

**다시 개발한다면.** 권한 거부·장치 부재·재연결 등 사용자 환경별 시나리오를 초기부터 정의하고, 클라이언트 오류를 수집할 수 있는 관측 지점을 마련하겠습니다.

## 4. 테스트·운영 환경 및 배포

4.5주간의 팀 프로젝트에서 제한된 인프라 자원을 활용하기 위해 단일 호스트에서 테스트·운영 환경을 병행했습니다. 앱 컨테이너와 데이터 접근 영역은 분리하고 공통 인프라는 공유했습니다. 개발 배포는 자동화하고 운영 배포는 버전 태그를 선택하도록 구성했습니다.

HTTPS 전환 후 브라우저의 혼합 콘텐츠 차단을 해결하고도 화상 접속이 실패해, 프록시에서 TLS를 종단하는 방식과 OpenVidu가 발급하는 접속 URL의 스킴을 맞추었습니다. 운영 절차와 장애 대응 방법은 문서로 남겼습니다.

- [Docker Compose](../infra/docker-compose.yml)
- [운영 프록시](../infra/nginx/conf.d/gakjapgo.conf)
- [개발 배포](../infra/jenkins/jobs/app-pipeline/config.xml) · [운영 배포](../infra/jenkins/jobs/prod-deploy/config.xml)
- [아키텍처](../infra/ARCHITECTURE.md) · [운영 런북](../infra/RUNBOOK.md)

**한계.** 실제 운영은 5일간 진행되었습니다. 약 60명이 가입했으나 수집한 사용자 피드백을 충분히 반영할 기간은 없었습니다. 대규모 부하 테스트, 운영 모니터링을 활용한 장애 진단, 다중 호스트 운영은 경험 범위에 포함하지 않습니다. 레지스트리 기반 이미지 관리, 버전 관리되는 DB 마이그레이션 체계, 장애 격리 및 관측성을 개선하고 싶습니다.

## 5. 개인 기여를 확인하는 방법

팀 GitLab 원본의 개발 이력에서 확인한 도입 커밋을 기준으로 개인 담당 영역을 정리했습니다. 공개본은 단일 스냅샷으로 시작했으므로 이 저장소의 커밋 수를 개인 기여도나 팀원 수로 해석하지 않아야 합니다. 위에 제시한 관련 소스 파일은 검토 가능한 구현 근거이며, 원본 MR이나 당시 테스트 실행 결과까지 대신하는 증빙은 아닙니다.
