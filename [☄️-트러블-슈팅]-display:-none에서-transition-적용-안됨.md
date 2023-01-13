## 문제

`display: none;`에서 <--> `display: block;` 간 transition이 적용되지 않음


### 문제 상황

<img src="https://velog.velcdn.com/images/sasha1107/post/3aa8d25b-1169-494e-a9ed-cf3a1920660d/image.gif" alt='display: "none"에서 왜 transition이 먹히지 않을까?' width="50%"/>

토스트 메시지를 띄웠다가 다시 사라지게 할 때, 효과를 부드럽게 주기 위해 transition 속성을 사용하고자 했다.

처음에는 토스트 메시지가 `display: none;` 상태에서 활성화되면 `display: block;` 속성으로 변경되었다가 사라질 때는 다시 `none` 상태로 변경되도록 코딩하고 부드럽게 나타내고 없어지게 하기 위해 `transition: .5s;` 로 설정했다. 

하지만 transition이 적용되지 않고 부드럽지 못하게 뚝뚝 끊기는 현상이 발생했다.

### 문제의 원인
transition이란 CSS 속성값이 변할 때 엘리먼트의 이전 프로퍼티의 상태와 이후 프로퍼티의 상태를 비교해서 그 차이를 부드럽게 만들어주는 속성이다.
왜 transition이 적용되지 않는 이유를 알아내기 위해서는 브라우저의 렌더링 과정을 다시 한번 복습해 볼 필요가 있었다.
브라우저가 렌더링 될 때 html과 css가 파싱되어 **DOM**, **CSSOM**이 생성되고 이들이 합쳐져 **렌더링 트리**가 형성된다. 렌더링 트리가 그려질 때는 <u>화면에 그려지지 않는 요소들은 포함하지 않는다.</u> 
- 예) <head> 태그, <script> 태그, <u>display:none이 적용된 엘리먼트</u> 등

transition이 적용되지 않는 이유는 `display: none` 속성을 주면 렌더링 트리에 해당 요소가 포함되지 않기 때문이다.
따라서 해당 요소는 렌더링 트리가 그려진 후의 레이아웃, 페인트 단계를 거치지 않는다.
`display: none`에서 `block`으로 변경이 될 때, 요소는 그제서야 렌더링 트리에 추가된다.

**👉 `transition`은 두 상태에서 속성의 변화가 일정 기간에 걸쳐 일어나도록 하지만 `display: none` 상태에서는 렌더링 트리에 존재하지 않았기 때문에 <u>`transition`의 시작점이 없는것이고, 비교할만한 두 상태가 없기 때문에 transition이 일어나지 않는 것처럼 보인다.</u>**

### 원인 해결을 위한 방법 고민
1. `transform : scale(1)`에서 `transform: scale(0)`로 변경해주었다.
- `scale(0)`이 되면 작아져 보이지 않기 때문이다.
- 2번의 opacity보다 역동적이어서 이 방법을 사용하기로 결정했다. 

2. opacity를 주자!
- `opacity: 0;` 으로 요소를 투명하게 만들어서 없는 것처럼 보이게 하는 것이다. 부드럽게 잘 사라진다. 

### 해결 방법 도입 및 결과
위 방법을 사용하면 비교할만한 두 상태가 존재하기 때문에 transition이 잘 적용돼서 원하던 부드러운 전환이 가능했다. 
하지만 접근성 면에서 scale, opacity 모두 요소가 보이지 않는 상태에서도 스크린 리더가 읽어버리는 문제가 발생한다. 요소를 시각적으로 숨길 때 스크린리더 또한 읽히면 안되는 경우가 많고 이 경우에도 그렇다. 이를 위해서는 visibility 속성을 추가로 사용해 주었다. visibility: hidden -> 스크린리더가 읽지 않기 때문이다. `display:none`과 달리 `visibility:hidden` 속성은 화면에서는 보이지 않아도 자신의 공간을 계속 차지하고 있다. `visibility` 속성을 가진 요소는 렌더링 트리 형성 이후 레이아웃 계산을 끝마쳤다는 것이다. 따라서 `visibility:hidden` 상태와 `visibility:visible` 상태를 서로 비교가 가능하고, transition 애니메이션을 사용할 수 있다!

**👉 scale과 visibility속성을 같이 주어 요소가 보이지 않을 때는 스크린리더가 읽지 못하게 하고, transition을 사용하여 부드러운 효과도 주었다.**


<img src="https://velog.velcdn.com/images/sasha1107/post/494264f9-be8b-497d-a723-9b19aaafccb1/image.gif" alt="토스트 메시지 결과" width="20%"/>

scale이 줄어들었다가 돌아오기 때문에 뭔가 안으로 빨려 들어가는 듯한 효과도 주면서 transition으로 효과가 부드럽게 적용된 모습이다.

- [🔗 관련 블로그 포스팅](https://velog.io/@sasha1107/display-block-none-transition-%EC%98%A4%EB%A5%98)