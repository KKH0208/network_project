# 인터페이스 포트 맵 (A3 구축 바인딩)

> Track A3. A2 링크 맵(20개)을 **Arista cEOS 실제 인터페이스 번호**에 바인딩하고,
> /30 링크의 양쪽 IP·description을 확정한다. GNS3에서 노드를 이 표대로 배선하고,
> `configs/baseline/*.cfg`는 이 포트 번호를 그대로 사용한다.
>
> **2026-07-23 갱신**: 벤더 전환(Cisco IOL → Arista cEOS)에 따라 포트 넘버링을 전면 재바인딩.

## cEOS 인터페이스 넘버링 전제

- Arista cEOS는 **슬롯 개념 없이 평면 번호**를 쓴다 → `Ethernet1`, `Ethernet2`, `Ethernet3` …
  (Cisco IOL의 `Ethernet0/0`, `Ethernet1/0` 같은 `슬롯/포트` 표기가 아님)
- **`Ethernet0`은 존재하지 않는다.** 컨테이너의 `eth0`은 GNS3 템플릿의 `MGMT_INTF=eth0` 설정에 의해
  **`Management0`**(관리 전용)으로 매핑되고, 데이터 포트는 `Ethernet1`부터 시작한다.
- GNS3 Docker 템플릿의 **Adapters 수 = 데이터 포트 수 + 1(관리용)**. 본 설계는 최대 8데이터포트를 쓰므로
  모든 노드 **Adapters = 9**로 통일한다.
- 표기: 본 문서·config는 `Et1` = `Ethernet1` 축약 사용.

### IOL → cEOS 포트 변환 규칙

기존 IOL 표기를 그대로 옮긴 결과다. 변환식: `Et번호 = 슬롯 × 4 + 포트 + 1`

| IOL | cEOS | | IOL | cEOS |
|---|---|---|---|---|
| e0/0 | **Et1** | | e1/0 | **Et5** |
| e0/1 | **Et2** | | e1/1 | **Et6** |
| e0/2 | **Et3** | | e1/2 | **Et7** |
| e0/3 | **Et4** | | e1/3 | **Et8** |

### L2/L3 역할 구현 (이미지 구분이 사라짐)

IOL 시절에는 L2 이미지·L3 이미지를 나눠 썼지만, **cEOS는 단일 이미지로 L2·L3를 모두 수행**한다.
(Arista의 "single image" 전략 — 실제 하드웨어 라인업 전체가 동일한 EOS를 씀)

| 역할 | 구현 |
|---|---|
| L2 스위치 (Access, 지사 SW) | 기본 상태(`switchport`) 그대로 사용 |
| L3 라우티드 포트 (Core 백본, Dist 업링크, Edge, 지사 RTR) | 해당 포트에 **`no switchport`** 후 IP 부여 |
| L3 스위치 (Dist) | 업링크는 `no switchport`, Access 방향은 trunk, 게이트웨이는 SVI(`interface Vlan<ID>`) |

> **주의**: EOS는 `ip routing`이 **기본 비활성**이다. L3 동작이 필요한 장비(Core/Dist/Edge/지사 RTR)는
> 반드시 전역에서 `ip routing`을 켜야 한다. (2026-07-22 실습에서 이걸 놓쳐 PC 간 통신이 안 됐던 이력 있음)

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

### 외부·DMZ 세그먼트
| 세그먼트 | 서브넷 | EDGE01 IP | 비고 |
|---|---|---|---|
| Internet (NAT outside) | GNS3 NAT 노드 대역 | DHCP 또는 static | GNS3 `NAT` 노드는 기본 `192.168.122.0/24` DHCP 게이트웨이 `.1` 제공. static 시 `192.168.122.2` |
| DMZ | `172.16.1.0/24` | `172.16.1.1` (GW) | 내부 `10/8`과 대역 분리로 격리 가시화. 웹서버 `172.16.1.10`, 메일 `172.16.1.20` |

> **DMZ 대역 선정 근거**: 사내 `10.0.0.0/8`과 완전히 다른 `172.16.1.0/24`를 써서 "DMZ는 내부가 아니다"를 주소로 드러낸다. ACL·NAT 정책에서도 목적지 구분이 쉬움.

## OOB 관리망 (Management0, `192.168.56.0/24`)

> 2026-07-24 Ansible PoC에서 확정. Ansible 컨트롤러(WSL)는 이 대역에서 각 장비의 `Management0`으로 SSH 접속한다.

데이터 평면과 분리된 **OOB(out-of-band)** 관리망이라, A4 장애 테스트에서 데이터 링크가 죽어도 관리 접속이 유지된다.
대역은 GNS3 VM host-only(`192.168.56.0/24`)를 그대로 쓴다. GNS3에서는 **배선 전용 host-only 어댑터**에
Cloud를 물려 연결한다(주력 어댑터 겸용 금지 — `docs/runbook/troubleshooting.md` 2026-07-24 참조).

- **고정 IP는 `.11~.23`만 사용** (`.101~`은 VirtualBox DHCP 풀 → 충돌 회피). `.1`=Windows, `.102`=GNS3 VM.
- 각 baseline config의 `VTY-MGMT` ACL이 시퀀스 `5`로 이 대역(`192.168.56.0/24`)을 허용한다.
- `Management0`은 기본 VRF에 두고 OSPF에 광고하지 않는다 (`passive-interface default`로 자동 격리).

| 장비 | Management0 | 매핑 근거 |
|---|---|---|
| HQ-CORE01 | `192.168.56.11/24` | Loopback0 `.1` + 10 |
| HQ-CORE02 | `192.168.56.12/24` | `.2` + 10 |
| HQ-DIST01 | `192.168.56.13/24` | `.3` + 10 |
| HQ-DIST02 | `192.168.56.14/24` | `.4` + 10 |
| HQ-EDGE01 | `192.168.56.15/24` | `.5` + 10 |
| BR1-RTR01 | `192.168.56.16/24` | `.6` + 10 |
| BR2-RTR01 | `192.168.56.17/24` | `.7` + 10 |
| HQ-ACC01 | `192.168.56.18/24` | L2 (순차) |
| HQ-ACC02 | `192.168.56.19/24` | L2 |
| HQ-ACC03 | `192.168.56.20/24` | L2 |
| BR1-SW01 | `192.168.56.21/24` | L2 |
| BR2-SW01 | `192.168.56.22/24` | L2 |

> L3 장비(`.11~.17`)는 Loopback0 마지막 옥텟 + 10으로 매핑(주소만 봐도 장비 식별). L2 스위치는 `.18~.22` 순차.
> Ansible `inventory`의 `ansible_host`가 이 값들이 된다.

---

## 장비별 포트 맵

### HQ-CORE01 (L3 백본 · Loopback0 10.255.0.1)
| 포트 | 상대 | 유형 | IP | description |
|---|---|---|---|---|
| Et1 | HQ-CORE02 | routed L3 (OSPF) | 10.255.2.1/30 | To_HQ-CORE02_Et1 |
| Et2 | HQ-DIST01 | routed L3 (OSPF) | 10.255.2.6/30 | To_HQ-DIST01_Et1 |
| Et3 | HQ-DIST02 | routed L3 (OSPF) | 10.255.2.14/30 | To_HQ-DIST02_Et1 |
| Et4 | HQ-EDGE01 | routed L3 (OSPF) | 10.255.2.22/30 | To_HQ-EDGE01_Et1 |

### HQ-CORE02 (L3 백본 · Loopback0 10.255.0.2)
| 포트 | 상대 | 유형 | IP | description |
|---|---|---|---|---|
| Et1 | HQ-CORE01 | routed L3 (OSPF) | 10.255.2.2/30 | To_HQ-CORE01_Et1 |
| Et2 | HQ-DIST01 | routed L3 (OSPF) | 10.255.2.10/30 | To_HQ-DIST01_Et2 |
| Et3 | HQ-DIST02 | routed L3 (OSPF) | 10.255.2.18/30 | To_HQ-DIST02_Et2 |
| Et4 | HQ-EDGE01 | routed L3 (OSPF) | 10.255.2.26/30 | To_HQ-EDGE01_Et2 |

### HQ-DIST01 (L3 스위치 · Loopback0 10.255.0.3 · **VRRP Master** VLAN 10/20/30/40/99)
| 포트 | 상대 | 유형 | IP/VLAN | description |
|---|---|---|---|---|
| Et1 | HQ-CORE01 | routed L3 (OSPF) | 10.255.2.5/30 | To_HQ-CORE01_Et2 |
| Et2 | HQ-CORE02 | routed L3 (OSPF) | 10.255.2.9/30 | To_HQ-CORE02_Et2 |
| Et3 | HQ-DIST02 | L2 trunk · **Po1** (LACP) | — | To_HQ-DIST02_Et3_Po1 |
| Et4 | HQ-DIST02 | L2 trunk · **Po1** (LACP) | — | To_HQ-DIST02_Et4_Po1 |
| Et5 | HQ-ACC01 | L2 trunk | — | To_HQ-ACC01_Et1 |
| Et6 | HQ-ACC02 | L2 trunk | — | To_HQ-ACC02_Et1 |
| Et7 | HQ-ACC03 | L2 trunk | — | To_HQ-ACC03_Et1 |

- SVI: 전 부서 VLAN(10/20/30/40/45/50/99/100/666) 게이트웨이 `.1`(**VRRP VIP**). Loopback0은 별도.

### HQ-DIST02 (L3 스위치 · Loopback0 10.255.0.4 · **VRRP Master** VLAN 45/50/100/666)
| 포트 | 상대 | 유형 | IP/VLAN | description |
|---|---|---|---|---|
| Et1 | HQ-CORE01 | routed L3 (OSPF) | 10.255.2.13/30 | To_HQ-CORE01_Et3 |
| Et2 | HQ-CORE02 | routed L3 (OSPF) | 10.255.2.17/30 | To_HQ-CORE02_Et3 |
| Et3 | HQ-DIST01 | L2 trunk · **Po1** (LACP) | — | To_HQ-DIST01_Et3_Po1 |
| Et4 | HQ-DIST01 | L2 trunk · **Po1** (LACP) | — | To_HQ-DIST01_Et4_Po1 |
| Et5 | HQ-ACC01 | L2 trunk | — | To_HQ-ACC01_Et2 |
| Et6 | HQ-ACC02 | L2 trunk | — | To_HQ-ACC02_Et2 |
| Et7 | HQ-ACC03 | L2 trunk | — | To_HQ-ACC03_Et2 |

### HQ-ACC01 (L2 · 단말 수용: PROD/SALES)
| 포트 | 상대 | 유형 | VLAN | description |
|---|---|---|---|---|
| Et1 | HQ-DIST01 | L2 trunk (uplink) | all | To_HQ-DIST01_Et5 |
| Et2 | HQ-DIST02 | L2 trunk (uplink) | all | To_HQ-DIST02_Et5 |
| Et3 | 테스트 호스트 | access | 30 (PROD) | PC_PROD |
| Et4 | 테스트 호스트 | access | 10 (SALES) | PC_SALES |
| Et5~ | (예비 단말) | access | 배정 시 | — |

### HQ-ACC02 (L2 · 단말 수용: DEV/GA/HR-FIN)
| 포트 | 상대 | 유형 | VLAN | description |
|---|---|---|---|---|
| Et1 | HQ-DIST01 | L2 trunk (uplink) | all | To_HQ-DIST01_Et6 |
| Et2 | HQ-DIST02 | L2 trunk (uplink) | all | To_HQ-DIST02_Et6 |
| Et3 | 테스트 호스트 | access | 20 (DEV) | PC_DEV |
| Et4 | 테스트 호스트 | access | 45 (HR-FIN) | PC_HRFIN |
| Et5 | 테스트 호스트 | access | 40 (GA) | PC_GA |

### HQ-ACC03 (L2 · 단말 수용: EXEC/SERVER/GUEST)
| 포트 | 상대 | 유형 | VLAN | description |
|---|---|---|---|---|
| Et1 | HQ-DIST01 | L2 trunk (uplink) | all | To_HQ-DIST01_Et7 |
| Et2 | HQ-DIST02 | L2 trunk (uplink) | all | To_HQ-DIST02_Et7 |
| Et3 | 테스트 호스트 | access | 50 (EXEC) | PC_EXEC |
| Et4 | 서버 (DHCP/DNS/파일) | access | 100 (SERVER) | SRV_FARM |
| Et5 | 게스트 단말 | access | 666 (GUEST) | PC_GUEST |

> **부서 분산 근거**: 9개 부서 VLAN을 3개 Access에 나눠 트렁크·STP·dual-homing을 골고루 시연.
> 모든 Access는 **전 VLAN을 트렁크로 수신**(dual-homing으로 두 Dist에 존재해야 VRRP/STP 이중화 성립).
> access 포트만 대표 VLAN에 배정. MGMT(99)는 각 스위치의 관리 SVI로 사용(단말 미배치).

### HQ-EDGE01 (L3 라우터 · Loopback0 10.255.0.5 · ABR/NAT)
| 포트 | 상대 | 유형 | IP | description |
|---|---|---|---|---|
| Et1 | HQ-CORE01 | routed L3 (OSPF area0) | 10.255.2.21/30 | To_HQ-CORE01_Et4 |
| Et2 | HQ-CORE02 | routed L3 (OSPF area0) | 10.255.2.25/30 | To_HQ-CORE02_Et4 |
| Et3 | Internet (GNS3 NAT) | routed, **NAT outside** | DHCP/`192.168.122.2` | INTERNET_UPLINK |
| Et4 | DMZ 서버 | routed, DMZ GW | 172.16.1.1/24 | DMZ_SEG |
| Et5 | BR1-RTR01 | routed L3 (OSPF area1) | 10.255.1.1/30 | To_BR1-RTR01_Et1 |
| Et6 | BR2-RTR01 | routed L3 (OSPF area2) | 10.255.1.5/30 | To_BR2-RTR01_Et1 |

- 내부 인터페이스(Et1·Et2·Et5·Et6) = **NAT inside**, Et3 = **NAT outside**.

### BR1-RTR01 (L3 라우터 · Loopback0 10.255.0.6 · 지사1 GW · OSPF area1 stub)
| 포트 | 상대 | 유형 | IP | description |
|---|---|---|---|---|
| Et1 | HQ-EDGE01 | routed L3 (OSPF area1) | 10.255.1.2/30 | To_HQ-EDGE01_Et5 |
| Et2 | BR1-SW01 | L2 트렁크(802.1Q 서브인터페이스) | — | To_BR1-SW01_Et1 |
| Et2.110 | (사용자 VLAN 110) | subif | 10.2.10.1/25 | BR1_USER_GW |
| Et2.199 | (관리 VLAN 199) | subif | 10.2.99.1/27 | BR1_MGMT_GW |

> EOS에서 서브인터페이스를 쓰려면 부모 포트가 **routed(`no switchport`)** 여야 하고,
> 각 서브인터페이스에 `encapsulation dot1q vlan <ID>`를 지정한다.

### BR1-SW01 (L2 · 지사1 액세스)
| 포트 | 상대 | 유형 | VLAN | description |
|---|---|---|---|---|
| Et1 | BR1-RTR01 | L2 trunk | 110,199 | To_BR1-RTR01_Et2 |
| Et2 | 테스트 호스트 | access | 110 (USER) | PC_BR1 |
| Et3~ | (예비 단말) | access | 110 | — |

### BR2-RTR01 (L3 라우터 · Loopback0 10.255.0.7 · 지사2 GW · OSPF area2 stub)
| 포트 | 상대 | 유형 | IP | description |
|---|---|---|---|---|
| Et1 | HQ-EDGE01 | routed L3 (OSPF area2) | 10.255.1.6/30 | To_HQ-EDGE01_Et6 |
| Et2 | BR2-SW01 | L2 트렁크(802.1Q 서브인터페이스) | — | To_BR2-SW01_Et1 |
| Et2.120 | (사용자 VLAN 120) | subif | 10.3.10.1/26 | BR2_USER_GW |
| Et2.199 | (관리 VLAN 199) | subif | 10.3.99.1/27 | BR2_MGMT_GW |

### BR2-SW01 (L2 · 지사2 액세스)
| 포트 | 상대 | 유형 | VLAN | description |
|---|---|---|---|---|
| Et1 | BR2-RTR01 | L2 trunk | 120,199 | To_BR2-RTR01_Et2 |
| Et2 | 테스트 호스트 | access | 120 (USER) | PC_BR2 |
| Et3~ | (예비 단말) | access | 120 | — |

---

## 배선 요약 (GNS3에서 연결할 21개 물리 링크)
| # | A 장비:포트 | B 장비:포트 | 유형 |
|---|---|---|---|
| 1 | HQ-CORE01:Et1 | HQ-CORE02:Et1 | L3 |
| 2 | HQ-DIST01:Et1 | HQ-CORE01:Et2 | L3 |
| 3 | HQ-DIST01:Et2 | HQ-CORE02:Et2 | L3 |
| 4 | HQ-DIST02:Et1 | HQ-CORE01:Et3 | L3 |
| 5 | HQ-DIST02:Et2 | HQ-CORE02:Et3 | L3 |
| 6 | HQ-DIST01:Et3 | HQ-DIST02:Et3 | L2 (Po1) |
| 7 | HQ-DIST01:Et4 | HQ-DIST02:Et4 | L2 (Po1) |
| 8 | HQ-ACC01:Et1 | HQ-DIST01:Et5 | L2 trunk |
| 9 | HQ-ACC01:Et2 | HQ-DIST02:Et5 | L2 trunk |
| 10 | HQ-ACC02:Et1 | HQ-DIST01:Et6 | L2 trunk |
| 11 | HQ-ACC02:Et2 | HQ-DIST02:Et6 | L2 trunk |
| 12 | HQ-ACC03:Et1 | HQ-DIST01:Et7 | L2 trunk |
| 13 | HQ-ACC03:Et2 | HQ-DIST02:Et7 | L2 trunk |
| 14 | HQ-EDGE01:Et1 | HQ-CORE01:Et4 | L3 |
| 15 | HQ-EDGE01:Et2 | HQ-CORE02:Et4 | L3 |
| 16 | HQ-EDGE01:Et3 | Internet(NAT 노드) | L3 (NAT outside) |
| 17 | HQ-EDGE01:Et4 | DMZ 서버 | L3 |
| 18 | HQ-EDGE01:Et5 | BR1-RTR01:Et1 | L3 WAN |
| 19 | HQ-EDGE01:Et6 | BR2-RTR01:Et1 | L3 WAN |
| 20 | BR1-RTR01:Et2 | BR1-SW01:Et1 | L2 trunk |
| 21 | BR2-RTR01:Et2 | BR2-SW01:Et1 | L2 trunk |

> 링크 6·7은 Port-Channel(Po1) 2-member라 물리 링크는 21개(A2 표의 논리 20 + Po member 1개).

> **구축 순서 참고**: 현재 GNS3 VM 리소스로는 동시 구동 상한이 약 9노드다(`../runbook/resource-sizing.md`).
> 12노드 전체 동시 구동은 호스트 RAM 증설(32GB) 이후에 가능하므로, A3 구축 중에는
> 백본(Core·Dist) → Access → 지사 순으로 **구간별로 나눠 띄우며** 진행한다.

<!-- A3 구축 시 이 표대로 GNS3 배선. config는 이 포트 번호를 그대로 사용. -->
