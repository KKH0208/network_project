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

## 2. 이중화 설계 (HSRP + RSTP + EtherChannel)

### 계층별 L2/L3 경계
- **Access ↔ Distribution**: L2 (802.1Q 트렁크 + RSTP + EtherChannel). VLAN은 여기까지 L2로 존재.
- **Distribution**: HSRP/SVI로 게이트웨이 종단(L3 경계). VLAN 서브넷을 OSPF에 광고.
- **Distribution ↔ Core**: L3 라우티드(OSPF, EtherChannel L3 가능).
- **Core**: 순수 L3 백본.

### 황금 규칙: VLAN별 **HSRP Active = STP Root** 정렬 + 부하분산
| 스위치 | 담당 VLAN | 역할 |
|---|---|---|
| HQ-DIST01 | 10, 20, 30, 40, 99 | HSRP Active + STP Root(primary) / 나머지엔 Standby·Secondary |
| HQ-DIST02 | 45, 50, 100, 666 | HSRP Active + STP Root(primary) / 나머지엔 Standby·Secondary |

- 두 Dist가 각각 절반 VLAN의 Active를 맡아 **둘 다 능동적으로 트래픽 처리**(한 대 idle 방지).

### HSRP
- 게이트웨이 = 각 서브넷 `.1`(VIP). Active 우선순위 **110 + preempt**(복구 후 탈환), Standby 100(기본).
- (선택) 업링크 track → 업링크 장애 시 우선순위 감소로 Active 양보.

### STP — Rapid-PVST+ (RSTP)
- 모드: `spanning-tree mode rapid-pvst` (VLAN별 RSTP).
- Root: 위 표대로 Dist01/Dist02가 담당 VLAN에 `root primary`, 상대 VLAN엔 `root secondary`.
- Access 단말 포트: `portfast` + `BPDU guard`.
- *채택 근거*: VLAN 9개로 소규모 → VLAN별 트리로 HSRP와 root 정렬이 자연스러움. MSTP는 대규모 VLAN용이라 여기선 복잡도만 증가.
- *RSTP 이점(vs STP)*: 수렴 30~50초 → 수초 이내(Alternate 포트·proposal/agreement·edge 포트·각 스위치 BPDU 생성).

### EtherChannel (LACP)
- Dist01↔Dist02 상호연결, 링크 이중화 구간(Access↔Dist 이중 링크 등)을 LACP 번들 → 대역폭↑ + 단일 링크 장애 시 STP 재수렴 없이 유지.
- 포트 단위 배치는 A2(물리 설계)에서 확정.

## 장애 대응 목표
- 링크/게이트웨이 장애 시 failover 시간 목표: TODO (A4에서 측정)
- 검증: 지속 ping 중 HSRP failover·EtherChannel 링크 down·STP 재수렴 관찰 (runbook/failure-scenarios.md).
