## 문제 상황

react hook form에서 이미지 인풋을 넣어도 유효성 검사를 하지 않는 문제가 발생함!!
이미지 인풋 넣고, 제목 인풋이나, 내용 인풋의 내용이 변해야지만 유효성 검사가 실시되는 문제가 발생
<br>
## 문제 원인

생각해보니 이미지 인풋의 Register 등록 시에 onChange 옵션으로 이미지 인풋이 변할 때 값을 저장하는 handleChange 함수가 실행되도록 넣어주었음!
 
<img width="648" alt="image" src="https://github.com/Quad8/quad8-front/assets/110798291/36c264da-f6c1-44fd-8bda-fe26f78b5ebe">

<br>
근데 react hook form의 mode도 onChange로 해서 onChange 마다 유효성 검사를 하도록 했었음<br>
<img width="513" alt="image" src="https://github.com/Quad8/quad8-front/assets/110798291/57d9b1cf-d754-4a16-a354-58512bc48a3b">

두 개 모두 Change 이벤트를 감지하니까 두 개가 충돌나서 유효성 검사를 안했던거임!!!!
<br>
## 문제 해결
유효성 검사를 하는 이벤트 모드를 onChange -> onTouched로 바꿔주니까 해결됐음 ~~