# yongsankim Project Notes

- Project: yongsankim Hugo site
- Type: digital-archives (용산 아카이브)
- Phase: Production
- Production URL: https://ys.docuteller.space/
- Language: ko, en

## Working Folders

- Hugo base path: `/Users/woonjjang/ai/archivej/yongsankim`
- Target folder: `/Users/woonjjang/Google Drive/공유 드라이브/yongsankim`
- Items folder: `/Users/woonjjang/ai/archivej/yongsankim/content/items`
- Owner requests: `/Users/woonjjang/Google Drive/공유 드라이브/yongsankim/PROJECT_REQUESTS.docx`
- Brain: `/Users/woonjjang/ai/archivej/yongsankim/dummy.md`
- Github: 별도 .git 저장소 운영

## Production

- URL: https://ys.docuteller.space/
- Status: Production (200 OK)
- Google Search / AI bot: 허용

## Content Structure

- `1. 기록물 원본 파일/` — 원본 기록물 자료
- `2. 미군기지와 도시산책/` — 미군 기지 관련 기록사진 및 도시산책 자료
- `3. kim의 사관/` — 개인 관찰·해석 기록
- Storage: 625 files, ~7.3GB (2026-06-07 기준)

## Working Rules

- Keep project-specific notes inside this folder.
- Record source folders, assumptions, and meaningful changes in `work-log.md`.
- Check `Owner requests` document before summarizing status or choosing the next task.
- 이 프로젝트는 별도 .git 저장소를 운영하므로, archivej 공통 배포 스크립트와 분리되어 있음.

## 작업 시작 규칙 (2026-12-14 woonjjang)

- **최신 commit 맞추기**: 작업을 시작할 때 `git fetch origin` 후 원격 최신 상태로 맞춘다 (`git pull` — 충돌·분기 시 작업하지 말고 소유자 보고). 구버전 위에서 작업하지 않는다.
- **최신 open 이슈 확인·보고**: 최근 열린 이슈를 확인해 보고한다 — `gh issue list -R <repo> --state open --limit 10`. 관련 이슈가 있으면 그 이슈 단위로 작업한다.

## 이슈 등록 범위 (2026-12-15 woonjjang)

- **yongsankim 한정**인 것: 아이템·갤러리·summary·yongsankim 사이트 빌드/배포·고객 요청 → `text-consulting-group/yongsankim` 이슈.
- **archivej 전체에 적용될 만한 것**은 AGENTS.md에서 에이전트가 직접 판단해 **`text-consulting-group/archivej` 이슈로 보내도 된다** (소유자 지시). 별도 승인 요청 없이 판단·등록한다.
- **상위로 보낼 예시**: Omarchy·VM 입력/키보드, Hugo·Cloudflare 공통, data-sync·multilingual·city-style 파이프라인, 도시형 전파, 검증 게이트 정책. (사례: Omarchy 한글 입력 오류 → [archivej #72](https://github.com/text-consulting-group/archivej/issues/72))
- **판단 기준**: 같은 결함·개선이 본 저장소 밖(다른 도시형·주제형·VM)에도 재발하거나 **공통 자동화/문서**를 건드리면 archivej, 본 프로젝트 자료·사이트에 한정되면 해당 저장소.
- 등록 시 재현 절차·확인 사실·영향·완료 조건을 남긴다. 어느 쪽이든 work-log에 이슈 URL을 기록한다.


## Hugo 빌드·배포 규칙 (2026-12-16)

- **수정은 Markdown 소스**(`content/`, `layouts/`, `config/`, `static/` 원본 등)에서만 한다.
- **반드시 Hugo 빌드로 생성**한다: `hugo --minify` (또는 프로젝트 지정 빌드 명령) → `public/` 산출.
- **`public/` 폴더를 직접 수정·배포하지 마세요** — 빌드 산출물이므로 즉시 덮어쓰이며, git·Pages 배포와도 어긋난다.
- 검증: 소스 수정 → `hugo --minify` EXIT 0 → (필요 시) commit·push → Pages 자동 배포 확인.
- 예외 없음: 긴급 수정도 `public/` 우회 금지. 템플릿/콘텐츠 수정 후 재빌드가 정본.
