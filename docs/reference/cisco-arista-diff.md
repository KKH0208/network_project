# Cisco ↔ Arista(EOS) 차이 치트시트

> 이 프로젝트는 원래 Cisco(IOL) 기준으로 설계했다가 **Arista cEOS**로 전환했다(근거: `journey.md` 2026-07-20).
> 전환 과정과 이후 실장비 구축에서 마주친 **CLI·플랫폼·동작 차이**를 한 곳에 모은 조회용 문서다.
>
> - **설계 전환의 서사·근거**는 `journey.md`와 `docs/design/routing-redundancy.md`.
> - **baseline config 전환 요약**은 `configs/baseline/README.md`(프로토콜/플랫폼/문법 3층위).
> - 이 문서는 그 둘을 보완하는 **"빠른 조회 + 실장비에서 실제로 데인 함정"** 모음이다.
>   각 항목에 발견 경위(커밋/journey 날짜)를 함께 남겨 면접에서 "왜/어떻게 알았나"에 답할 수 있게 한다.

---

## 1. 기본 생성 VLAN

| | Cisco IOS | Arista EOS |
|---|---|---|
| 기본 VLAN | VLAN **1, 1002, 1003, 1004, 1005** | VLAN **1** 하나뿐 |
| 1002~1005 정체 | FDDI·Token Ring 레거시(fddi/token-ring/fddinet/trnet-default) | **없음** — EOS는 레거시 잔재를 안 만듦 |

- Cisco의 1002~1005는 1990년대 FDDI/Token Ring 잔재로, 요즘은 안 쓰지만 하위호환으로 계속 자동 생성된다.
- **cEOS엔 이 4개가 존재하지 않으므로** 트렁크 `allowed vlan` 계산이나 정리에서 신경 쓸 필요가 없다.
- VLAN 1은 양쪽 다 기본 존재 → 보안상 트렁크 `allowed vlan`에서 제외하는 게 정석(우리 baseline이 이미 그렇게 함).

---

## 2. 프로토콜 대응물 (Cisco 독점 → 업계 표준)

| 기존 (Cisco) | 채택 (Arista/표준) | 메모 |
|---|---|---|
| HSRP | **VRRP** (RFC 5798) | 가상IP/우선순위/preempt 개념 1:1 대응 |
| Rapid-PVST+ | **MSTP** (IEEE 802.1s) | VLAN 9개 → **인스턴스 2개**로 축약(설계 의도와 1:1) |
| EtherChannel | **Port-Channel** | LACP(802.3ad) 동일 표준, 명칭만 다름 |

**★ VRRP VRID는 8비트(1~255)** — HSRPv2는 그룹 번호를 4095까지 지원했지만 VRRP는 불가.
→ **VLAN 666은 VRID 66으로 매핑**했다. "VRID = VLAN ID" 가독성 규칙의 유일한 예외.
*(단순 문법 번역이 아니라 프로토콜 스펙 차이까지 확인해야 함을 보여주는 사례.)*

---

## 3. 플랫폼 차이 (컨테이너·이미지 구조)

| 항목 | Cisco IOL | Arista cEOS |
|---|---|---|
| 인터페이스 넘버링 | `Ethernet0/0`, `Ethernet1/0` (슬롯/포트) | `Ethernet1`, `Ethernet5` (평면 번호) |
| 첫 포트 | `Ethernet0/0` | **`Ethernet0` 없음** — `eth0`은 `Management0`으로, 데이터는 `Ethernet1`부터 |
| L2/L3 구분 | L2 이미지 / L3 이미지 별도 | **단일 이미지** + `no switchport`로 역할 결정 |
| IP 라우팅 | 라우터는 기본 on | **기본 off** → L3 장비는 `ip routing` 명시 필수 |
| SSH 키 | `crypto key generate rsa` 사전 실행 | **불필요** (EOS가 자동 생성) |

- 인터페이스 변환식: `Et = 슬롯×4 + 포트 + 1` (상세: `docs/design/interface-map.md`).

---

## 4. 문법 표기

| 기존 (Cisco) | 변경 (EOS) |
|---|---|
| `ip address 10.1.10.2 255.255.255.192` | `ip address 10.1.10.2/26` (prefix 표기) |
| `deny ip any 10.1.45.0 0.0.0.63` (와일드카드) | `deny ip any 10.1.45.0/26` (prefix) |
| `ip access-list extended NAME` | `ip access-list NAME` + 시퀀스 번호 |
| `area 1 stub no-summary` | `area 0.0.0.1 stub no-summary` (dotted 표기) |
| `switchport trunk encapsulation dot1q` | 불필요 (EOS는 dot1q만 지원) |
| `line vty 0 4` + `access-class` | `management ssh` + `ip access-group` |
| `ip default-gateway <gw>` | `ip route 0.0.0.0/0 <gw>` (EOS에 default-gateway 없음) |

---

## 5. ★ 실장비에서 실제로 데인 함정 (구축 중 발견)

> 아래는 문서만 봐선 몰랐고, cEOS에 직접 붙여 구축하다 확인한 것들. 발견 경위를 함께 남긴다.

### 5.1 `enable secret` 거부 → `enable password`
- **증상**: `enable secret qwe123` 입력 시 `% Invalid input`.
- **원인**: cEOS는 `enable secret` 문법을 지원하지 않는다. `enable password`를 쓴다.
- **주의**: `username ... secret`의 `secret`은 **EOS에서도 유효**하므로 유지. (enable 쪽만 다름)
- 발견: `journey.md` 2026-07-25, 커밋 `c80e1c3`.

### 5.2 NAT 데이터플레인 없음 → GNS3 NAT 클라우드 위임
- **증상**: `ip nat source dynamic ... overload`가 `% Invalid input`. `ip ?` 목록에 `nat` 서브커맨드 자체가 없음.
- **원인**: 문법 오류가 아니라 **cEOS-lab 이미지에 NAT 데이터플레인 에이전트가 아예 없음**(공식 문법과 우리 입력이 일치했음 → syntax 배제).
- **대응**: EDGE01은 라우팅(OSPF ABR)·ACL만 담당하고, 실제 주소변환은 **GNS3 NAT 노드(`192.168.122.1`)**가 시뮬레이션 바깥에서 처리(대안 A 채택).
- 발견: `journey.md` 2026-07-26. 상세: `docs/runbook/build-order.md` §6.

### 5.3 VRRP 문법 신형/구형 분기 (구축 시 검증할 것)
- EOS 4.22 전후로 VRRP CLI가 바뀌었다. 우리 baseline은 **신형** 기준.
  - 신형: `vrrp 10 ipv4 10.1.10.1` / `vrrp 10 priority-level 110`
  - 구형: `vrrp 10 ip 10.1.10.1` / `vrrp 10 priority 110`
- **장비에서 `vrrp 10 ?`로 확인** 후 구형이면 교체. (Dist01/02 구축 시 다음 관문)
- 근거: `journey.md` 2026-07-23 / 2026-07-25.

### 5.4 콘솔 붙여넣기 라인 드랍
- **증상**: 여러 줄을 한 번에 빠르게 붙여넣으면 `docker exec -it Cli` 콘솔이 못 따라가 명령이 씹히거나 순서가 꼬임(예: `router ospf 1` 진입이 씹혀 인터페이스 모드에 갇힌 채 `network` 문 전체가 `% Invalid input`).
- **대응**: **인터페이스/섹션 단위로 끊어서** 붙여넣고, 프롬프트가 기대한 모드로 바뀌었는지 확인 후 다음 블록.
- 발견: `journey.md` 2026-07-26.

### 5.5 ACL `remark`도 시퀀스 번호를 차지
- **증상**: `remark`를 번호 없이 넣으면 자동배정(첫 줄이면 10)되는데, 바로 다음 줄에 명시적 `10 ...`을 치면 `% Error: Duplicate sequence number`.
- **대응**: remark에 **전용 시퀀스 번호**(5/25/55 등 규칙 사이 여유값)를 명시 부여.
- 발견: `journey.md` 2026-07-26.

---

## 참고 (cross-reference)
- 설계 전환 서사·근거: `journey.md`(2026-07-20 벤더 전환), `docs/design/routing-redundancy.md` §2
- baseline 전환 요약(3층위): `configs/baseline/README.md`
- cEOS 운용 수칙(부팅 대기·docker exec·write·종료 순서·rsyslog): `CLAUDE.md`, `docs/runbook/troubleshooting.md`
- 인터페이스 넘버링 변환: `docs/design/interface-map.md`
