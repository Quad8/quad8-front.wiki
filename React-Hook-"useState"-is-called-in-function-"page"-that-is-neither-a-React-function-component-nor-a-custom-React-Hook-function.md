**문제 상황** 

<img width="493" alt="image" src="https://github.com/Quad8/quad8-front/assets/110798291/e7d5efe9-36a6-4296-80c9-3e697b340a19">

Error: React Hook "useState" is called in function "page" that is neither a React function component nor a custom React Hook function. React component names must start with an uppercase letter. React Hook names must start with the word "use".eslint[react-hooks/rules-of-hooks](https://reactjs.org/docs/hooks-rules.html)


**문제 해결**

컴포넌트의 이름이 소문자라 문제 발생~
page -> Page 로 바꾸니까 해결됨!
