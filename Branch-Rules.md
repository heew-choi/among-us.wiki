# Naming rules
### Release branch
- `release`
### Master branch
- `master`
### 신규 기능 개발
- `feature/feature 명`
  - e.g) `feature/unitTest`
### 수정
- `fix/수정 명`
  - e.g) `fix/addUserBug`

# Merge rules
- `master` branch에는 직접 commit 하지 않는다.
- `release` branch를 제외한 모든 branch는 `master` branch로 merge 한다
  - Pull request / Code review 필수
- 하나의 기능을 여러 명이 나누어 개발하는 경우에는, 각 feature branch를 해당 기능의 main branch로 삼고, 개발자별로 branch를 새로 할당한다.
  - e.g) `feature/unitTest` 를 메인으로 하는 `feature/unitTest-TH`, `feature/unitTest-HW` 2개의 branch로 나누어 개발하고, `feature/unitTest` branch로 Pull request