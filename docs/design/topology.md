# 네트워크 토폴로지

> Track A2에서 물리 배치·링크·포트까지 확정. 아래는 A0 논의 기준 초안.

## 논리 구조 (본사 3-tier + WAN + DMZ)
```
                    [ Internet ]
                         │
                    ┌────┴────┐
                    │  FW/DMZ │   ← 방화벽 + DMZ(웹/메일 서버)
                    └────┬────┘
        ┌────────────────┴────────────────┐   ← 본사(HQ) Core (L3, 이중화)
        │        Core-SW1 / Core-SW2       │      HSRP/VRRP, 상호 EtherChannel
        └───┬───────────────────────┬──────┘
            │                       │
      ┌─────┴─────┐           ┌─────┴─────┐        ← Distribution (L3)
      │  Dist-SW1 │           │  Dist-SW2 │
      └─────┬─────┘           └─────┬─────┘
            │                       │
     ┌──────┼──────┐         ┌──────┼──────┐       ← Access (L2)
  Acc-SW1  Acc-SW2 ...     Acc-SW3  Acc-SW4         VLAN: 영업/개발/생산/경영/게스트/관리
            │
     [ 서버팜 VLAN ]  ← DHCP/DNS/파일

        [ WAN 라우터 ] ═══ VPN/MPLS ═══ [ 지사1 라우터 ]─(지사 L3SW)
                       ╲
                        ═══════════════ [ 지사2 라우터 ]─(지사 L3SW)
```

## 계층별 역할
| 계층 | 장비(예) | 역할 |
|---|---|---|
| Internet Edge | FW/Router | 인터넷 접속, NAT/PAT, DMZ |
| Core | Core-SW1/2 (L3) | 고속 스위칭, 게이트웨이 이중화(HSRP), OSPF 백본 |
| Distribution | Dist-SW1/2 (L3) | Inter-VLAN 라우팅, 정책(ACL) 적용점 |
| Access | Acc-SW (L2) | 단말 수용, VLAN 할당, (선택)port-security |
| WAN | WAN 라우터 | 본사–지사 연결 |
| Branch | 지사 라우터 + L3SW | 지사 로컬 네트워크 |

## 장비 인벤토리 (A1에서 예비 확정, A2에서 포트까지 상세화)
| 사이트 | 장비 | 수 | 계층/역할 |
|---|---|---|---|
| HQ | HQ-CORE01 / HQ-CORE02 | 2 | Core, L3 백본, OSPF |
| HQ | HQ-DIST01 / HQ-DIST02 | 2 | Distribution, HSRP/SVI 게이트웨이, STP root |
| HQ | HQ-ACC01 / HQ-ACC02 / HQ-ACC03 | 3 | Access, L2 단말 수용 |
| HQ | HQ-EDGE01 | 1 | 인터넷 NAT + WAN + OSPF ABR + default 주입 |
| BR1 | BR1-RTR01 / BR1-SW01 | 2 | 지사1 라우터 + 액세스 |
| BR2 | BR2-RTR01 / BR2-SW01 | 2 | 지사2 라우터 + 액세스 |

**합계 ≈ 12 노드** (+ 인터넷 클라우드, DMZ 서버, 테스트 호스트). Cisco IOL, Windows 16GB로 여유.
- Access 3대: 부서를 여러 스위치에 분산해 트렁크·STP·EtherChannel 시연.
- *fallback*: 노드가 빠듯하면 Core+Distribution을 collapsed core로 통합.

## 물리 링크 맵 (A2 확정)
**Access는 dual-homing**(각 Access를 Dist01·Dist02 둘 다에 연결) → STP·HSRP 이중화 성립.

| # | A 장비 | B 장비 | 유형 | 비고 |
|---|---|---|---|---|
| 1 | HQ-CORE01 | HQ-CORE02 | L3 (OSPF) | 코어 상호연결 |
| 2~5 | HQ-DIST01/02 | HQ-CORE01/02 | L3 (OSPF) | 풀메시 4링크 → ECMP·이중화 |
| 6 | HQ-DIST01 | HQ-DIST02 | L2 트렁크 **EtherChannel(2링크)** | HSRP hello·VLAN 동기 |
| 7~12 | HQ-ACC01/02/03 | HQ-DIST01·DIST02 | L2 트렁크 | 각 Access를 두 Dist에(dual-homing) |
| 13~14 | HQ-EDGE01 | HQ-CORE01·CORE02 | L3 (OSPF) | 엣지↔백본 이중 경로 |
| 15 | HQ-EDGE01 | Internet(클라우드) | L3, NAT outside | 인터넷 출구 |
| 16 | HQ-EDGE01 | DMZ 서버 | L3 | DMZ 세그먼트 |
| 17 | HQ-EDGE01 | BR1-RTR01 | L3 WAN /30 | Area 1 경계 |
| 18 | HQ-EDGE01 | BR2-RTR01 | L3 WAN /30 | Area 2 경계 |
| 19 | BR1-RTR01 | BR1-SW01 | L2 | 라우터가 지사 GW |
| 20 | BR2-RTR01 | BR2-SW01 | L2 | 라우터가 지사 GW |

- **EtherChannel**: Dist01↔Dist02(2링크 번들). Access-Dist 이중화는 dual-homing + STP로 처리.
- 세부 정책(트렁크 allowed VLAN 등)·실제 인터페이스 번호는 A3 구축 시 바인딩.

<!-- TODO(A2/A3): GNS3 배치 후 다이어그램 이미지 추가 -->
