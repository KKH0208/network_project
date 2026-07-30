# 보안 설계

> Track A2. 접근통제·격리·관리평면 보호. 각 정책의 근거를 남긴다. (심화 하드닝은 후반 선택)

## 설계 원칙
1. **최소 권한(least privilege)**: 업무에 필요한 방향·포트만 허용, 나머지 default deny.
2. **민감정보 보호**: HR-FIN(인사·재무) 격리.
3. **측면이동(pivot) 방지**: 침해 가능성이 높은 구역(DMZ)·서비스 제공 구역(SERVER)의 내부 방향 접속 차단.
4. **방향성 + stateful**: "A→B 허용"이 "B→A 허용"은 아님. 응답 트래픽은 stateful로 자동 허용.

## 부서 간 접근 정책 매트릭스 (출발 → 목적지)
| 출발 \ 목적지 | HR-FIN | SERVER | MGMT | DMZ | 인터넷 | 일반 타부서 |
|---|---|---|---|---|---|---|
| 일반부서(SALES/DEV/PROD/GA/EXEC) | ✗ | ✓ 필요포트 | ✗ | ✓ | ✓ | ✓ |
| HR-FIN | — | ✓ 필요포트 | ✗ | ✓ | ✓ | ✗ |
| GUEST | ✗ | ✗ | ✗ | ✗ | ✓ | ✗ |
| 관리자 호스트(지정) | ✓ | ✓ | ✓ | ✓ | ✓ | ✓ |
| SERVER | ✗ | — | ✗ | ✗ | 제한 | ✗ |
| DMZ | ✗ | ✗ | ✗ | — | 응답만 | ✗ |
| 인터넷 | ✗ | ✗ | ✗ | ✓ web/mail | — | ✗ |

- 지사(BR1/BR2) 사용자 = "일반부서"와 동일 정책(서버·인터넷은 본사 경유).
- **부서 간 기본 허용(방식 A 채택)**: 협업 통신 허용, 관리 단순. (마이크로세그멘테이션은 미채택)

### 항목별 근거 (rationale)
- **일반부서 → HR-FIN ✗**: 일반 직원이 인사/재무 시스템 접근할 이유 없음 → 급여·개인정보 보호.
- **일반부서 → SERVER ✓ 필요포트만**: 파일(445)·DNS(53)·그룹웨어 등 서비스 포트만 개방(서버 전체 X) → 공격면 축소.
- **모두 → MGMT ✗ (관리자 제외)**: 관리망 접근은 장비 탈취 위험 → 관리평면 격리.
- **HR-FIN → 타부서 ✗**: "타부서→HR-FIN 차단"이 핵심이나 반대 방향도 막아 **양방향 격리** → 감염 시 측면이동 방지.
- **GUEST**: 인터넷만. 내부 자원 접근 이유 전무, 침해돼도 내부 접근 0.
- **관리자 호스트 → 전부 ✓**: 관리 업무상 필요. 단 **지정 점프호스트/관리 워크스테이션만**(Ansible 호스트 포함).
- **SERVER 아웃바운드 대부분 ✗**: 서버는 서비스 제공자 → 먼저 접속할 일 없음. 침해 시 데이터 유출·측면이동 차단. 인터넷은 업데이트 등 제한 허용(C2 방지).
- **DMZ → 내부 전부 ✗**: DMZ는 최고 노출 구역 → 뚫려도 내부 pivot 불가(DMZ의 존재 이유).
- **인터넷 → DMZ web/mail만**: 외부 접근은 공개 서비스로 한정. 내부는 NAT+방화벽으로 직접 진입 불가(응답만 복귀).

## DMZ 설계
- **인터넷 → DMZ**: 웹(80/443)·메일(25) 등 공개 포트만 허용.
- **DMZ → 내부**: 차단(pivot 방지).
- **내부 → DMZ**: 허용(관리·이용).

## 관리평면(Management Plane) 보호 — 장비 하드닝
- SSH만 허용, telnet 차단 (`transport input ssh`).
- VTY 접근 ACL: MGMT/관리자 서브넷 소스만 장비 접속.
- enable secret, 로컬 계정, `exec-timeout`, 로그인 배너, 불필요 서비스 비활성(`no ip http server` 등).
- ★ Ansible이 MGMT 경로로 SSH 접속 → Track B 접점.

## 후반 선택 항목 (핵심 트랙 완성 후)
- AAA(TACACS+/RADIUS), port-security, DHCP snooping, DAI, 802.1X.

## A3 구현 현황 (baseline config)
매트릭스를 원래 **SVI inbound(출발지 기준) ACL**로 구현했으나(반환 트래픽 안 깨짐), **2026-07-29 실장비 검증에서
cEOS-lab이 SVI에 `ip access-group`을 지원하지 않음이 확정**됨(같은 ACL을 라우티드 물리 포트에는 정상 적용 —
SVI 한정 하드웨어 제약). DIST01/02 둘 다 전 VLAN의 SVI를 갖고 있어(VRRP) 부서간 트래픽이 Core를 거치지 않고
같은 Dist 박스 안에서 SVI↔SVI로 로컬 라우팅될 수 있어, ACL을 Core 업링크로 옮기는 우회도 불충분.
→ **모든 호스트 트래픽이 반드시 거치는 Access방향 trunk 포트(Et5/Et6/Et7)에 Port ACL로 이전**,
기존 3개(USER-STD-IN/HRFIN-IN/GUEST-IN)를 규칙에 출발지 서브넷을 명시한 `DIST-ACCESS-IN` 하나로 통합.
DIST01/02 동일 적용(VRRP failover 대비). 상세 근거는 `configs/baseline/HQ-DIST01.cfg` 해당 섹션 주석 참조.

**★2026-07-30 실장비 검증(호스트 ping 테스트)에서 버그 발견 및 수정**: HR-FIN·GUEST의 "타부서 차단"을
`deny ip <출발지> 10.0.0.0/8` 한 줄로 뭉뚱그려 썼는데, 이 대역에 **자기 자신의 게이트웨이 주소도 포함**돼
자기 게이트웨이 핑조차 실패하는 문제였음. 일반부서 규칙처럼 목적지를 서브넷별로 명시하는 방식으로 수정.

| 정책 | 구현 | 위치 |
|---|---|---|
| 일반부서 → HR-FIN·MGMT 차단, HR-FIN 양방향 격리, GUEST 인터넷만 | `DIST-ACCESS-IN` (통합) | HQ-DIST0x Et5/Et6/Et7 in |
| 지사 사용자 → HR-FIN·MGMT 차단(일반부서와 동일 정책) | `BRANCH-ACCESS-IN` | HQ-EDGE01 Et5/Et6 in |
| 인터넷 인바운드 anti-spoofing + 공개서비스만 | `INTERNET-IN` | HQ-EDGE01 e0/2 in |
| DMZ → 내부 차단(pivot 방지) | `DMZ-IN` | HQ-EDGE01 e0/3 in |
| SSH 전용 + VTY 소스 제한 | `VTY-MGMT` | 전 장비 line vty |

**★2026-07-31 발견·수정**: "지사 사용자 = 일반부서와 동일 정책"이라 명시해뒀지만, 지사 트래픽은
Dist의 Core방향 업링크(Et1/Et2)로 들어와 `DIST-ACCESS-IN`(Access방향 Et5~7 전용)을 거치지 않아
실제로는 미차단 상태였음. 지사 트래픽이 반드시 거치는 유일한 지점인 EDGE01의 WAN 포트(Et5/Et6)에
`BRANCH-ACCESS-IN`을 적용해 해결. PC_BR1 → HR-FIN 게이트웨이 ping 차단 확인 완료.

### A4로 이월(심화, stateful 필요)
- **SERVER 아웃바운드 제한**: 서버 응답(DHCP offer·DNS reply 등)을 stateless로 구분하기 어려워 서비스 파손 위험 → reflexive ACL 또는 ZBF로 구현 예정.
- 인터넷 반환 트래픽도 현재 `established`/reply 근사 → 정밀화는 reflexive/ZBF.

<!-- 정책 매트릭스·근거 확정(A2). ACL은 A3 baseline에 구현(위 표), 심화는 A4. -->
