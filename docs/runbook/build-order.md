# 구축 순서 런북 (Build Order) — A3

> Track A3. **Windows GNS3에서 이 순서대로** 토폴로지를 만들고 `configs/baseline/*.cfg`를 적용한다.
> 각 단계 끝의 스모크 체크로 다음 단계 진입 전 상태를 확인한다.
> 전체 검증(A4)은 `verification.md`, 장애주입은 `failure-scenarios.md`.

## 0. 사전 준비 (Windows)
1. **IOL 이미지 확인**: GNS3에 L2 이미지(스위치)·L3 이미지(라우터) 등록 여부 확인.
   - L2 = HQ-CORE01/02, HQ-DIST01/02, HQ-ACC01/02/03, BR1/BR2-SW01
   - L3 = HQ-EDGE01, BR1/BR2-RTR01
   - 이미지가 하나뿐이면: L2 이미지만 있으면 Edge/RTR도 L2 이미지로 만들되 `no switchport`+`ip routing`으로 라우팅. L3만 있으면 스위치 계층 대체 필요 → 설계 재검토(journey에 기록).
2. **노드 생성**: 각 IOL 노드의 **Ethernet adapters = 2(8포트)**로 통일.
3. **배선**: `docs/design/interface-map.md` §배선 요약(21개 링크)대로 연결.
4. **SSH 사전 exec**(각 장비, config 붙여넣기 전):
   ```
   configure terminal
    hostname <장비명>
    ip domain name hanbit.lab
    username netadmin privilege 15 secret Lab0nly!
   end
   crypto key generate rsa modulus 2048
   ```
   그 다음 해당 `.cfg` 본문을 콘솔에 붙여 넣는다.
   > IOL이 `switchport trunk encapsulation dot1q`를 거부하면(순수 dot1q 플랫폼) 그 줄만 무시하고 진행.

## 1. 코어 백본 (CORE01/02 + EDGE01)
1. `HQ-CORE01.cfg`, `HQ-CORE02.cfg`, `HQ-EDGE01.cfg` 적용.
2. **스모크 체크**:
   - `show ip interface brief` — routed 링크 up, IP 정상.
   - `show ip ospf neighbor` — CORE01↔CORE02, CORE↔EDGE **FULL** 인접.
   - `show ip route ospf` — loopback(10.255.0.x) 상호 학습.
> 이 단계에서 area0 백본이 먼저 살아야 이후 Dist/지사가 붙는다.

## 2. Distribution (DIST01/02)
1. `HQ-DIST01.cfg`, `HQ-DIST02.cfg` 적용.
2. **스모크 체크**:
   - `show etherchannel summary` — Po1 = `SU`, 멤버 `P`(2개 bundled).
   - `show ip ospf neighbor` — DIST↔CORE FULL(각 2개).
   - `show spanning-tree vlan 10` — DIST01이 root(primary). `vlan 45` → DIST02 root.
   - `show standby brief` — VLAN별 Active/Standby가 설계대로(10/20/30/40/99=DIST01 Active).
   - `show ip route ospf` on CORE — 10.1.x SVI 서브넷 학습.

## 3. Access (ACC01/02/03)
1. `HQ-ACC01/02/03.cfg` 적용.
2. **스모크 체크**:
   - `show interfaces trunk` — 업링크 e0/0·e0/1 trunk, allowed VLAN 목록 일치.
   - `show vlan brief` — access 포트 VLAN 배정 확인.
   - `show spanning-tree vlan 30` — 한 업링크 FWD, 다른 하나 BLK(dual-homing 정상).
3. **단말 배치**: 각 access 포트에 VPCS/호스트 연결(interface-map 표대로).

## 4. 통신 기본 검증 (본사 내부)
- 단말에 DHCP 또는 static IP 부여(서버팜 DHCP 미구성 시 static).
  - 예) PC_PROD: `10.1.30.10/25` GW `10.1.30.1`.
- **같은 VLAN ping** → **inter-VLAN ping**(GW .1 경유) → **loopback ping**.
- ACL 기대치:
  - PC_SALES(10) → PC_HRFIN(45) **차단**(USER-STD-IN).
  - PC_HRFIN(45) → 서버(10.1.100.10) **허용**, → PC_DEV(20) **차단**(HRFIN-IN).
  - PC_GUEST(666) → 내부 **차단**, 인터넷 방향만.

## 5. 지사 (BR1/BR2)
1. `BR1-RTR01.cfg`,`BR1-SW01.cfg`,`BR2-RTR01.cfg`,`BR2-SW01.cfg` 적용.
2. **스모크 체크**:
   - `show ip ospf neighbor` on EDGE — EDGE↔BR1, EDGE↔BR2 FULL.
   - `show ip route` on BR1-RTR01 — **`O*IA 0.0.0.0/0`**(totally stubby default)만 area 밖 경로로 존재(상세경로 없음).
   - 지사 단말 → 본사 서버 ping(백홀 경로).

## 6. 인터넷 / NAT
1. EDGE `e0/2`를 GNS3 **NAT 노드**(또는 Cloud)에 연결.
2. **스모크 체크**:
   - `show ip route` — EDGE에 default(`S* 0.0.0.0/0`), 내부 장비엔 `O*E2 0.0.0.0/0`(default-information originate).
   - 내부 단말 → `8.8.8.8` ping(또는 NAT 노드 게이트웨이) → `show ip nat translations`에 변환 엔트리.
   - GUEST 단말 → 인터넷 O, 내부 X 재확인.

## 7. 마감 (config 백업)
- 각 장비 `show running-config`를 `configs/backups/<장비명>-running.txt`로 저장 → git commit.
- `show` 검증 출력은 `verification.md` 결과 섹션에 붙여넣기.
- 문제 발생 시 `troubleshooting.md`에 `증상→원인→해결` 기록.

## 자주 겪는 함정 (예방)
| 증상 | 원인 | 조치 |
|---|---|---|
| OSPF 인접 안 붙음 | /30 양단 area 불일치 or MTU/network type | `show ip ospf interface`, 양단 `ip ospf network point-to-point` 확인 |
| SVI down | 해당 VLAN이 up 포트에 없음 | 트렁크 allowed VLAN·`show vlan` 확인 |
| HSRP 양쪽 다 Active | Po1(트렁크) 미형성으로 hello 미교환 | `show etherchannel summary`, allowed VLAN 확인 |
| 지사에 상세경로 잔뜩 | totally stubby 미적용 | ABR(EDGE) `area X stub no-summary`, 지사 `area X stub` 확인 |
| 인터넷 안 됨 | NAT inside/outside 지정 누락 or default 미주입 | `show ip nat statistics`, `show ip route` default 확인 |
| SSH 접속 거부 | crypto key 미생성 or VTY-MGMT 소스 불일치 | key 재생성, 접속 소스가 MGMT 대역인지 확인 |

<!-- A3 구축 절차. 실행 결과는 verification.md / configs/backups 로. -->
