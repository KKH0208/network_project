# 인터페이스 포트 맵 (A3 구축 바인딩)

> Track A3. A2 링크 맵(20개)을 **IOL 실제 인터페이스 번호**에 바인딩하고,
> /30 링크의 양쪽 IP·description을 확정한다. GNS3에서 노드를 이 표대로 배선하고,
> `configs/baseline/*.cfg`는 이 포트 번호를 그대로 사용한다.

## IOL 인터페이스 넘버링 전제
- Cisco IOL은 **어댑터당 4포트** → `Ethernet0/0~0/3`, `Ethernet1/0~1/3`, `Ethernet2/0…`
- GNS3 노드 생성 시 **Ethernet adapters 수**를 지정(기본 2 = 8포트). 아래 표에서 필요한 최대 슬롯을 확인.
  - Dist/Edge는 슬롯 0·1(≤8포트)로 충분. 모든 노드 **어댑터 2개(8포트)**로 통일 권장.
- 표기: 본 문서·config는 `e0/0` = `Ethernet0/0` 축약 사용.
- **이미지 매핑(표준 가정, Windows에서 실물 확인 후 조정)**:
  - **L2 IOL 이미지** (i86bi *l2*): HQ-CORE01/02, HQ-DIST01/02, HQ-ACC01/02/03, BR1/BR2-SW01
    - Core는 스위치포트 대신 `no switchport`(routed port)로 L3 백본 사용.
  - **L3 IOL 이미지** (i86bi *l3*, 순수 라우터): HQ-EDGE01, BR1/BR2-RTR01

## /30 링크 IP 할당 규칙
각 /30에서 **표에 먼저 나온 장비 = 첫 호스트(.1/.5/.9…)**, 상대 = 두 번째 호스트.

### 본사 내부 L3 링크 (`10.255.2.0/24`, /30)
| 링크 | 서브넷 | A측 IP | B측 IP |
|---|---|---|---|
| CORE01–CORE02 | 10.255.2.0/30 | CORE01 `.1` | CORE02 `.2` |
| DIST01–CORE01 | 10.255.2.4/30 | DIST01 `.5` | CORE01 `.6` |
| DIST01–CORE02 | 10.255.2.8/30 | DIST01 `.9` | CORE02 `.10` |
| DIST02–CORE01 | 10.255.2.12/30 | DIST02 `.13` | CORE01 `.14` |
| DIST02–CORE02 | 10.255.2.16/30 | DIST02 `.17` | CORE02 `.18` |
| EDGE01–CORE01 | 10.255.2.20/30 | EDGE01 `.21` | CORE01 `.22` |
| EDGE01–CORE02 | 10.255.2.24/30 | EDGE01 `.25` | CORE02 `.26` |

### WAN 링크 (`10.255.1.0/24`, /30)
| 링크 | 서브넷 | A측 IP | B측 IP |
|---|---|---|---|
| EDGE01–BR1-RTR01 | 10.255.1.0/30 | EDGE01 `.1` | BR1-RTR01 `.2` |
| EDGE01–BR2-RTR01 | 10.255.1.4/30 | EDGE01 `.5` | BR2-RTR01 `.6` |

### 외부·DMZ 세그먼트 (신규 확정)
| 세그먼트 | 서브넷 | EDGE01 IP | 비고 |
|---|---|---|---|
| Internet (NAT outside) | GNS3 NAT 노드 대역 | DHCP 또는 static | GNS3 `NAT` 노드는 기본 `192.168.122.0/24` DHCP 게이트웨이 `.1` 제공. static 시 `192.168.122.2` |
| DMZ | `172.16.1.0/24` | `172.16.1.1` (GW) | 내부 `10/8`과 대역 분리로 격리 가시화. 웹서버 `172.16.1.10`, 메일 `172.16.1.20` |

> **DMZ 대역 선정 근거**: 사내 `10.0.0.0/8`과 완전히 다른 `172.16.1.0/24`를 써서 "DMZ는 내부가 아니다"를 주소로 드러낸다. ACL·NAT 정책에서도 목적지 구분이 쉬움.

---

## 장비별 포트 맵

### HQ-CORE01 (L3 백본 · Loopback0 10.255.0.1)
| 포트 | 상대 | 유형 | IP | description |
|---|---|---|---|---|
| e0/0 | HQ-CORE02 | routed L3 (OSPF) | 10.255.2.1/30 | To_HQ-CORE02_e0/0 |
| e0/1 | HQ-DIST01 | routed L3 (OSPF) | 10.255.2.6/30 | To_HQ-DIST01_e0/0 |
| e0/2 | HQ-DIST02 | routed L3 (OSPF) | 10.255.2.14/30 | To_HQ-DIST02_e0/0 |
| e0/3 | HQ-EDGE01 | routed L3 (OSPF) | 10.255.2.22/30 | To_HQ-EDGE01_e0/0 |

### HQ-CORE02 (L3 백본 · Loopback0 10.255.0.2)
| 포트 | 상대 | 유형 | IP | description |
|---|---|---|---|---|
| e0/0 | HQ-CORE01 | routed L3 (OSPF) | 10.255.2.2/30 | To_HQ-CORE01_e0/0 |
| e0/1 | HQ-DIST01 | routed L3 (OSPF) | 10.255.2.10/30 | To_HQ-DIST01_e0/1 |
| e0/2 | HQ-DIST02 | routed L3 (OSPF) | 10.255.2.18/30 | To_HQ-DIST02_e0/1 |
| e0/3 | HQ-EDGE01 | routed L3 (OSPF) | 10.255.2.26/30 | To_HQ-EDGE01_e0/1 |

### HQ-DIST01 (L3 스위치 · Loopback0 10.255.0.3 · HSRP Active VLAN 10/20/30/40/99)
| 포트 | 상대 | 유형 | IP/VLAN | description |
|---|---|---|---|---|
| e0/0 | HQ-CORE01 | routed L3 (OSPF) | 10.255.2.5/30 | To_HQ-CORE01_e0/1 |
| e0/1 | HQ-CORE02 | routed L3 (OSPF) | 10.255.2.9/30 | To_HQ-CORE02_e0/1 |
| e0/2 | HQ-DIST02 | L2 trunk · **Po1** (LACP) | — | To_HQ-DIST02_e0/2_Po1 |
| e0/3 | HQ-DIST02 | L2 trunk · **Po1** (LACP) | — | To_HQ-DIST02_e0/3_Po1 |
| e1/0 | HQ-ACC01 | L2 trunk | — | To_HQ-ACC01_e0/0 |
| e1/1 | HQ-ACC02 | L2 trunk | — | To_HQ-ACC02_e0/0 |
| e1/2 | HQ-ACC03 | L2 trunk | — | To_HQ-ACC03_e0/0 |

- SVI: 전 부서 VLAN(10/20/30/40/45/50/99/100/666) 게이트웨이 `.1`(HSRP VIP). Loopback0은 별도.

### HQ-DIST02 (L3 스위치 · Loopback0 10.255.0.4 · HSRP Active VLAN 45/50/100/666)
| 포트 | 상대 | 유형 | IP/VLAN | description |
|---|---|---|---|---|
| e0/0 | HQ-CORE01 | routed L3 (OSPF) | 10.255.2.13/30 | To_HQ-CORE01_e0/2 |
| e0/1 | HQ-CORE02 | routed L3 (OSPF) | 10.255.2.17/30 | To_HQ-CORE02_e0/2 |
| e0/2 | HQ-DIST01 | L2 trunk · **Po1** (LACP) | — | To_HQ-DIST01_e0/2_Po1 |
| e0/3 | HQ-DIST01 | L2 trunk · **Po1** (LACP) | — | To_HQ-DIST01_e0/3_Po1 |
| e1/0 | HQ-ACC01 | L2 trunk | — | To_HQ-ACC01_e0/1 |
| e1/1 | HQ-ACC02 | L2 trunk | — | To_HQ-ACC02_e0/1 |
| e1/2 | HQ-ACC03 | L2 trunk | — | To_HQ-ACC03_e0/1 |

### HQ-ACC01 (L2 · 단말 수용: PROD/SALES)
| 포트 | 상대 | 유형 | VLAN | description |
|---|---|---|---|---|
| e0/0 | HQ-DIST01 | L2 trunk (uplink) | all | To_HQ-DIST01_e1/0 |
| e0/1 | HQ-DIST02 | L2 trunk (uplink) | all | To_HQ-DIST02_e1/0 |
| e0/2 | 테스트 호스트 | access | 30 (PROD) | PC_PROD |
| e0/3 | 테스트 호스트 | access | 10 (SALES) | PC_SALES |
| e1/0~ | (예비 단말) | access | 배정 시 | — |

### HQ-ACC02 (L2 · 단말 수용: DEV/GA/HR-FIN)
| 포트 | 상대 | 유형 | VLAN | description |
|---|---|---|---|---|
| e0/0 | HQ-DIST01 | L2 trunk (uplink) | all | To_HQ-DIST01_e1/1 |
| e0/1 | HQ-DIST02 | L2 trunk (uplink) | all | To_HQ-DIST02_e1/1 |
| e0/2 | 테스트 호스트 | access | 20 (DEV) | PC_DEV |
| e0/3 | 테스트 호스트 | access | 45 (HR-FIN) | PC_HRFIN |
| e1/0 | 테스트 호스트 | access | 40 (GA) | PC_GA |

### HQ-ACC03 (L2 · 단말 수용: EXEC/SERVER/GUEST)
| 포트 | 상대 | 유형 | VLAN | description |
|---|---|---|---|---|
| e0/0 | HQ-DIST01 | L2 trunk (uplink) | all | To_HQ-DIST01_e1/2 |
| e0/1 | HQ-DIST02 | L2 trunk (uplink) | all | To_HQ-DIST02_e1/2 |
| e0/2 | 테스트 호스트 | access | 50 (EXEC) | PC_EXEC |
| e0/3 | 서버 (DHCP/DNS/파일) | access | 100 (SERVER) | SRV_FARM |
| e1/0 | 게스트 단말 | access | 666 (GUEST) | PC_GUEST |

> **부서 분산 근거**: 9개 부서 VLAN을 3개 Access에 나눠 트렁크·STP·dual-homing을 골고루 시연.
> 모든 Access는 **전 VLAN을 트렁크로 수신**(dual-homing으로 두 Dist에 존재해야 HSRP/STP 이중화 성립).
> access 포트만 대표 VLAN에 배정. MGMT(99)는 각 스위치의 관리 SVI로 사용(단말 미배치).

### HQ-EDGE01 (L3 라우터 · Loopback0 10.255.0.5 · ABR/NAT)
| 포트 | 상대 | 유형 | IP | description |
|---|---|---|---|---|
| e0/0 | HQ-CORE01 | routed L3 (OSPF area0) | 10.255.2.21/30 | To_HQ-CORE01_e0/3 |
| e0/1 | HQ-CORE02 | routed L3 (OSPF area0) | 10.255.2.25/30 | To_HQ-CORE02_e0/3 |
| e0/2 | Internet (GNS3 NAT) | routed, **NAT outside** | DHCP/`192.168.122.2` | INTERNET_UPLINK |
| e0/3 | DMZ 서버 | routed, DMZ GW | 172.16.1.1/24 | DMZ_SEG |
| e1/0 | BR1-RTR01 | routed L3 (OSPF area1) | 10.255.1.1/30 | To_BR1-RTR01_e0/0 |
| e1/1 | BR2-RTR01 | routed L3 (OSPF area2) | 10.255.1.5/30 | To_BR2-RTR01_e0/0 |

- 내부 인터페이스(e0/0·e0/1·e1/0·e1/1) = **NAT inside**, e0/2 = **NAT outside**.

### BR1-RTR01 (L3 라우터 · Loopback0 10.255.0.6 · 지사1 GW · OSPF area1 stub)
| 포트 | 상대 | 유형 | IP | description |
|---|---|---|---|---|
| e0/0 | HQ-EDGE01 | routed L3 (OSPF area1) | 10.255.1.2/30 | To_HQ-EDGE01_e1/0 |
| e0/1 | BR1-SW01 | L2 트렁크(802.1Q 서브인터페이스) | — | To_BR1-SW01_e0/0 |
| e0/1.110 | (사용자 VLAN 110) | subif | 10.2.10.1/25 | BR1_USER_GW |
| e0/1.199 | (관리 VLAN 199) | subif | 10.2.99.1/27 | BR1_MGMT_GW |

### BR1-SW01 (L2 · 지사1 액세스)
| 포트 | 상대 | 유형 | VLAN | description |
|---|---|---|---|---|
| e0/0 | BR1-RTR01 | L2 trunk | 110,199 | To_BR1-RTR01_e0/1 |
| e0/1 | 테스트 호스트 | access | 110 (USER) | PC_BR1 |
| e0/2~ | (예비 단말) | access | 110 | — |

### BR2-RTR01 (L3 라우터 · Loopback0 10.255.0.7 · 지사2 GW · OSPF area2 stub)
| 포트 | 상대 | 유형 | IP | description |
|---|---|---|---|---|
| e0/0 | HQ-EDGE01 | routed L3 (OSPF area2) | 10.255.1.6/30 | To_HQ-EDGE01_e1/1 |
| e0/1 | BR2-SW01 | L2 트렁크(802.1Q 서브인터페이스) | — | To_BR2-SW01_e0/0 |
| e0/1.120 | (사용자 VLAN 120) | subif | 10.3.10.1/26 | BR2_USER_GW |
| e0/1.199 | (관리 VLAN 199) | subif | 10.3.99.1/27 | BR2_MGMT_GW |

### BR2-SW01 (L2 · 지사2 액세스)
| 포트 | 상대 | 유형 | VLAN | description |
|---|---|---|---|---|
| e0/0 | BR2-RTR01 | L2 trunk | 120,199 | To_BR2-RTR01_e0/1 |
| e0/1 | 테스트 호스트 | access | 120 (USER) | PC_BR2 |
| e0/2~ | (예비 단말) | access | 120 | — |

---

## 배선 요약 (GNS3에서 연결할 20개 링크)
| # | A 장비:포트 | B 장비:포트 | 유형 |
|---|---|---|---|
| 1 | HQ-CORE01:e0/0 | HQ-CORE02:e0/0 | L3 |
| 2 | HQ-DIST01:e0/0 | HQ-CORE01:e0/1 | L3 |
| 3 | HQ-DIST01:e0/1 | HQ-CORE02:e0/1 | L3 |
| 4 | HQ-DIST02:e0/0 | HQ-CORE01:e0/2 | L3 |
| 5 | HQ-DIST02:e0/1 | HQ-CORE02:e0/2 | L3 |
| 6 | HQ-DIST01:e0/2 | HQ-DIST02:e0/2 | L2 (Po1) |
| 7 | HQ-DIST01:e0/3 | HQ-DIST02:e0/3 | L2 (Po1) |
| 8 | HQ-ACC01:e0/0 | HQ-DIST01:e1/0 | L2 trunk |
| 9 | HQ-ACC01:e0/1 | HQ-DIST02:e1/0 | L2 trunk |
| 10 | HQ-ACC02:e0/0 | HQ-DIST01:e1/1 | L2 trunk |
| 11 | HQ-ACC02:e0/1 | HQ-DIST02:e1/1 | L2 trunk |
| 12 | HQ-ACC03:e0/0 | HQ-DIST01:e1/2 | L2 trunk |
| 13 | HQ-ACC03:e0/1 | HQ-DIST02:e1/2 | L2 trunk |
| 14 | HQ-EDGE01:e0/0 | HQ-CORE01:e0/3 | L3 |
| 15 | HQ-EDGE01:e0/1 | HQ-CORE02:e0/3 | L3 |
| 16 | HQ-EDGE01:e0/2 | Internet(NAT 노드) | L3 (NAT outside) |
| 17 | HQ-EDGE01:e0/3 | DMZ 서버 | L3 |
| 18 | HQ-EDGE01:e1/0 | BR1-RTR01:e0/0 | L3 WAN |
| 19 | HQ-EDGE01:e1/1 | BR2-RTR01:e0/0 | L3 WAN |
| 20 | BR1-RTR01:e0/1 | BR1-SW01:e0/0 | L2 trunk |
| 21 | BR2-RTR01:e0/1 | BR2-SW01:e0/0 | L2 trunk |

> 링크 6·7은 EtherChannel(Po1) 2-member라 물리 링크는 21개(A2 표의 논리 20 + Po member 1개).

<!-- A3 구축 시 이 표대로 GNS3 배선. config는 이 포트 번호를 그대로 사용. -->
