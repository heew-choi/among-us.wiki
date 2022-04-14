# PR (Pull Request) 정책
(미작성)


# Commit 정책
## Commit message 구조
Commit message는 아래와 같이 3개의 구역으로 구성
> [Type] Subject
>
> Body (optional)
>
> Footer (optional)


### Type
커밋에 대한 의도를 전달하기 위해 아래 정의된 Type을 Subject 앞에 기입
* Feature : 새로운 기능 개발
* Fix : 버그 수정
* Refactor : 기존 코드의 리팩토링
* Test : Production code를 제외한 테스트 코드 추가 및 수정


### Subject
커밋에 대한 요약을 50자 내로 작성


### Body
필요 시 Code 변경점에 대한 세부 내용과 의도 및 배경을 75자 내로 작성


### Footer
Issue tracker ID 명시가 필요한 경우 선택적으로 작성


### Commit message 예시
>[Feature] 문자열 길이 유사도 검사 기능 개발
>
>- 문자열 유사도 평가 항목 중 길이 유사도에 대한 검사 method 추가
>- 길이 유사도 평가 정책에 따라 0 ~ 50 사이의 점수 반환