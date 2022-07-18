# Git/Github Conventions

### 기본원칙
> 1개의 이슈에 대해 1개의 Branch 1개의 PR을 사용한다.

# Branch
### Branch Naming Convention
이슈추적을 사용한다면 이와 같은 형식을 따른다.
- `feature/{issue-number}-{feature-name}` 
  - ex) `feature/1-init-project`, `feature/2-build-gradle-script-write`

# Commit 
## Commit 생성 기준
- feature / diff / etc .

## Commit Naming Convention
- Commit 은 [gitmoji](https://gitmoji.dev/) 와 Commit 이름을 혼합하여 사용한다.
- Commit 내용 마지막에는 이슈넘버를 등록해준다. (`#이슈번호`)
- 네이밍에 있어서 영어는 소문자만 사용한다.

> ✨ feat : 수면계산 기능 추가 #7 <br/>
> 🐛 fix : 버그 수정 #6

<img width="1022" alt="image" src="https://user-images.githubusercontent.com/63157395/179434135-77d25239-2f95-4c01-89f8-74f7476d2c8d.png">


# Issue
> 1. 작업 시작전 Issue 로 작업 티켓을 등록합니다.
> 2. 버그 발생시 이슈를 등록합니다.

### Issue 작업 등록 방법 
- 제목 : Commit Naming Convention 을 활용
- 내용 : `Issue: 인셉션 issue template 템플릿` 사용 
- Assignees : 작업 예정자
- Labels : 작업 관련 라벨 [`작업담당자` / `작업구분` / `작업화면`(화면관련작업시)]
- Projects : 프로젝트에 연결

### 버그 리포트 등록 방법
- 제목 : `🐞 bug : - `
- 내용 : `Issue: 인셉션 Bug report` 템플릿 사용 
- Assignees : 작업 예정자
- Labels : 작업 관련 라벨 [`작업담당자` / `작업구분` / `작업화면`(화면관련작업시)]
- Projects : 프로젝트에 연결


# PR
### PR 등록방법
- PR 제목 : Commit Naming Convention 을 활용
- Labels : 작업 관련 라벨 [`작업담당자` / `작업구분` / `작업화면`(화면관련작업시)]
- 내용 : PR 템플릿  활용
  - 관련이슈에 해당 PR 과 관련있는 이슈 번호를 작성하고 Merge 할 경우 자동으로 Close 되도록 설정해준다.



