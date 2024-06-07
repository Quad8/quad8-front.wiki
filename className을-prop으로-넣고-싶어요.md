**문제 상황**

button 컴포넌트의 확장성을 위해 className을 prop으로 받아서 추가적인 스타일링이 가능하도록 하려했음
근데 스타일 지정이 안됨 why?

**문제 해결**

prop으로 클래스이름을 전달할 때는 그냥 text만 넣으면 당연히 스타일이 지정이 안됨!
cn을 감싸서 넣어야함!

<img width="332" alt="image" src="https://github.com/Quad8/quad8-front/assets/110798291/d1e18b5d-b4d7-4be5-b31e-79f18632a138">

