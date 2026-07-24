# 라우팅 & 이중화 설계

> Track A1. 프로토콜 선택과 이중화 방식을 근거와 함께 기록. 면접 단골 질문 영역.

## 1. 라우팅 설계 — OSPF 멀티 area

### Area 구성
```
        [인터넷] ─ NAT/PAT ─ [HQ 방화벽/엣지] ← default-information originate
                                    │ (ABR)
        ┌──────────── Area 0 (본사 backbone) ────────────┐
        │        Core-SW1/2 ─ Dist-SW1/2 ─ Access(L3)     │
        └───────┬──────────────────────────────┬─────────┘
         WAN링크(ABR)                    WAN링크(ABR)
     Area 1 = BR1 (totally stubby)   Area 2 = BR2 (totally stubby)
```

| 항목 | 설계 | 근거 |
|---|---|---|
| IGP | OSPF 단일 도메인 | 표준, CCNA 자산 활용 |
| Area 0 | 본사 전체(Core·Dist·Access L3) + WAN 링크의 본사측 | backbone은 모든 area의 중심 |
| Area 1 / 2 | 지사1 / 지사2, **totally stubby area** | 지사는 출구가 하나 → 상세경로 대신 default만 수신(테이블 경량화) |
| ABR | HQ 엣지(지사 방향 라우터) | 영역 경계 + totally stubby area에 default 주입 |
| 경로 요약 | ABR에서 본사=`10.1.0.0/16`, 지사=`10.2.0.0/16`·`10.3.0.0/16` | 사이트별 /16 배분 덕에 한 줄로 요약 |
| router-id | 각 장비 Loopback0 (`10.255.0.x`) | 안정적 RID |

### 인터넷 / default route
- **중앙 집중형(백홀)**: 모든 인터넷 트래픽은 본사 엣지로 모여 NAT/PAT 후 인터넷으로. 지사도 본사를 거쳐 나감.
- 엣지가 `default-information originate`로 OSPF에 default(`0.0.0.0/0`) 주입 → 내부 전 장비가 "모르는 목적지=인터넷=엣지로".
- 지사(totally stubby)는 ABR이 주는 default로 본사 방향 → 본사에서 인터넷.

### 설계 근거 (rationale)
- **멀티 area 채택**: 멀티area·ABR·스텁·요약·default 주입을 한 번에 시연 → 설계 성숙도 어필.
- **지사 = totally stubby**: 출구가 본사 하나뿐이라 상세 경로 불필요, default만으로 충분 → 라우팅 테이블·자원 절약.
- **중앙 집중형 인터넷(백홀)**: 보안·정책·로그를 본사 한 곳에 일원화(방화벽 중복 제거). *단점*: 헤어핀 지연·WAN 대역 소모. *대안*: 로컬 브레이크아웃(SD-WAN/SASE) — 본 프로젝트는 랩 단순화(인터넷 출구 1개) + 정통 설계 이유로 백홀 채택.

## 2. 이중화 설계 (VRRP + MSTP + Port-Channel)

> **2026-07-23 갱신**: 벤더 전환(Cisco → Arista EOS)에 따라 Cisco 독점 기능을 표준 대응물로 교체.
> **논리(이중화 구조·부하분산 의도)는 그대로 유지**하고 프로토콜만 바꿨다.
>
> | 기존 (Cisco) | 변경 (Arista EOS) | 성격 |
> |---|---|---|
> | HSRP | **VRRP** | Cisco 독점 → IEEE/IETF 표준(RFC 5798) |
> | Rapid-PVST+ | **MSTP** | Cisco 독점 → IEEE 802.1s 표준 |
> | EtherChannel(LACP) | **Port-Channel(LACP)** | 명칭 차이. LACP(802.3ad)는 동일 표준 |

### 계층별 L2/L3 경계
- **Access ↔ Distribution**: L2 (802.1Q 트렁크 + MSTP). VLAN은 여기까지 L2로 존재.
- **Distribution**: VRRP/SVI로 게이트웨이 종단(L3 경계). VLAN 서브넷을 OSPF에 광고.
- **Distribution ↔ Core**: L3 라우티드(OSPF).
- **Core**: 순수 L3 백본(`no switchport` routed port).

### 황금 규칙: VLAN별 **VRRP Master = STP Root** 정렬 + 부하분산
| 스위치 | 담당 VLAN | MST 인스턴스 | 역할 |
|---|---|---|---|
| HQ-DIST01 | 10, 20, 30, 40, 99 | **instance 1** | VRRP Master + MST1 Root / 나머지엔 Backup·Secondary root |
| HQ-DIST02 | 45, 50, 100, 666 | **instance 2** | VRRP Master + MST2 Root / 나머지엔 Backup·Secondary root |

- 두 Dist가 각각 절반 VLAN의 Master를 맡아 **둘 다 능동적으로 트래픽 처리**(한 대 idle 방지).
- **정렬의 이유**: L2 경로(STP root 방향)와 L3 게이트웨이(VRRP Master)가 어긋나면, 트래픽이
  Dist01까지 갔다가 Po1을 건너 Dist02로 되돌아가는 **비대칭·우회 경로**가 생긴다. 둘을 같은 장비로
  맞추면 상면 트래픽이 최단 경로로 흐른다.

### VRRP
- 게이트웨이 = 각 서브넷 `.1`(가상 IP). Master 우선순위 **110 + preempt**(복구 후 탈환), Backup 100(기본).
- VRID = VLAN ID 사용(가독성). VLAN 666처럼 255를 넘는 VLAN도 **VRID는 별도 범위(1~255)**이므로
  그대로 쓸 수 없다 → **VLAN 666은 VRID 66**으로 매핑한다. *(HSRPv2는 4095까지 지원했으나 VRRP는 8비트)*
- (선택) 업링크 track → 업링크 장애 시 우선순위 감소로 Master 양보.

> **HSRP → VRRP 채택 근거**: ① 표준 프로토콜이라 멀티벤더 환경에서 그대로 통용됨(포트폴리오의
> "벤더 중립" 서사와 일치) ② HSRP와 개념·설정이 1:1 대응(가상IP/우선순위/preempt)이라 CCNA 자산이
> 그대로 전이됨 ③ Arista 고유의 **VARP**(양쪽 동시 Active)도 후보였으나, Active/Standby 개념과
> "Master=Root 정렬" 서사가 사라져 설계 의도를 설명하기 어려워지므로 제외.

### STP — MSTP (802.1s), 2 인스턴스
- 모드: `spanning-tree mode mstp` (EOS 기본값).
- 리전: name `KHTECH`, revision `1`. **모든 스위치에서 완전히 동일해야 함**(불일치 시 서로 다른 리전으로 인식).
- 인스턴스 매핑: `instance 1 → vlan 10,20,30,40,99` / `instance 2 → vlan 45,50,100,666`
- Root: DIST01이 instance 1에 priority `8192`(root), instance 2에 `16384`(secondary). DIST02는 반대.
- Access 단말 포트: `spanning-tree portfast` + `spanning-tree bpduguard enable`.
- *채택 근거*: 설계상 필요한 트리는 **"DIST01이 root인 그룹"과 "DIST02가 root인 그룹" 단 2개**뿐이다.
  Rapid-PVST+는 같은 모양의 트리를 VLAN 수(9개)만큼 중복 계산하지만, MSTP는 인스턴스 2개로 끝난다.
  → **설계 의도와 구현이 1:1로 대응**하고, VLAN이 늘어도 트리 수가 늘지 않아 확장성이 좋다.
  또한 802.1s 표준이자 Arista 기본값이라 벤더 중립.
- *함정(A4 트러블슈팅 소재)*: 리전 name/revision/VLAN 매핑이 한 글자라도 다르면 인스턴스가 어긋나
  의도한 부하분산이 깨진다. `show spanning-tree mst configuration`으로 리전 일치 여부를 검증할 것.

### Port-Channel (LACP)
- Dist01↔Dist02 상호연결(Po1, 2-member) → 대역폭↑ + 단일 링크 장애 시 STP 재수렴 없이 유지.
- EOS 설정: 물리 포트에 `channel-group 1 mode active`(LACP active), 논리 인터페이스는 `interface Port-Channel1`.
- 포트 단위 배치는 A2(물리 설계) 및 `interface-map.md`에서 확정.

> **MLAG 미채택 근거**: Arista의 대표 기능인 MLAG(두 스위치를 한 대처럼 보이게 해 Access가 양쪽에
> 동시 업링크)를 쓰면 STP 차단 포트가 사라져 대역폭이 2배가 된다. 그러나 ① MLAG는 VARP와 짝을 이루는
> 설계라 위 VRRP 결정과 충돌하고 ② A1/A2에서 세운 STP·게이트웨이 이중화 서사(황금 규칙)가 통째로
> 사라진다. **본 프로젝트는 "이중화 원리를 이해하고 설계했다"를 보이는 게 목적**이므로 정통 구성을
> 택했다. MLAG는 향후 선택 과제(C1 이후 심화 데모)로 남긴다.

## 장애 대응 목표
- 링크/게이트웨이 장애 시 failover 시간 목표: TODO (A4에서 측정)
- 검증: 지속 ping 중 HSRP failover·EtherChannel 링크 down·STP 재수렴 관찰 (runbook/failure-scenarios.md).
