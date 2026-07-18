# CLAUDE.md — 프로젝트 가이드

이 문서는 Claude Code 세션이 이 프로젝트의 맥락을 빠르게 파악하기 위한 가이드다.
**현재 진행 상황과 최신 결정은 항상 [`journey.md`](./journey.md)를 먼저 확인할 것.**

## 프로젝트 목적
네트워크 엔지니어 취업을 위한 포트폴리오. **중견기업 규모의 네트워크를 직접 설계·구축**하고,
**Ansible로 설정을 자동화**한다. 두 축(네트워크 설계·구축 / 자동화)을 동등한 비중으로 다룬다.

## 핵심 제약과 2-PC 워크플로우
장비 시뮬레이션은 x86 Cisco 이미지가 필요하고, 개발용 Mac은 M1/8GB라 로컬 구동에 부적합하다.
따라서 두 대의 컴퓨터로 역할을 나눈다.

```
┌─────────────────────────┐        git push/pull        ┌──────────────────────────┐
│   MacBook (M1) + Claude  │  ◀──────────────────────▶   │   Windows Desktop (16GB)  │
│  · 설계/계획 (Claude와)      │                             │  · GNS3 토폴로지 구동          │
│  · playbook·템플릿·문서 작성 │                             │  · Ansible 컨트롤러(WSL)      │
│  · config/로그 리뷰·디버깅   │                             │  · 실제 playbook 실행         │
└─────────────────────────┘                             └──────────────────────────┘
```

**협업 루프**: Mac에서 Claude와 playbook·config·문서를 설계·작성 → `git push` →
Windows에서 `pull` → GNS3에 실행 → 결과(`show` 출력·로그·config 백업)를 `git`으로 다시 가져와 → Mac에서 Claude와 리뷰·디버깅.

> **중요**: Claude(이 세션)는 GNS3나 실행 결과를 직접 볼 수 없다. 반드시 사용자가 **실행 결과물을
> 파일로 저장해 git으로 커밋**해야 리뷰·디버깅이 가능하다. `configs/backups/`, `docs/runbook/` 에 결과를 남긴다.

## 기술 스택
- **시뮬레이터**: GNS3 (Windows에 설치됨), 장비 이미지 = **Cisco IOL** (노드당 ≈100MB, 12~16노드)
- **벤더**: Cisco 단일 시작 → 여유 시 Arista vEOS 1대로 멀티벤더 데모(선택)
- **자동화**: Ansible + `cisco.ios` 컬렉션, `network_cli` connection, Jinja2 템플릿
- **컨트롤러**: Windows WSL (GNS3 장비와 같은 로컬 네트워크에서 SSH)
- **문서/기록**: Markdown, git

## 저장소 구조
```
docs/design/    네트워크 설계 문서 (요구사항·토폴로지·IP/VLAN·라우팅·보안·명명규칙)
docs/runbook/   검증 절차·장애 시나리오·트러블슈팅 로그
docs/roadmap.md 단계별 실행 로드맵 (Track A 설계·구축 / Track B 자동화)
topology/       GNS3 프로젝트 export, 다이어그램 이미지
configs/baseline/  수동 최초 설정(자동화 전 기준선, 참고용)
configs/backups/   Ansible이 백업한 running-config
ansible/        inventory / playbooks / roles / templates / ansible.cfg
scripts/        보조 스크립트
```

## 작업 규칙
- **문서화 우선**: 설계 결정은 항상 근거(rationale)와 함께 남긴다. 면접에서 "왜?"에 답할 수 있어야 한다.
- **journey.md 갱신 시점**: 각 Phase 완료 시, 또는 주요 의사결정이 있을 때 날짜별 엔트리로 기록.
- **세션 워크플로우**: **페이즈 경계마다 `/clear`** 를 권장한다. 페이즈를 넘어가기 전 journey.md에 **결론 + "다음 액션"** 을 적고 커밋한다(핸드오프 장치). 새 세션은 이 CLAUDE.md → journey.md → 해당 페이즈 문서 순으로 상태를 복원한다. 단 페이즈 중 반복 수정·디버깅 중에는 clear하지 않는다.
- **민감정보 금지**: 실제 자격증명은 커밋하지 않는다(ansible-vault/환경변수). `.gitignore` 참조.
- **응답 언어**: 한국어 (기술 용어·코드 식별자는 원문 유지).

## 로드맵 요약
- **Track A (설계·구축)**: A0 셋업 → A1 논리설계 → A2 물리·보안설계 → A3 구축 → A4 검증·장애테스트 → A5 엔드투엔드 검증
- **Track B (자동화)**: B1 기반접속 → B2 Day-0 프로비저닝 → B3 서비스배포 → **B4 신규장비 온보딩 ★** → B5 운영자동화 → B6 CI/CD·멀티벤더(선택)
- **마무리 C1**: 다이어그램·데모·정량 성과 → README 정리

상세는 [`docs/roadmap.md`](./docs/roadmap.md) 참조.
