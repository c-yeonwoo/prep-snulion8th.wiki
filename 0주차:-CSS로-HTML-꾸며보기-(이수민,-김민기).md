# CSS 들어가기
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
```css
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
CSS 작업의 경우에는 원리를 이해하고 나면 반복적인 작업들이 많기 때문에, 대표적으로 몇 가지 태그들에 대해서만 함께 꾸며보겠습니다.

우선 기본적으로 태그들에 들어가 있는 글씨체들을 지정해주겠습니다.

웹 상에서 보여지는 글씨체를 설정해주는 가장 쉽고 보편적인 방법은 구글 폰트 api를 사용하는 것 입니다.
(구글 폰트) `https://fonts.google.com/` 들어가기

<img width="1432" alt="스크린샷 2020-01-03 오전 2 24 04" src="https://user-images.githubusercontent.com/48688233/71681642-8f5e7080-2dd0-11ea-867c-088d7f7c66dc.png">

그림에 나와 있는 순서대로 원하는 글씨체를 선택한 뒤, 코드를 복사해 html의 head태그에 복사해줍니다.

```html
#index.html

<head>
  ...
  <link href="https://fonts.googleapis.com/css?family=Nanum+Gothic&display=swap&subset=korean" rel="stylesheet">
  ...
</head>
```

```css
#index.css

* {
    font-family: 'Nanum Gothic', sans-serif;
}
```
이렇게 하면 브라우저 상에 보이는 글꼴이 바뀐 것을 확인할 수 있습니다!

다음으로 헤더의 속성에 맞게 css 코드를 작성해준 예시는 다음과 같습니다.

```css
#index.css

.header {
    height: 77px; 
    width: 100%; /* 화면 넓이에 꽉 차게 하는 속성 */
    position: fixed; /*스크롤해도 항상 위에 고정시키는 속성 */
    top: 0; /*화면 가장 위에 위치시키는 속성 */
    z-index: 1; /* 배치 순서를 나타내는 속성, 숫자가 클 수록 앞에 보이게 됨 */
    background-color: white;
    border-bottom: 1px solid rgba(var(--b6a,219,219,219),1);
}
```
이렇게 하면 전체 header를 감싸는 div의 스타일 속성들을 결정해줄 수 있습니다.

다른 class의 div들도 같은 방법으로 꾸며주면 되는데, 이 때 자주 사용되는 주요 속성들에 대해 간략히 설명하겠습니다.
* position : 태그의 위치 및 태그 간의 관계 등을 설정
* display : 자식 태그들의 배열 속성을 설정 
* border : 태그의 테두리 두께 및 색상 등을 설정
* font-~ : size, color, weight 등으로 글꼴 관련 스타일 설정
* padding : 태그의 안쪽 여백을 설정
* margin : 태그의 바깥쪽 여백을 설정

(둘의 차이를 더 알고 싶다면?) `https://coding-factory.tistory.com/187`

이러한 속성을 이용해서 작성해둔 html 코드를 꾸며줄 css 코드를 완성한 예시는 아래와 같습니다.
```css
#index.css
* {
    font-family: 'Nanum Gothic', sans-serif;
    margin: 0;
    padding: 0;
}

.header {
    height: 77px; 
    width: 100%; /* 화면 넓이에 꽉 차게 하는 속성 */
    position: fixed; /*스크롤해도 항상 위에 고정시키는 속성 */
    top: 0; /*화면 가장 위에 위치시키는 속성 */
    z-index: 1; /* 배치 순서를 나타내는 속성, 숫자가 클 수록 앞에 보이게 됨 */
    background-color: white;
    border-bottom: 1px solid rgba(var(--b6a,219,219,219),1);
}

.header_inner {
    max-width: 1010px;
    padding: 16px; 
    margin: auto;
    width: 100%;
    display: flex;
}

.logo {
    height: 46px;
    width: auto;
    flex: 1 9999 0%;
}

.logo_img {
    height: 100%;
    width: auto;
}

.search {
    height: 28px;
    width: 215px;
    margin: auto;
}

.search_box {
    height: 100%;
    width: 100%;
    background: #fafafa;
    border: solid 1px #dbdbdb;
    border-radius: 3px;
    color: #999;
    cursor: text;
    font-size: 14px;
    font-weight: 300;
    text-align: center;
}

.button {
    flex-direction: row;
    flex: 1 0 0%;
    justify-content: flex-end;
    height: 24px;
    margin-top: auto;
    margin-bottom: auto;
    display: flex;
}

.icon {
    width: 22px;
    height: 22px;
    position: relative;
    margin-left: 15px;
    margin-right: 15px;
}

.feed {
    background-color: rgba(var(--b3f,250,250,250),1);
    margin-top: 77px;
    height: 100%;
}

.article {
    position: absolute;
    width: 614px;
    background-color: white;
    border-radius: 3px;
    border: 1px solid #e6e6e6;
    margin-left: 96px;
    margin-top: 60px;
}

.article_header {
    height: 16px;
    padding: 25px 30px;
    font-size: 15px;
    font-weight: bold;
}

.photo {
    width: 100%;
    height: auto;
}

.article_button {
    padding-left: 30px;
    padding-right: 30px;
    margin-top: 8px;
    height: 40px;
    display: flex;
}

.like {
    height: 22px;
    width: 22px;
    border: none;
    margin-top: auto;
    margin-bottom: auto;
}

.article_comment {
    height: 56px;
    margin-top: 6px;
    padding-right: 30px;
    padding-left: 30px;
    border-top: 1px #dbdbdb solid;
    display: flex;
}

.commentbox {
    border: 0 solid;
    margin-top: auto;
    margin-bottom: auto;
    font-size: 12px;
    box-decoration-break: initial;
}

```

 이제 완성된 코드를 브라우저로 확인해보면 우리가 목표로했던 instagram의 화면을 구현한 것을 확인할 수 있습니다!