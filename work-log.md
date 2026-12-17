## 2026-12-18 02:15 KST — yongsankim VM 백업 마운트 연결 (yongsankim #4)

- `archivej-backups:yongsankim` -> `~/백업` rclone 마운트 구성 (playbook §4-5). homi(#37)과 동일: remote 이식 + `mount-backup.sh` + systemd `backup-mount.service`(**Type=simple**) + hypr autostart 이중.
- 검증: `~/백업/DESIGN.md` 노출 · `active` · fuse.rclone 마운트 확인. 자동백업 스케줄 미설치(마운트만). vm-management.md·playbook §11 표 갱신.


## 2026-12-18 KST — 이슈 #3 재검증 + 잔여 2건 소유자 보류 결정 (yongsankim #3)

- 완료 4건 재검증 유지:
  - Hugo 빌드 `--panicOnWarning` **0경고** (KO 323 / EN 328, EXIT 0, hugo v0.172.3)
  - 주요 URL 8개 전부 **200 OK** (`https://ys.docuteller.space`)
  - 문서 커밋·push: local = origin/main = `2326052`
  - production-status legacy 해제: archivej `ede74b5` 반영 확인
- 잔여 2건 **소유자 결정으로 보류** (2026-12-18):
  - items md 백업 복원(0/602): **추후 처리** — 이 VM에 rclone 설치만 되어 있고 원격 설정·Drive 접근 없음. 백업 본체는 Drive `backups/2026-06-07-final-source/content/items/`
  - PROJECT_REQUESTS 갤러리·해제 규칙 점검: **보류** — Drive 문서 접근 불가

## 2026-12-15 KST — 이슈 #3 잔여 할일 처리 + Hugo deprecation 경고 제거 (yongsankim #3)

- `hugo --panicOnWarning` **0경고 통과** (KO 323 / EN 328, EXIT 0) — 템플릿 6곳 `.Params.summary`/`.Params.description` → `.RawSummary`/`.Description` 교체 (Hugo 0.169+ deprecation).
  - 대상: `_default/taxonomy.html`, `_default/baseof.html`, `_default/terms.html`, `_default/search.json`, `categories/terms.html`, `categories/taxonomy.html`, `posts/list.html`, `items/list.html`, `items/single.html`, `exhibition/section_single.html`, `partials/marketing/elements/header.html`, `partials/marketing/customs/today-yongsankim.html`, `partials/roll/browse/item-list-sections.html`
- 주요 URL 실측: `/`, `/items/`, `/posts/`, `/categories/`, `/tags/`, `/search/`, `/sitemap.xml`, `/index.xml` 모두 **200 OK** (`https://ys.docuteller.space`).
- production-status `legacy projects` 분류 재검토: yongsankim은 2026-07-04 legacy 메모 대상이나, ① Brain path가 AGENTS.md에 명시 ② dummy.md 생성 완료(2026-09-20 production-status 기록) ③ Production 운영 중 → **legacy 분류 해제 타당**. 단, archivej `context/legacy/production-status.md` Live checks 행의 baseURL이 `yongsankim.pages.dev`로 되어 있어 `ys.docuteller.space`로 갱신 필요 (archivej 저장소 작업 — 별도 처리).
- items 백업 복원·PROJECT_REQUESTS 점검: **이 VM에서 Google Drive 접근 불가** (Mount·rclone 없음, AGENTS.md 경로는 맥 전용) — 복원 범위 소유자 확정 필요.
- dummy.md: 이 저장소에 존재하지 않음. Brain은 맥 `/Users/woonjjang/ai/archivej/yongsankim/dummy.md` (AGENTS.md 기재) — 저장소 외 파일이므로 커밋 대상 아님.

## 2026-12-15 02:25 KST — yongsankim VM(mini) 생성 + ~/ai/yongsankim 작업환경 구축 (plans #242)

- mini Omarchy VM `yongsankim` (`yongsankim-vm`) 생성 — SSH 2227 · noVNC 6085 · `https://yongsankim.tcgc.uk` (무Access 열림).
- 게스트 셋업: gh(tcg-mimo) · mimo · Zed(기본폴더 `~/ai/yongsankim`) · Superwhisper(ko) · wayvnc · 화면 14px+1.6배율 · hugo 빌드 검증(KO 323/EN 328, EXIT 0).

## 2026-11-27 KST — Google Search Console 연동·SEO 키워드 등록 (archivej #40)

- GSC 사이트 등록·sitemap 제출·검증 완료(tcgc.uk 계열은 도메인 검증 커버).
- 소유권 검증 메타 태그 반영 + API 검증 완료. docuteller.space 도메인 속성은 DNS TXT 대기.
- SEO 대상 키워드 config 등록: yongsankim, 용산킴, 용산킴 아카이브, YongsanKim archives
- 키워드 노출 데이터는 `plans/gsc/gsc_tool.py sync` 보고서로 정기 집계. 상세: archivej #40.

## 2026-11-16 KST — 커스텀 도메인 ys.docuteller.space 연결 (yongsankim #1)

- 소유자 지시("yongsankim 사이트 도메인을 ys.docuteller.space") → [yongsankim #1](https://github.com/text-consulting-group/yongsankim/issues/1) 신설·처리.
- Pages 프로젝트 `yongsankim`에 `ys.docuteller.space` 등록 완료(초기화 중 — DNS 대기) · config `baseURL` 전환·재빌드(ko 440/en 328)·배포 완료.
- **DNS CNAME 소유자 조치 필요**: wrangler 토큰 DNS 쓰기 불가(code 10000) — `ys` → `yongsankim.pages.dev` (Proxied) 레코드를 docuteller.space 존에 추가 필요.
- npm 의존성 미설치로 빌드 실패 → `npm install` 후 통과(postcss/tailwind).

# yongsankim 작업 기록

## 2026-10-23 KST — 할 일 정리 (추적용)

| # | 할 일 | 상태 | 비고 |
|---|-------|------|------|
| 1 | `content/items` md 백업 복원 완료 | **보류** (소유자 결정 2026-12-18 — 추후 처리) | 이 VM 0/602, Drive 접근 불가(rclone 원격 설정 없음). 백업 본체는 Drive `backups/2026-06-07-final-source/content/items/` 602개 |
| 2 | `AGENTS.md`·`dummy.md`·`work-log.md` git 커밋 | **완료** | AGENTS.md·work-log.md 커밋됨. dummy.md는 저장소 외 Brain(맥 경로) — 커밋 대상 아님 |
| 3 | `PROJECT_REQUESTS.md` 갤러리·해제 규칙 점검 | **보류** (소유자 결정 2026-12-18) | Drive 문서 접근 불가 — 업로드 또는 맥에서 확인 후 재개 |
| 4 | production-status `legacy projects` 분류 재검토 | **완료** (2026-12-15) | yongsankim legacy 해제 타당 (Brain path·dummy.md·Production 운영 확인). archivej production-status baseURL 갱신은 별도 |
| 5 | Hugo 빌드 회귀 (`hugo --panicOnWarning`) | **완료** (2026-12-15) | 0경고 KO 323/EN 328. 주요 URL 8개 200 OK |
| 6 | 원격 push (github.com/text-consulting-group/yongsankim) | **완료** (2026-12-15) | 커밋 동기화 후 push |

### 참고 (2026-10-23 확인)

- git history: items md **미추적** (first commit에 `.DS_Store`만). 삭제 커밋 없음
- 복구 정본: Drive 백업 602개 (2026-06-07-final-source)
- Owner requests: Drive `PROJECT_REQUESTS.docx` / `PROJECT_REQUESTS.md` — 확정 작업은 `[V]` 위주, 신규 요청은 해당 문서에 기록
- Production URL: https://yongsankim.pages.dev/

## 2026-09-18 — 작업 로그 초기 생성

- 기존 프로젝트 폴더에 `work-log.md`와 `worklog.md`가 없어 표준 작업 로그를 생성함
- 다음 작업부터 날짜·대상·처리 내용·확인 결과·다음 상태를 기록함
