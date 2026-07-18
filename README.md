# Enterprise Network Design & Automation

중견기업 규모의 엔터프라이즈 네트워크를 직접 **설계·구축**하고, **Ansible로 설정을 자동화**한 포트폴리오 프로젝트.

> 🚧 진행 중 — 현재 단계: **A0(계획 수립 완료)**. 상세 진행 상황은 [`journey.md`](./journey.md) 참조.

## 프로젝트 개요
- **목표**: 실제 기업 네트워크에 준하는 토폴로지를 설계·구현하고, 신규 장비 추가 시 표준 설정이 자동 적용되는 자동화 파이프라인 구축.
- **규모**: 가상 중견기업(직원 ≈500) — 본사 3-tier + 지사 2 + WAN + DMZ.
- **차별점**: 네트워크 **설계 근거 문서화** + **장애 시나리오 검증** + Ansible **신규 장비 온보딩 자동화**.

## 아키텍처
```
                    [ Internet ]
                         │
                    ┌────┴────┐
                    │  FW/DMZ │
                    └────┬────┘
        ┌────────────────┴────────────────┐   ← 본사(HQ) Core (L3, 이중화, HSRP)
        │        Core-SW1 / Core-SW2       │
        └───┬───────────────────────┬──────┘
        Dist-SW1                 Dist-SW2       ← Distribution (L3)
        ┌───┴───┐               ┌───┴───┐
      Access-SW ...           Access-SW ...     ← Access (L2), VLAN별 부서
                    [ WAN 라우터 ] ═══ VPN/MPLS ═══ [ 지사1 ] / [ 지사2 ]
```
> 상세 다이어그램은 `topology/` 및 [`docs/design/topology.md`](./docs/design/topology.md) 참조. (구현 후 이미지 추가 예정)

## 사용 기술
| 영역 | 기술 |
|---|---|
| 시뮬레이션 | GNS3, Cisco IOL |
| L2/L3 | VLAN, 802.1Q Trunk, RSTP, EtherChannel(LACP), Inter-VLAN, OSPF, HSRP/VRRP |
| WAN/서비스 | Static/VPN, DHCP, DNS, NAT/PAT, ACL |
| 자동화 | Ansible, `cisco.ios`, Jinja2, WSL |
| 검증 | show/ping/traceroute, 장애주입 테스트, (엔드투엔드) VirtualBox |

## 저장소 구조
- [`docs/design/`](./docs/design/) — 요구사항·토폴로지·IP/VLAN·라우팅·보안·명명규칙 설계 문서
- [`docs/runbook/`](./docs/runbook/) — 검증 절차·장애 시나리오·트러블슈팅 로그
- [`docs/roadmap.md`](./docs/roadmap.md) — 단계별 실행 로드맵
- [`ansible/`](./ansible/) — inventory / playbooks / roles / templates
- [`configs/`](./configs/) — 수동 기준선 설정 / Ansible 백업 config
- [`topology/`](./topology/) — GNS3 프로젝트 export, 다이어그램

## 성과 (구현 후 정량 지표 기록 예정)
- ⏱️ 장비 N대 기본 프로비저닝 소요 시간
- 🔁 링크 장애 시 failover 소요 시간
- ✅ 신규 장비 온보딩 자동화 데모

---
*이 프로젝트는 네트워크 엔지니어 취업 포트폴리오로 진행됩니다.*
