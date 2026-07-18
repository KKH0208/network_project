# 명명 규칙 (Naming Convention)

> Track A2. 일관된 이름은 운영·자동화(Ansible inventory)의 기반이 된다.

## 장비 호스트명 (확정)
- 형식: `<사이트>-<계층/역할><번호>` (사이트 코드: `HQ`/`BR1`/`BR2`, 역할: `CORE`/`DIST`/`ACC`/`EDGE`/`RTR`/`SW`)

| 호스트명 | 계층/역할 | Loopback0 |
|---|---|---|
| HQ-CORE01 / HQ-CORE02 | Core (L3 백본, OSPF) | 10.255.0.1 / .2 |
| HQ-DIST01 / HQ-DIST02 | Distribution (HSRP/SVI, STP root) | 10.255.0.3 / .4 |
| HQ-ACC01 / HQ-ACC02 / HQ-ACC03 | Access (L2) | — |
| HQ-EDGE01 | Edge (인터넷 NAT + WAN + OSPF ABR) | 10.255.0.5 |
| BR1-RTR01 / BR1-SW01 | 지사1 라우터(GW) / L2 스위치 | 10.255.0.6 / — |
| BR2-RTR01 / BR2-SW01 | 지사2 라우터(GW) / L2 스위치 | 10.255.0.7 / — |

## 인터페이스 설명(description)
- 형식(초안): `To_<상대장비>_<상대포트>` 또는 `<용도>`
  - 예) `To_HQ-DIST01_Gi0/1`, `UPLINK_CORE`, `SERVER_FARM`

## VLAN 이름
- 대문자 부서/용도 코드 (예: `SALES`, `DEV`, `MGMT`, `SERVER`, `GUEST`)

## 기타
- Loopback: `Loopback0` = router-id 용
- 명명 규칙은 Ansible `host_vars`/`group_vars` 키와 일치시켜 자동화 용이하게 유지

<!-- 호스트명·Loopback 확정(A2). 실제 인터페이스 번호(IOL e0/0 등)는 A3 구축 시 바인딩. -->
