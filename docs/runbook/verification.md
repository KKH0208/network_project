# 검증 절차 (Verification)

> Track A4. 구축 후 통신·설정이 의도대로 동작하는지 확인하는 절차와 결과 기록.
> **Windows에서 실행한 결과(show 출력 등)를 여기에 붙여넣어 git으로 커밋** → Mac에서 리뷰.

## L2 검증
- [ ] `show vlan brief` — VLAN 할당 확인
- [ ] `show interfaces trunk` — 트렁크/allowed VLAN 확인
- [ ] `show etherchannel summary` — LACP 번들 상태
- [ ] `show spanning-tree` — root bridge/포트 역할 확인

## L3 검증
- [ ] `show ip interface brief` — 인터페이스/IP 상태
- [ ] `show ip route` — 라우팅 테이블(OSPF 학습 경로)
- [ ] `show ip ospf neighbor` — OSPF 인접 관계
- [ ] `show standby brief` — HSRP Active/Standby

## 서비스/통신 검증
- [ ] Inter-VLAN ping (부서 간 정책대로 허용/차단)
- [ ] DHCP 주소 할당, DNS 질의
- [ ] 인터넷 방향 NAT/PAT (`show ip nat translations`)
- [ ] traceroute로 경로 확인

## 결과 기록
<!-- 실행 결과 붙여넣기 (날짜/장비/명령/출력) -->
