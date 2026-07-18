# 보안 설계

> Track A2. 접근통제·격리·관리평면 보호. (심화 하드닝은 후반 선택 항목)

## 접근 통제 (ACL)
- 부서 간 통신 정책 매트릭스: TODO
  - 예) 게스트 → 인터넷만 허용, 사내망 차단
  - 예) 일반 부서 → 서버팜은 필요한 포트만
- ACL 적용 지점: Distribution 계층

## 세그먼트 격리
- **DMZ**: 외부 공개 서버(웹/메일)를 내부망과 분리
- **management VLAN 분리**: 장비 관리(SSH)를 사용자 트래픽과 분리

## Management Plane 보호
- SSH만 허용(telnet 차단), 접속 소스 제한(ACL/VTY)
- 계정·비밀번호 정책, (선택)AAA

## 후반 선택 항목 (핵심 트랙 완성 후)
- port-security, DHCP snooping, DAI, 802.1X, AAA(TACACS+/RADIUS)

<!-- TODO(A2): 정책 매트릭스 확정, ACL 규칙 초안 -->
