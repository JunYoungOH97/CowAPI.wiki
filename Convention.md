# Convention

# Repository

- origin : git 원격 저장소
- local : 로컬 메모리 저장소

# 브랜치 전략

| Branch | 설명 |
| --- | --- |
| main | 제품 출시 브랜치 |
| dev | 다음 출시 버전을 개발하는 브랜치 |
| feature | 기능을 개발하는 브랜치 |
- main : 제품 출시가 된 브랜치
- dev: 다음 출시 버전을 개발하는 브랜치
- feature: dev에서 파생하며 기능을 개발하는 브랜치 (feature 이름을 가진 branch를 따로 두지 않는 전략으로 변경)

# 커밋 메시지 규칙

```jsx
<Type> : <Subject>

<Body>
```

## Type

- Feat : 새로운 기능 추가
- Fix : 버그 수정 및 기능 수정
- Docs : 문서 수정
- Test : 테스트 코드 작성
- Refactor : 리펙토링

## Subject

- 영어만으로 작성
- 마침표를 붙이지 않는다
- [무엇을] for [이유]

## Body

- 한글로 설명

# 커밋 그래프 관리

```jsx
$ git fetch origin
$ git checkout -b feature_user –-track origin/dev

// 작업 후

$ git add
$ git commit

$ git pull –-rebase origin dev

$ git push origin feature_user
```

- 최대한 간결하게 유지

☆ TDD기반으로 항상 feature를 개발할 때, Test가 먼저 커밋 되어야 함