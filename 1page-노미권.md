# The Past, Present, and Future of JavaScript 자바스크리트의 과거, 현재, 미래

Over recent years, JavaScript has seen an impressive rise in popularity.
최근 몇년 동안, 자바스크립트의 인기가 인상적으로 상승하는 것을 본다.

Initially, that popularity was fueled by the success of client-side scripting, but JavaScript is increasingly being used in a general-purpose capacity, e.g. to write server and desktop applications.
처음에는 자바스크립트의 인기가 클라이언트측 스크립팅에 의해 공급되었다. 
그러나 자바스크립트는 더욱더 범용적으로 사용되어지고 있다. 
예를 들면 서버와 데스크톱 응용 프로그램을 작성한다.

This article examines the JavaScript phenomenon from three angles:
이 문서에서는 세가지 각도에서 자바스크립트 현상을 실험한다. 

• “The past” on page 1 1p 과거
• “The present” on page 5 5p 현재
• “The future” on page 5 5p 미래

We conclude with a wish list and a few parting thoughts.
우리는 위시리스트와 몇가지 나눠진 생각들에 대해서 결론을 내린다. 

### The past
In 1995, Netscape’s Navigator was the dominant web browser and the company decided
to add interactivity to HTML pages, via a lightweight programming language. 
1995년에 Netscape의 Navigator는 웹브라우저에서 우세했다. 
그리고 Netscape는 경량화된 프로그래밍 언어를 통해서 HTML 페이지들에 상호작용을 추가하기로 결정했다.

They hired Brendan Eich to implement it. 
Netscape는 그것을 구현하기 위해 Brendan Eich을 고용했다.

He finished a first version of the language in 10days, in May 1995. Its initial name was Mocha which was changed to the more Netscape-esque LiveScript in September. 
그는 1995년 5월에 언어의 첫번째 버전을 10일동안 완성했다.
그것의 첫번째 이름은 Mocha였다. Mocha는 9월에 Netscape의 LiveScript로 변경되었다.

In December, Netscape and Sun had a licensing agreement that led to the programming language’s final name, JavaScript. 
12월에 Netscape와 Sun은 프로그래밍 언어의 마지막 이름을 JavaScript로 하기로 라이센스 계약을 했다.

At that point, it was included in Netscape Navigator 2.0B3.
그 시점에서, 그것은 Netscape Navigator 2.0B3에 포함되었다.


The name “JavaScript” hints at the originally intended role for the language: Sun’s Java
was to provide the large-scale building blocks for web applications, while JavaScript
was to be the glue, connecting the blocks. 
자바스크립트라는 이름은 원래 언어의 의도된 역할을 넌지시 알린다. : Sun의 자바는 웹 애플리케이션을 위해 큰 규모의 빌딩 블럭을 제공한다. 반면 자바스크립트는 블럭들을 연결해서 붙인다? 

Obviously, that shared client-side responsibility never transpired: JavaScript now dominates the browser, Java is mostly dead there.
명백하게, 그것은 클라이언트측 책임을 결코 증발시키지 않으면서 공유한다 : 자바스크립트는 지금 브라우저를 지배한다. 자바는 대부분 죽었다. 

JavaScript was influenced by several programming languages: The Lisp dialect Scheme
gave it its rules for variable scoping, including closures.
자바스크립트는 몇몇의 프로그래밍 언어들에 영향을 받았다 :  Lisp dialect Scheme는 변수 스코프, 클로져를 포함해서 규칙을 주었다. 

The Self programming language—a Smalltalk descendant—gave it prototypal inheritance (object-based as opposed to class-based).
셀프 프로그래밍 언어(smalltalk의 자손)는 프로토타입 상속(클래스기반의 반대인 객체기반)을 주었다.