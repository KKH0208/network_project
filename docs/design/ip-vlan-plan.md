# IP / VLAN 주소 설계

> Track A1. VLSM으로 부서·사이트별 서브넷을 설계하고, 각 결정의 근거를 남긴다.

## VLAN 계획
| VLAN ID | 이름 | 용도 | 서브넷 | 게이트웨이 |
|---|---|---|---|---|
| 10 | SALES | 영업 | TODO | TODO |
| 20 | DEV | 개발 | TODO | TODO |
| 30 | PROD | 생산 | TODO | TODO |
| 40 | MGMT-DEPT | 경영지원 | TODO | TODO |
| 99 | MGMT | 장비 관리(SSH) | TODO | TODO |
| 100 | SERVER | 서버팜 | TODO | TODO |
| 666 | GUEST | 게스트 | TODO | TODO |

## IP 주소 체계 (초안)
- 사설 대역: 예) `10.0.0.0/8` 을 사이트/계층별로 분할 (TODO)
- 본사 / 지사1 / 지사2 대역 분리
- Loopback, P2P 링크(/30 or /31), management 대역 별도 계획

<!-- TODO(A1): VLSM 서브넷 확정, 게이트웨이(HSRP VIP) 배정, P2P 링크 주소 -->
