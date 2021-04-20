* Jenny:<br/>
[오늘 한 내용]: Header 부분 전반적인 구조 및 styled-components 적용, mouseLeave, mouseEnter 적용<br/>
[궁금한것]:<br>
`<ThemeProvider theme={theme}><ThemeProvider/>` 이런식으로 컴포넌트를 감싸고 `color: ${(props) => props.theme.colors.gray};`를 적용하나, <br>
윗단에 `import theme from "파일경로"` 해서 `color: ${theme.colors.gray}` 이렇게 주나 둘 다 작동해서 상관없어보이는데 그게 맞는걸까용?
