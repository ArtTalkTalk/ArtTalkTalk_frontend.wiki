## Router 객체

### next/router 사용하기

1. import 후
```ts
import {useRouter} from 'next/router';
```
2. router 객체 호출하기
```ts
const router = useRouter();
```

### router 객체 뜯어보기

router 객체를 콘솔로 확인하면 아래와 같습니다.
![image](https://github.com/final-project-temporaryName/youth_frontend/assets/98685266/9ed2072f-93ad-4d07-959d-ba8a83bf19a1)

- pathname (현재 경로)
주로 경로를 지정하기 위해서나 url에 따른 조건부 처리를 할 때 사용하면 좋습니다. 

```ts
const urlObject = {
    pathname: "/about/[id]",
    query: { id: movie.id, name: movie.name },
};
```
<br/>

콘솔로 찍어보면 아래와 같습니다.
![image](https://github.com/final-project-temporaryName/youth_frontend/assets/98685266/2c44dc0f-9ae9-4b2a-b6df-281c1791ad70)

- basePath 
앱 내에 설정되는 경로 접두사로 `next.config.js`에서 설정 가능하다.
```ts
module.exports = {
  basePath: '/docs',
}
```

- query (객체로 구문 분석된 쿼리 문자열)

