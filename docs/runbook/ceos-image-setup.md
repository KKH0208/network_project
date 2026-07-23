# cEOS 이미지 수동 등록 절차 (GNS3 + Docker)

> GNS3의 Import Appliance 마법사(`.gns3a` 기반) 대신 **수동으로** cEOS 이미지를 등록하는 절차.
> 2026-07-22~23 실제 수행 기록 기준. 문제 발생 이력은 [`troubleshooting.md`](./troubleshooting.md) 참조.

## 전제 조건

- Windows에 GNS3 설치됨
- **GNS3 VM이 구동 중** (VirtualBox 기반). Docker 컨테이너는 리눅스 커널이 필요하므로 필수.
  - Preferences → GNS3 VM → Enable 체크, Virtualization engine = VirtualBox
  - VM 콘솔의 `Information` 메뉴에서 IP 확인 (예: `192.168.56.102`, Host-only 대역)
  - 기본 계정: `gns3` / `gns3`

---

## 1. 이미지 다운로드 (Arista)

[arista.com](https://www.arista.com/en/support/software-download) → 무료 계정 등록 → **cEOS-lab** 섹션

- 받을 것: **`cEOS64-lab-<버전>.tar.xz`** (예: `cEOS64-lab-4.36.1F.tar.xz`)
- 주의: `cEOS-lab`(32bit, 레거시), `cEOSarm-lab`(ARM)이 아니라 **`cEOS64-lab`**

## 2. GNS3 VM으로 파일 전송 (scp)

> ⚠️ **반드시 별도의 인터랙티브 터미널**(PowerShell/Git Bash 직접 실행)에서 수행할 것.
> 에이전트/파이프 기반 실행 채널은 TTY가 없어 SSH 비밀번호 프롬프트가 뜨지 않고 조용히 실패한다.
> (이때 나오는 `Host key verification failed`는 오해를 부르는 메시지 — 실제 원인은 `read_passphrase: can't open /dev/tty`)

```bash
scp "C:\Users\<사용자>\Downloads\cEOS64-lab-4.36.1F.tar" gns3@192.168.56.102:/home/gns3/
```

## 3. VM 접속 후 압축 해제

```bash
ssh gns3@192.168.56.102

unxz ~/cEOS64-lab-4.36.1F.tar     # .tar.xz → .tar (원본 대체됨)
file ~/cEOS64-lab-4.36.1F.tar         # 반드시 검증
```
이거 확장자는 tar로 써있는데 내용은 tar.xz임. 

- 기대 출력: `POSIX tar archive` (약 2.7GB)
- `XZ compressed data`가 나오면 아직 압축 상태 — Windows GUI 압축 도구는 **이름만 바꾸고 내용은 안 푸는 경우가 있음**. 반드시 `file`로 실제 포맷 검증.

## 4. Docker 이미지 등록 — `import` (⚠️ `load` 아님)

```bash
docker import ~/cEOS64-lab-4.36.1F.tar ceos64:4.36.1F
docker images    # 등록 확인
```

- `sha256:...` 해시가 출력되면 성공
- **`docker load`를 쓰면 `unrecognized image format` 에러가 난다.**
  - `docker load` = `docker save`로 만든 아카이브(레이어 + `manifest.json` 구조)를 복원
  - `docker import` = **rootfs를 통째로 tar로 뜬 것**에서 새 이미지 생성 ← Arista의 배포 형식

## 5. GNS3 Docker 템플릿 생성

GNS3 GUI → **Edit → Preferences → Docker containers → New**

| 항목 | 값 |
|---|---|
| Existing image | `ceos64:4.36.1F` |
| Name | `ceos64` |
| Adapters | 필요한 인터페이스 수 (예: 4) |
| Console type | `telnet` |
| Start command | 아래 참조 |
| **Additional directories** | **`/mnt/flash`** ← ★필수 |

**Start command** (한 줄):
```
/sbin/init systemd.setenv=INTFTYPE=eth systemd.setenv=ETBA=1 systemd.setenv=SKIP_ZEROTOUCH_BARRIER_IN_SYSDBINIT=1 systemd.setenv=CEOS=1 systemd.setenv=EOS_PLATFORM=ceoslab systemd.setenv=container=docker systemd.setenv=MAPETH0=1 systemd.setenv=MGMT_INTF=eth0
```

각 파라미터 의미:
- `INTFTYPE=eth` — 인터페이스 이름 접두사
- `ETBA=1` — EOS 부팅 에이전트 활성화
- `SKIP_ZEROTOUCH_BARRIER_IN_SYSDBINIT=1` — ZTP(제로터치 프로비저닝) 대기 건너뛰기 (없으면 부팅이 멈춤)
- `CEOS=1`, `EOS_PLATFORM=ceoslab`, `container=docker` — 컨테이너 모드로 동작하도록 지정
- `MAPETH0=1`, `MGMT_INTF=eth0` — 컨테이너의 `eth0`을 관리 인터페이스(`Management0`)로 매핑

### ★ `/mnt/flash`를 반드시 등록해야 하는 이유

`/mnt/flash`는 EOS가 설정(`startup-config`)·Sysdb를 저장하는 곳으로, **실장비의 flash 메모리에 해당**한다.
등록하지 않으면 컨테이너 오버레이 파일시스템 안에만 존재하므로, **컨테이너가 재생성될 때 `write`한 설정이 통째로 소실**된다.
(노드 Stop/Start로 같은 컨테이너를 재시작할 때는 멀쩡해 보여서 발견이 늦어지기 쉬움)

**검증 방법** — 컨테이너 안에서:
```bash
docker exec -it <container_id> bash
findmnt /mnt/flash
```
`/dev/sdb1[/gns3/projects/<프로젝트UUID>/project-files/docker/<노드UUID>/mnt/flash]` 처럼
**실제 ext4 경로**가 나와야 정상. 아무것도 안 나오면 마운트 실패.

> 참고: GNS3는 Additional directories를 일단 `/gns3volumes/<경로>`에 바인드한 뒤,
> 컨테이너 entrypoint(`/gns3/init.sh`)가 `GNS3_VOLUMES` 환경변수를 보고 실제 경로로 옮긴다.
> `docker exec <id> env | grep GNS3_VOLUMES`로 목록에 포함됐는지 확인 가능.

---

## 6. 노드 배치 및 접속

1. 토폴로지에 노드 배치 → **Start**
2. **1~2분 대기** ← ★필수
   - cEOS는 `docker ps`에 `running`으로 떠도 EOS 내부 에이전트(AAA 인가 provider 포함)가 다 올라오기까지 시간이 더 걸린다.
   - 성급히 접속하면 `% Authorization denied for command 'enable': Default authorization provider rejects all commands` 발생.
3. 접속:
   ```bash
   docker ps                              # 컨테이너 ID 확인
   docker exec -it <container_id> Cli      # EOS CLI 진입
   ```
   > GNS3 내장 telnet 콘솔은 현재 정상 동작하지 않음(컨테이너 PID1 systemd에 read-only로 붙어 부팅 로그만 반복 재생).
   > `docker exec` 방식을 표준 접속 수단으로 사용 중.
4. 설정 후 **반드시 `write`**

## 7. 종료 절차

순서를 지키지 않으면 좀비 컨테이너가 남아 다음 실행 시 `409 Conflict`(컨테이너 이름 충돌)가 발생한다.

1. 프로젝트의 **노드 전체 Stop**
2. GNS3 GUI를 **File → Quit** 으로 종료 (창 X 버튼 아님. 별도 "Close Project" 메뉴는 없고 Quit이 그 역할을 겸함)
3. GNS3 VM: `ssh gns3@192.168.56.102` → `sudo shutdown -h now`

**409 Conflict 발생 시 대처**:
```bash
docker rm <에러 메시지에 나온 container_id>
# 또는 쌓인 Exited 컨테이너 일괄 정리
docker container prune
```

---

## 부록 — 자주 쓰는 확인 명령

```bash
docker ps                          # 실행 중 컨테이너
docker ps -a                       # 종료된 것 포함 전체
docker images                      # 등록된 이미지
docker inspect <id>                # 마운트·환경변수·부팅 파라미터 전체
docker exec -it <id> Cli           # EOS CLI 진입
docker exec -it <id> bash          # 컨테이너 리눅스 셸 (EOS CLI가 잠겼을 때의 최후 수단)
```

> **cEOS의 장점**: EOS CLI가 AAA 설정 등으로 완전히 잠겨도 `docker exec ... bash`로 OS 레벨 접근이
> 항상 남아있어 `/mnt/flash/startup-config`를 직접 편집해 복구할 수 있다. 실물 장비 대비 컨테이너 랩의 실질적 이점.
