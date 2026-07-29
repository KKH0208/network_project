# 구축 순서 런북 (Build Order) — A3

> Track A3. **Windows GNS3에서 이 순서대로** 토폴로지를 만들고 `configs/baseline/*.cfg`를 적용한다.
> 각 단계 끝의 스모크 체크로 다음 단계 진입 전 상태를 확인한다.
> 전체 검증(A4)은 `verification.md`, 장애주입은 `failure-scenarios.md`.
>
> **2026-07-23 갱신**: 벤더 전환(Cisco IOL → Arista cEOS)에 맞춰 전면 개정.
> 이미지 등록 절차는 [`ceos-image-setup.md`](./ceos-image-setup.md), 리소스 한계는 [`resource-sizing.md`](./resource-sizing.md) 참조.

---

## 0. 사전 준비 (Windows)

### 0-1. 환경 확인
1. **GNS3 VM 구동 중**(상태등 초록) + cEOS 이미지·템플릿 등록 완료 — `ceos-image-setup.md` 참조.
2. **템플릿 설정 확인** (Preferences → Docker containers → `ceos64`):
   - Adapters = **9** (데이터 포트 8 + 관리 1)
   - Start command = cEOS 부팅 파라미터 (`/sbin/init systemd.setenv=...`)
   - **Additional directories = `/mnt/flash`** ← 없으면 `write`한 설정이 컨테이너 재생성 시 소실됨
3. **데이터 배선**: `docs/design/interface-map.md` §배선 요약(21개 링크)대로 연결.
   - cEOS는 평면 넘버링(`Ethernet1`~). `Ethernet0`은 없고 `Management0`으로 매핑됨.
4. **OOB 관리망 배선** (Ansible 접속용 — `interface-map.md` OOB 관리망 절 참조):
   - VirtualBox에 **배선 전용 host-only 어댑터**(예 `eth2`, 무차별 모드=모두 허용)를 추가하고,
     GNS3 **Cloud** 노드를 그 인터페이스에 바인딩한다. ★VM 주력 어댑터(eth0)에 물리지 말 것
     (재시작 시 배선 두절 — `troubleshooting.md` 2026-07-24).
   - **각 노드의 어댑터0(`eth0`=`Management0`)** 을 이 Cloud에 연결. baseline에 이미 노드별
     `Management0` IP(`192.168.56.11~.22`)가 들어 있어, config 적용 후 WSL에서 SSH·Ansible 접속이 된다.
   - A3 구축·검증 자체는 `docker exec Cli`로도 가능하므로, OOB 배선은 **Track B 착수 전까지 갖추면 된다**
     (백본만 먼저 붙여 접속 확인 후 확장 권장).

### 0-2. ★ 리소스 제약에 따른 구간별 구동
현재 GNS3 VM 동시 구동 상한은 **약 9노드**다(노드당 RAM 약 1.1GB, 실측). 12노드 전체 동시 구동은
호스트 RAM 32GB 증설 이후에 가능하므로, **아래 단계별로 필요한 노드만 켜고 진행**한다.

| 단계 | 동시 구동 노드 | 개수 |
|---|---|---|
| 1. 백본 | CORE01/02 + EDGE01 | 3 |
| 2. Distribution | + DIST01/02 | 5 |
| 3. Access | + ACC01~03 (+단말) | 8 |
| 4. 지사 | Access 일부를 내리고 BR1/BR2 4대 투입 | ~9 |
| A5 엔드투엔드 | **전 12노드 동시** | 12 ← RAM 증설 필요 |

### 0-3. 노드 기동 및 접속 (매 노드 공통)
1. 노드 Start
2. **1~2분 대기** ← ★필수
   - cEOS는 `docker ps`가 `running`이어도 EOS 에이전트(AAA 인가 provider 포함) 기동에 시간이 더 걸린다.
   - 성급히 접속하면 `% Authorization denied for command 'enable'`이 발생한다. **설정 문제가 아니다.**
3. GNS3 VM에 SSH 후 접속:
   ```bash
   docker ps                            # 컨테이너 ID 확인
   docker exec -it <container_id> Cli
   ```
   > GNS3 내장 telnet 콘솔은 현재 정상 동작하지 않음(PID1 systemd에 read-only attach).
4. **rsyslog 루프 차단** (전 노드 기동 후 한 번에):
   ```bash
   for c in $(docker ps -q); do docker exec $c systemctl mask --now rsyslog; done
   ```
   > 안 하면 컨테이너마다 rsyslogd가 초당 수백 번 재시작하며 CPU를 갉아먹는다(load 3.47 → 1.17로 개선 확인).
   > `/etc`는 영구 볼륨이 아니라 컨테이너 재생성 시 원복되므로 매번 실행 필요.
5. `enable` → `configure terminal` → 해당 `.cfg` 본문 붙여넣기 → **`write`**

> **IOL 시절과 달라진 점**: `crypto key generate rsa` 사전 단계는 **불필요**하다(EOS가 SSH 키 자동 생성).
> `switchport trunk encapsulation dot1q`도 EOS에 없다(dot1q만 지원하므로 명령 자체가 없음).

---

## 1. 코어 백본 (CORE01/02 + EDGE01)
1. `HQ-CORE01.cfg`, `HQ-CORE02.cfg`, `HQ-EDGE01.cfg` 적용.
2. **스모크 체크**:
   - `show ip interface brief` — routed 링크 up, IP 정상.
     - IP가 안 붙으면 `no switchport`가 적용됐는지 확인(EOS 포트는 기본 L2).
   - `show ip route` — **`! IP routing not enabled`** 문구가 보이면 `ip routing` 누락.
   - `show ip ospf neighbor` — CORE01↔CORE02, CORE↔EDGE **FULL** 인접.
   - `show ip route ospf` — loopback(10.255.0.x) 상호 학습.

> 이 단계에서 area0 백본이 먼저 살아야 이후 Dist/지사가 붙는다.
> **EDGE01의 NAT는 이 단계에서 검증하지 않는다** — 6단계에서 별도 확인(cEOS 지원 여부 불확실).

## 2. Distribution (DIST01/02)
1. `HQ-DIST01.cfg`, `HQ-DIST02.cfg` 적용.
2. **스모크 체크**:
   - `show port-channel summary` — Po1 활성, 멤버 2개 bundled.
   - `show ip ospf neighbor` — DIST↔CORE FULL(각 2개).
   - **`show spanning-tree mst configuration`** — 양쪽의 리전 name(`KHTECH`)·revision(`1`)·
     instance 매핑이 **완전히 동일**한지 확인. ★가장 흔한 실수 지점
   - `show spanning-tree mst 1` — DIST01이 root. `mst 2` → DIST02가 root.
   - **`show vrrp brief`** — VLAN별 Master/Backup이 설계대로
     (10/20/30/40/99 = DIST01 Master, 45/50/100/666 = DIST02 Master).
     - **VLAN 666은 VRID 66**으로 조회해야 한다(VRRP VRID는 8비트라 666 불가).
   - `show ip route ospf` on CORE — 10.1.x SVI 서브넷 학습.
   - **`show ip access-lists DIST-ACCESS-IN`** — `Configured/Active on Ingress: Et5-7`인지 확인.
     ★SVI(Vlan10 등)에 `ip access-group`을 걸면 `% Unavailable command (not supported on
     this hardware platform)`로 거부됨(cEOS-lab 하드웨어 제약, 2026-07-29 확정) — Et5~7 Port ACL로
     구현돼 있어야 정상. 아래 함정표 참조.

## 3. Access (ACC01/02/03)
1. `HQ-ACC01/02/03.cfg` 적용.
2. **스모크 체크**:
   - `show interfaces trunk` — 업링크 Et1·Et2 trunk, allowed VLAN 목록 일치.
   - `show vlan` — access 포트 VLAN 배정 확인.
   - **`show spanning-tree mst configuration`** — Dist와 **동일한 리전**인지 재확인.
     리전이 다르면 각 스위치가 독립 리전이 되어 의도한 부하분산이 깨진다.
   - `show spanning-tree mst 1` — 한 업링크 Forwarding, 다른 하나 Blocking(dual-homing 정상).
3. **단말 배치**: 각 access 포트에 VPCS/호스트 연결(interface-map 표대로).
   > VPCS는 IP 설정 후 **`save`**를 해야 유지된다(라우터의 `write`에 해당).

## 4. 통신 기본 검증 (본사 내부)
- 단말에 DHCP 또는 static IP 부여(서버팜 DHCP 미구성 시 static).
  - 예) PC_PROD: `10.1.30.10/25` GW `10.1.30.1`.
- **같은 VLAN ping** → **inter-VLAN ping**(GW .1 경유) → **loopback ping**.
- ACL 기대치:
  - PC_SALES(10) → PC_HRFIN(45) **차단**(USER-STD-IN).
  - PC_HRFIN(45) → 서버(10.1.100.10) **허용**, → PC_DEV(20) **차단**(HRFIN-IN).
  - PC_GUEST(666) → 내부 **차단**, 인터넷 방향만.

## 5. 지사 (BR1/BR2)
1. `BR1-RTR01.cfg`,`BR1-SW01.cfg`,`BR2-RTR01.cfg`,`BR2-SW01.cfg` 적용.
2. **스모크 체크**:
   - `show ip ospf neighbor` on EDGE — EDGE↔BR1, EDGE↔BR2 FULL.
   - `show ip route` on BR1-RTR01 — **default(`0.0.0.0/0`)만** area 밖 경로로 존재(상세경로 없음)
     → totally stubby 정상 동작.
   - 지사 단말 → 본사 서버 ping(백홀 경로).

## 6. 인터넷 / NAT

> ### ★ 확정(2026-07-26): cEOS NAT 미지원 → (A) GNS3 NAT 클라우드 위임
> `HQ-EDGE01`에서 `ip nat source dynamic access-list NAT-INSIDE overload` 실장비 검증 결과
> **`% Invalid input`** — `ip ?` 목록에 `nat` 서브커맨드 자체가 없음(문법 오류가 아니라 기능 자체 부재 확정).
> Arista 공식 문서 문법(`ip nat source dynamic access-list acl_name [pool pool_name | overload]`)과
> 우리가 쓴 문법이 동일했으므로, cEOS-lab 이미지에 NAT 데이터플레인 에이전트가 빠져있다고 결론.
>
> **채택: (A) GNS3 NAT 클라우드에 위임.** EDGE01은 라우팅/ACL만 담당하고, 실제 주소변환은 GNS3
> NAT 노드(`192.168.122.1`)가 시뮬레이션 바깥에서 처리. `ip nat source ...` 설정 라인 삭제,
> `ip route 0.0.0.0/0 192.168.122.1`·`INTERNET-IN` ACL은 그대로 유지.
> *근거*: 노드 추가 없이(현재 9노드 상한 유지) 바로 진행 가능. "NAT를 장비에서 직접 구현"보다
> "플랫폼 제약(cEOS NAT 미지원)을 파악하고 설계로 우회했다"는 스토리로 대체.
> (B) VyOS/Linux NAT 전용 노드 추가는 노드 예산·이미지 등록 비용 대비 이득이 적어 기각.

1. EDGE `Ethernet3`을 GNS3 **NAT 노드**(또는 Cloud)에 연결.
2. **스모크 체크**:
   - `show ip route` — EDGE에 default(static), 내부 장비엔 OSPF external default(`default-information originate`).
   - 내부 단말 → 외부 ping으로 인터넷 도달성 확인(변환은 GNS3가 처리하므로 `show ip nat translations` 확인 불가 — EDGE01엔 NAT 상태 자체가 없음).
   - GUEST 단말 → 인터넷 O, 내부 X 재확인.

## 7. 마감 (config 백업)
- 각 장비 `show running-config`를 `configs/backups/<장비명>-running.txt`로 저장 → git commit.
- `show` 검증 출력은 `verification.md` 결과 섹션에 붙여넣기.
- 문제 발생 시 `troubleshooting.md`에 `증상→원인→해결` 기록.

### 종료 절차 (반드시 준수)
순서를 어기면 좀비 컨테이너가 남아 다음 실행 시 `409 Conflict`가 발생한다.
1. 노드 전체 **Stop**
2. GNS3 GUI **File → Quit** (창 X 버튼 아님)
3. GNS3 VM: `ssh gns3@<VM_IP>` → `sudo shutdown -h now`

---

## 자주 겪는 함정 (예방)

### 네트워크 설계 관련
| 증상 | 원인 | 조치 |
|---|---|---|
| OSPF 인접 안 붙음 | /30 양단 area 불일치, network type 불일치, stub 타입 불일치 | `show ip ospf interface`, 양단 `ip ospf network point-to-point` 확인. 지사는 양쪽 다 stub 선언 필요 |
| `! IP routing not enabled` | EOS는 IP 라우팅이 **기본 비활성** | `configure terminal` → `ip routing` |
| 인터페이스에 IP가 안 붙음 (`not a routed port`) | EOS 물리 포트는 기본 L2(switchport) | 해당 포트에 `no switchport` 후 IP 부여 |
| SVI down | 해당 VLAN이 up 포트에 없음 | 트렁크 allowed VLAN·`show vlan` 확인 |
| VRRP 양쪽 다 Master | Po1(트렁크) 미형성으로 advertisement 미교환 | `show port-channel summary`, allowed VLAN 확인 |
| **MST 부하분산이 안 됨** | 리전 name/revision/VLAN 매핑 불일치 → 서로 다른 리전으로 인식 | `show spanning-tree mst configuration`을 **전 스위치에서 비교** |
| VLAN 666의 VRRP가 설정 거부됨 | VRRP VRID는 8비트(1~255) | **VRID 66**으로 매핑(설계 확정 사항) |
| 지사에 상세경로 잔뜩 | totally stubby 미적용 | ABR(EDGE) `area 0.0.0.1 stub no-summary`, 지사 `area 0.0.0.1 stub` 확인 |
| 인터넷 안 됨 | GNS3 NAT 클라우드 미연결 or default 미주입 | 위 §6 확정사항 확인, `show ip route` default 확인 |
| ACL 입력 시 `Duplicate sequence number` | **`remark`도 시퀀스 번호를 차지함**(번호 생략 시 자동배정, 첫 줄이면 보통 10) → 다음에 명시적으로 `10 ...`을 치면 충돌 | remark에 **명시적 번호**를 미리 부여(예: 5, 25, 55 — 실제 규칙 사이 여유값). `show ip access-lists <이름>`으로 실제 배정된 번호 확인 후 `no <번호>`로 정리 |

### cEOS/GNS3 환경 관련
| 증상 | 원인 | 조치 |
|---|---|---|
| `Authorization denied for command 'enable'` | **부팅이 덜 끝남** (설정 문제 아님) | 1~2분 기다렸다가 재접속 |
| 재부팅하니 설정이 다 사라짐 | `/mnt/flash` 미마운트 or `write` 누락 | 템플릿 Additional directories에 `/mnt/flash`, 컨테이너 안에서 `findmnt /mnt/flash`로 검증 |
| PC(VPCS) IP가 초기화됨 | VPCS도 명시적 저장 필요 | `save` (라우터의 `write`에 해당) |
| `409 Conflict` (컨테이너 이름 충돌) | 비정상 종료로 좀비 컨테이너 잔존 | `docker rm -f <id>` 또는 `docker container prune`. 예방은 위 종료 절차 준수 |
| VM이 느리고 커널에 `rcu_preempt stall` | 컨테이너 내 rsyslog 무한 재시작 루프 | `docker exec <id> systemctl mask --now rsyslog` |
| GNS3 콘솔에 부팅 로그만 반복 | PID1(systemd)에 read-only attach | `docker exec -it <id> Cli` 사용 |
| 노드 start 시 404 `not found` | 컨트롤러↔GNS3 VM 상태 불일치 (또는 버전 불일치) | GNS3 완전 재시작. 반복되면 `gns3server --version`(VM)과 GUI 버전 비교 |
| 노드 재시작 후 `Cannot connect to compute 'GNS3 VM'`, 이후 프로젝트 재오픈 시 여러 노드에서 `409 Conflict` | 개별 노드 Stop 후 **완전히 꺼지기 전에 Start를 눌러버림**(2026-07-30 실사고) → VM/컨테이너 상태 꼬임 | Stop은 실제로 완료될 때까지 기다린 후 Start(전체 종료 순서뿐 아니라 개별 노드 재시작에도 적용). 이미 꼬였으면 `docker ps -a`로 좀비 확인 후 `docker rm -f <id>` |
| SVI(`interface Vlan##`)에 `ip access-group` 시 `% Unavailable command (not supported on this hardware platform)` | cEOS-lab이 SVI에 라우티드 ACL을 지원 안 함(하드웨어 제약, ACL 정의 유무 무관). 물리 라우티드 포트(`no switchport`)에는 정상 적용됨 | Access방향 trunk 포트(Et5~7)에 Port ACL로 적용(`DIST-ACCESS-IN`). 규칙에 출발지 서브넷 명시 필요(포트 하나에 여러 VLAN 섞이므로) |

<!-- A3 구축 절차. 실행 결과는 verification.md / configs/backups 로. -->
