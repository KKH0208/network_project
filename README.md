# Enterprise Network Design & Automation

# 프로젝트 소개

중견기업 규모(직원수 약 500명)의 엔터프라이즈 네트워크를 GNS3 가상 에뮬레이션 위에서 구현하였습니다. 이후 본사 및 지사의 라우터, 스위치등 네트워크 장비의 running-config 탬플릿화 하여 설정 이상이 감지되면 관리자에게 알림이 가도록 자동 드래프트 감지를 구현을 목표로 합니다.

# 전체 네트워크 토폴로지 
![네트워크 토폴로지](./images/topology.jpg)

# 사용 기술
| 영역 | 기술 |
|---|---|
| 시뮬레이션 | GNS3, Arista cEOS(Docker 컨테이너), VirtualBox |
| L2/L3 | VLAN, 802.1Q Trunk, MSTP, Port-Channel(LACP), OSPF, VRRP |
| 보안 | ACL(부서간 접근 통제)  |
| 자동화 | Ansible, arista.eos 컬렉션, Jinja2 템플릿화, WSL |

# 성과 
수작업으로 확인하던 네트워크 장비의 설정 이상 유무를 약 2분만에 확인  
![설정 드리프트](./images/drift.jpg)
