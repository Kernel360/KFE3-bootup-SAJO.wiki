## Git Branch 전략

- **Git Flow** 선택

<img width="600" alt="Image" src="https://github.com/user-attachments/assets/127e0232-f948-44e4-b1f8-93bcf254a7aa" />

1. 브랜치 이름은 `<타입>/이름-#이슈번호` 형식으로 작성 ex) `feat/button-component-#1`
    - 모두 소문자로 작성
    - 타입: feat(기능개발), refact(리팩토링), hotfix(핫픽스), fix(버그픽스), design(퍼블리싱,css 관련), chore(그 외 기타)

2. feature 브랜치는 develop 브랜치에 Merge
    - PR을 통해서만 Merge 가능
    - 1명 이상의 승인이 있어야 Merge 가능

3. develop 브랜치를 main에 Merge

- 선택이유: 
   - 이번 프로젝트는 팀 스왑이 잦고, 3개월이란 기간 동안 여러 기능들을 구현 후 개선 및 고도화까지 진행한다는 점에서 Git Flow를 선택
   - 새로운 팀원이 투입될 때마다 develop 브랜치를 통해 안정적인 코드 베이스를 제공 가능
   - feature → develop → release → main으로 이어지는 단계별 검증 프로세스가 안정적인 릴리즈 관리에도 수월하다고 판단

## Merge 전략

- `Merge commit` (기본 머지) 사용
- Merge 완료한 브랜치는 바로 삭제!(중요)
    - Merge한 사람이 브랜치 지우기

## Commit 컨벤션

- 각 팀원 로컬에서 자동화 설정


