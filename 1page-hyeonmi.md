# The Past, Present, and Future of JavaScript

Over recent years, JavaScript has seen an impressive rise in popularity. 
최근 몇년 동안, 자바스크립트의 인상적인 인기 상승을 목격했다.

Initially, that popularity was fueled by the success of client-side scripting, 
처음에, 클라이언트 사이드 스크립트의 성공이 자바스크립트의 인기에 불지폈다.

but JavaScript is increasingly being used in a general-purpose capacity, 
그러나 자바스크립트는 점점 범용적 용어로 사용되곤 했다.

e.g. to write server and desktop applications. 
예를 들면 서버와 데스크탑 응용프로그램을 작성하는데

This article examines the JavaScript phenomenon from three angles:
이 기사는 3가지 각도에서 자바스크립트의 현상을 검토 할것이다.

* “The past” on page 1
* “The present” on page 5
* “The future” on page 5

We conclude with a wish list and a few parting thoughts. 
우리는 우리의 몇가지 소망들과 몇몇 일부 생각들로 이야기를 마무리 지을것이다.

## The past

In 1995, Netscape’s Navigator was the dominant web browser and the company decided to add interactivity to HTML pages, via a lightweight programming language. 
1995년에, 네스케이프의 네비게이터는 우세한 웹브라우져 였다. 그리고 네스케이프는 경량의 프로그래밍 언어를 지나 상호작용하는 HTML 페이지를 더하기로 결정했다. 

They hired Brendan Eich to implement it. 
그들은 그것을 구현할 브렌단 아이히를 고용했다.

He finished a first version of the language in 10 days, in May 1995. 
그는 첫번째 버젼의 언어를 1995년 5월 10일만에 완료하였다.

Its initial name was Mocha which was changed to the more Net- scape-esque LiveScript in September. 
그것의 초창기 이름은 모카였다. 그것은 9월에 좀 더 네스캐이프스러운 라이브스크립트로 바뀌었다.

In December, Netscape and Sun had a licensing agreement that led to the programming language’s final name, JavaScript. 
12월, 네스캐이프와 썬은 자바스크립트 그 언어의 최종 이름을 결정하는 라이센스 계약을 했다.

At that point, it was included in Netscape Navigator 2.0B3.
그 시점에, 자바스크립트는 네스케이프 네비게이터 2.0B3에 포함되어 있었다.

The name “JavaScript” hints at the originally intended role for the language: 
자바스크립트 이름은 원래 그 언어의 역할을 위해 만들어 진것을 암시한다

Sun’s Java was to provide the large-scale building blocks for web applications, 
썬의 자바는 큰 규모로 만들어진 웹어플리케이션 단위를 제공하였다

while JavaScript was to be the glue, connecting the blocks. 
자바스크립트는 그 단위들을 연결하는 접착제가 되는 동안 

Obviously, that shared client-side responsibility never transpired: 
확실히, 자바스크립트는 공유된 클라이언트-사이드 의무는 절대 일어나지 않았다.??

JavaScript now dominates the browser, Java is mostly dead there.
이제 자바스크립트가 브라우져에서 우세하고 자바는 거의 죽었다.

JavaScript was influenced by several programming languages: 
자바스크립트는 몇몇 프로그래밍 언어에 영향을 받았다.

The Lisp dialect Scheme gave it its rules for variable scoping, including closures. 
리스프의 방어 스키마는 변수 유효범위 클로저 규칙 주었고

The Self programming language —a Smalltalk descendant—gave it prototypal inheritance (object-based as opposed to class-based). 
셀프 프로그래밍 언어(스몰토크자손인)는 프로토타입의 상속을 주었다. (클래스 기반과 다른 객체 기반)
