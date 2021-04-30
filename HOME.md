Team 21 AJA팀의 위키에 오신것을 환영합니다 ~(❁´◡`❁)

<details>
<summary>협업 룰</summary>

## Ground Rules

1. 무시하지 않기!
2. 화내지 않기!
3. 답답해하지 않기!
4. 7시에 마무리톡 하기!
5. PR에 넣고 싶은 메시지를 활동기록(Wiki)에 쓰기!
6. PR은 최대한 자주! 월수금 계획!
7. 구조를 바꾸고 싶으면 먼저 상의하기!
8. 아자아자!
9. **텀(📌텅 아님)장님 말씀 잘듣기!**

<br>

## Rules

- 10 to 7, PR 메시지를 자세하게 쓰자.
- PR은 12시에 보낸다. 슬랙으로 보내거나 위키에 활동기록(그날 한 일, 구현한 것 등) 정리해놓은 것을 바탕으로 보낸다.

### 1. Branch Rules

1. PR 후 fetch, rebase 한다.
2. branch 만들 때 AJA > dev > feature (feature 브랜치 이름 - feature/XXX)
3. PR은 dev > upstream으로, fetch, rebase는 upstream > AJA로
4. feature > dev PR은 7시 마무리톡을 하면서 한다.
5. 저녁 시간을 이용해서 각자 리뷰해주고 12시에 merge 후 upstream으로 PR
6. upstream merge 전까지 **dev는 건드리지 않기!** (dev에서 태어난 prac 브랜치에서 연습하되 함부로 dev에 merge하지는 말 것)

### 2. Commit Message Rules

**[Add]**: 페이지(html), 함수(js)가 새로 추가됨<br>
**[Fix]**: 버그를 고침<br>
**[Modify]**: 함수, 기능 등을 수정함<br>
**[Refactor]**: 페이지(html), 함수(js) 가 필요없어서 삭제하거나, 이름이 마음에 안들어서 바꿈<br>
**[Style]**: 스타일(css)이 추가, 수정, 삭제되거나 html 이랑 link 됨<br>
**[Docs]**: 문서(md)가 추가, 수정, 삭제됨<br>
**[Test]**: 테스트 코드를 추가, 수정 삭제함<br>
**[Chore]**: 그외 기타 (오타 등 자잘한 수정 포함)<br>
**[Feat]**: 기능이 완성됐을 때<br>


### 3. Code Review Rules

1. 제안을 할 때에는 근거를 함께 말하기
2. 제안에 맞춰 p1 ~ p5 달아주기 
```
리뷰어가 코멘트를 강조하는 정도를 표현하는 룰

P1 : 꼭 반영해주세요 (Request changes)
P2 : 적극적으로 고려해주세요 (Request changes)
P3 : 웬만하면 반영해주세요 (Comment)
P4 : 반영해도 좋고 넘어가도 좋습니다 (Approve)
P5 : 그냥 사소한 의견입니다. (Approve)
```

### 4. Projects, Issues, Milestone

- 설계하면서 차차 하기로!

### 5. Naming Rules

1. 파일, 컴포넌트 이름: 대문자로 시작하는 camel case (파스칼 케이스)
2. 컴포넌트는 arrow function으로 한다. 
3. data, name 등 이렇게 너무 일반적인 이름짓지 않기

</details>