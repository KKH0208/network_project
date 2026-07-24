# 트러블슈팅 로그 (Troubleshooting)

> 구축·자동화 중 만난 문제를 `증상 → 원인 → 해결`로 기록한다.
> 실무에서 가장 자주 받는 면접 질문이 "어떤 문제를 어떻게 해결했나"이다. 꾸준히 남길 것.

## 템플릿
### YYYY-MM-DD — (한 줄 제목)
- **증상**: 무엇이 안 됐는가 (에러 메시지/현상)
- **환경**: 장비/명령/조건
- **진단 과정**: 확인한 것(show 명령, 로그 등)
- **원인**: 근본 원인
- **해결**: 조치 내용
- **배운 점**: 재발 방지/교훈

---

### 2026-07-22 — GNS3 라우터 팔레트가 비어있고, cEOS Import Appliance에서 이미지 파일이 안 보임

- **증상**:
  1. GNS3 좌측 디바이스 패널(라우터 카테고리)에 아무것도 없음.
  2. Arista cEOS를 등록하려고 File → Import Appliance에서 다운받은 `.tar.xz` 이미지를 Browse해도 파일 탐색 창에 파일 자체가 안 보임.
     - `.tar.xz` → `.tar`로 압축 해제 시도 → 그래도 안 보임
     - 32bit `cEOS-lab` → 64bit `cEOS64-lab`로 교체 시도 → 그래도 안 보임
     - 최신 버전(4.36.1F) → 구버전으로 교체 시도 → 그래도 안 보임
- **환경**: Windows GNS3 2.2.59, Arista cEOS64-lab, VirtualBox
- **진단 과정**: 파일 확장자/버전을 바꿔가며 여러 번 재시도했지만 전부 실패 → 파일 자체 문제가 아니라 GNS3 서버 구성 문제로 의심 → Edit → Preferences → GNS3 VM 화면 확인 → **"Enable the GNS3 VM" 체크박스가 꺼져 있고 VM name도 비어있음을 발견**.
- **원인**: **증상이 두 개였고, 원인도 두 개였다.** (※ 아래 2번은 2026-07-23에 뒤늦게 규명 — 최초 기록 시엔 1번 하나로 뭉뚱그려 잘못 적었음)
  1. **증상 1(라우터 팔레트가 비어있음)의 원인**: GNS3 VM(Docker 컨테이너를 실행할 수 있는 리눅스 서버 역할)이 아예 설정되어 있지 않았음. Arista cEOS는 Docker 컨테이너 이미지인데, Windows는 Docker를 네이티브로 못 돌리기 때문에 GNS3 VM 없이는 애초에 등록 자체가 불가능한 구조였음.
  2. **증상 2(Browse 창에 tar 파일이 안 보임)의 원인**: **Import Appliance의 파일 선택 창은 `.gns3a` 파일만 보이도록 필터가 걸려 있음.** `.gns3a`는 "이 어플라이언스는 어떤 이미지 파일이 필요하고, 부팅 파라미터·어댑터 수는 무엇인지"를 담은 **레시피(JSON) 파일**이고, Arista에서 받은 `.tar`는 그 레시피가 요구하는 **재료**일 뿐이다. 올바른 순서는 ① GNS3 Marketplace에서 cEOS용 `.gns3a`를 받아 Import → ② 마법사가 이미지 파일을 요구하는 **다음 단계에서** tar를 지정. 우리는 레시피 없이 재료만 들고 1단계에 들어갔으므로, 확장자·버전을 아무리 바꿔도 목록에 뜰 수 없었다.
- **해결**:
  1. VirtualBox(이미 설치돼 있던 것) 사용하기로 결정 (VMware 대신)
  2. GNS3 VM 이미지(.ova) 다운로드 → VirtualBox에서 파일 → 가상 시스템 가져오기로 import
  3. GNS3 Preferences → GNS3 VM에서 Enable 체크, Virtualization engine = VirtualBox, VM name 선택(Refresh 필요) → Apply
  4. VM 부팅 후 콘솔에서 `Information` 메뉴로 IP 확인 (`192.168.56.102`, VirtualBox Host-only 대역)
- **배운 점**:
  - **증상이 두 개면 원인도 두 개일 수 있다.** "라우터 팔레트가 비어있다"와 "Browse에 파일이 안 보인다"를 하나의 원인(GNS3 VM 미설정)으로 묶어 결론 내렸지만, 실제로는 별개 원인이었다. 시간적으로 같이 발생했다는 이유만으로 인과를 묶지 말 것.
  - **파일 선택 창에 파일이 안 보이면 "그 창이 무슨 확장자를 원하는지"부터 확인할 것.** 파일 자체(압축 상태·버전)를 의심하기 전에, 도구가 요구하는 입력 형식이 내가 가진 것과 같은 종류인지 먼저 봐야 한다. `.gns3a`(레시피)와 `.tar`(이미지 본체)는 애초에 역할이 다른 파일이었다.
  - GNS3에서 "장비 패널이 비어있다" = 십중팔구 해당 카테고리 이미지/템플릿이 아직 등록 안 된 것. Docker 계열 이미지라면 **그 이미지를 실행할 서버(로컬 vs GNS3 VM)가 제대로 설정됐는지**도 함께 확인해야 함.
  - Docker 기반 이미지(cEOS 등)는 Windows에서 GNS3 VM(리눅스 VM) 없이는 실행 불가. Dynamips/IOU 계열과 달리 필수 전제조건.
  - GNS3 VM은 VMware 권장이지만 VirtualBox로도 완전히 대체 가능.

### 참고 — vEOS vs cEOS (설계 시 재확인용)

| | vEOS(-lab) | cEOS(-lab) |
|---|---|---|
| 형태 | 완전한 VM(QEMU/KVM) | Docker 컨테이너 |
| 리소스 | ~1~2GB RAM/노드, 부팅 1~3분 | ~0.3~0.5GB RAM/노드, 부팅 10~20초 |
| 하드웨어 재현도 | 실제 스위치에 더 근접 | 일부 컨테이너 한계(특정 인터페이스 타입 등) |
| 이 프로젝트 선택 이유 | — | 12~16노드 토폴로지를 16GB Windows에서 돌려야 해서 경량 컨테이너인 cEOS64-lab 채택 |

### 2026-07-22 — cEOS 이미지를 GNS3 VM에 수동 등록 (docker load 실패 → docker import로 해결)

- **증상**: GNS3 Import Appliance 마법사가 계속 실패해서(위 항목) 수동으로 등록하기로 함.
  1. Windows에서 GNS3 VM(192.168.56.102)으로 `scp` 시도 → `Host key verification failed`
  2. `ssh-keyscan`으로 known_hosts에 키 등록해도 동일 에러 지속
  3. `scp -v`로 verbose 확인해보니 실제 원인은 host key가 아니라 **비밀번호 프롬프트가 안 뜨는 것**(`read_passphrase: can't open /dev/tty`)이었음 — Claude Code 세션의 `!` 명령 실행 채널은 TTY가 없어서 SSH 비밀번호 인증 자체가 불가능.
  4. 별도 터미널(PowerShell/Git Bash 직접 실행)에서 scp/ssh 실행하니 정상적으로 비밀번호 프롬프트 뜨고 해결.
  5. VM 안에서 `docker load -i cEOS64-lab-4.36.1F.tar` 실행 → `unrecognized image format` 에러.
  6. 파일 실체 확인(`file` 명령) → Windows에서 압축 풀었다고 생각한 파일이 실제로는 **여전히 XZ 압축 상태**(이름만 `.tar`로 바뀜, 내용물은 안 풀림). VM 안에서 `unxz`로 직접 재압축 해제(617MB → 2.7GB 순수 tar로 확인).
  7. 압축 푼 순수 tar로 다시 `docker load` 시도 → **또 `unrecognized image format`**.
- **원인**: 압축 문제가 아니라, **Arista cEOS 이미지 자체가 `docker load`용 포맷이 아님**. `docker load`는 `docker save`로 만든 이미지(레이어+manifest.json 구조)를 복원하는 명령인데, Arista는 cEOS를 컨테이너 rootfs를 통째로 tar만 뜬 형태로 배포함 → 이건 `docker import`로 새 이미지를 만드는 용도.
- **해결**:
  ```
  docker import ~/cEOS64-lab-4.36.1F.tar ceos64:4.36.1F
  ```
  정상적으로 `sha256:...` 해시가 출력되며 이미지 생성 완료. `docker images`로 확인 후 GNS3 Preferences → Docker containers → New에서 `ceos64:4.36.1F`로 템플릿 등록.
- **배운 점**:
  - **SSH 비밀번호 인증은 TTY가 필요하다.** 자동화/에이전트 채널(파이프 기반 실행)에서 `ssh`/`scp`가 비번을 물어보면 조용히 실패할 수 있음 — 이럴 땐 별도 인터랙티브 터미널에서 실행하거나 키 기반 인증으로 전환해야 함.
  - **`docker load` ≠ `docker import`.** 벤더가 배포하는 컨테이너 이미지가 항상 `docker save` 포맷이라고 가정하면 안 됨. `file` 명령으로 실제 tar 내부 구조를 의심하고, 에러 메시지("unrecognized image format")가 반복되면 압축 문제가 아니라 **포맷 자체가 다른 명령을 요구하는 것**일 수 있음을 우선순위 높여 의심할 것.
  - Windows GUI 압축 도구(7-Zip 등)로 `.tar.xz`를 풀 때, "풀렸다고 표시되는 파일명"과 "실제 내용물"이 다를 수 있음 — 압축 해제 후 항상 `file` 등으로 실제 포맷을 검증하는 습관 필요.

### 2026-07-22/23 — cEOS 노드 부팅·콘솔·리소스 관련 잡다한 이슈 모음

- **GNS3 VM 스펙이 계속 1vCPU/2048MB로 되돌아감**
  - **증상**: VirtualBox에서 직접 vCPU/RAM을 올려도, GNS3가 VM을 켤 때마다 값이 원래대로 리셋됨.
  - **원인**: GNS3 자체(Preferences → GNS3 VM)에 "Allocate vCPUs and RAM"이라는 별도 설정이 있고, 이 값을 GNS3가 VM 시작할 때마다 강제로 밀어넣음. VirtualBox 쪽 수동 설정은 무의미함.
  - **해결**: VirtualBox가 아니라 **GNS3 Preferences → GNS3 VM 화면에서 직접** vCPU/RAM 값을 수정해야 함.
  - **배운 점**: GNS3처럼 "VM을 관리하는 도구"가 있는 경우, 리소스 설정은 항상 그 관리 도구 쪽 설정이 우선(source of truth)일 수 있음 — 하위 레벨(VirtualBox)에서 바꿔도 상위 관리자가 매번 덮어쓸 수 있다는 걸 염두에 둘 것.

- **GNS3 내장 콘솔이 systemd 부팅 로그만 계속 재생하고 로그인 프롬프트가 안 뜸**
  - **증상**: 노드 콘솔(telnet)을 열면 rsyslog 재시작 실패 로그가 계속 스크롤되고, 재접속해도 매번 같은 부팅 로그가 처음부터 다시 나옴. 실제 입력이 안 먹힘.
  - **원인 추정**: `docker import`로 만든 이미지의 컨테이너 PID1이 `/sbin/init`(systemd)인데, GNS3의 telnet 콘솔은 이 PID1의 stdout/stdin에 read-only에 가깝게 붙는 방식으로 동작. 컨테이너 콘솔에 로그인 getty가 제대로 안 붙어있어서 인터랙티브한 프롬프트가 안 나타남.
  - **확인 방법**: GNS3 콘솔 대신 `docker exec -it <컨테이너ID> Cli`로 직접 접속하면 EOS CLI 프롬프트가 정상적으로 뜸 → EOS 소프트웨어 자체는 문제없고, GNS3 콘솔 attach 방식만의 문제로 확인.
  - **임시 해결**: GNS3 VM에 SSH로 들어가서 `docker exec -it <컨테이너ID> Cli`를 콘솔 대용으로 사용. (근본 해결은 미해결 — systemd 콘솔 getty 설정을 더 깊이 손봐야 할 수도 있음, 추후 과제로 남김)

- **GNS3 VM 커널이 CPU 기아 상태(rcu_preempt stall, watchdog timeout) 빠짐**
  - **증상**: VM 콘솔에 `rcu_preempt self-detected stall`, `systemd-udevd.service: Watchdog timeout`, `nmi_backtrace_stall_check` 등 커널 경고가 대량으로 뜸.
  - **원인**: cEOS 노드를 여러 개 동시에 띄운 상태 + 각 노드마다 rsyslog 무한 재시작 루프가 CPU를 잡아먹으면서, 호스트가 VM의 vCPU에게 충분한 스케줄링 시간을 못 줌 (CPU 오버서브스크립션).
  - **대응 방향**: (1) 동시에 띄우는 노드 수를 줄이고 필요한 것만 선택적으로 구동, (2) 각 컨테이너에서 `systemctl mask rsyslog`로 재시작 루프 자체를 차단, (3) 물리 코어 수 대비 과도한 vCPU 할당 지양.
  - **배운 점**: 12~16노드를 동시에 항상 다 띄운다는 가정은 리소스 예산(RAM/CPU)을 과소평가한 것일 수 있음 — 설계 단계의 "16GB로 충분" 가정을 실측 없이 과신하지 말고, 단계적으로 늘려가며 검증할 것.

- **PC1↔PC2 핑 타임아웃 (각자 게이트웨이는 정상 통신)**
  - **증상**: 라우터를 사이에 둔 PC1-Router-PC2 구성에서, 각 PC는 자기 게이트웨이와 통신되는데 PC1↔PC2는 안 됨. 라우터 자신은 양쪽 PC 모두에게 핑이 됨(로컬 인터페이스 기준이라 라우팅과 무관).
  - **원인**: `show ip route`에 `! IP routing not enabled` 문구 확인 — connected 라우트는 테이블에 있어도 **인터페이스 간 실제 패킷 포워딩이 전역적으로 꺼져있는 상태**였음.
  - **해결**: `configure terminal` → `ip routing`
  - **배운 점**: EOS(및 대부분의 L3 스위치)는 IP 라우팅이 **기본값 꺼짐(off)**. 이는 실수 방지용 안전장치 — 같은 장비가 순수 L2(Access)로도 L3(Core/Dist)로도 쓰이기 때문에, "IP를 붙였다고 자동으로 라우팅까지 켜지면" 의도치 않게 격리해야 할 네트워크끼리 연결될 위험이 있음. 이 프로젝트의 VLAN 격리 설계(GUEST/HR-FIN/MGMT)와 같은 "기본 차단, 명시적 허용" 철학의 연장선.
  - **트러블슈팅 순서 정리(재사용 가능한 절차)**: ① 양 끝단이 각자 게이트웨이와 통신되는지 확인(L2/ARP 문제 배제) → ② 중간 장비(라우터) 자신이 양쪽 목적지에 핑이 되는지 확인(포워딩 엔진 자체 문제 배제) → ③ `show ip route`로 connected 라우트 존재 여부 + **라우팅 활성화 여부**(`IP routing not enabled` 문구) 확인 → ④ ARP 테이블 확인.

- **노드 재부팅 시 설정이 초기화됨 — 라우터(EOS)는 `write`, PC(VPCS)는 `save`를 각각 명시적으로 해야 함**
  - **증상**: 라우터/PC 껐다 켜면(또는 컨테이너 재생성되면) 설정한 IP 등이 다 날아감.
  - **원인**: GNS3의 모든 노드 타입은 기본적으로 **명시적으로 저장하지 않으면 재시작 시 초기화**되는 게 원칙. 노드 타입마다 저장 명령이 다름:
    - **EOS 라우터**: `write` (또는 `copy running-config startup-config`) — 안 하면 running-config만 메모리에 있다가 날아감
    - **VPCS(PC)**: `save` — 프로젝트 폴더 안 `startup.vpc` 파일에 저장됨. (처음엔 "PC는 자동 저장된다"고 잘못 안내했었는데, 실제로는 라우터와 동일하게 명시적 저장이 필요함 — 정정)
  - **추가 주의**: 오늘 겪었던 것처럼 VM 크래시 등으로 **컨테이너 자체가 통째로 재생성**되는 경우엔, `write`/`save`로 저장했어도 그 컨테이너의 파일시스템 자체가 사라진 거라 소용없음. 이 경우는 "저장을 안 해서"가 아니라 "저장할 대상 자체가 사라진" 별개의 문제.
  - **배운 점**: GNS3에서 뭔가 설정하고 나면 **노드 타입에 맞는 저장 명령을 습관적으로 실행**할 것 (라우터=`write`, PC=`save`). 특히 리소스 문제로 노드가 죽었다 살아나는 일이 잦은 이 환경에서는 저장 습관이 더 중요함.

### 2026-07-23 — Docker 컨테이너 이름 충돌(409 Conflict)이 재부팅해도 반복됨 → 정상 종료 순서로 해결 확인

- **증상**: 프로젝트를 열 때 `Docker has returned an error: 409 Conflict. The container name "/GNS3.ceos64-3...." is already in use by container "...".` 에러. 노드 전체 Stop, GNS3 VM `sudo shutdown -h now`로 정상 종료, PC 재부팅까지 했는데도 재발함.
- **원인**: GNS3에서 노드를 Stop해도 컨테이너 자체는 지워지지 않고 **Exited 상태로 남아서 재사용**되도록 설계돼 있음(`docker stop`이지 `docker rm`이 아님). 정상적으로는 다음 Start 때 이 컨테이너를 재사용하는데, **GNS3 컨트롤러가 "이 노드 = 이 컨테이너 ID"라는 매핑을 프로젝트를 제대로 닫지 않은 채로 잃어버리면** 재사용 대신 새 컨테이너를 만들려다 이름이 겹쳐서 충돌함. 노드 Stop과 VM 정상 종료만으로는 부족하고, **GNS3 앱 자체를 File → Quit으로 닫는 것**까지 해야 컨트롤러가 매핑을 정리함.
- **해결(즉시)**: 에러 메시지에 나온 컨테이너 ID로 `docker rm <id>` 실행 후 재시도.
- **해결(재발 방지, 사용자 확인 완료)**: 종료 순서를 다음과 같이 지키면 정상적으로 꺼짐 —
  1. 프로젝트에서 노드 전체 Stop
  2. GNS3 GUI를 **File → Quit**으로 종료 (창 X 버튼이 아니라 메뉴의 Quit)
  3. GNS3 VM은 SSH 접속 후 `sudo shutdown -h now`
- **배운 점**: GNS3에는 별도 "Close Project" 메뉴가 없고, **File → Quit이 프로젝트 종료 + 컨테이너 매핑 정리 신호를 겸함**. 창을 강제로 닫거나 VM/PC를 먼저 재부팅해버리면 이 정리 절차를 건너뛰게 되어 다음 실행 때 컨테이너 이름 충돌이 재발할 수 있음. "Stop 노드 → File→Quit → VM 정상 종료" 순서를 습관화할 것.

### 2026-07-23 — `no aaa root`/설정 초기화가 반복 재발하는 근본 원인: `/mnt/flash`가 애초에 영구 볼륨이 아니었음

- **증상**: 위 두 항목(409 Conflict 해결, `no aaa root` 우회)을 다 처리했는데도, 컨테이너가 새로 만들어질 때마다(특히 GNS3를 File→Quit으로 깨끗하게 종료했다가 다시 켠 뒤) `enable` 권한 거부 문제가 계속 재발함. 이번엔 `/mnt/flash/startup-config` 파일 자체가 아예 존재하지 않는 상태(`sed: can't read ... No such file or directory`)로 재발.
- **진단 과정**:
  1. `/mnt/flash/`를 `ls`해보니 `kickstart-config`, `zerotouch-config`만 있고 `startup-config`가 없음 → 이 컨테이너는 한 번도 `write`가 반영된 적 없는 완전 새 상태.
  2. `docker inspect <container_id>`로 `Mounts` 항목 확인 → 호스트에 바인드 마운트된 경로는 `/etc/network` 하나뿐. **`/mnt/flash`는 컨테이너 오버레이 파일시스템 안에만 존재하는 완전 휘발성 디렉토리**였음.
- **원인**: GNS3 Docker 템플릿(`ceos64`)을 만들 때 "Additional directories"에 `/mnt/flash`를 등록하지 않았음. 그래서 컨테이너가 살아있는 동안(Stop/Start로 같은 컨테이너 재시작)엔 `write`한 내용이 유지되는 것처럼 보였지만, **컨테이너 자체가 삭제·재생성되는 순간(예: GNS3 File→Quit 후 재시작, 또는 리소스 문제로 컨테이너가 재생성될 때) `/mnt/flash` 전체가 통째로 날아감**. 앞서 겪었던 "노드 재부팅 시 설정 초기화" 문제, `no aaa root` 반복 재발 문제 모두 결국 이 마운트 누락이 근본 원인이었을 가능성이 큼.
- **해결(즉시, 해당 세션 한정)**: bash 셸에서 `/mnt/flash/startup-config`를 직접 생성(`aaa root` 명시 포함) 후 노드 재부팅.
- **해결(근본, 진행 중)**: GNS3 Preferences → Docker containers → `ceos64` 템플릿 → **Additional directories에 `/mnt/flash` 추가**. 단, 이미 배치된 기존 노드는 템플릿을 고쳐도 자동 반영이 안 될 수 있어 노드 자체의 Configure 화면에서 동일 항목을 추가하거나, 안 되면 노드를 삭제 후 새로 배치해야 함. **(진행 중 — 다음 세션에서 결과 확인 필요)**
- **배운 점**: GNS3 Docker 템플릿을 만들 때 "이 컨테이너가 재생성돼도 살아남아야 하는 디렉토리가 뭔지"를 처음부터 명시적으로 챙겨야 함. cEOS의 경우 `/mnt/flash`(EOS의 설정·라이선스·로그 저장 위치, 실장비의 flash 메모리에 해당)가 그 대상. 컨테이너는 기본적으로 "언제든 버려지고 새로 만들어질 수 있는 존재"라는 전제로 설계됐기 때문에, 영구 데이터는 반드시 명시적으로 볼륨/바인드 마운트해야 한다는 Docker의 기본 원칙을 다시 확인한 사례.

### 2026-07-23 — ★진짜 원인: `Authorization denied for command 'enable'`은 **부팅이 덜 끝난 상태에서 접속**한 것이었음

- **증상**: 노드 재부팅 후 `docker exec -it <id> Cli`로 접속하면 `% Authorization denied for command 'enable': Default authorization provider rejects all commands`. `no aaa root` 제거, `aaa root secret` 설정, `/mnt/flash` 영구 마운트, `write`까지 다 해도 **재부팅할 때마다 재발**.
- **진단 과정 (오래 헤맨 경로 — 전부 오답이었음)**:
  1. `no aaa root`가 범인이라 판단 → `sed`로 startup-config에서 제거 → 그때는 되는 것 같았으나 재발
  2. `aaa root secret <pw>` 명시 설정 → 재발
  3. `/mnt/flash`가 영구 볼륨이 아니라서 설정이 날아가는 거라 판단 → GNS3 템플릿·노드에 Additional directories로 `/mnt/flash` 추가 → `findmnt`로 실제 ext4 영구 경로에 바인드된 것 확인 → 그래도 재발
  4. EOS가 Sysdb를 우선하고 텍스트 startup-config를 무시한다고 판단 → `/mnt/flash` 통째로 비우고 재부팅 → **성공** (그러나 이건 착시였음: 이때는 초기화가 오래 걸려서 결과적으로 오래 기다린 뒤 접속했던 것)
  5. 다시 재부팅하니 또 재발 → **"재부팅 직후 바로 들어갔는가?"를 의심** → 1~2분 기다린 뒤 접속하니 정상 동작. **원인 확정.**
- **원인**: cEOS는 컨테이너가 `running` 상태가 된 뒤에도 EOS 내부 에이전트(AAA 인가 provider 포함)가 전부 기동되기까지 **1~2분** 더 걸린다. 그 전에 `Cli`로 접속하면 인가를 처리할 provider가 아직 없어서 "Default authorization provider rejects all commands"로 모든 명령이 거부된다. **AAA 설정 문제도, 설정 영속성 문제도 아니었음.**
- **해결**: 노드 Start 후 **1~2분 기다렸다가** 접속한다. 그게 전부.
- **배운 점**:
  - **`docker ps`가 `running`이라고 해서 그 안의 애플리케이션이 준비된 건 아니다.** 컨테이너 생명주기(프로세스가 떴는가)와 애플리케이션 준비 상태(readiness)는 별개 — Docker/K8s에서 liveness와 readiness probe를 나누는 이유가 정확히 이것. 네트워크 장비 시뮬레이션에서도 "부팅 완료"의 기준을 컨테이너 상태가 아니라 **서비스 응답 가능 여부**로 잡아야 함.
  - **증상이 "조치를 해도 재발"하면, 조치 자체가 아니라 '조치 후 검증 방법'을 의심할 것.** 이번엔 매번 조치 직후 성급하게 접속해서 실패를 확인했기 때문에, 모든 조치가 무효인 것처럼 보였다. 4번 단계에서 우연히 성공한 것도 "오래 기다렸다"는 숨은 변수 때문이었고, 이 변수를 통제하지 않아 잘못된 결론(Sysdb 우선순위 가설)까지 갔다.
  - **부수 효과**: 헤매는 과정에서 `/mnt/flash` 영구 마운트를 제대로 설정한 것은 결과적으로 잘한 일. 원래 이게 없으면 컨테이너 재생성 시 설정이 실제로 날아가는 게 맞으므로, baseline 절차에 반드시 포함할 것.

### 참고 — cEOS 노드 기동 시 정상 절차 (정리)

1. GNS3에서 노드 Start
2. **1~2분 대기** (컨테이너가 `running`이어도 EOS 에이전트 기동 중)
3. `docker exec -it <container_id> Cli`로 접속 → `enable`
4. 설정 후 반드시 `write`
5. GNS3 종료 시: 노드 전체 Stop → **File → Quit** → GNS3 VM은 `sudo shutdown -h now`

> `/mnt/flash`가 Additional directories에 등록되어 있어야 `write`한 설정이 컨테이너 재생성 후에도 살아남는다. (`findmnt /mnt/flash`로 컨테이너 안에서 검증 가능)

### 2026-07-24 — ★GNS3 재시작 후 관리망 통신 두절: Cloud를 VM 주력 인터페이스에 물린 게 원인 → 배선 전용 host-only 어댑터 분리로 해결

- **배경**: Ansible PoC용 OOB 관리망(cEOS `Management0` → GNS3 Cloud → VM host-only `192.168.56.0/24`). 전날은 정상 동작(WSL→장비 SSH·Ansible 성공)했으나, GNS3/VM을 껐다 켠 뒤 **관리망 통신이 통째로 끊김**.
- **증상**:
  - 노드는 `running`, `show ip interface brief`에서 `Management0 192.168.56.11/24` **up/up**, promiscuous mode도 "모두 허용" 유지 — **다 정상처럼 보이는데** ping이 안 됨.
  - Windows/WSL → 장비(.11) `Destination Host Unreachable`(ARP 무응답). 단, Windows/WSL → VM(.102)은 정상 → **host-only 망 자체는 멀쩡, 컨테이너만 격리**.
  - 도중에 404(`No such container: <id>`), 유령 링크(`Link ID ... doesn't exist`) 동반.
- **진단 과정 (좁혀간 순서)**:
  1. **위치별 ping으로 격리**: VM→장비는 원래 ubridge 구조상 실패할 수 있어(컨테이너 응답이 VM 커널이 아닌 바깥으로 나감) 판단 기준이 못 됨. **컨테이너에서 바깥으로 나가는 ping**(`ceos64-3# ping 192.168.56.102`)을 기준으로 삼음 → `100% loss` = **컨테이너 egress 격리 확정**.
  2. `ip -br link show`(VM) → **veth 인터페이스가 하나도 없음**. 배선꾼(ubridge)은 떠 있는데 이을 가상선이 없는 상태.
  3. `docker exec <id> ip -br link show`(컨테이너 내부) → `eth0`(=Management0)~`eth3`가 **정상 주입돼 있고 LOWER_UP**. → **컨테이너 쪽 배선은 정상, host 쪽 veth↔ubridge↔eth0 구간이 안 섬**으로 확정.
  4. 링크 삭제·재연결, 컨테이너 전체 제거(`docker rm -f`) 후 클린 리셋(File→Quit로 VM 정상 종료 → 재부팅) → **그래도 재발**. 클린 리셋만으로는 부족.
- **원인**: GNS3 Cloud를 **VM의 주력 인터페이스 `eth0`(관리 IP `.102` + GNS3 컨트롤러 3080 접속을 겸하는 인터페이스)** 에 바인딩한 구성. VM 커널과 ubridge가 같은 eth0을 두고 경합해, 재시작 시 컨테이너 배선(veth 주입 + ubridge 브리지)이 안 서는 경우가 생김. 전날 성공은 우연히 순서가 맞았던 것.
- **해결(근본)**: VirtualBox → GNS3 VM 설정 → 네트워크에 **host-only 어댑터를 하나 더 추가(→ `eth2`)** 하고 **무차별 모드=모두 허용**, GNS3에서 Cloud를 **eth0이 아니라 이 전용 eth2에 재바인딩**. 배선 전용 인터페이스를 분리하니 겸용 충돌이 사라져 정상화(컨테이너→.102, Windows/WSL→.11 전부 성공).
  - **주의**: 클린 리셋(컨테이너 제거+VM 재부팅)만으로는 해결 안 됨 — 어댑터 분리가 실제 해결책이었음.
- **배운 점**:
  - **GNS3 Cloud는 VM 주력/관리 인터페이스에 물리지 말 것.** 배선 전용 host-only 어댑터를 따로 두는 게 정석(관리망과 랩 배선망 분리). 재시작 내구성이 여기서 갈림.
  - **"살아있어 보이는 것 ≠ 실제로 동작하는 것"의 반복 사례.** 컨테이너 running·Management0 up/up·promiscuous 유지 — 표면은 다 정상인데 실제 L2 경로는 끊겨 있었음. 앞선 "docker ps running ≠ EOS 준비 완료"와 같은 계열.
  - **진단 기준점을 올바로 잡기.** VM→컨테이너 ping은 구조상 실패할 수 있어 오답을 유발함. **컨테이너에서 바깥으로 나가는 ping(egress)** 을 기준으로 삼아야 "배선이 끊긴 것"이 명확히 드러남.
  - **404/409/유령 링크/veth 없음은 전부 "GUI(컨트롤러) 기억 ≠ 서버 실제 상태"라는 한 뿌리**의 다른 증상. (참고: 이 환경은 종료 시 컨테이너를 삭제하고 시작 시 새 ID로 재생성함 — 위 07-23 409 항목의 "Exited 재사용" 서술과 다름. 컨테이너 생명주기는 환경 설정에 따라 다를 수 있으니 실제 `docker ps -a`로 확인할 것.)

<!-- 이후 항목을 위 템플릿으로 추가 -->
