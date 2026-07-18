# configs/baseline — 수동 최초 설정(기준선)

> Track A3. 자동화(Track B) 이전의 **수동 기준선 config**. GNS3에서 이 파일 내용을 콘솔에
> 붙여 넣어 장비를 구축한다. Ansible이 이후 이 상태를 재현·관리하는 "기준(golden)"이 된다.

## 공통 규칙
- **인터페이스 번호**: `docs/design/interface-map.md` 기준. `e0/0` = `Ethernet0/0`.
- **IOL 이미지 매핑**: Core/Dist/Access/지사SW = L2 이미지, Edge/지사RTR = L3 이미지.
  - Core는 L2 이미지에서 `no switchport`로 routed port를 만든다(순수 L3 백본).
- **OSPF**: process 1, router-id = Loopback0. /30 링크는 `ip ospf network point-to-point`(DR/BDR 생략, 수렴↑).
- **자격증명(중요)**: 아래 값은 **랩 전용 placeholder**다. 실운영·공개 저장소 금지.
  Track B에서 `ansible-vault`/환경변수로 대체한다. (CLAUDE.md 민감정보 규칙)
  - `username netadmin` / `enable secret` = `Lab0nly!` (랩 격리 GNS3 전용)
  - Ansible 접속 계정도 동일 `netadmin` 사용 예정.

## config에 넣을 수 없는 사전 exec 단계 (붙여넣기 전 실행)
crypto key 생성은 config 라인이 아니라 exec 명령이라 .cfg에 없다. SSH를 켜려면 각 장비에서:
```
configure terminal
 hostname <이 장비명>
 ip domain name hanbit.lab
 username netadmin privilege 15 secret Lab0nly!
 crypto key generate rsa modulus 2048   ← (exec처럼 동작, domain·hostname 선행 필요)
end
```
그 다음 해당 `.cfg` 본문을 붙여 넣는다. (런북 `docs/runbook/build-order.md` 참조)

## 파일 목록
| 파일 | 장비 | 계층 |
|---|---|---|
| HQ-CORE01.cfg / HQ-CORE02.cfg | 코어 | L3 백본 |
| HQ-DIST01.cfg / HQ-DIST02.cfg | 디스트리뷰션 | L3 스위치(HSRP/STP/EtherChannel) |
| HQ-ACC01.cfg / HQ-ACC02.cfg / HQ-ACC03.cfg | 액세스 | L2 |
| HQ-EDGE01.cfg | 엣지 | ABR/NAT/ACL |
| BR1-RTR01.cfg / BR1-SW01.cfg | 지사1 | 라우터+L2 |
| BR2-RTR01.cfg / BR2-SW01.cfg | 지사2 | 라우터+L2 |
