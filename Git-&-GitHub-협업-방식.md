## 꼭 읽어보기

SAJO는, 
`Git Flow`(Git Branch 전략)를 사용합니다.

upstream의 디폴트 branch는 `develop` 입니다.

upstream/develop(최신 변경사항)은 로컬 develop 브랜치에 merge 되며,

로컬 develop 브랜치에서 목적에 따라 새로운 브랜치를 생성합니다.

## 전체 워크플로우 개요

```
Organization 저장소(upstream) ← Fork → 개인 저장소(origin) ← Clone → 로컬 저장소
```

## 🔧 1단계: 초기 설정

### 1-1. Organization 저장소 Fork하기

```bash
# 1. Kernel360 Organization에서 "KFE3-bootup-팀명" 저장소를 본인 계정으로 Fork

# GitHub 웹사이트에서 저장소 페이지 → Fork 버튼 클릭
```

### 1-2. Fork한 저장소를 로컬에 Clone

```bash
# 본인의 GitHub 계정으로 Fork한 저장소를 클론

git clone https://github.com/본인아이디/KFE3-bootup-팀명.git

cd KFE3-bootup-팀명

# upstream 저장소 추가 (원본 저장소)

git remote add upstream https://github.com/Kernel360/KFE3-bootup-팀명.git

# 리모트 확인

git remote -v

# origin    https://github.com/본인아이디/KFE3-bootup-팀명.git (fetch)
# origin    https://github.com/본인아이디/KFE3-bootup-팀명.git (push)
# upstream  https://github.com/Kernel360/KFE3-bootup-팀명.git (fetch)
# upstream  https://github.com/Kernel360/KFE3-bootup-팀명.git (push)
```

## 🎯 2단계: 이슈 기반 작업 프로세스

### 2-1. GitHub 이슈 생성 (upstream repo에 이슈 생성)

```
GitHub Kernel360/KFE3-bootup-팀명 레포 → Issues 탭 → New Issue ticket 생성

(참고) Wiki 탭에 이슈/ PR 작성방법 
```

### 2-2. 최신 upstream 내용 동기화

```bash
# upstream의 최신 변경사항을 가져오기

git fetch upstream

# develop 브랜치로 이동 후 upstream의 develop과 동기화
# upsteam 의 default branch 는 develop 

git checkout develop         # 내 로컬의 develop 브랜치로 이동 후

git merge upstream/develop   # upstream의 디폴트 브랜치인 develop 최신 변경사항을 병합

# 본인 Fork 저장소에도 반영

git push origin develop
```

### 2-3. 이슈 번호 기반 브랜치 생성

```bash
# 이슈 번호가 #5라면

git checkout -b feat/login-page-#5
```

## 💻 3단계: 개발 및 커밋

### 3-1. 코드 작성 및 커밋

```bash
# 파일 수정 후
git add .

# 커밋 메시지에 이슈 번호 포함
git commit -m "feat: 로그인 페이지 기본 구조 구현 (#15)"

# 만약 .gitmessage.txt가 자동 세팅 되어있다면
git commit  
```

### 3-2. 개인 저장소에 푸시

```bash
git push origin feat/login-page-#5
```

## 🔄 4단계: Pull Request 생성

### 4-1. GitHub에서 PR 생성

```
GitHub 웹사이트 → 본인 Fork 저장소 → Compare & pull request

Base repository: Kernel360/KFE3-bootup-팀명 (upstream)
Base: develop
Head repository: 본인아이디/KFE3-bootup-팀명 (origin)  
Compare: feat/login-page-#5

PR 작성방법 (wiki 탭 참고)
```

## ⚠️ 주의사항 및 팁

### 절대 하지 말아야 할 것

```bash
# ❌ upstream에 직접 푸시 (절대 금지!)
git push upstream main

# ❌ main 브랜치에서 직접 작업
git checkout main
# 여기서 코드 수정 후 커밋 (위험!)
```

# 권장사항

* PR이 merge되면, upstream의 develop 브랜치(default)가 최신 상태가 된다

* 새로운 기능을 개발한다면, 그전에 항상 최신 상태를 동기화 하자

* 이후 내 로컬 develop 브랜치에서 새로운 브랜치를 생성한다

```bash
# ✅ 작업 전 항상 최신 상태 동기화

git fetch upstream
git checkout develop
git merge upstream/develop

# ✅ 의미있는 브랜치명 사용

feat/이슈번호-간단한설명
fix/이슈번호-버그설명
hotfix/이슈번호-긴급수정

```

