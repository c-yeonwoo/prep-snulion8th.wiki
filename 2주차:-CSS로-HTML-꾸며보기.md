###CSS 들어가기
지난 주에는 웹의 레이아웃을 짜고, 내부 Html을 넣는 작업을 했습니다.

그런데 그 날 우리가 보았던 결과물은, 목표로 두었던 instagram의 화면과는 꽤나 거리가 있었죠?

그 갭을 메꿔줄 녀석주는 역할을 하는 것이 바로 css(Cascading Style Sheets)입니다.

css는 HTML 문서의 스타일을 꾸밀 때 사용하는 스타일 시트 언어로, 글꼴이나, 배경색, 너비와 높이 등을 지정해줄 수 있습니다.

## 스타일 적용 방법
이 때, 스타일을 꾸미는 방법은 크게 세 가지가 있는데요,
1. 태그에 style 속성을 부여해서 적용하는 방법
```html
  <div style=“background-color:blue; width: 100px; height: 100px”></div>
```

2. <head>태그 내부에 style 태그를 사용하는 방법
```html
  <head>
  …
    <style type=“text/css”>
    div {
      background-color : blue;
      width: 100px;
      height: 100px;
    }
    </style>
    …
    </head>
```

3. Css 파일을 별도로 만들어 html 문서와 연결하는 방법이 있습니다.
```html
#index.css

div {
  background-color : blue;
  width: 100px;
  height: 100px;
}
```
```html
#index.html
<head>
…
<link rel=“stylesheet” type=“text/css” href=“index.css” />
…
</head>
```
모두 같은 결과를 나타나게 하는 코드들입니다.

당장에는 3번째 방법이 제일 번거로워 보이지만, 코드의 가독성을 위해서는 파일을 분리해서 적용하는 것이 좋습니다.

이제 index.css 파일에 가서 지난 시간에 만들어 둔 내용들을 본격적으로 꾸며볼텐데요, 그러기 위해서는 우리가 원하는 태그들만 선택해서 지칭하는 방법을 알아야 하고, 이 때 지난 시간에 배운 class라는 속성을 이용합니다.

앞의 예제처럼 css 파일에서 class 명 앞에 .을 붙여주면 해당 이름을 클래스로 가지는 태그들을 전부 지칭할 수 있게 되고, 여기서 스타일을 지정해주면 해당 태그들의 스타일을 동시에 설정할 수 있습니다.

이제 본격적으로 html 문서를 꾸며봅시다.

## 실습