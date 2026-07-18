# 장애 시나리오 검증 (Failure Scenarios)

> Track A4. 이중화 설계가 실제로 동작하는지 **장애를 주입**해 확인한다. 포트폴리오의 강력한 차별점.
> 각 시나리오: 주입 방법 → 기대 동작 → 실제 결과 → failover 시간.

## 시나리오 템플릿
### S1. Core 게이트웨이 장애 (HSRP failover)
- **주입**: Active Core-SW의 업링크/장비 down
- **기대**: Standby가 Active로 승격, 단말 통신 유지
- **측정**: 지속 ping 중 손실 패킷 수 → failover 시간
- **결과**: TODO

### S2. 링크 장애 (EtherChannel / STP 재수렴)
- **주입**: 번들 내 물리 링크 1개 down / 트렁크 링크 down
- **기대**: 잔여 링크로 트래픽 유지 or STP 대체 경로 활성
- **결과**: TODO

### S3. Distribution 장애
- **주입**: Dist-SW1 down
- **기대**: 대체 경로(OSPF)로 재라우팅
- **결과**: TODO

### S4. WAN 링크 장애 (해당 시)
- **주입**: 본사–지사 주경로 down
- **기대**: 백업 경로 전환
- **결과**: TODO

<!-- TODO(A4): 시나리오별 실행 로그·측정값 기록 -->
