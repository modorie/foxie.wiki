# 수정 예정!

## ✅ Commit Message Template

```jsx
type: subject

body

footer
```

### Commit Type

|                              Types                         |  Description |
| ------------------------------------------------------------------ | ----------- |
| 기능 추가                                                          |       |
| 버그 수정                                                          |       |
| 코드 리팩토링                                                      |    |
|                                  |   패키지 관련 설정, 보일러 플레이트     |
|  |  코드 형식, 정렬, 주석 등의 변경(동작에 영향을 주는 코드 변경 없음)  |
| 디자인                                                             |    |
| 진행 중인 사항                                                     |        |
| 문서 변경 (README)                                                 |       |
- **feat**: 새로운 기능을 추가
- **fix**: 버그를 수정했을 때
- **docs**: 문서를 수정했을 때
- **design**: 기능보다는 미적인 개발을 했을 때
- **refac**: 코드 리팩토링
- **test:** 테스트 추가, 테스트 리팩토링(테스트 코드에 관련된 모든 변경에 해당)
- **wip**: 진행중인 업무

### Body

- **HOW**보단 **WHAT, WHY** 위주 내용
- 제목과 구분 위해 한 칸 띄움

### Footer

- Issue Tracker 기능 활용 → 안 쓸 예정

## ✅ Issue Template

### Issue

- 이슈 등록 → 작업 → PR에 이슈 연동 (선 이슈 후 개발 지키기!)

 

### Issue Template Sample

```
---------제목--------
[Feat] Add dropdown to header (한글도 OK)

---------내용--------
## Description

- 설명

## Progress

- [ ] todo1
- [ ] todo2
- [ ] todo3

## Comments

- (PR관련 코멘트, 관련 이슈, 토의할 내용..)
```

## ✅ PR Template

### PR

- `resolved #[issue num]` 을 입력
    - PR을 merge하면 Issue 자동으로 close
- 최대한 동료가 이해하기 쉽게 작성
- 스크린샷을 통해 이해를 도와준다.

### PR Title

- Issue template과 규칙 동일
- **이슈와 동일한 이름**으로 작성
- Issue의 id로 끝냄 (#1, #2 등)

### PR Template Sample

```
---------제목--------
[Feat/#75] Add dropdown to header (한글도 OK)

---------내용--------
closed #[issue number]   (ex: closed #1)

## Description

- 설명

## Progress

- [ ]
- [ ] 
- [ ] 

## Screenshot

## Comments (질문, 토의할 내용, 코드 리뷰)
- [ ]
- [ ] 
- [ ] 
```

## ✅ Git branch

- **Git-flow**
    - **main** : 제품 릴리즈 브랜치
    - **dev**: 개발 브랜치(릴리즈 버전 단위) → 테스트 마친 후 main 브랜치에 병합
    - **feat** : 기능 개발 브랜치 → 개발 후 dev 브랜치에 병합
    - release : 이번 출시 버전을 준비하는 브랜치
    - hotfix : 출시 버전에서 발생한 버그를 수정 하는 브랜치

## ✅ Merge

![https://s3-us-west-2.amazonaws.com/secure.notion-static.com/6ef76999-32ef-4ef6-aea4-4c4dbb267001/Untitled.png](https://s3-us-west-2.amazonaws.com/secure.notion-static.com/6ef76999-32ef-4ef6-aea4-4c4dbb267001/Untitled.png)

### Merge 전략

- **Create a merge commit**(기본 방식)을 사용할 예정

### Branch protection rule

- Protected Branch로 master branch를 보호
- 최소 리뷰어를 통해 웬만해서는 Approve 받고 Merge 하기
- 최소 인원 1명
