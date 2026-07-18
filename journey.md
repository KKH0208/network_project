# Journey — 의사결정 & 진행 기록

이 프로젝트의 주요 결정과 진행 상황을 시간순으로 기록한다.
**기록 시점**: 각 Phase 완료 시, 또는 주요 의사결정이 있을 때.
각 엔트리는 `결정 / 근거 / 다음 액션` 형식을 지향한다.

---

## 2026-07-18 — 프로젝트 킥오프 & 전체 계획 수립 (A0)

### 배경
네트워크 엔지니어 취업용 포트폴리오로, 중견기업 네트워크를 직접 설계·구축하고 Ansible로 자동화하는 프로젝트를 시작.
CCNA 학습(2,688줄 정리) 및 Python 자동화(infraops_toolkit) 경험 보유. 실장비·타 벤더 경험은 없음.

### 확정된 6가지 핵심 결정
1. **구동 환경** — Windows GNS3 + **Cisco IOL 이미지**로 구축.
   - *근거*: 개발용 Mac은 M1/8GB라 x86 Cisco 이미지 로컬 구동 부적합. 별도 Windows 데스크탑(16GB)에 GNS3 설치본 존재. IOL은 노드당 ≈100MB로 12~16노드 여유.
   - GNS3 vs PNETLab/EVE-NG/Containerlab/Packet Tracer 비교 후 **GNS3 확정**: 이미 설치됨, Cisco IOL 지원 최광, 실 SSH로 Ansible 완전 연동, 자료 최다. (PNETLab=단일 PC nested VM 부담 / Containerlab=Cisco 이미지 빈약 / Packet Tracer=실 SSH 불가로 자동화 부적합)

2. **장비 벤더** — **Cisco 단일**로 코어 완성 → 여유 시 Arista vEOS 1대로 "벤더 무관 playbook" 데모(선택).
   - *근거*: CCNA 자산 활용, 국내 채용시장 표준. 신입 포트폴리오는 "여러 벤더 얕게"보다 "한 벤더 깊게"가 유리. 멀티벤더는 자동화 단계에서 최소 비용으로 어필하는 게 가성비 최적.

3. **토폴로지 규모** — 가상 중견기업(직원 ≈500, 본사+지사2). **본사 3-tier(Core 이중화/Distribution/Access) + WAN + DMZ/방화벽**.
   - 기술 커버리지: VLAN·Trunk·RSTP·EtherChannel(LACP), Inter-VLAN, OSPF(본사)·WAN(초기 static/VPN), HSRP/VRRP, DHCP·DNS·NAT·ACL, 별도 management VLAN.
   - *근거*: 중견기업 표준형이자 포트폴리오 설득력이 좋은 규모. 16GB로 12~16노드 무난.

4. **Ansible 자동화 로드맵** — 기반접속 → Day-0 프로비저닝(Jinja2) → 서비스 선언적 배포 → **신규장비 온보딩(★하이라이트)** → 백업·drift 점검 → (선택)CI/CD·멀티벤더.
   - 컨트롤러는 Windows(WSL)에 두고 GNS3 장비와 같은 로컬 네트워크에서 실행.
   - *근거*: "단말 추가 시 자동 설정"이라는 핵심 요구를 B4(신규장비 온보딩)로 구체화.

5. **협업 워크플로우** — Mac(Claude와 설계·문서) ↔ **git** ↔ Windows(GNS3·Ansible 실행). 실행 결과는 git으로 회수해 리뷰.
   - *근거*: 두 PC를 네트워크로 직접 연결할 필요 없음. GNS3 작업은 Windows에서, 파일은 git으로 오감. Claude는 실행 결과 파일을 통해서만 상황을 파악하므로 결과물을 반드시 커밋.

6. **저장소 구성** — `network_project`를 자체 GitHub remote를 가진 **독립 git repo**로 구성.
   - *근거*: Desktop/git은 프로젝트별 독립 repo를 모아두는 컨테이너. 형제 프로젝트(infraops_toolkit·home_server·webGame·study_log)와 동일 패턴. 현 위치 유지, 폴더 이동 불필요.

### 포트폴리오 보강 방침
- **기본 포함**: 트러블슈팅/장애 시나리오, 엔드투엔드 검증(VirtualBox 실호스트), 결과 가시화·정량 성과, 설계 근거 문서화.
- **후반 보류(사용자 결정: "핵심만")**: 모니터링 스택, 보안 하드닝 심화, IPv6/QoS — 핵심 트랙 완성 후 여유 시 추가.

### 이번 세션 산출물
- 독립 git repo 초기화 + `.gitignore`
- 디렉토리 구조 스캐폴딩
- 핵심 문서: `CLAUDE.md`, `journey.md`, `README.md`, `docs/roadmap.md`
- 설계/런북 문서 스켈레톤 (`docs/design/`, `docs/runbook/`)

### 다음 액션
- [x] GitHub 원격 저장소 생성 + `git push` → https://github.com/KKH0208/network_project (private)
- [ ] Windows에 Cisco IOL 이미지 확보 상태 확인
- [x] **Phase A1 착수**: 요구사항 분석 → VLAN·IP 주소 설계(VLSM) → 라우팅·이중화 설계 (아래 A1 엔트리 참조)
- [ ] (완성 후) 저장소 public 전환 검토

### 세션 워크플로우 습관 (합의)
이 프로젝트는 상태를 문서(journey.md·CLAUDE.md·설계 문서)와 git에 남기므로, 세션 컨텍스트에 의존하지 않는다.
- **페이즈 경계마다 `/clear` 권장** → 새 세션이 CLAUDE.md(자동 로드) → journey.md → 해당 페이즈 문서로 상태 복원.
  - *근거*: 각 페이즈가 비교적 독립적이고, 긴 세션은 자동 요약(compaction)으로 뉘앙스가 뭉개지고 느려짐. 새 세션이 더 날카로움.
- **페이즈 중에는 유지**: 같은 산출물을 반복 수정 중이거나 디버깅 중일 땐 clear하지 않는다.
- **철칙**: 페이즈를 넘어가기 전, journey.md에 **결론 + "다음 액션"** 을 적고 커밋한 뒤 clear. (이게 핸드오프 장치)
- 시작 시: "journey.md 읽고 A2 시작하자" 한마디로 이어감. (`/clear` 대신 `/compact`도 대안)

---

## 2026-07-18 — Phase A1 완료 (요구사항·논리 설계)

### 확정 결정
1. **회사/규모**: 한빛정밀(가칭), 500명. 본사(서울) 340 + BR1(부산) 100 + BR2(대전) 60.
2. **VLAN 설계**: 사람 부서 6(PROD/SALES/DEV/GA/HR-FIN/EXEC) + 인프라 3(SERVER/MGMT/GUEST).
   - **인사·재무(HR-FIN)를 민감정보 VLAN으로 분리**(방식 B) → A2 ACL 격리 명분.
3. **IP 주소 설계(VLSM, 방식 A)**: 사이트별 /16(`10.1`=HQ, `10.2`=BR1, `10.3`=BR2, `10.255`=인프라).
   - VLAN별 인원에 맞춰 가변 prefix(PROD /25, 대부분 /26, EXEC /27). 3옥텟=VLAN ID로 가독성.
   - *근거*: 사설IP 무비용 → 절약보다 요약·가독성·확장 우선. /16은 "3옥텟=VLAN" 가독성의 대가.
4. **라우팅**: OSPF 멀티 area. Area 0=본사, Area 1/2=지사(**totally stubby**), ABR=HQ-EDGE01.
   - 인터넷 = **중앙 집중형(백홀)**: 지사도 본사 거쳐 NAT/인터넷. 엣지가 `default-information originate`.
   - *근거*: 보안 일원화. 단점 헤어핀 지연, 대안 SD-WAN/SASE 로컬 브레이크아웃.
5. **이중화**: 게이트웨이(HSRP)를 **Distribution**에 배치(Core 표기에서 정정). 
   - **황금 규칙**: VLAN별 HSRP Active = STP Root 정렬 + Dist01/Dist02 부하분산.
   - STP = **Rapid-PVST+(RSTP)** (VLAN 9개 소규모 → MSTP 불필요). EtherChannel=LACP.
6. **장비 인벤토리(예비)**: HQ = Core×2 + Dist×2 + Access×3 + Edge×1, 지사 각 라우터+스위치 → **≈12노드**.

### 산출물 (문서 반영 완료)
- `design/requirements.md`, `company-profile.md` — 요구사항·부서·인프라 구획
- `design/ip-vlan-plan.md` — VLAN + VLSM + 근거
- `design/routing-redundancy.md` — OSPF 멀티area + HSRP/RSTP/EtherChannel + 근거
- `design/topology.md` — 장비 인벤토리(예비)

### 다음 액션 (A2) — 완료 (아래 A2 엔트리 참조)
- [x] 물리 설계: 링크 맵·EtherChannel 배치·Access dual-homing
- [x] Loopback 배정표(`10.255.0.x`) + 내부 L3 링크 /30 상세
- [x] 보안 설계: 부서 간 ACL 정책 매트릭스(HR-FIN 격리), DMZ, mgmt plane
- [x] 명명 규칙 최종 확정
- [ ] (준비) Windows에 Cisco IOL 이미지 확보 상태 확인 → A3 이월

---

## 2026-07-19 — Phase A2 완료 (물리·보안 설계)

### 확정 결정
1. **명명 규칙 + 인벤토리 확정**: HQ-CORE01/02, HQ-DIST01/02, HQ-ACC01~03, HQ-EDGE01, BR1/BR2-RTR01·SW01. Loopback `10.255.0.1~7`.
2. **물리 링크 맵**: Dist-Core **풀메시 4링크**(L3/OSPF/ECMP), Dist01↔Dist02 **EtherChannel(2링크)**, **Access는 dual-homing**(각 Access를 두 Dist에 → STP·HSRP 이중화 성립), Edge↔양 Core 이중경로, Edge에 인터넷/DMZ/WAN(BR1·BR2).
3. **인프라 주소**: 내부 L3 링크 `10.255.2.0/24`를 /30으로(0,4,8,12,16,20,24 정렬), WAN `10.255.1.0/30`·`.4/30`.
4. **보안 설계(ACL 매트릭스)**: 방식 A(일반부서 간 기본 허용). 3대 격리 = **GUEST(인터넷만)·HR-FIN(양방향 격리)·MGMT(관리자만)**. DMZ→내부 차단(pivot 방지), SERVER 아웃바운드 차단, 항목별 근거 문서화.
5. **관리평면 보호**: SSH 전용·VTY ACL·하드닝 → Ansible 접점(MGMT).

### 산출물 (문서 반영 완료)
- `design/naming-convention.md` — 호스트명·Loopback 확정
- `design/topology.md` — 물리 링크 맵
- `design/ip-vlan-plan.md` §4 — Loopback·L3 /30·WAN /30
- `design/security-design.md` — ACL 매트릭스 + 항목별 근거 + DMZ + mgmt plane

### 다음 액션 (A3 — GNS3 구축)
- [ ] **Windows에 Cisco IOL 이미지 확보 상태 확인** (구축 전 필수 관문)
- [ ] GNS3에 토폴로지 배치 + 실제 인터페이스 번호 바인딩(링크 맵 기준)
- [ ] 수동 기준선 설정: VLAN/트렁크/EtherChannel → OSPF 멀티area → HSRP/STP → NAT/DHCP/ACL
- [ ] end-to-end 통신 확보 후 `configs/baseline/`에 config 저장, `runbook/verification.md`에 결과 기록

---

## 2026-07-19 — Phase A3 (1) Mac측 산출물 완료 (구축 전 준비물)

### 배경
A3는 Windows GNS3에서 실제 구축하는 페이즈. Claude(Mac)는 GNS3를 직접 볼 수 없으므로,
이 세션에서는 **"Windows에서 그대로 복붙·배선하면 되는 산출물"**(포트맵·baseline config·런북)을 완성했다.
IOL 이미지 종류는 미확인 → **표준 가정(L2 이미지=스위치, L3 이미지=라우터)**으로 작성, Windows에서 실물 확인 후 조정.

### 확정/구현
1. **인터페이스 포트 맵**(`design/interface-map.md`): A2 링크맵 20개 → IOL 실제 포트(e0/0…) 바인딩.
   - /30 링크 양단 IP 확정, DMZ 대역 `172.16.1.0/24` 신규 선정(10/8과 분리 = 격리 가시화).
   - 부서→Access 분산 배치(ACC01=PROD/SALES, ACC02=DEV/GA/HR-FIN, ACC03=EXEC/SERVER/GUEST).
2. **baseline config 13개**(`configs/baseline/*.cfg`): Core2·Dist2·Access3·Edge1·지사4 + README.
   - Core: `no switchport` routed 백본 + OSPF area0(interface 방식).
   - Dist: VLAN/SVI + **HSRPv2**(황금규칙대로 Active=STP root 정렬, 부하분산) + **Po1(LACP)** + routed uplink + OSPF(network문, passive-default).
   - Access: 순수 L2, dual-homing trunk, portfast+BPDU guard, 관리 SVI+default-gateway.
   - Edge: **OSPF ABR**(area0 + area1/2 totally stubby `no-summary`) + `default-information originate` + **NAT/PAT** + DMZ GW.
   - 지사: router-on-a-stick(dot1Q subif) + OSPF area stub + DHCP relay.
3. **보안 ACL 매트릭스 구현**: SVI **inbound(출발지 기준)** 방식으로 반환 트래픽 미파손.
   - `USER-STD-IN`(일반부서→HR-FIN·MGMT 차단), `HRFIN-IN`(HR-FIN 양방향 격리), `GUEST-IN`(인터넷만),
     `INTERNET-IN`(anti-spoofing+공개서비스), `DMZ-IN`(내부 pivot 차단), `VTY-MGMT`(SSH 소스 제한).
   - **A4 이월**: SERVER 아웃바운드 제한·정밀 stateful은 reflexive/ZBF 필요(문서화됨).
4. **DHCP**: user SVI/지사에 `ip helper-address 10.1.100.10`(서버팜) — 서버 노드는 구축 시 세팅(미구성 시 단말 static).
5. **하드닝 공통**: SSH v2 전용, `no ip http server`, VTY ACL, exec-timeout, 배너. 자격증명은 랩 placeholder(`Lab0nly!`), Track B에서 vault 대체.

### 산출물
- `design/interface-map.md` (신규) — 포트맵·배선표(21링크)
- `configs/baseline/` 13개 .cfg + README.md
- `runbook/build-order.md` (신규) — 단계별 구축 순서 + 스모크 체크 + 함정표
- `design/security-design.md` — A3 ACL 구현 현황표 추가

### 다음 액션 (A3 (2) — Windows 실행)
- [ ] IOL 이미지 실물 확인 → 이미지 매핑 확정(불일치 시 config 조정)
- [ ] GNS3 배선(interface-map §배선요약) + `crypto key generate` 후 각 .cfg 붙여넣기
- [ ] `build-order.md` 순서대로 단계별 스모크 체크(백본→Dist→Access→지사→NAT)
- [ ] `show` 출력을 `verification.md`·`configs/backups/`에 커밋 → Mac에서 리뷰·디버깅
