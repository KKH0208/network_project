# configs/baseline — 수동 최초 설정(기준선)

> Track A3. 자동화(Track B) 이전의 **수동 기준선 config**. GNS3에서 이 파일 내용을 콘솔에
> 붙여 넣어 장비를 구축한다. Ansible이 이후 이 상태를 재현·관리하는 "기준(golden)"이 된다.
>
> **2026-07-23 전면 재작성**: 벤더 전환(Cisco IOL → Arista cEOS)에 따라 13개 config를
> **Arista EOS 문법**으로 재작성. 설계 논리는 A1/A2 그대로 유지하고 구현 수단만 교체했다.

## Cisco → Arista 전환 요약

전환은 세 층위로 나뉜다. 상세 근거는 `docs/design/routing-redundancy.md` 참조.
빠른 조회용 차이 치트시트(+실장비 함정 모음)는 `docs/reference/cisco-arista-diff.md`.

### ① 프로토콜 교체 (Cisco 독점 → 업계 표준)
| 기존 | 변경 | 비고 |
|---|---|---|
| HSRP | **VRRP** (RFC 5798) | 가상IP/우선순위/preempt 개념 1:1 대응 |
| Rapid-PVST+ | **MSTP** (IEEE 802.1s) | VLAN 9개 → **인스턴스 2개**로 축약(설계 의도와 1:1) |
| EtherChannel | **Port-Channel** | LACP(802.3ad)는 동일 표준, 명칭만 다름 |

> **★ VRID 제약**: VRRP의 VRID는 8비트(1~255)라 **VLAN 666은 VRID 66으로 매핑**했다.
> HSRPv2는 그룹 번호를 4095까지 지원했으나 VRRP는 불가 — "VRID = VLAN ID" 규칙의 유일한 예외.

### ② 플랫폼 차이
| 기존 (IOL) | 변경 (cEOS) |
|---|---|
| `Ethernet0/0`, `Ethernet1/0` (슬롯/포트) | `Ethernet1`, `Ethernet5` (평면 번호) |
| L2 이미지 / L3 이미지 분리 | **단일 이미지** + `no switchport`로 역할 결정 |
| `line vty 0 4` + `access-class` | `management ssh` + `ip access-group` |
| `ip default-gateway` | `ip route 0.0.0.0/0 <gw>` (EOS에 해당 명령 없음) |
| `crypto key generate rsa` 사전 실행 필요 | **불필요** (EOS는 SSH 키를 자동 생성) |

### ③ 문법 표기
| 기존 | 변경 |
|---|---|
| `ip address 10.1.10.2 255.255.255.192` | `ip address 10.1.10.2/26` |
| `deny ip any 10.1.45.0 0.0.0.63` (와일드카드) | `deny ip any 10.1.45.0/26` (prefix) |
| `ip access-list extended NAME` | `ip access-list NAME` + 시퀀스 번호 |
| `area 1 stub no-summary` | `area 0.0.0.1 stub no-summary` (dotted) |
| `switchport trunk encapsulation dot1q` | 불필요 (EOS는 dot1q만 지원) |

## 공통 규칙
- **인터페이스 번호**: `docs/design/interface-map.md` 기준. `Et1` = `Ethernet1`.
  - `Ethernet0`은 없다. 컨테이너 `eth0`은 `Management0`으로 매핑되고 데이터 포트는 `Ethernet1`부터.
- **OOB 관리(Management0)**: 각 장비는 `Management0`에 `192.168.56.11~.22/24`(장비별 고정)를 갖는다.
  Ansible 컨트롤러(WSL)가 이 OOB 대역에서 SSH 접속하며, `VTY-MGMT` ACL이 시퀀스 `5`로 이 대역을 허용한다.
  노드별 IP 배정·GNS3 배선(전용 host-only 어댑터)은 `interface-map.md`의 OOB 관리망 절 참조.
- **`ip routing`**: EOS는 IP 라우팅이 **기본 비활성**. L3 장비(Core/Dist/Edge/지사RTR)는 반드시 명시.
  순수 L2 장비(Access/지사SW)에는 넣지 않는다.
- **OSPF**: process 1, router-id = Loopback0. /30 링크는 `ip ospf network point-to-point`(DR/BDR 생략, 수렴↑).
- **MST 리전**: name `KHTECH` / revision `1` / instance 매핑이 **본사 5대(DIST01·02, ACC01~03)에서 완전히 동일**해야 한다.
  한 글자라도 다르면 서로 다른 리전으로 인식되어 부하분산이 깨진다. → `show spanning-tree mst configuration`으로 검증.
- **자격증명(중요)**: 아래 값은 **랩 전용 placeholder**다. 실운영·공개 저장소 금지.
  Track B에서 `ansible-vault`/환경변수로 대체한다. (CLAUDE.md 민감정보 규칙)
  - `username netadmin` / `enable secret` = `qwe123` (랩 격리 GNS3 전용)
  - Ansible 접속 계정도 동일 `netadmin` 사용 예정.

## 붙여넣기 전 주의

IOL 시절 필요했던 `crypto key generate rsa` 사전 단계는 **EOS에서 불필요**하다.
대신 다음을 지킨다:

1. **노드 Start 후 1~2분 대기** — cEOS는 컨테이너가 `running`이어도 EOS 에이전트 기동에 시간이 더 걸린다.
   성급히 접속하면 `Authorization denied for command 'enable'`이 발생한다.
2. 접속: `docker exec -it <container_id> Cli` → `enable` → `configure terminal`
3. config 본문 붙여넣기
4. **`write`** — `/mnt/flash`가 영구 볼륨으로 마운트되어 있어야 재생성 후에도 유지된다.

상세 절차는 `docs/runbook/ceos-image-setup.md`, 구축 순서는 `docs/runbook/build-order.md` 참조.

## 검증 필요 항목 (A3 구축 시 확인)

실장비가 아닌 cEOS-lab 환경이라, 아래는 실제로 명령이 수용되는지 확인이 필요하다.

| 항목 | 대상 | 대안 |
|---|---|---|
| **VRRP CLI 문법** | DIST01/02 | EOS 4.22 전후로 문법이 바뀜. 현재 신형(`vrrp 10 ipv4 ...`, `priority-level`) 기준으로 작성. 장비에서 `vrrp 10 ?`로 확인 후 구형(`vrrp 10 ip ...`, `priority`)이면 교체 |
| **NAT 지원 여부** | EDGE01 | cEOS는 커널 포워딩이라 NAT 미지원 가능성. 불가 시 ① GNS3 NAT 클라우드에 위임 ② 엣지만 VyOS/Linux로 대체 |

## 파일 목록
| 파일 | 장비 | 계층 |
|---|---|---|
| HQ-CORE01.cfg / HQ-CORE02.cfg | 코어 | L3 백본 (routed port only) |
| HQ-DIST01.cfg / HQ-DIST02.cfg | 디스트리뷰션 | L3 스위치 (SVI+**VRRP** / **MSTP** root / **Po1**) |
| HQ-ACC01.cfg / HQ-ACC02.cfg / HQ-ACC03.cfg | 액세스 | L2 (dual-homing trunk + MST 리전 참여) |
| HQ-EDGE01.cfg | 엣지 | OSPF ABR / NAT / 인터넷·DMZ ACL |
| BR1-RTR01.cfg / BR1-SW01.cfg | 지사1 | 라우터(router-on-a-stick) + L2 |
| BR2-RTR01.cfg / BR2-SW01.cfg | 지사2 | 라우터(router-on-a-stick) + L2 |
