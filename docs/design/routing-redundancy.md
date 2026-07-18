# 라우팅 & 이중화 설계

> Track A1. 프로토콜 선택과 이중화 방식을 근거와 함께 기록. 면접 단골 질문 영역.

## 라우팅 설계
- **본사 내부**: OSPF
  - Area 설계: TODO (예: backbone area 0 + 필요 시 분할)
  - *근거*: TODO
- **WAN(본사–지사)**: 초기 static 또는 VPN → 여유 시 동적/DMVPN
  - *근거*: TODO
- **인터넷**: default route + NAT/PAT

## 이중화 설계
- **게이트웨이 이중화**: HSRP(또는 VRRP) — Core-SW1/2
  - Active/Standby, VLAN별 우선순위, preempt 정책: TODO
- **링크 이중화**: EtherChannel(LACP)
- **L2 루프 방지**: RSTP — root bridge 지정(Core), 포트 역할 계획: TODO

## 장애 대응 목표
- 링크/게이트웨이 장애 시 failover 시간 목표: TODO (A4에서 측정)

<!-- TODO(A1): OSPF area·cost, HSRP 그룹/우선순위, STP root 배치 확정 -->
