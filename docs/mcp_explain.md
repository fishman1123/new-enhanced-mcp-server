# auto-mcp-server 프로젝트 설명

> Claude Desktop / Claude Code용 로컬 MCP(Model Context Protocol) 서버
> Jira · Confluence · Git · Kroki 통합 자동화 도구

---

## 1. 프로젝트 개요

- **Claude Desktop / Claude Code용 로컬 MCP 서버 개발**
- Jira 이슈 관리, Confluence 위키 자동 생성, Git 저장소 분석, 다이어그램 생성을
  **단일 MCP 서버로 통합**하여 총 **19개의 툴** 제공
- AI 에이전트가 개발자의 반복적인 **이슈 관리 → 커밋 분석 → 문서화** 파이프라인을
  자연어 명령만으로 완결할 수 있도록 자동화

---

## 2. 통합 및 자동화 역량

### 2.1 Jira 통합

- **Jira REST API 기반 이슈 조회/전이/완료/필터(JQL) 생성 기능 구현**
- 프로젝트별 커스텀 필드(due_date, wiki_date 등) **동적 매핑** 구현
- **영/한 상태값 매핑 레이어 개발** — 에이전트가 "done"을 요청하면
  프로젝트별 실제 상태값("완료", "배포완료" 등)으로 자동 확장 처리
- Jira 첨부파일(텍스트/엑셀/이미지) 자동 파싱 및 MCP `ImageContent`로 변환하여
  Claude가 시각적으로 확인 가능하도록 개발
- 워크로그, 워쳐, 스프린트, 릴리즈 버전 등 부가 기능 통합 개발

### 2.2 Confluence 위키 자동 생성

- **Jira 이슈 메타데이터 + Git 커밋 이력을 결합한 위키 페이지 자동 생성 로직 개발**
- **Jinja2 템플릿 엔진 + YAML 정의 기반 3가지 워크플로우 개발**
  - **Workflow A**: Jira 이슈 기반 자동 페이지 생성
  - **Workflow B**: Git 커밋/브랜치 직접 입력 기반 페이지 생성
  - **Workflow C**: 자유 양식 커스텀 페이지 생성
- **세션 기반 다단계 승인 워크플로우 구현** (30분 TTL 인메모리 세션 스토어)
  — 초안 생성 → 사용자 검토 → 최종 승인/게시 흐름 지원
- 연/월별 페이지 제목 포맷 자동 계산 (작성자 이름 치환 포함)
- Confluence CRUD 전 기능 통합 (생성/조회/수정/삭제/댓글/첨부/이력)

### 2.3 Git 로컬 저장소 분석

- **다중 Git 저장소 자동 감지 및 브랜치 판별 로직 개발**
  - 머지 커밋 우선 탐색 → 활성 브랜치 순으로 검색
  - 모호할 경우 사용자에게 명시적 선택 요청
- **브랜치별 커밋 수집 및 diff 분석 기능 구현**
- `MAX_DIFF_CHARS` 기반 **diff 크기 제한 처리**로 LLM 컨텍스트 최적화
- `GIT_REPOSITORIES` 환경변수 기반 다중 저장소 매핑 지원

### 2.4 다이어그램 자동 생성

- **Kroki 기반 15+ 다이어그램 유형 렌더링 통합**
  (Mermaid, PlantUML, C4, GraphViz, BlockDiag 등)
- **Docker 컨테이너 라이프사이클 자동 관리 구현**
  — 서버 시작 시 자동 기동, 종료 시 자동 정지로 수동 Docker 관리 불필요
- 생성된 다이어그램을 **Confluence 페이지에 자동 첨부** 기능 개발

---

## 3. 아키텍처 설계

### 3.1 헥사고날(포트 & 어댑터) 아키텍처 적용

```
src/
├── domain/         # 순수 엔티티/비즈니스 로직 (외부 의존성 없음)
├── application/    # use-case + service + port 인터페이스
├── adapters/
│   ├── inbound/    # MCP 프로토콜 인터페이스 (툴 디스패처)
│   └── outbound/   # 외부 시스템 클라이언트 (Jira/Confluence/Git/Kroki)
└── configuration/  # 설정 로드 + DI 컨테이너
```

- **레이어 분리로 신규 통합 확장 용이** — GitLab, Slack 등 추가 시
  어댑터만 구현하면 되는 구조 확보

### 3.2 의존성 주입(DI) 컨테이너 구현

- 애플리케이션 부팅 시 모든 어댑터 · 유스케이스를 **단일 컨테이너에 조립**
- **싱글톤 캐싱**으로 재사용성 및 부팅 성능 확보

### 3.3 멀티테넌트 설정 시스템

- **`JIRA_PROJECT_CONFIGS` JSON 기반 프로젝트별 설정 외부화**
- 프로젝트마다 상이한 커스텀 필드 ID, 상태값, 완료일 필드를
  **코드 수정 없이 환경변수로 관리** 가능하도록 설계
- 신규 프로젝트 추가 시 배포 없이 설정만으로 대응

---

## 4. 기술 스택 및 라이브러리 활용

| 분류            | 기술/라이브러리                | 활용 목적                              |
| --------------- | ------------------------------ | -------------------------------------- |
| 프로토콜        | MCP SDK (mcp==1.9.4)           | Claude와의 stdio 기반 통신             |
| 언어/런타임     | Python 3, asyncio              | 비동기 I/O 처리                        |
| 데이터 검증     | Pydantic, dataclass(frozen)    | 설정/엔티티 불변성 보장                |
| HTTP 클라이언트 | httpx                          | Jira/Confluence REST API 호출          |
| 템플릿 엔진     | Jinja2                         | 위키 페이지 동적 생성                  |
| 설정 관리       | python-dotenv, PyYAML          | 환경변수 + YAML 템플릿 로드            |
| 컨테이너        | Docker (Kroki)                 | 다이어그램 렌더링 격리 실행            |
| 로깅            | logging (RotatingFileHandler)  | stderr + 파일 이중 로깅                |

---

## 5. 기술적 특이사항

- **불변성 지향 설계** — `frozen=True` dataclass로 설정 · 엔티티의 상태
  예측 가능성 확보
- **이중 로깅 구성** — Claude Desktop 콘솔(stderr) + 로테이팅 파일
  (`logs/mcp-server.log`)로 디버깅 편의성 향상
- **자동 리소스 관리** — Kroki Docker 컨테이너를 서버 라이프사이클에 바인딩
- **비동기 스트리밍 통신** — `stdio_server()` 기반으로 Claude와의 실시간
  요청/응답 처리

---

## 6. 개발 성과

- 개발자의 **이슈 관리 → 커밋 분석 → 위키 문서화**의 전체 파이프라인을
  Claude 에이전트를 통해 **자연어 명령만으로 완결** 가능하도록 자동화
- **19개 MCP 툴** 제공으로 반복 업무 시간 절감
- **헥사고날 아키텍처** 채택으로 신규 통합(GitLab, Slack 등) 추가 시
  어댑터만 구현하면 되는 확장성 확보
- **멀티테넌트 설정 시스템**으로 여러 Jira 프로젝트를 단일 서버로 지원

---

## 7. 제공 MCP 툴 목록 (19개)

### Jira (6개)
`get_jira_issue`, `get_jira_issues`, `complete_jira_issue`,
`transition_jira_issue`, `create_jira_filter`, `get_jira_project_meta`

### Git (2개)
`collect_branch_commits`, `analyze_branch_changes`

### Wiki (8개)
`create_wiki_issue_page`, `create_wiki_page_with_content`,
`create_wiki_custom_page`, `get_wiki_page`, `update_wiki_page`,
`get_wiki_child_pages`, `get_wiki_generation_status`,
`approve_wiki_generation`

### Diagram (2개)
`generate_diagram`, `attach_diagram_to_wiki`

### Utility (1개)
`reload_wiki_templates`
