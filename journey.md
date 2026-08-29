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
1. **회사/규모**: KHTECH(가칭), 500명. 본사(서울) 340 + BR1(부산) 100 + BR2(대전) 60.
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
5. **하드닝 공통**: SSH v2 전용, `no ip http server`, VTY ACL, exec-timeout, 배너. 자격증명은 랩 placeholder(`qwe123`), Track B에서 vault 대체.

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

---

## 2026-07-20 — ★중대 결정: 벤더 전환 Cisco → Arista (A0 결정 수정)

### 무엇을 바꿨나
구축 벤더를 **Cisco IOL → Arista EOS(cEOS)** 로 전환. 시뮬레이터는 **GNS3 유지**.
자동화(Ansible)는 그대로, Ansible 컬렉션만 `cisco.ios` → `arista.eos`.
> A0 결정 #1·#2(GNS3+Cisco IOL, Cisco 단일)를 이 엔트리로 **수정**한다.

### 왜 (근거)
1. **Cisco IOL은 무료·합법 입수 경로가 없다.** Cisco 내부용이라 공개 배포 안 됨. 인터넷에 도는 이미지는
   무단 복제(EULA 위반)라 배제. 합법 경로는 CML뿐인데 **CML Free=5노드(우리 12노드 토폴로지 불가)**,
   CML Personal=연 $199(예산 밖). → 무료·합법으로는 Cisco IOL 불가 판정.
2. **하나의 GNS3 플랫폼에서 설계→구축→자동화 완결**을 원함(PT+CML로 쪼개면 "포트폴리오"가 아니라 "공부용"으로 보임).
3. **Arista vEOS/cEOS는 이메일 등록만으로 무료·합법 다운로드 + GNS3 네이티브**. Ansible `arista.eos`로 자동화 완주.
4. **EOS CLI가 Cisco IOS와 매우 유사** → CCNA 자산 대부분 전이. "Cisco 먼저 익히고 싶다"는 욕구도 상당 부분 충족.
5. **성능**: 16GB에서 vEOS(풀 VM 1~2GB/노드)는 빠듯 → **cEOS(컨테이너 ~0.5GB/노드) 채택**으로 12노드 여유.

### 트레이드오프 (정직하게)
- **아쉬움**: 국내 채용은 Cisco 표준이 다수. "순수 Cisco 실장비 경험"은 아님. HSRP 등 Cisco 독점 기능은 대응물로 대체.
- **상쇄**: 벤더중립·코드형 인프라(자동화 트렌드)를 시연 → "원리를 이해하는 엔지니어"로 어필. IOS 유사 CLI라 이후 Cisco 전환 용이. 설계 원리(3-tier/OSPF/이중화/STP)는 벤더 무관 표준이라 그대로 자산.

### 설계 자산 영향 — 논리는 유지, 문법·대응물만 교체
- **유지(벤더 무관)**: A1·A2 설계 전부(요구사항·VLAN·IP/VLSM·OSPF 멀티area·보안 매트릭스·명명규칙·포트맵).
- **대응물 교체**: HSRP → **VRRP(또는 VARP)** / EtherChannel(LACP) → **port-channel/MLAG** / Rapid-PVST+ → RSTP·MSTP.
- **재작성 대상**: `configs/baseline/*.cfg` 13개(IOS→EOS 문법). Ansible 컬렉션·`ansible_network_os` 표기.

### 다음 액션 (마이그레이션 M1)
- [ ] `CLAUDE.md` 기술스택 갱신(Cisco IOL → Arista cEOS, `cisco.ios` → `arista.eos`, GNS3 Docker/cEOS 셋업)
- [ ] 설계 문서 대응물 표기 수정: `routing-redundancy.md`(HSRP→VRRP), `topology.md`/`interface-map.md`(EtherChannel→MLAG/port-channel), `security-design.md`(VTY→EOS 관리평면)
- [ ] `configs/baseline/*.cfg` 13개 EOS 문법으로 재작성(논리 동일, 문법만)
- [ ] `build-order.md` Arista/cEOS 기준으로 갱신(이미지 등록·GNS3 Docker 셋업·EOS show 명령)
- [x] (선행) Windows GNS3에 cEOS 이미지 등록 + Docker/GNS3 VM 셋업 상태 확인 (아래 2026-07-22 엔트리 참조)

---

## 2026-07-22 — GNS3 VM 셋업 + cEOS(Docker) 이미지 등록 완료 (마이그레이션 M1 선행 작업)

### 배경
M1 마이그레이션의 선행 조건이던 "Windows GNS3에 cEOS 이미지 등록"을 실제로 진행. 예상보다 훨씬 많은 시행착오를 거쳤고, 전 과정은 `docs/runbook/troubleshooting.md`에 상세 기록함. 이 엔트리는 결론과 남은 과제만 요약.

### 확정/완료
1. **GNS3 VM을 VirtualBox 기반으로 신규 구축**(VMware 대신). GNS3 Preferences에서 Enable + VirtualBox 엔진 선택, `.ova` import로 생성.
   - *교훈*: GNS3 자체의 "Allocate vCPUs/RAM" 설정이 VirtualBox 수동 설정보다 우선순위가 높음 — 리소스는 GNS3 Preferences에서 직접 조정해야 함.
2. **Arista cEOS64-lab 4.36.1F를 GNS3 VM에 수동 등록** — GNS3 내장 Import Appliance 마법사가 계속 실패(체크섬/버전 매칭 문제로 추정)해서 우회:
   - `scp`로 GNS3 VM에 이미지 전송 → `unxz`로 압축 해제 → **`docker import`**(주의: `docker load` 아님, Arista 배포 방식이 rootfs 통짜 tar라 `import`가 맞음)로 `ceos64:4.36.1F` 이미지 생성
   - GNS3 Docker 템플릿 수동 생성: Start command에 cEOS 표준 부팅 파라미터(`/sbin/init systemd.setenv=...MGMT_INTF=eth0` 등) 지정
3. **라우터 노드 배치 + 기본 연결성 검증 성공**: PC1-Router-PC2 구성에서 `ip routing` 활성화 후 PC 간 통신 확인 완료.

### 미해결 이슈 (이월)
1. **GNS3 내장 telnet 콘솔이 정상 동작 안 함** — 컨테이너 PID1(systemd)의 출력에 read-only로 붙는 방식이라 로그인 프롬프트가 안 뜨고 부팅 로그만 반복 재생됨. 현재는 GNS3 VM에 SSH 후 `docker exec -it <컨테이너ID> Cli`로 우회 중. 근본 해결(콘솔 getty 설정 등)은 추후 과제.
2. **리소스 산정 재검토 필요** — A0에서 세운 "cEOS 노드당 0.3~0.5GB, 16GB로 12~16노드 무난" 가정이 낙관적이었을 가능성. 노드 2개 + rsyslog 무한 재시작 루프만으로도 GNS3 VM 커널이 CPU 기아(rcu_preempt stall, watchdog timeout) 상태에 빠지는 걸 실제로 확인함. 향후 노드를 단계적으로 늘려가며 실측 기반으로 vCPU/RAM 재산정 필요.

### 다음 액션 (M1 잔여 + 이월)
- [ ] `CLAUDE.md` 기술스택 갱신(Cisco IOL → Arista cEOS 표기)
- [ ] 설계 문서 대응물 표기 수정(HSRP→VRRP, EtherChannel→MLAG 등)
- [ ] `configs/baseline/*.cfg` 13개 EOS 문법 재작성
- [ ] `build-order.md` Arista/cEOS 기준 갱신
- [ ] GNS3 네이티브 콘솔 문제 근본 해결(또는 `docker exec` 방식을 공식 워크플로우로 문서화)
- [ ] 노드 수 늘려가며 GNS3 VM vCPU/RAM 실측 기반 재산정, rsyslog 루프 마스킹을 baseline 절차에 포함할지 결정

---

## 2026-07-23 — cEOS 환경 안정성 트러블슈팅 (컨테이너 생명주기·AAA 이슈)

### 배경
7/22 cEOS 등록 이후 처음으로 노드를 실제 운용(재시작·재접속 반복)하면서, GNS3/Docker의 **비정상 종료가 어떻게 연쇄적으로 문제를 일으키는지**를 체감한 세션. 설계보다는 운영 안정성 트러블슈팅에 집중.

### 확정/완료
1. **Docker 컨테이너 이름 충돌(409 Conflict) 원인과 해결**: GNS3/GNS3 VM을 비정상 종료(강제 종료)하면 GNS3가 자기 컨테이너 정리(`docker rm`)를 못 하고 좀비 컨테이너가 남음 → 다음에 같은 이름으로 노드를 켜려 하면 `409 Conflict`. 해결은 `docker rm <container_id>`로 좀비 제거 후 재시도.
2. **PC1↔PC2 통신 두절 재발 원인이 EOS AAA 설정 손상으로 밝혀짐**: 컨테이너 강제 재생성 과정에서 startup-config에 `no aaa root`가 남았고, 이는 "로컬 root 접속 시 AAA 우회하고 자동으로 전체 권한 부여"하는 cEOS 기본 동작을 꺼버리는 명령. 이후 콘솔이든 `docker exec -it <id> Cli`든 `enable`부터 `Default authorization provider rejects all commands`로 거부당함.
   - 인터페이스 flap, 노드 전체 재부팅(Stop/Start)으로도 해결 안 됨 — AAA 자체가 CLI 계층을 막고 있어서 CLI로는 못 고침(닭과 달걀 문제).
   - **탈출구**: `docker exec -it <id> bash`로 EOS CLI가 아니라 **컨테이너의 리눅스 셸에 직접** 들어가서 `/mnt/flash/startup-config`를 `sed`로 편집해 `no aaa root` 라인 제거 → 재부팅으로 해결.
   - *교훈*: cEOS는 결국 컨테이너이기 때문에, EOS CLI가 AAA 등으로 완전히 잠겨도 **OS 레벨(리눅스 셸) 접근이 항상 최후 탈출구로 남아있음** — 실물 장비 대비 컨테이너 기반 랩의 실질적 장점.
3. **GNS3 정상 종료 절차 확정(사용자 확인 완료)**: 노드 전체 Stop → GNS3 GUI를 **File → Quit**으로 종료(별도 "Close Project" 메뉴는 없고 Quit이 그 역할까지 겸함) → GNS3 VM은 SSH로 `sudo shutdown -h now`로 정상 종료. 이 순서를 지키면 409 Conflict가 정상적으로 재발하지 않음을 실제로 확인함. VirtualBox/GNS3 강제 종료가 AAA 손상·좀비 컨테이너 등 연쇄 문제들의 근본 원인으로 확인됨.
4. **진단 방법론 재확인**: ARP는 "요청이 도달했는가(인터페이스 input 카운터)"와 "실제로 처리·응답했는가(ARP 테이블)"를 분리해서 봐야 좁혀진다는 것을 실전에서 재확인. `show ip route`(connected 라우트 + routing 활성화 여부) → `show interfaces`(카운터) → `show arp` 순으로 좁혀가는 절차가 이번에도 유효했음.
5. **PC1↔PC2 통신 최종 확인 완료**: AAA 이슈 해결 후 재테스트하여 정상 통신 확인.

### ★후속 — AAA 이슈의 진짜 원인 규명 (2번 항목 정정)
2번에서 `no aaa root`를 범인으로 지목했으나 **오진이었음.** 이후 `aaa root secret` 설정, `/mnt/flash` 영구 마운트, `write`를 다 해도 재부팅마다 재발 → 최종적으로 **"재부팅 직후 성급하게 접속한 것"**이 진짜 원인으로 확인됨.
- cEOS는 컨테이너가 `running` 상태가 된 뒤에도 **EOS 내부 에이전트(AAA 인가 provider 포함)가 전부 올라오는 데 1~2분 더 걸림.** 그 전에 접속하면 인가 provider가 없어서 모든 명령이 거부됨.
- **해결: 노드 Start 후 1~2분 기다렸다가 접속.** 그게 전부였음.
- *교훈*: `docker ps`가 `running`이라고 해서 그 안의 애플리케이션이 준비된 건 아님(liveness ≠ readiness). 또한 **"조치해도 재발"할 땐 조치가 아니라 '조치 후 검증 방법'을 의심**해야 함 — 매번 성급하게 접속해 실패를 확인하는 바람에 모든 조치가 무효로 보였고, 중간에 우연히 성공한 케이스(오래 기다렸던)를 잘못 해석해 엉뚱한 가설(Sysdb 우선순위)까지 감.
- *부수 성과*: 헤매는 과정에서 **`/mnt/flash`를 Additional directories에 등록해 영구 마운트한 것은 결과적으로 필수 조치**였음. 이게 없으면 컨테이너 재생성 시 설정이 실제로 소실되므로 baseline 절차에 포함할 것. (`findmnt /mnt/flash`로 검증 완료)

### ★리소스 실측 완료 — A0 가정이 틀렸음이 확인됨 (7/22 이월 항목 종결)
`docs/runbook/resource-sizing.md`에 전 과정 기록. 요지:
- **cEOS 노드당 RAM 실측 약 1.1GB** — A0 가정(0.3~0.5GB)의 2~3배. 컨테이너 메모리 상한을 768MB로 제한해보니 `memory cgroup out of memory`로 EOS 기동 실패 + VM 전체 정지 → **1.1GB는 여유분이 아니라 실사용 하한**임이 확인됨.
- **CPU는 병목이 아니었음.** 정상 상태 load 3.47의 원인은 **컨테이너 내부 rsyslog 무한 재시작 루프**(AppArmor가 `/run/syslogd.pid` 생성을 차단 → 실패 → systemd 재시작 반복, 5초에 프로세스 약 800개 생성·소멸). `systemctl mask --now rsyslog`로 차단하니 **load 3.47 → 1.17 (▼66%)**. 2026-07-22의 `rcu_preempt stall`도 이것이 진범.
- **현재 상한: 약 9노드** (GNS3 VM에 12GB 할당 시). 목표 12노드에는 부족.

### 결정
1. **토폴로지 축소는 하지 않는다.** 병목이 RAM 단독이고, 호스트 DIMM 슬롯 2개가 비어 있어 **동일 규격(Samsung DDR4-3200 8GB) 2장 추가로 32GB 증설**하면 설계 변경 없이 12노드를 달성할 수 있기 때문. *(호스트: i5-12400F 6C/12T, 16GB, NVMe 1TB — CPU·저장장치는 12노드에 충분)*
2. **증설 전까지는 부분 구동으로 A3 구축을 진행한다.** 전체 12노드 동시 구동이 필수인 시점은 A5 엔드투엔드 검증이므로, 그 전에 증설하면 된다.
3. **rsyslog 마스킹을 baseline 절차에 포함한다.** 단 `/etc`는 영구 볼륨이 아니라 컨테이너 재생성 시 원복되므로, 항구 해결은 `docker commit`으로 이미지에 굽거나 B4 온보딩 playbook에 편입.

### 미해결 이슈 (이월)
- **GNS3 노드 start 시 404 (`POST /projects/.../docker/nodes/<uuid>/start not found`)** — 오늘 반복 발생하며 구축을 막고 있음. GNS3 GUI(컨트롤러)와 GNS3 VM 내 `gns3server` **버전 불일치**가 유력한 가설(2.2.x vs 3.x는 API 경로가 다름). **미확인 — 다음 세션 최우선.**
- GNS3 네이티브 콘솔 문제(7/22 이월) 여전히 미해결.
- 호스트 RAM 32GB 증설 (구매 예정)

---

## 2026-07-23 — M1 마이그레이션 대부분 완료 (설계 문서 + baseline config 13개 EOS 전환)

### 확정 결정 — Cisco 독점 기능의 대응물
| 기존 (Cisco) | 채택 (Arista/표준) | 근거 |
|---|---|---|
| HSRP | **VRRP** (RFC 5798) | ① 표준이라 멀티벤더 통용 → "벤더 중립" 서사와 일치 ② 가상IP·우선순위·preempt가 1:1 대응해 CCNA 자산 전이 ③ Arista 고유 VARP도 후보였으나 Active/Standby 개념과 "Master=Root 정렬" 서사가 사라져 제외 |
| Rapid-PVST+ | **MSTP** (IEEE 802.1s), 인스턴스 2개 | 설계상 필요한 트리는 "DIST01이 root인 그룹"과 "DIST02가 root인 그룹" **2개뿐**인데 PVST는 VLAN 수(9개)만큼 중복 계산함. MSTP는 인스턴스 2개로 **설계 의도와 구현이 1:1 대응**하고 확장성도 좋음. EOS 기본값 |
| EtherChannel(LACP) | **Port-Channel(LACP)** | 명칭만 다름. 802.3ad 동일 |
| — | **MLAG 미채택** | 대역폭 2배라는 장점이 있으나 ① VARP와 짝을 이루는 설계라 VRRP 결정과 충돌 ② A1/A2의 STP·게이트웨이 이중화 서사가 통째로 사라짐. 본 프로젝트 목적은 "이중화 원리를 이해하고 설계했다"를 보이는 것 → 정통 구성 채택. 향후 심화 데모로 이월 |

### ★작업 중 발견한 설계 제약 — VRRP VRID는 8비트
**VLAN 666의 VRID를 66으로 변경.** HSRPv2는 그룹 번호를 4095까지 지원하지만 VRRP의 VRID는 1~255다.
"VRID = VLAN ID" 가독성 규칙의 유일한 예외가 됨. → *단순 문법 번역이 아니라 프로토콜 스펙 차이까지 확인해야 함을 보여주는 사례.*

### 완료된 산출물
1. **`design/interface-map.md` 전면 갱신** — IOL 슬롯/포트(`e0/0`) → cEOS 평면 번호(`Ethernet1`) 전면 재바인딩(변환식 `Et = 슬롯×4 + 포트 + 1`). `Ethernet0`은 존재하지 않고 `Management0`으로 매핑된다는 점, L2/L3 이미지 구분이 사라지고 `no switchport`로 역할이 결정된다는 점 명시.
2. **`design/routing-redundancy.md` §2 재작성** — VRRP/MSTP/Port-Channel 기준으로 교체하고 위 근거 전부 기록. MST 리전 불일치 함정을 A4 트러블슈팅 소재로 명시.
3. **`configs/baseline/*.cfg` 13개 전부 EOS 문법 재작성** — Core2·Dist2·Access3·Edge1·지사4 + README.
4. **`configs/baseline/README.md` 재작성** — 전환 내용을 ①프로토콜 교체 ②플랫폼 차이 ③문법 표기 3층위로 정리.

### 검증 필요 (A3 구축 시 최우선)
- **VRRP CLI 문법**: EOS 4.22 전후로 문법이 바뀌었다. 현재 신형(`vrrp 10 ipv4 ...` / `priority-level`) 기준으로 작성했으므로, 장비에서 `vrrp 10 ?`로 확인 후 구형이면 교체.
- **cEOS의 NAT 지원 여부**: 컨테이너는 리눅스 커널 포워딩을 쓰므로 실장비 NAT가 그대로 동작하지 않을 수 있음. 불가 시 대안 두 가지를 EDGE01 config 주석에 기록해둠(GNS3 NAT 클라우드에 위임 / 엣지만 VyOS·Linux로 대체). **어느 쪽이든 OSPF ABR·스텁·default 주입 설계는 유지된다.**

### 다음 액션
- [ ] **404 원인 규명** — `gns3server --version`(VM) vs Help→About(GUI) 버전 비교. 불일치 시 버전 정합 작업 ← **구축 착수 전 필수**
- [x] (M1) `CLAUDE.md` 기술스택 갱신 — cEOS 운용 5대 수칙(부팅 대기·`docker exec` 접속·`write`/`/mnt/flash`·종료 순서·rsyslog 마스킹) 포함
- [x] (M1) `build-order.md` 전면 개정 — 구간별 구동 계획, MST 리전 검증·VRRP 확인 절차, cEOS NAT 미지원 시 대안 A/B, 함정표를 "설계"와 "환경" 두 갈래로 분리
- [ ] (M1 잔여) `topology.md`·`security-design.md`의 잔여 Cisco 용어 정리
- [ ] **A3(2) 구축 착수** — 백본(Core·Dist) → Access → 지사 순으로 구간별 구동(현재 동시 구동 상한 약 9노드)
- [ ] 호스트 RAM 32GB 증설 (A5 이전까지)
- [ ] GNS3 네이티브 콘솔 근본 해결 또는 workaround 공식화
- [ ] (습관) GNS3 종료 시 "노드 Stop 전체 → File→Quit → VM `sudo shutdown -h now`" 순서 준수

---

## 2026-07-24 — ★ Ansible 자동화 PoC 성공 (A3 착수 전 선행 검증)

### 결정
12노드 본구축에 들어가기 전에 **cEOS 1노드로 "Ansible이 실제로 붙고 설정을 바꾸는가"를 먼저 검증**했다.
"가장 위험한 가정을 가장 먼저 깬다"는 PoC 원칙. 결과: **전 항목 통과.** 이제 되돌릴 위험 없이 A3·Track B로 진행 가능.

### 왜 지금, 왜 이 순서
- 12대를 수동으로 다 세운 뒤 Track B에서 "SSH가 안 닿는다 / 컨테이너라 모듈이 안 먹는다"를 발견하면 되돌리는 비용이 크다.
- 검증한 위험 3가지: ① WSL→VM→컨테이너 SSH 도달성 ② `arista.eos` 모듈이 cEOS-lab(실장비 아님)에서 동작하는가 ③ `write`한 설정의 영구성.

### 핵심 설계 판단 — OOB(Management0) 관리망
- cEOS 컨테이너의 `eth0`은 `MGMT_INTF=eth0` 매핑으로 **`Management0`**이 된다. 데이터 포트(`Ethernet1`~)와 겹치지 않아 **어댑터0이 비어 있어** 그대로 관리망으로 쓸 수 있다.
- **in-band(VLAN 99) 대신 OOB 채택**: A4 장애 테스트에서 데이터 링크를 죽여도 관리 접속이 살아있어야 config를 걷을 수 있다. in-band면 장애 중 접속이 같이 끊긴다.
- 관리망 대역 = **GNS3 VM host-only(`192.168.56.0/24`)**. 라우팅·NAT 불필요. 장비 고정 IP는 **`.11~.23`** (`.101~`은 VirtualBox DHCP 풀이라 충돌 회피).

### 하드하게 얻은 교훈 3가지
1. **VirtualBox host-only 어댑터는 promiscuous mode = "모두 허용"이 필수.**
   기본값은 어댑터 본래 MAC만 통과시켜, GNS3 VM 뒤에 숨은 컨테이너(다른 MAC)의 프레임을 버린다.
   증상: `Destination Host Unreachable`(ARP 무응답). Windows→VM(.102)은 되는데 Windows→컨테이너(.11)만 안 되면 이것.
2. **VM→컨테이너 ping은 구조상 실패할 수 있다(오답 아님).** GNS3 ubridge가 컨테이너 응답을 VM 자기 커널이 아니라 바깥(Windows)으로 내보내기 때문. **도달성 판단 기준은 VM이 아니라 Windows/WSL로 삼아야 한다.**
3. **cEOS는 SSH `password` 인증을 거부하고 `keyboard-interactive`만 허용한다.**
   → Ansible 전송 라이브러리를 **paramiko가 아니라 `ansible-pylibssh`(libssh)**로 써야 한다. paramiko는 keyboard-interactive 자동 처리 불가.
   - 부수 교훈: 손으로 친 비번은 화면에 안 보여 오타를 못 잡는다. 자동화가 오히려 자격증명을 정확하게 강제한다(당시 비번의 끝 특수문자 `!` 유무 불일치를 Ansible이 잡아냄).

### 검증 결과 (통과)
- **PoC-1 접속**: `eos_facts` 수집 성공(version 4.36.1F, serial, 메모리) + `show running-config` 성공 → **become(enable) 동작 확인**. `ok=4 failed=0`.
- **PoC-2 설정**: 선언형 `eos_vlans`로 VLAN 999 투입 → **재실행 시 `changed=0`(멱등성 증명)** → `--check --diff` 드라이런 안전성 → `state=deleted` 원복 → `configs/backups/`에 before/after 회수. 전부 성공.
- **멱등성(`changed=0`)이 PoC의 핵심 증거**: "명령 실행"이 아니라 "상태 선언"이라는 자동화 본질을 입증.

### 산출물
- `ansible/ansible.cfg` — network_cli 타임아웃 상향, libssh 사용 근거 주석. `/mnt/c`가 world-writable이라 `export ANSIBLE_CONFIG=$PWD/ansible.cfg` 필요.
- `ansible/inventory/poc.yml`, `inventory/group_vars/ceos.yml` — network_cli + `become: enable`, 자격증명은 환경변수(`CEOS_USER`/`CEOS_PW`) 주입(커밋 금지).
- `ansible/playbooks/poc-01-connect.yml`, `poc-02-config.yml`.
- `docs/runbook/ansible-poc.md` — OOB 근거, 주소 배분(DHCP 풀 회피), 도달성 사다리, 실패 대응표, WSL 메모리 상한.

### 다음 액션
- [ ] **baseline config 13개의 `VTY-MGMT` ACL에 OOB 대역 추가** — 현재 `10.1.99.0/26` 등만 허용해 Ansible이 SSH에서 거부된다. `5 permit ip 192.168.56.0/24 any` 추가 필요. **본구축 전 필수.**
- [ ] `design/interface-map.md`에 Management0 = OOB 관리망 + 노드별 관리 IP(`.11~.23`) 표 확정.
- [ ] `inventory/production.yml` 작성(core/dist/access/edge/branch 그룹).
- [ ] baseline config → Jinja2 템플릿 분해(B2 Day-0 프로비저닝).
- [ ] (이월) 404 원인 규명, `topology.md`·`security-design.md` 잔여 Cisco 용어 정리, 호스트 RAM 32GB 증설.

---

## 2026-07-24 — OOB 관리망 배선 트러블슈팅: Cloud를 전용 host-only 어댑터로 분리

PoC 성공 다음 날, GNS3/VM 재시작 후 **관리망 통신이 전면 두절**. 하루 종일 잡아 근본 원인·해결 확정.

- **증상**: 노드 running·`Management0` up/up·promiscuous 유지인데 Windows/WSL→장비(.11) 불통.
  VM(.102)은 닿으므로 host-only 망은 정상, **컨테이너만 격리**. 도중 404·유령 링크 동반.
- **진단**: 컨테이너 egress ping(`ceos64-3# ping .102`)=`100% loss` → `ip -br link show`(VM)에 **veth 없음**
  → 컨테이너 내부엔 eth0~3 정상 주입(LOWER_UP) → **host 쪽 veth↔ubridge↔eth0 구간이 안 섬**으로 확정.
- **원인**: Cloud를 **VM 주력 인터페이스 eth0(관리 IP .102 + 컨트롤러 3080 겸용)** 에 바인딩 → VM 커널과
  ubridge가 eth0을 두고 경합, 재시작 시 배선 미형성. 전날 성공은 우연.
- **해결(근본)**: VirtualBox에 **host-only 어댑터 추가(eth2, 무차별 모드=모두 허용)** → Cloud를 eth2에 재바인딩.
  배선 전용 인터페이스 분리로 정상화. **클린 리셋(컨테이너 제거+VM 재부팅)만으로는 해결 안 됨** — 어댑터 분리가 핵심.
- **문서화**: `troubleshooting.md`(2026-07-24 상세), `ansible-poc.md §2`(배선 절차를 전용 어댑터 방식으로 개정).
- **교훈**: ① GNS3 Cloud는 VM 관리 인터페이스에 물리지 말 것(전용 어댑터 정석) ② 진단 기준은 VM→컨테이너가
  아니라 **컨테이너 egress ping** ③ 404/409/유령 링크/veth 없음은 "GUI 기억 ≠ 서버 실제"의 한 뿌리.

### 다음 액션
- [ ] **재시작 내구성 검증** — 이 어댑터 분리 구성이 GNS3/VM 재시작 후에도 배선이 유지되는지 확인(원래 문제가 "재시작하면 깨짐"이었으므로 최소 1회 재시작 후 통신 재확인). 유지되면 이 구성을 본구축 표준으로 확정.
- [ ] 위 검증 통과 후 A3 본구축 재개 + baseline 13개 VTY-MGMT ACL에 OOB 대역(`192.168.56.0/24`) 추가.

---

## 2026-07-25 — OOB 관리망 확정: 재시작 내구성 검증 + baseline 13개 Management0/ACL 반영

- **재시작 내구성 검증 완료(사용자 확인)**: 전용 host-only 어댑터(eth2) 분리 구성이 GNS3/VM 재시작 후에도
  배선 유지됨을 확인. → 이 구성을 본구축 표준으로 확정. (원래 문제였던 "재시작 시 통신 두절" 해소)
- **baseline config 12개 전면 반영**:
  - `VTY-MGMT` ACL에 시퀀스 `5 permit ip 192.168.56.0/24 any` 추가 — OOB 대역 허용(없으면 Ansible이 SSH 거부).
  - `interface Management0` 블록 추가 — 장비별 고정 IP `.11~.22/24`.
- **관리 IP 배정 규칙**: L3 장비는 Loopback0 마지막 옥텟 + 10(CORE01 .1→.11 … BR2-RTR .7→.17),
  L2 스위치는 `.18~.22` 순차. `interface-map.md`에 OOB 관리망 절로 표 확정.
- **설계 근거**: Management0은 기본 VRF에 두고 OSPF 미광고(`passive-interface default`로 자동 격리) →
  관리 트래픽이 데이터 라우팅과 분리. ACL 소스로 `/24` 전체를 연 이유는 WSL→Windows NAT로 출발지가
  `192.168.56.1`처럼 보이는 등 정확한 소스가 환경별로 달라, 관리 대역 전체를 여는 게 안정적(랩 관례).

### 다음 액션
- [ ] `ansible/inventory/production.yml` 작성 — 역할별 그룹(core/dist/access/edge/branch),
      각 host의 `ansible_host` = 위 Management0 IP(.11~.22).
- [ ] A3 본구축 착수 — 백본(Core·Dist·Edge) → Access → 지사 순, 구간별 구동(동시 상한 ~9노드).
- [ ] baseline config를 Jinja2 템플릿으로 분해(B2 Day-0 프로비저닝).
- [ ] (이월) `topology.md`·`security-design.md` 잔여 Cisco 용어 정리, 호스트 RAM 32GB 증설.

---

## 2026-07-25 (진행중) — A3 백본 구축 착수 + 정체성 정리

세션 마무리 시점 스냅샷. **A3 백본(CORE01/02+EDGE01) 구축을 시작**했고, 구축 중 실장비 검증으로 문법 오류 1건을 잡았다.

### 이번 세션에 한 것
- **정체성 정리**: 회사명 KHTECH, 도메인 `khtech.lab`, MST 리전명 `KHTECH`, 랩 비번 `qwe123`으로 전 파일 통일(커밋 `70fbd82`). 업종 프레이밍 제거(업종 무관).
- **A3 실장비 검증 1건**: cEOS는 `enable secret`을 거부(`% Invalid input`) → **`enable password`**로 수정(커밋 `c80e1c3`). username의 `secret`은 EOS도 유효하므로 유지.
- OOB 관리망(Management0 IP·ACL·전용 어댑터)·재시작 내구성은 앞 엔트리에서 확정 완료.

### ★ 다음 재개 지점 (내일 이어서)
- **HQ-CORE01 config 이어붙이기**: 인터페이스(Et1~Et4)까지 붙여넣음. **다음은 OSPF 섹션(`router ospf 1`, 약 50번째 줄)부터.** (해당 .cfg에 `! 여기까지 함` 마커 있음 — 미커밋 로컬 북마크)
- 이어서 **CORE02 → EDGE01** 붙여넣기 → `write`.
- 백본 스모크 체크: `show ip interface brief` / **`show ip ospf neighbor`(CORE↔CORE, CORE↔EDGE FULL)** / `show ip route ospf`.
- 접속: `docker exec -it <id> Cli`, 비번 **qwe123**. 노드 Start 후 1~2분 대기.

### 남은 실장비 검증 관문 (예상)
- **VRRP 문법**(DIST01/02, 2단계): `vrrp 10 ipv4 ...`/`priority-level` 신형 기준 작성 — 구형이면 `vrrp 10 ip ...`/`priority`로.
- **NAT 지원 여부**(EDGE01, 6단계): cEOS 미지원 가능 → build-order §6 대안 (A)/(B). → **2026-07-26 결론 확정, 아래 엔트리 참조**

---

## 2026-07-26 — ★확정: cEOS NAT 미지원 → GNS3 NAT 클라우드 위임 (대안 A 채택)

### 무엇을 검증했나
HQ-CORE01/02 OSPF 이어붙이기 완료 후 HQ-EDGE01 진행 중, `ip nat source dynamic access-list NAT-INSIDE overload`가
`% Invalid input`으로 거부됨. `ip ?` 목록에 `nat` 서브커맨드 자체가 없는 것을 확인 — **문법 오류가 아니라
cEOS-lab 이미지에 NAT 데이터플레인 에이전트가 아예 없다는 확정 증거**. Arista 공식 문서(`ip nat source dynamic
access-list acl_name [pool pool_name | overload]`)와 우리가 쓴 문법이 정확히 일치했으므로 syntax 문제 가능성은 배제.

### 결정 — (A) GNS3 NAT 클라우드에 위임 채택 (build-order.md에 예비돼 있던 대안)
- EDGE01은 라우팅(OSPF ABR)·ACL만 담당. 실제 주소변환은 EDGE01 뒤에 연결된 GNS3 NAT 노드(`192.168.122.1`)가
  시뮬레이션 바깥에서 처리.
- *근거*: ① 노드 추가 없이 즉시 진행 가능(현재 9노드 상한에 여유 없음) ② "NAT를 장비에서 직접 구현"보다
  "플랫폼 제약(cEOS NAT 미지원)을 파악하고 설계로 우회했다"는 스토리도 포트폴리오 관점에서 유효한 판단.
- **기각한 대안 (B) VyOS/Linux NAT 전용 노드 추가**: NAT 시연 자체는 유지되나, 노드 1개·링크 1개·이미지 등록
  비용 추가가 지금 리소스 제약(9노드 상한, RAM 32GB 증설 대기 중) 대비 이득이 적다고 판단.

### 반영 완료
- `configs/baseline/HQ-EDGE01.cfg`: `ip nat source ...` 라인 삭제, `NAT-INSIDE` ACL·static NAT 주석 블록 삭제
  (더 이상 EDGE01이 참조하지 않는 죽은 설정이라 제거). 헤더·섹션 주석을 GNS3 위임 구조로 갱신.
- `docs/runbook/build-order.md` §6: 대안 표를 "확정 사실 + 근거" 박스로 교체, 스모크 체크에서
  `show ip nat translations` 항목 제거(EDGE01엔 NAT 상태 자체가 없음), 함정표 문구 갱신.

### 다음 액션
- [x] EDGE01 나머지 config(OSPF~end) 이어붙이기 → `write`.
- [x] 백본(CORE01/02/EDGE01) 스모크 체크: `show ip ospf neighbor` FULL 확인 — **통과** (아래 엔트리 참조)
- [ ] GNS3에서 EDGE01 `Ethernet3`를 NAT 노드/Cloud에 실제로 연결(진행 중 — GNS3 VM에 NAT 노드 배치까지 완료, 배선·검증 남음).
- [ ] 이어서 Dist01/02 진행 — **VRRP 문법 검증**(다음 관문).

---

## 2026-07-26 (계속) — ★백본(CORE01/02/EDGE01) 구축 완료 + 실장비 검증 2건

### 결과
`show ip ospf neighbor` — CORE01(`10.255.0.1`)·CORE02(`10.255.0.2`) 모두 EDGE01과 **FULL** 인접.
`show ip route ospf` — 서로 loopback·인접 링크 대역(`10.255.2.x/30`) 상호 학습 확인. **백본 스모크 체크 통과.**

### 과정에서 잡은 실장비 함정 2건 (build-order.md 함정표에 반영 완료)
1. **콘솔 붙여넣기 중 라인 드랍/뒤섞임** — 여러 줄을 한 번에 빠르게 붙여넣으면 `docker exec -it Cli` 콘솔이
   처리 속도를 못 따라가 명령이 씹히거나 순서가 꼬임(CORE02 인터페이스 IP 뒤섞임, EDGE01 `router ospf 1`
   진입 자체가 씹혀 인터페이스 모드에 갇힌 채 `network` 문 전체가 `% Invalid input`). → **인터페이스/섹션 단위로
   끊어서 붙여넣고, 프롬프트가 기대한 모드로 바뀌었는지 확인 후 다음 블록 진행** 하는 걸 관례화.
2. **ACL의 `remark`도 시퀀스 번호를 차지함** — 번호 생략하고 넣으면 자동배정(첫 줄이면 10)되는데, 바로 다음 줄에
   명시적으로 `10 ...`을 치면 `% Error: Duplicate sequence number`. → `HQ-EDGE01.cfg`의 `INTERNET-IN`·`DMZ-IN`
   ACL에 remark 전용 번호(5/25/55 등, 실제 규칙 사이 여유값) 명시적으로 부여해 재발 방지.

### 미해결/경미한 이슈
- EDGE01 `show running-config section ospf`에 `router-id 10.255.0.5` 명시 줄이 없음(CORE01엔 있음).
  현재는 Loopback IP와 자동선택값이 우연히 일치해 동작에 문제 없으나, 일관성을 위해 다음 접속 때
  `router ospf 1` → `router-id 10.255.0.5` 명시 입력 권장 (급하지 않음).

### 다음 액션
- [x] 백본 3대(CORE01/CORE02/EDGE01) 상호 `show ip ospf neighbor`/`show ip route ospf` 교차 검증 — **전부 FULL, O/O IA 정상.**
- [x] GNS3 NAT 노드 ↔ EDGE01 Et3 배선 완료.
- [ ] EDGE01 `router-id` 명시 설정 (사소, 여유 있을 때).
- [ ] `configs/backups/`에 CORE01/CORE02/EDGE01 `show running-config` 백업 저장 → git commit. **(RAM 증설 대기 전 우선 수행 권장)**
- [ ] **Dist01/02는 호스트 RAM 32GB 증설 후 착수** — 현재 가용 RAM ~2GB로 cEOS 신규 노드 기동 시 OOM 재발 위험(7/23 실측 기록 참조). VRRP 문법 검증이 다음 관문.

### ★ 호스트 RAM 32GB 증설 발주 (2026-07-26)
7/23에 미뤄뒀던 "동일 규격 DDR4-3200 8GB×2 추가" 증설을 발주함. 도착 후 장착·부팅 확인되면 Dist01/02부터 재개.
백본 단계(9노드 상한 이내)는 증설 없이도 끝까지 완주함 — 애초 결정("토폴로지 축소 안 함, 증설 전까지 부분 구동")대로 진행된 것.

---

## 2026-07-29 — RAM 32GB 증설 완료 + Dist 구축 중 ★확정: cEOS-lab SVI ACL 미지원 → Port ACL로 전환

### RAM 증설 완료
호스트 32GB 인식 확인, GNS3 VM 할당량도 24GB/vCPU 8로 상향(호스트에 8GB·4스레드는 남겨 Windows+WSL Ansible
컨트롤러 병행 여유 확보). 이제 Dist01/02 착수 가능.

### ★실장비 검증: cEOS-lab이 SVI에 `ip access-group`을 지원하지 않음 (확정)
Dist01에 baseline 붙여넣던 중 `interface Vlan10`에 `ip access-group USER-STD-IN in`을 넣으니
`% Unavailable command (not supported on this hardware platform)`로 거부됨. ACL 정의 유무와 무관함을
더미 ACL(permit ip any any)로 재현 확인. **같은 ACL을 라우티드 물리 포트(Et1)에는 정상 적용됨** →
문법 오류가 아니라 SVI 한정 하드웨어 제약으로 확정(7/26 NAT 발견과 같은 유형: "플랫폼이 기능 자체가 없음").

`vlan access-map`(Cisco VACL)은 EOS에 아예 없는 명령(`% Invalid input`)이라 기각. 대신 **Port ACL**
(L2 트렁크 물리 포트에 `ip access-group` 직접 적용)이 성공 — 이걸 채택.

### 결정 — 부서간 ACL을 SVI에서 Access방향 trunk 포트(Et5/Et6/Et7)로 이전
- **왜 Core 업링크가 아니라 Access방향 포트인가**: DIST01/02 둘 다 전 VLAN의 SVI를 갖고 있어(VRRP
  Master/Backup 이중화 구조상 양쪽 다 완전한 SVI 보유), 부서간 트래픽(예: SALES→HR-FIN)이 같은 Dist
  박스 안에서 SVI↔SVI로 로컬 라우팅되어 Core나 Po1을 아예 안 거칠 수 있음. Core 업링크에 ACL을 걸면
  이 로컬 라우팅 트래픽을 놓친다. **Et5/Et6/Et7 = 모든 호스트 트래픽이 Dist에 들어오는 유일한 문**이라
  이 지점이 유일하게 완전한 강제점.
- **기존 3개 ACL(USER-STD-IN/HRFIN-IN/GUEST-IN)을 `DIST-ACCESS-IN` 하나로 통합**: SVI 적용 시엔
  "어느 SVI에 걸렸는가"로 출발지 부서가 암묵적으로 정해졌지만, 포트 하나에 여러 VLAN이 섞여 들어오므로
  각 규칙에 출발지 서브넷을 명시해야 함. 다행히 주소체계가 "3옥텟=VLAN ID"라 서브넷만으로 부서 판별 가능.
- DIST01/02 Et5~7 전부 동일 적용(VRRP failover 대비, 기존 원칙 유지).

### 반영 완료
- `configs/baseline/HQ-DIST01.cfg`, `HQ-DIST02.cfg`: SVI의 `ip access-group` 제거, Et5~7에
  `ip access-group DIST-ACCESS-IN in` 추가, ACL 정의 3개→`DIST-ACCESS-IN` 통합 + 근거 주석.
- `docs/design/security-design.md` §A3 구현 현황 — Port ACL 전환 근거·매핑 표 갱신.
- `docs/runbook/build-order.md` — Dist 스모크체크에 ACL 확인 항목 추가, 함정표에 이 이슈 등재.

### 다음 액션 → 아래 2026-07-30 엔트리에서 이어감

---

## 2026-07-30 — ★ DIST01/02 + Access01/02/03 구축·검증 완료 (A3 백본~Access 종결)

### DIST01 마무리
전날 남겨둔 정리(TESTACL 정리, Vlan10 description 오타, 나머지 VLAN의 helper-address·vrrp)를 이어서 완료.
스모크 체크 전부 통과: Po1(당시 DIST02 미기동으로 LACP 대기는 정상), OSPF FULL(CORE01/02),
MST 리전 일치, `DIST-ACCESS-IN` 17개 규칙 Et5-7 Active, VRRP 9개 VLAN 전부 정상(짝 없어 전부 Master는
DIST02 미기동 상태의 정상 현상).

### DIST02 구축 중 ★실사고 — GNS3 노드 재시작 절차 위반 → 좀비 컨테이너 → 409 Conflict
DIST02를 재부팅하려고 **Stop 누른 직후, 완전히 꺼지길 기다리지 않고 바로 Start를 눌러버림** → 상태가 꼬여
GNS3를 강제종료하고 재기동. 이후 두 가지 장애 연쇄:
1. 프로젝트 오픈 시 `Cannot connect to compute 'GNS3 VM'` — VM은 켜졌지만 `gns3server` 서비스가
   완전히 준비되기 전에 접근한 것으로 추정(다시 한번 "전원 on ≠ 서비스 ready" 패턴).
2. 이후 `Docker 409 Conflict`(CORE01 컨테이너 이름 충돌) — 비정상 종료로 좀비 컨테이너 잔존.
   `docker rm -f <id>`로 제거 후 정상화.

**복구 후 DIST02는 좀비 컨테이너 정리만으로 완전히 정상화됨** — OSPF FULL(CORE01/02), Po1 bundled(LACP 정상),
MST2 root가 DIST02로 정확히 이전, VRRP 45/50/100/666이 DIST02 Master로 정확히 전환. **config 자체는 처음부터
문제없었고, 전부 GNS3/Docker 레벨 문제였음이 확인됨** — 이번 사고로 "노드는 Stop이 실제로 완료될 때까지
기다린 후 Start"라는 새 운영 규칙이 추가됨(기존 "노드 전체 종료 후 GNS3 Quit → VM shutdown" 순서와는 별개로,
개별 노드 재시작 시에도 동일하게 적용해야 함).

### Access01/02/03 구축 완료 + 실장비 오류 1건
ACC02·ACC03은 트렁크/VLAN/MST 리전/dual-homing forwarding-blocking 스플릿까지 첫 시도에 전부 정확.
**ACC01에서 Et4(PC_SALES) 설정 오류 발견**: `switchport access vlan 10` 대신 실수로 `30`이 들어가
Et3·Et4 둘 다 VLAN30(PROD)에 속해있고 VLAN10엔 access 포트가 없는 상태였음. `show vlan`으로 발견,
정정 후 재확인하여 VLAN10=Et4·VLAN30=Et3로 정상화 확인.

### 검증 완료 요약 (A3 백본~Access)
- MST: 전 장비 리전(KHTECH/rev1) 일치, DIST01=instance1 root·DIST02=instance2 root, Access 3대
  전부 Et1(→DIST01)=instance1 forwarding, Et2(→DIST02)=instance2 forwarding으로 정확히 스플릿.
- VRRP: 9개 VLAN 전부 설계대로 Master/Backup 배정.
- ACL: `DIST-ACCESS-IN`(2026-07-29 Port ACL 전환분) DIST01/02 Et5-7 전부 정상 활성.
- OSPF: CORE↔CORE, CORE↔DIST01, CORE↔DIST02, CORE↔EDGE 전부 FULL.

### §4 통신 기본 검증 완료 + ★ACL 버그 발견·수정
VPCS 8대(PC_PROD/SALES/DEV/HRFIN/GA/EXEC/GUEST, SRV_FARM)를 각 Access 포트에 배치해 ping 매트릭스 실행.

**버그 발견**: PC_HRFIN이 **자기 게이트웨이(10.1.45.1)** 핑조차 실패. 원인은 `DIST-ACCESS-IN`의
HR-FIN·GUEST 격리 규칙이 "타부서 차단"을 `deny ip <출발지> 10.0.0.0/8` 한 줄로 뭉뚱그려 쓴 것 —
이 대역에 **자기 자신의 게이트웨이 주소까지 포함**되어 같이 차단됐던 것. Port ACL 전환(7/29)과는
무관하게, **원래 SVI 기반 설계(A2/A3 최초 버전)에 처음부터 있던 버그**였고 실제 호스트로 end-to-end
테스트한 게 이번이 처음이라 이제야 드러남. GUEST도 동일 패턴의 버그 보유(미테스트였지만 로직상 확정).

**수정**: 일반부서→HR-FIN/MGMT 차단 규칙과 동일한 방식으로, "전체 대역 차단" 대신 **목적지를 서브넷별로
명시**하도록 변경(자기 게이트웨이·인터넷은 어느 deny에도 안 걸려 catch-all로 자동 허용). 수정 후 재테스트:
**ping 매트릭스 전체 통과** — 게이트웨이·inter-VLAN 허용 조합·loopback 전부 성공, ACL 차단 대상
(SALES→HR-FIN, HR-FIN→타부서/MGMT, GUEST→내부) 전부 정상 차단 확인.

### 반영 완료
- `configs/baseline/HQ-DIST01.cfg`, `HQ-DIST02.cfg`: `DIST-ACCESS-IN`의 HR-FIN(32번)·GUEST(40번)
  광역 deny를 서브넷별 명시 deny로 교체 + 근거 주석.
- `docs/design/security-design.md` §A3 구현 현황에 버그·수정 내역 추가.

### 다음 액션 → 아래 엔트리에서 이어감

---

## 2026-07-31 — ★ 지사(BR1/BR2) 구축 완료 + NAT/인터넷 도달성 한계 확인 (A3 사실상 종결)

### §5 지사 구축 완료
BR1-RTR01·BR1-SW01·BR2-RTR01·BR2-SW01 4대 구축. GNS3 VM 24GB 할당 이후로는 9노드 상한이 풀려
**Access를 안 내리고 전체 동시 구동**으로 진행(과거 계획 대비 단순화됨). 스모크 체크 전부 통과:
- EDGE01↔BR1/BR2 OSPF FULL, BR1/BR2 라우팅 테이블엔 `0.0.0.0/0` 하나만(O IA) — totally stubby 정상.
- BR1-SW01·BR2-SW01 트렁크(110·199 / 120·199) 정상.
- PC_BR1·PC_BR2 → 게이트웨이·본사 서버(SRV_FARM)·CORE01 loopback까지 ping 전부 성공 — 지사↔본사 백홀 경로 검증 완료.

### §6 인터넷/NAT — GNS3 NAT 노드 도달 불가 확인, "always"로 라우팅만 분리 검증
EDGE01의 `Ethernet3`(INTERNET_UPLINK)가 up/up·connected인데도 **output 패킷이 영구적으로 0**
(카운터 클리어 후 ping 5회 보내도 그대로 0) — NAT 노드(`192.168.122.1`)로 가는 배선이 GNS3 레벨에서
죽어있는 것으로 확인. 시도한 복구책 전부 실패:
1. `shutdown`/`no shutdown` bounce — 무효
2. GNS3에서 NAT1↔EDGE01 링크 삭제 후 재연결(노드 Stop 상태에서) — 무효
3. (GNS3 GUI가 노드 상태를 실시간으로 못 따라가는 별개의 표시 지연도 같이 확인됨 — `docker ps`가 진실)

**판단**: 이 프로젝트가 실제로 증명하려는 건 "OSPF default route 주입·전파 설계"와 "인터넷 경계
ACL(GUEST 격리 등)"이지, 실제 8.8.8.8까지 왕복하는 것 자체는 아님(NAT 자체도 cEOS 미지원이라 이미
GNS3에 위임한 상태 — "우리가 NAT를 구현했다"는 서사도 아님). 그래서 **`default-information originate`에
`always` 키워드를 임시로 추가**해 EDGE01 자신의 실제 default route 유무와 무관하게 OSPF 전파만 분리
검증 → **CORE01에서 `O E2 0.0.0.0/0 via 10.255.2.21(EDGE01)` 확인, 라우팅 설계 정상 입증**.

**결정**: GNS3 NAT 노드 배선 문제는 **cEOS-lab NAT 미지원(7/26)과 같은 급의 "환경 제약"으로 문서화하고
더 이상 추적하지 않는다.** `always` 설정을 그대로 최종본으로 유지(랩 환경에서 실용적 선택이기도 함).
라우팅·ACL 설계는 이미 다른 수단(OSPF 전파 확인·ACL config 검증)으로 충분히 검증됨.

### 반영 완료
- `configs/baseline/HQ-EDGE01.cfg`: `default-information originate` → `default-information originate always`
  + 근거 주석(GNS3 NAT 노드 도달 불가, 라우팅 전파는 always로 분리 검증했다는 내용).

### ★ A3(구축) 사실상 종결
백본(Core/Edge) → Dist → Access → 지사까지 전 구간 구축·스모크체크·호스트 통신검증 완료.
남은 건 문서 정리성 이월 항목뿐.

### ★ 지사→HR-FIN/MGMT 접근통제 공백 수정 완료
EDGE01의 WAN 포트(Et5=BR1, Et6=BR2)에 `BRANCH-ACCESS-IN` Port ACL 신설·적용
(지사 서브넷→HR-FIN·MGMT 차단, 그 외 허용 = "지사=일반부서 동일 정책" 실제 구현).
PC_BR1 → HR-FIN 게이트웨이(`10.1.45.1`) ping timeout으로 차단 확인 완료.
`configs/baseline/HQ-EDGE01.cfg`, `docs/design/security-design.md` 반영.

### 다음 액션
- [ ] (계속 이월) CORE01/CORE02/EDGE01/DIST01/DIST02/ACC01~03/BR1·BR2 `show running-config` 백업
      저장 → git commit. (A4/A5 진입 전 우선 권장 — 지금까지 한 번도 못 함)
- [ ] (계속 이월) EDGE01 `router-id` 명시 설정, `topology.md`·`security-design.md` 잔여 Cisco 용어 정리.
- [ ] A4(장애 시나리오 테스트) 착수 검토 — 백본·Dist·Access·지사 전 구간 구축이 끝났으니 다음 단계로 넘어갈 시점.
- [ ] (보류) GNS3 NAT 노드 실제 인터넷 도달성 — 환경 제약으로 판단, 필요시 Cloud+VM NAT어댑터 방식 대안 시도 가능.

---

## 2026-08-01 — Ansible 백업 자동화 첫 실전(B5 착수) + B2/B4 스코프 논의

### 배경 및 결정: OOB 전체 배선 대신 임시 브릿지로 1회성 백업
전 장비 OOB(Management0) 배선을 12개 다 하는 대신, "평소 routine 자동화는 in-band, A4 장애테스트만 OOB"라는
실무 패턴에 맞춰 임시 브릿지 방식 채택:
- CORE01의 빈 포트(Et8)에 `10.255.0.33/30` 부여, OSPF `network 10.255.0.32/30 area 0.0.0.0` 광고
  (Management0 자체는 전혀 건드리지 않음 — OOB/데이터망 분리 원칙 그대로 유지)
- Windows 호스트에 보조 IP(`10.255.0.34/30`) + `10.0.0.0/8` 정적 라우팅 추가해 WSL→전 장비 도달
- 인벤토리(`production.yml`)는 Management0 주소 대신 **Loopback0/Vlan99 주소**로 구성 — routine 자동화와
  A4용 OOB 목적을 명확히 분리하는 설계 원칙 확립.
- 이 브릿지 설정은 임시 표시만 해두고 CORE01에 그대로 둠(다음에 필요시 원복 또는 재사용 결정 — 아직 미정).

### 실행 결과
- 12대 중 11대는 `backup-running-config.yml`로 자동 백업 성공.
- **BR2-SW01만 실패** — ICMP는 0% 손실인데 SSH(TCP22)는 응답 없이 행. BR1-SW01과 config 완전 대칭인데도
  재현됨. 원인 미확정(GNS3 링크 레벨 문제로 추정) — `show running-config` 수동 복사로 우회,
  `configs/backups/BR2-SW01-running.cfg`로 저장(gitignore 대상, 로컬에만 존재).
- WSL Ansible 컨트롤러가 문서(`ansible-poc.md`)엔 venv로 돼있었지만 실제론 `pip install --user`로
  설치돼있었음 발견 — venv 없이도 정상 동작 확인, 문서와 실제 불일치만 기록(문서 수정은 안 함).

### B2/B4 스코프 논의 (결정)
- B2(Jinja2 템플릿화)는 "시간 절약"이 아니라 **"반복 수동 입력에서 나온 실제 버그 재발 방지"**
  (ACC01 VLAN 오타, HR-FIN 광역 deny 등 이미 이 프로젝트에서 실제로 겪은 사례) 관점에서 계속 진행하기로 함.
- B4(신규장비 온보딩)는 애초 구상("자동 감지·제로터치")이 과설계라고 판단, **"지사3(BR3) 온보딩" 시나리오**로
  스코프 축소: ① 신규 장비(BR3-RTR01/SW01)는 템플릿+host_vars로 완전 생성, ② 기존 장비(EDGE01)엔 최소
  침습적 변경(신규 subinterface/OSPF area/ACL 라인 추가)만 얹는 게 핵심 데모 포인트.
- **협업 방식 변경(B2부터 적용)**: 완성된 playbook을 통째로 주는 대신, 개념 설명 → 사용자가 초안 작성 →
  리뷰 방식으로 전환. 이유: 자동화(Ansible)를 취업 강점으로 내세우려면 실제로 짤 줄 알아야 함
  (복붙만으로는 실전에서 못 씀 — 사용자 피드백).

### 다음 액션
- [ ] B2(Day-0 프로비저닝, Jinja2 템플릿화) 착수 — group_vars/host_vars 설계부터, 사용자가 초안 작성
- [ ] BR2-SW01 SSH(TCP22) 행 이슈 — 원인 미확정, 다음에 여유 있을 때 재조사(GNS3 링크 상태 점검 등)
- [ ] CORE01 Et8 임시 브릿지 설정 — 계속 둘지 원복할지 아직 결정 안 함
- [ ] (계속 이월) EDGE01 router-id 명시, topology.md/security-design.md 잔여 Cisco 용어 정리
- [ ] (계속 이월) A4 장애테스트 착수 검토 — 진짜 OOB 배선 필요

---

## 2026-08-30 — B2(Day-0 템플릿화) 6개 역할 전체 완료

### 배경
전 세션에서 결정한 Track B 최종 목표(① 템플릿-vs-실제 드리프트 감지, ② 선언형 신규장비 온보딩) 둘 다
Jinja2 템플릿화(B2)가 선행 조건이라, Access부터 시작해 역할별로 순차 진행. 협업 방식은 8/1 결정대로
"개념 설명 → 사용자가 초안 작성 → 리뷰"를 전 역할에 걸쳐 유지(포맷/구분자 같은 순수 기계적 수정과,
baseline→YAML 단순 데이터 전사— VRRP 9개 VLAN 값, host_vars 값 채우기 등 — 은 예외적으로 직접 처리).

### 산출물
`ansible/templates/{access,core,dist,edge,branch_router,branch_switch}.j2` +
`ansible/inventory/host_vars/{HQ-ACC01~03,HQ-CORE01~02,HQ-DIST01~02,HQ-EDGE01,BR1-RTR01,BR2-RTR01,BR1-SW01,BR2-SW01}.yml`
+ 역할별 `*-render-check.yml` 검증용 플레이북. 전 12대 장비를 템플릿+host_vars 렌더링 결과와
`configs/backups/` 실제 백업을 diff해서 baseline과 일치함을 확인 완료.

### 인벤토리 구조 변경
`production.yml`의 `branch` 그룹을 `branch_router`/`branch_switch` 하위 그룹으로 분리
(라우터·스위치가 템플릿이 달라 그룹명=템플릿명 패턴을 다른 역할들과 통일하기 위함).

### Ansible/Jinja2 관련 기술 교훈 (재발 방지용 기록)
- **Ansible의 Jinja2는 `trim_blocks=True`가 기본값** — `{% endif %}`/`{% endfor %}` 같은 블록 태그
  바로 뒤 줄바꿈 하나가 자동 삭제됨. 그래서 `{% if %}...{% endif %}` 다음 줄에 곧바로 다른 명령이
  오거나(Dist VRRP), 루프 마지막 줄이 `{% endif %}`로 끝나면(Branch 라우터 ROSA_PORT) 다음 내용이
  같은 줄에 붙어버려 EOS가 파싱 못 하는 무효 명령어가 됨. **해결: `{% endif %}` 다음에 빈 줄 하나를
  버퍼로 끼워 넣기.**
- **Ansible Jinja2는 없는 dict 키에 접근하면(`p.helper`) `AnsibleUndefinedVariable` 예외를 던짐**
  (순수 Jinja2와 달리 조용히 falsy 처리 안 함). `{% if p.helper %}` 대신 `{% if p.helper is defined %}`
  사용해야 안전.
- **같은 값을 두 곳에 중복 저장하지 않기** — OSPF network 줄을 인터페이스 루프(`core_port`/`dist_port_1_2`
  등)와 별개로 하드코딩하면, 나중에 IP 하나 바꿀 때 두 군데 다 고쳐야 하는 리스크 발생. 인터페이스 루프에
  `network` 필드를 추가해 재사용하는 패턴으로 통일.
- **드리프트 감지(Phase 2, `eos_config --check --diff`)는 구조화 비교**라 빈 줄·`!` 구분자 유무 같은
  포맷 차이는 신경 쓸 필요 없음(반면 지금 하는 수작업 렌더-vs-백업 눈대조 검증은 텍스트 diff라 이런
  차이도 잡힘 — Phase 1 한정 이슈).

### 템플릿 검증 과정에서 발견한 실장비 이슈 (아직 미수정, 수동 조치 필요)
- **HQ-ACC01 Ethernet4(PC_SALES)**: 실장비가 VLAN30으로 설정돼있음 — VLAN10이어야 함
  (2026-07-30에 고쳤던 버그의 재발로 추정).
- **HQ-ACC02 VLAN100 이름**: 실장비에 소문자 `server`로 설정돼있음 — `SERVER`(대문자)여야 함
  (다른 전 장비와 표기 통일 필요).
- **HQ-EDGE01 `DMZ-IN` ACL 설계 공백**: `remark`가 "DMZ는 내부(10/8)로 pivot 불가"라고 명시하지만
  실제 deny 대상은 `10.0.0.0/8`뿐이라 OOB 관리망(`192.168.56.0/24`)으로의 pivot은 안 막힘.
  Management0가 별도 VRF로 분리돼있지 않아, DMZ가 뚫리면 Ansible 컨트롤러 관리망까지 도달 가능한
  경로가 이론상 존재. 기존 HR-FIN 자기 게이트웨이 차단 버그·지사→HR-FIN 접근 공백과 같은 패턴
  ("의도한 정책 범위"와 "실제 규칙의 범위"가 안 맞는 문제).
- **`BRANCH-ACCESS-IN` ACL(EDGE01)은 지사별 규칙이 수동 하드코딩**이라, 신규 지사(BR3) 추가 시
  자동으로 안 늘어남 — 규칙에 안 넣으면 신규 지사가 HR-FIN/MGMT에 그대로 뚫림(2026-07-31에 고쳤던
  버그와 동일 패턴 재발 위험). Phase 3(B4 온보딩) 설계 시 반드시 반영해야 함.

### 다음 액션
- [ ] 위 4개 실장비 이슈 수동 수정 (ACC01 Et4 VLAN, ACC02 VLAN100 이름, DMZ-IN OOB pivot 차단,
      BRANCH-ACCESS-IN 확장 설계)
- [ ] **Phase 2(B5) 착수**: `ansible/playbooks/drift-check.yml`(`eos_config --check --diff` 기반) +
      `scripts/drift-cron.sh` + crontab 등록
- [ ] Phase 2 착수 전 CORE01 Et8 임시 브릿지·WSL 방화벽 상태 재확인 (재부팅 등으로 유실됐을 수 있음)
- [ ] (계속 이월) BR2-SW01 SSH(TCP22) 행 이슈 — 원인 미확정
- [ ] (계속 이월) EDGE01 router-id 명시, topology.md/security-design.md 잔여 Cisco 용어 정리
- [ ] (계속 이월) A4 장애테스트 착수 검토 — 진짜 OOB 배선 필요
