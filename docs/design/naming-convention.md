# 명명 규칙 (Naming Convention)

> Track A2. 일관된 이름은 운영·자동화(Ansible inventory)의 기반이 된다.

## 장비 호스트명
- 형식(초안): `<사이트>-<계층/역할><번호>`
  - 예) `HQ-CORE01`, `HQ-DIST01`, `HQ-ACC01`, `HQ-WAN01`, `BR1-RTR01`
- 사이트 코드: `HQ`(본사), `BR1`/`BR2`(지사)
- 역할 코드: `CORE`, `DIST`, `ACC`, `WAN`, `RTR`, `FW`

## 인터페이스 설명(description)
- 형식(초안): `To_<상대장비>_<상대포트>` 또는 `<용도>`
  - 예) `To_HQ-DIST01_Gi0/1`, `UPLINK_CORE`, `SERVER_FARM`

## VLAN 이름
- 대문자 부서/용도 코드 (예: `SALES`, `DEV`, `MGMT`, `SERVER`, `GUEST`)

## 기타
- Loopback: `Loopback0` = router-id 용
- 명명 규칙은 Ansible `host_vars`/`group_vars` 키와 일치시켜 자동화 용이하게 유지

<!-- TODO(A2): 최종 호스트명 목록 확정 후 inventory와 동기화 -->
