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
