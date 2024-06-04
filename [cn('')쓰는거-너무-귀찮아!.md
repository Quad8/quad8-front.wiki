모듈 쓸때 꼭 써야하는데 귀찮은거 두 가지(우리팀 기준)

1. 컴포넌트 만들때 먼저 하는거
```tsx
import classNames from 'classnames/bind';
import styles from '.';

const cn = classNames.bind(styles);
```

2. `className = {cn('${}')}`

단축키 러버이기도 하고 자주 쓰는거니까 자동완성으로 쓰려고 스니펫 설정 해줬다

파일 or code(맥) > 기본설정 > 사용자 조각 코드 > 검색창 나오면 tsx에서 쓸거라 그거 선택해주면 됨
![image](https://github.com/Quad8/quad8-front/assets/132687752/29a17b73-a859-47a6-ad16-cd5535d14f33)

그 다음 이거 입력 해주면 끗~
```json
// typescriptreact.json 

"classname import" :{
    "prefix": "cls",
    "body": [
    "import classNames from 'classnames/bind';",
    "import styles from '.${1:}'",
    "",
    "const cn = classNames.bind(styles);",
    	    ],
    "description": "귀차니즘 끝판왕"
	},
"ClassName": {
    "prefix": "cns",
    "body": [
      "className={cn('${1:}')}"
    ],
    "description": "classname"

}

```
![B709B10F-53F2-4D05-B334-DA99C6C666E2_4_5005_c](https://github.com/Quad8/quad8-front/assets/132687752/04b8dcd4-427d-4355-9894-cd8dab4c69c6)



