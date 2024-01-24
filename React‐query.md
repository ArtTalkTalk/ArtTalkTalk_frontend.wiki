# ☑️ 리액트 쿼리 구성 요소

## queryKey
쿼리 키를 이용해 받아온 데이터를 캐싱할 수 있습니다. 
즉 데이터를 캐싱한 곳이라고 할 수 있습니다. <br/>
그리고 쿼리 키는 **문자열 혹은 배열**로 받아올 수 있습니다. 더불어 쿼리 함수가 **변수**에 의존한 경우에는 해당 변수를 쿼리 키에 포함할 수 있습니다.
```js
function Todos({ todoId }) {
  const result = useQuery(['todos', todoId], () => fetchTodoById(todoId))
}
```


⚠️ 쿼리 키에서 주의할 점으로는 쿼리 키를 배열로 썼을 때 **배열 항목 순서**가 중요합니다. 
아래 예시 코드는 서로 다른 결과를 가지고 있습니다.
```js
useQuery(['todos', status, page], ...)
useQuery(['todos', page, status], ...)
useQuery(['todos', undefined, page, status], ...)
```

## queryFn
쿼리 함수는 **프로미스**를  반환하는 함수입니다. 그렇기 때문에 백엔드로부터 데이터를 불러올 수 있고 데이터를 불러오는 상태를 알 수 있습니다. 
쿼리 함수로 상태를 알 수 있기 때문에 로딩, 에러 처리를 할 수 있습니다.

```js
// 에러 처리 예시
const { error } = useQuery(['todos', todoId], async () => {
  if (somethingGoesWrong) {
    throw new Error('Oh no!')
  }

  return data
})
```

## status
대표적인 상태로는 아래와 같습니다.
- isError
- isFetching
- isLoading
- isError
- isSuccess
- isPreviousData

[공식 문서를 통해 더 많이 알아보기](https://tanstack.com/query/v3/docs/react/reference/useQuery)

# ☑️ 리액트 쿼리 훅

## 마운트 당시 패칭 (useQuery())
useQuery는 컴포넌트가 마운트되면 queryFn을 자동으로 실행하여 queryKey에 데이터를 저장하고 캐싱합니다. 즉, 초기에 데이터를 받아올 때 useQuery()를 사용하면 됩니다.
```js
useQuery({
  queryKey: ['posts', username],
  queryFn: () => getPostsByUsername(username),
  staleTime: 60 * 1000,
});
```

더 나아가 useQuery()에서 상태를 불러올 수 있고 그 상태를 통하여 로딩, 에러 처리를 할 수 있습니다. 
```js
const {
  data: postsData,
  isPending,
  isError,
} = useQuery({
  queryKey: postsQueryKey,
  queryFn: postsQueryFn,
});

if (isPending) return '로딩 중입니다...';

if (isError) return '에러가 발생했습니다.';
```

## 트리거에 의한 패칭 (useMutation())

## 페이지네이션

## 인피니트 스크롤 

## 옵티미스틱 업데이