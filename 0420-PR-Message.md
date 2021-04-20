### Jenny
1. 오늘 한 내용 
   - Header 부분 전반적인 구조 및 styled-components 적용 
   - mouseLeave, mouseEnter 적용
2. 궁금한 내용 
   - `<ThemeProvider theme={theme}><ThemeProvider/>` 이런식으로 컴포넌트를 감싸고 `color: ${(props) => props.theme.colors.gray};`를 적용하나, 윗단에 `import theme from "파일경로"` 해서 `color: ${theme.colors.gray}` 이렇게 주나 둘 다 작동해서 상관없어 보이는데 그게 맞는걸까용?

### Adela
1. 오늘 한 내용
   - 범용 Button, Label 컴포넌트 생성
   - styled-component 적용
2. 궁금한 내용
   - 현재 Label.jsx, Button.jsx에서 variable처럼 사용하는 객체를 가지고 있는데, contant.js 에다가 저장하는게 좀 더 자연스러울까요? 
   - fetch 받아오는 데이터는 각 탭 혹은 버튼을 누를 때마다 그에 해당하는 데이터를 요청하는 것이 더 나은가요? 아니면 한꺼번에 받아와놓고 필요한 부분만 조건부로 렌더링 하는 방식으로 구현하는 것이 더 좋을까요?
   - `@import url(http://fonts.googleapis.com/earlyaccess/notosanskr.css);`

### Autumn
1. 오늘 한 내용
   - Card, Price 컴포넌트 생성
2. 궁금한 내용
   - Styled component와 그냥 tag에 `className=""`를 혼용해서 써도 괜찮을지, 한 가지로 통일하는 게 좋은지 궁금합니다. 지난 프로젝트에서는 모든 태그를 다 Styled component로 썼었는데, 개인적인 느낌으로는 컴포넌트가 너무 많은 것 같기도 하고 Styled component 안에서 중첩해서 태그 또는 클래스이름을 넣을 수 있어서 굳이 다 styled component로 만들 필요가 있나 싶어서요!
   - Styled component에 괜찮은(?) 네이밍 컨벤션이 있는지 궁금합니다. 검색해봐도 잘 모르겠어요 😓