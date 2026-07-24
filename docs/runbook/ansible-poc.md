# Ansible PoC — cEOS 자동 설정 가능성 검증

> Track B 착수 전 **선행 검증**. 12노드를 다 세운 뒤 "Ansible이 안 붙는다"를 발견하면
> 되돌리는 비용이 크다. cEOS 1노드로 **접속 경로 → 인증 → 설정 투입 → 멱등성 → 백업**까지
> 먼저 관통시킨 뒤 A3 본구축으로 넘어간다.

## 0. 왜 OOB(Management0) 관리망인가

| | in-band (VLAN 99 / 10.1.99.x) | **OOB (Management0)** |
|---|---|---|
| 컨트롤러 도달 경로 | 토폴로지 라우팅에 의존 | host-only L2 한 홉 |
| A4 장애 테스트 중 | 링크 죽이면 **관리 접속도 끊김** | 데이터 평면과 무관하게 생존 |
| 구축 초기(라우팅 미완성) | 접속 불가 | 즉시 접속 가능 |

cEOS는 컨테이너 `eth0`이 `MGMT_INTF=eth0` 설정에 의해 **`Management0`으로 매핑**된다.
우리 `interface-map.md`는 데이터 포트를 `Ethernet1`부터 쓰므로 **어댑터0이 비어 있다.**
여기에 관리망을 붙이면 설계 변경 없이 OOB가 확보된다.

**관리망 대역은 GNS3 VM의 host-only 대역을 그대로 쓴다** (통상 `192.168.56.0/24`).
별도 라우팅·NAT가 필요 없고, Windows·WSL이 이미 그 대역에 도달 가능하기 때문이다.

### 주소 배분 — **DHCP 풀을 피할 것**

VirtualBox host-only 네트워크는 기본적으로 **`.101 ~ .254`를 DHCP 풀**로 쓴다.
여기에 고정 IP를 넣으면 나중에 DHCP가 같은 주소를 재할당해 **IP 충돌**이 난다.
따라서 장비 고정 IP는 **`.2 ~ .99`** 구간만 사용한다.

| 범위 | 용도 |
|---|---|
| `192.168.56.1` | Windows 호스트 (VirtualBox가 자동 부여) |
| `192.168.56.2 ~ .9` | 예약 (GNS3 VM 등) |
| **`192.168.56.11 ~ .23`** | **장비 Management0 (고정)** |
| `192.168.56.101 ~ .254` | VirtualBox DHCP 풀 — **사용 금지** |

| 노드 | Management0 |
|---|---|
| PoC 검증용 1호기 (`poc-sw01`) | 192.168.56.11/24 |
| (본구축 시) HQ-CORE01 ~ BR2-SW01 | 192.168.56.11 ~ .23 |

---

## 1. 컨트롤러(WSL) 준비

```bash
sudo apt update && sudo apt install -y python3-pip python3-venv
python3 -m venv ~/.venv/net && source ~/.venv/net/bin/activate

pip install ansible ansible-pylibssh
#   ansible-pylibssh: network_cli 커넥션 성능/안정성이 paramiko보다 낫다.
#   설치 실패 시 paramiko로도 동작하나, 세션이 느려 command_timeout을 늘려야 한다.

cd /mnt/c/Users/KIM\ KIHYUN/Desktop/git/network/ansible
ansible-galaxy collection install -r requirements.yml

ansible --version && ansible-galaxy collection list arista.eos
```

> `ansible.cfg`는 **현재 디렉터리에 있을 때만** 읽힌다. 반드시 `ansible/`에서 실행할 것.
> (world-writable 디렉터리에서는 무시된다 — `/mnt/c` 경로에서 경고가 뜨면
> `export ANSIBLE_CONFIG=$PWD/ansible.cfg` 로 명시한다.)

---

## 2. GNS3 — 관리망 배선

> **★★ 가장 중요 — Cloud를 VM 주력 인터페이스에 물리지 말 것.**
> Cloud를 VM의 관리 IP가 붙은 인터페이스(예: `.102`가 달린 그것)에 바인딩하면,
> VM 커널과 ubridge가 같은 인터페이스를 두고 경합해 **재시작 시 배선(veth/ubridge)이 안 서서
> 통신이 두절**된다(2026-07-24 troubleshooting 참조 — 하루 종일 잡은 문제).
> 반드시 **배선 전용 host-only 어댑터를 따로 추가**해서 그것에 Cloud를 물린다.

**0. (선행) VM에 배선 전용 host-only 어댑터 추가** — VirtualBox에서
- GNS3 VM 종료 → 설정 → 네트워크 → 빈 어댑터 하나를 **호스트 전용 어댑터**로 연결
  (관리용과 **같은** `VirtualBox Host-Only Ethernet Adapter` = 같은 `192.168.56.0/24` 대역)
- **고급 → 무차별 모드 → 모두 허용** (컨테이너의 다른 MAC 프레임을 통과시키기 위해 필수)
- VM 부팅 후 새 인터페이스 이름 확인:
  ```bash
  ip -br link show          # 관리용(eth0, .102 달림) 외에 IP 없는 새 인터페이스(예: eth2)
  ```
  → **IP가 없는** 그 새 인터페이스(예 `eth2`)가 Cloud 전용이다.

1. GNS3 캔버스에 **Cloud** 노드를 놓고, **0에서 추가한 배선 전용 인터페이스(예 `eth2`)** 에 바인딩한다.
   - ⚠️ 관리 IP(`.102`)가 달린 인터페이스(eth0)에 물리지 말 것.
2. cEOS 노드의 **어댑터0(`eth0` = `Management0`)** 을 Cloud에 연결한다.
   - 노드 템플릿의 adapter 수가 부족하면 늘린다. 데이터 포트는 `Ethernet1`(어댑터1)부터다.
3. 노드 Start → **1~2분 대기** → `docker exec -it <id> Cli`

> **재시작 후 통신이 끊기면** (컨테이너 running·Management0 up/up인데 ping 안 됨):
> ① 컨테이너에서 egress 확인 `ceos64-3# ping 192.168.56.102` → `100% loss`면 배선 격리.
> ② `ip -br link show`(VM)에 `veth`가 없으면 배선 안 선 것. → 컨테이너 전체 제거 후 노드 재생성.
> ③ 그래도 반복되면 위 "전용 어댑터 분리"가 됐는지 재확인. 상세는 troubleshooting.md 2026-07-24.

---

## 3. 장비 측 최소 설정

```
enable
configure terminal
!
hostname poc-sw01
!
username netadmin privilege 15 role network-admin secret Lab0nly!
enable secret Lab0nly!
!
interface Management0
   no shutdown
   ip address 192.168.56.11/24
!
management ssh
   no shutdown
!
end
write
```

> **★ ACL 주의**: `configs/baseline/*.cfg`의 `management ssh`에는 `ip access-group VTY-MGMT in`이
> 걸려 있고, `VTY-MGMT`는 `10.1.99.0/26` · `10.3.99.0/27` · `10.255.0.0/24`만 허용한다.
> **OOB 대역이 빠져 있어 Ansible이 SSH 단계에서 거부된다.**
> PoC에서는 ACL 없이 검증하고, 통과 후 13개 config의 `VTY-MGMT`에 아래를 추가한다.
> ```
> 5 permit ip 192.168.56.0/24 any    ! OOB 관리망 (Ansible 컨트롤러)
> ```

---

## 4. 도달성 사다리 (실패 지점을 좁히는 순서)

한 번에 WSL→장비를 시도하지 말고 **아래 순서로 끊어서** 확인한다.
어느 칸에서 끊기는지가 곧 원인이다.

| # | 위치 | 명령 | 실패 시 원인 |
|---|---|---|---|
| 1 | cEOS | `show ip interface brief` | Management0에 IP/up 미적용 |
| 2 | GNS3 VM | `ping 192.168.56.11` | Cloud 바인딩 인터페이스 오지정 |
| 3 | Windows(PowerShell) | `ping 192.168.56.11` | VirtualBox host-only 어댑터 비활성/방화벽 |
| 4 | WSL | `ping 192.168.56.11` | **WSL2 NAT가 host-only로 라우팅 못 함** (아래 참조) |
| 5 | WSL | `ssh netadmin@192.168.56.11` | 계정/`management ssh`/ACL |

**4번에서 막히면** — WSL2는 자체 NAT 네트워크라 VirtualBox host-only 대역으로 못 나갈 수 있다.

> **★ `networkingMode=mirrored`는 이 환경에서 쓸 수 없다.**
> 미러 네트워킹은 **Windows 11 22H2 이상 전용**이고, 본 호스트는 Windows 10 (19045)이다.
> 즉 "안 되면 미러 모드"라는 안전판이 없으므로, 아래 순서로 대응한다.

1. **먼저 그냥 시도한다.** WSL2는 Windows 호스트를 게이트웨이로 쓰므로,
   host-only 대역으로 그대로 나가지는 경우가 많다. 상당수는 여기서 끝난다.
2. 안 되면 WSL에서 라우팅·NAT 상태를 확인한다.
   ```bash
   ip route            # default via 172.x.x.1 (= Windows 호스트) 인지
   traceroute -n 192.168.56.11
   ```
   Windows 방화벽이 vEthernet(WSL) → host-only 전달을 막는 경우가 있으므로
   PowerShell(관리자)에서 임시로 프로필 방화벽을 내려 원인을 분리한다.
3. 그래도 안 되면 **Ansible 컨트롤러를 GNS3 VM 안에 둔다**
   (`pip install --user ansible`). 저장소는 VM에서 `git clone`.
   도달성 문제는 완전히 사라지지만 ① 저장소 사본이 하나 더 생기고
   ② 부족한 VM RAM을 추가로 쓴다. playbook은 그대로 재사용 가능하다.

### WSL 메모리 상한 (필수)

WSL2는 기본적으로 호스트 RAM의 50%(16GB 호스트 → 최대 8GB)까지 점유한다.
GNS3 VM이 11~12GB를 선점한 상태라 그대로 두면 호스트가 스왑에 빠진다.
Ansible 컨트롤러는 실사용 200~400MB면 충분하므로 상한을 건다.

```ini
# C:\Users\<user>\.wslconfig
[wsl2]
memory=2GB
processors=2
swap=2GB
```
저장 후 PowerShell에서 `wsl --shutdown` (다음 기동부터 적용).

---

## 5. 플레이북 실행

```bash
cd ansible
export CEOS_USER=netadmin
export CEOS_PW='Lab0nly!'

# ① 붙는가
ansible-playbook playbooks/poc-01-connect.yml -v

# ② 드라이런 — 무엇이 바뀔지 사전 확인
ansible-playbook playbooks/poc-02-config.yml --check --diff

# ③ 실제 투입
ansible-playbook playbooks/poc-02-config.yml --diff

# ④ 재실행 → changed=0 이어야 멱등성 통과
ansible-playbook playbooks/poc-02-config.yml --diff

# ⑤ 원복
ansible-playbook playbooks/poc-02-config.yml -e poc_state=deleted --diff
```

### 통과 기준
- [ ] `poc-01`에서 `ansible_net_version` = `4.36.1F` 출력
- [ ] `poc-01`의 `show running-config`가 성공 → **become(enable) 동작 확인**
- [ ] `poc-02` 1회차 `changed=1`, **2회차 `changed=0`** → 멱등성 확인
- [ ] `--check --diff`가 실제 투입 없이 변경 예정 명령을 출력
- [ ] `configs/backups/poc-sw01-{before,after}.cfg` 생성
- [ ] 노드 재기동 후에도 VLAN 999 생존 → `write` + `/mnt/flash` 영구화 확인

---

## 6. 예상 실패와 대응

| 증상 | 원인 | 대응 |
|---|---|---|
| `Authorization denied for command 'enable'` | **부팅 미완료** (컨테이너 running ≠ EOS 준비 완료) | 1~2분 대기 후 재시도. 설정 문제가 아니다 |
| `Failed to authenticate` | 계정 미생성 / 환경변수 미설정 | `echo $CEOS_PW` 확인, 장비에서 `show user-account` |
| `timeout ... waiting for privilege escalation prompt` | `ansible_become_password` 누락 | group_vars 확인. EOS는 `become_method: enable` |
| `Connection refused` (22) | `management ssh` shutdown | 장비에서 `show management ssh` |
| 연결은 되는데 즉시 끊김 | `VTY-MGMT` ACL이 OOB 대역 미허용 | §3 ACL 주의 참조 |
| `command timeout triggered` | cEOS 응답 지연 | `ansible.cfg`의 `command_timeout` 상향 |
| `ansible.cfg` 무시됨 | `/mnt/c`가 world-writable | `export ANSIBLE_CONFIG=$PWD/ansible.cfg` |

---

## 7. PoC 통과 후 할 일

1. 13개 baseline config의 `VTY-MGMT`에 OOB 대역 추가
2. `docs/design/interface-map.md`에 **Management0 = OOB 관리망** 항목 추가, 노드별 관리 IP 표 확정
3. `inventory/production.yml` 작성 (역할별 그룹: core / dist / access / edge / branch)
4. baseline config를 Jinja2 템플릿으로 분해 → **B2 Day-0 프로비저닝**
