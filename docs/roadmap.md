# 실행 로드맵

**설계·구축(Track A)과 자동화(Track B)를 동등 비중으로 구성.** Track A를 충분히 완성한 뒤 Track B로 진행한다.
각 Phase 완료 시 [`../journey.md`](../journey.md)에 결과를 기록한다.

## Track A — 네트워크 설계·구축 (포트폴리오 1순위)

| Phase | 내용 | 산출물 |
|---|---|---|
| **A0** ✅ | 저장소·문서 기반 + 계획 확정 | repo, CLAUDE.md, journey.md, roadmap.md |
| **A1** | 요구사항·논리 설계 — 요구사항 분석 → VLAN·**IP 주소 설계(VLSM)** → 라우팅 설계(OSPF area 분할·WAN) → 이중화 설계(HSRP/STP root/EtherChannel). **각 결정의 근거 문서화** | `design/requirements.md`, `ip-vlan-plan.md`, `routing-redundancy.md` |
| **A2** | 물리·보안 설계 — 장비 배치·링크·명명 규칙 + 보안 설계(ACL·DMZ·mgmt plane 분리) | `design/topology.md`, `security-design.md`, `naming-convention.md` |
| **A3** | 구축 — GNS3 토폴로지 구성 + **수동 기준선 설정**으로 end-to-end 통신 확보 | `configs/baseline/`, `topology/` |
| **A4** | 검증·장애 테스트 — show/ping/traceroute 검증 + **장애주입(링크 down)→failover 확인** + 트러블슈팅 로그 | `runbook/verification.md`, `failure-scenarios.md`, `troubleshooting.md` |
| **A5** | 엔드투엔드 검증 — VirtualBox 실제 호스트로 통신·서비스 증명 | 검증 로그 |

## Track B — Ansible 자동화 (차별점)

| Phase | 내용 | 산출물 |
|---|---|---|
| **B1** | 기반 — inventory·SSH 접속·facts 수집 (management VLAN을 GNS3 Cloud로 로컬 노출) | `ansible/inventory/`, `ansible.cfg` |
| **B2** | Day-0 프로비저닝 — hostname·mgmt·SSH·계정·NTP·logging·banner를 Jinja2 템플릿으로 일괄 주입 | `templates/`, `playbooks/` |
| **B3** | 서비스 배포 — VLAN·trunk·OSPF를 데이터 모델(group/host_vars) 기반 선언적 배포 | `group_vars/`, `host_vars/`, `playbooks/` |
| **B4** ★ | **신규 장비 온보딩** — inventory 추가→playbook→표준설정+VLAN 자동 완성 (핵심 시나리오) | 온보딩 playbook + 데모 |
| **B5** | 운영 자동화 — config 백업 + 의도설정 대비 drift(컴플라이언스) 점검 | `configs/backups/`, 점검 playbook |
| **B6** (선택) | CI/CD(git push→검증→배포), 멀티벤더(Arista) playbook | 파이프라인 정의 |

## 마무리
| Phase | 내용 |
|---|---|
| **C1** | 포트폴리오 가시화 — 토폴로지 다이어그램 + Ansible 실행/failover **데모(GIF)** + **정량 성과**("장비 N대 X초 프로비저닝", "링크 장애 Y초 failover") → README 정리 |

## 포트폴리오 보강 방침
- **기본 포함(확정)**: 트러블슈팅/장애 시나리오(A4), 엔드투엔드 검증(A5), 결과 가시화·정량 성과(C1), 설계 근거 문서화(A1~A2).
- **후반 보류("핵심만")**: 관측성/모니터링 스택(syslog·SNMP→Grafana/LibreNMS), 보안 하드닝 심화(port-security·DHCP snooping·AAA), IPv6/QoS — 핵심 트랙 완성 후 여유 시에만 추가.
- **후반 선택(심화 데모)**: 지사↔본사 **eBGP 전환**(현재 OSPF 단일도메인 확장 → 사이트 내부 OSPF/사이트 간 eBGP + 재분배로 교체. 노드 추가 없이 HQ-EDGE01·BR1/BR2-RTR01 설정만 변경. MPLS/통신사망 경유 시나리오를 시연하는 실무형 WAN 엣지 패턴). MLAG 등과 같은 급의 선택 심화 항목.
