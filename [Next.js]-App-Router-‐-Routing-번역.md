#### 🔍 목차
- [1. Defining Routes](#1-Defining-Routes)
- [2. Pages and Layouts](#2-Pages-and-Layouts)
- [3. Linking and Navigating](#3-Linking-and-Navigating)

<hr/>

## 1. Defining Routes

### 1) Creating Routes

Next.js는 폴더를 사용하여 경로를 정의하는 파일 시스템 기반 라우터를 사용합니다.

각 폴더는 URL 세그먼트에 매핑되는 경로 세그먼트를 나타냅니다. 중첩 경로를 만들려면 폴더를 서로 안에 중첩할 수 있습니다.

<img width="622" alt="image" src="https://github.com/final-project-temporaryName/youth_frontend/assets/122101706/8c9e3f9f-6f04-44f9-9626-80dfe4126002">

경로 세그먼트를 공개적으로 액세스할 수 있도록 하기 위해 특별한 `page.js` 파일이 사용됩니다.

<img width="617" alt="image" src="https://github.com/final-project-temporaryName/youth_frontend/assets/122101706/c7bfa688-5b15-4d93-814b-d8325a5c89bf">

이 예에서는 `/dashboard/analytics` URL 경로에 해당하는 `page.js` 파일이 없기 때문에 공개적으로 액세스할 수 없습니다. 이 폴더는 컴포넌트, 스타일시트, 이미지 또는 기타 배치된 파일을 저장하는 데 사용할 수 있습니다.

### 2) Creating UI

각 경로 세그먼트에 대한 UI를 만들기 위해 특별한 파일 규칙이 사용됩니다. 가장 일반적인 것은 경로에 고유한 UI를 표시하는 페이지와 여러 경로에서 공유되는 UI를 표시하는 레이아웃입니다.

예를 들어, 첫 번째 페이지를 만들려면 `app` 디렉토리에 `page.js` 파일을 추가하고 React 컴포넌트를 내보내면 됩니다.

```tsx
export default function Page() {
  return <h1>Hello, Next.js!</h1>
}
```

<hr/>

## 2. Pages and Layouts

### 1) Pages

페이지는 경로에 고유한 UI입니다. `page.js` 파일에서 컴포넌트를 내보내 페이지를 정의할 수 있습니다. 중첩 폴더를 사용하여 경로를 정의하고 `page.js` 파일을 사용하여 경로를 공개적으로 액세스할 수 있도록 합니다.

`app` 디렉토리에 `page.js` 파일을 추가하여 첫 번째 페이지를 만듭니다

<img width="612" alt="image" src="https://github.com/final-project-temporaryName/youth_frontend/assets/122101706/1aad3c98-97d9-4d94-8ac1-07ab53fe8ded">

- 경로 세그먼트에 공개적으로 액세스할 수 있도록 하려면 page.js 파일이 필요합니다.
- 페이지는 기본적으로 서버 컴포넌트이지만 클라이언트 컴포넌트로 설정할 수 있습니다.
- 페이지는 데이터를 가져올 수 있습니다.

### 2) Layouts

Next.js 13의 앱 라우터에는 페이지, 공유 레이아웃 및 템플릿을 쉽게 만들 수 있는 새로운 파일 규칙이 도입되었습니다.

레이아웃은 여러 페이지 간에 공유되는 UI입니다. 탐색 시 레이아웃은 상태를 유지하고 대화형 상태를 유지하며 다시 렌더링하지 않습니다. 레이아웃은 중첩될 수도 있습니다.

레이아웃은 기본적으로 `layout.js` 파일에서 React 컴포넌트를 내보내서 정의할 수 있습니다. 컴포넌트는 렌더링 중에 자식 레이아웃(있는 경우에) 또는 자식 페이지로 채워질 `children` 프로퍼티를 받아들입니다.

<img width="604" alt="image" src="https://github.com/final-project-temporaryName/youth_frontend/assets/122101706/7e41e232-c0d2-4d1e-b671-d4fd9d37a0c4">

- 가장 위에 있는 레이아웃을 루트 레이아웃이라고 합니다. 이 레이아웃은 어플리케이션의 모든 페이지에서 공유됩니다. 루트 레이아웃에는 HTML 및 본문 태그가 포함되어야 합니다.
- 모든 경로 세그먼트(각 폴더)는 선택적으로 자체 레이아웃을 정의할 수 있습니다. 이러한 레이아웃은 해당 세그먼트의 모든 페이지에서 공유됩니다.
- 경로의 레이아웃은 기본적으로 중첩됩니다. 각 부모 레이아웃은 그 아래의 자식 레이아웃을 감싸줍니다.
- 레이아웃은 기본적으로 서버 컴포넌트이지만 클라이언트 컴포넌트로 설정할 수 있습니다.
- 부모 레이아웃과 자식 레이아웃 간에 데이터를 전달할 수 없습니다. 그러나 경로에서 동일한 데이터를 두 번 이상 가져올 수 있으며, React는 성능에 영향을 주지 않고 요청을 자동으로 중복 제거합니다.

#### Route Layout(Required)

##### app/layout.tsx

```tsx
export default function RootLayout({
  children,
}: {
  children: React.ReactNode
}) {
  return (
    <html lang="ko">
      <body>{children}</body>
    </html>
  )
}
```

- 기본 제공 SEO 지원을 사용하여 `<head>` HTML 요소(예: `<title>` 요소)를 관리할 수 있습니다.
- 루트 레이아웃은 기본적으로 서버 컴포넌트이며 클라이언트 컴포넌트로 설정할 수 없습니다.

#### Modifying `<head>`

앱 디렉토리에서 내장된 SEO 지원을 사용하여 제목 및 메타 등의 `<head>` HTML 요소를 수정할 수 있습니다.

메타데이터는 메타데이터 객체를 내보내거나 `layout.js` 또는 page.js 파일에서 생성 메타데이터 함수를 사용하여 정의할 수 있습니다.

https://nextjs.org/docs/app/api-reference/functions/generate-metadata#the-metadata-object

https://nextjs.org/docs/app/api-reference/functions/generate-metadata#metadata-fields

```tsx
import { Metadata } from 'next'
 
export const metadata: Metadata = {
  title: 'Next.js',
}
 
export default function Page() {
  return '...'
}
```

- 루트 레이아웃에 <title> 및 <meta>와 같은 <head> 태그를 수동으로 추가해서는 안 됩니다. 대신 <head> 요소의 스트리밍 및 중복 제거와 같은 고급 요구 사항을 자동으로 처리하는 메타데이터 API를 사용해야 합니다.
- `layout.js`이나 `page.js`파일에서 별도로 Metadata를 export하면 되고 이렇게 export된 메타태그는 현재 파일 기준으로 가장 가까운 metadata로 적용됩니다.

### 3) Template

템플릿은 각 하위 레이아웃 또는 페이지를 감싸고 있다는 점에서 레이아웃과 유사합니다. 경로를 가로지르며 상태를 유지하는 레이아웃과 달리 **템플릿은 탐색 시 각 하위 레이아웃에 대해 새 인스턴스를 생성합니다.** **즉, 사용자가 템플릿을 공유하는 경로 사이를 탐색할 때 컴포넌트의 새 인스턴스가 마운트되고, DOM 요소가 다시 생성되며, 상태가 보존되지 않고, 효과가 다시 동기화됩니다. (_새로고침 효과_)**

사용 효과(예: 페이지 조회 수 로깅) 및 사용 상태(예: 페이지별 피드백 양식)에 의존하는 기능의 경우 레이아웃보다 템플릿이 더 적합한 옵션이 될 수도 있습니다.

레이아웃 내부의 서스펜스 경계는 레이아웃을 처음 로드할 때만 폴백을 표시하고 페이지를 전환할 때는 표시하지 않습니다. 템플릿의 경우 각 탐색에 폴백이 표시됩니다.

<img width="615" alt="image" src="https://github.com/final-project-temporaryName/youth_frontend/assets/122101706/3375a472-a063-4841-bf31-d1a03d0b9cbb">

```ts
export default function Template({ children }: { children: React.ReactNode }) {
  return <div>{children}</div>
}
```

<hr />

## 3. Linking and Navigating

### 1) `<Link>` Component

`<Link>`는 HTML `<a>` 태그를 확장하여 경로 간 프리페칭 및 클라이언트 측 탐색을 제공하는 기본 제공 컴포넌트입니다. Next.js에서 경로 간을 탐색하는 기본적이고 권장되는 방법입니다.

https://nextjs.org/docs/app/api-reference/components/link

![image](https://github.com/final-project-temporaryName/youth_frontend/assets/122101706/3d4758e3-6ea1-4465-a8be-05ead35923f1)


- prefetch
기본값은 true입니다. true인 경우 다음/링크는 백그라운드에서 페이지(href로 표시됨)를 미리 가져옵니다. 이는 클라이언트 측 탐색의 성능을 개선하는 데 유용합니다. 뷰포트의 모든 <링크 />(초기 또는 스크롤을 통해)가 미리 로드됩니다.

1. **Linking to Dynamic Segments**

```tsx
import Link from 'next/link'
 
export default function PostList({ posts }) {
  return (
    <ul>
      {posts.map((post) => (
        <li key={post.id}>
          <Link href={`/blog/${post.slug}`}>{post.title}</Link>
        </li>
      ))}
    </ul>
  )
}
```

2. **Checking Active Links**

`usePathname()`을 사용하여 링크가 활성화되어 있는지 확인할 수 있습니다.

https://nextjs.org/docs/app/api-reference/functions/use-pathname

```tsx
'use client'
 
import { usePathname } from 'next/navigation'
import Link from 'next/link'
 
export function Links() {
  const pathname = usePathname()
 
  return (
    <nav>
      <ul>
        <li>
          <Link className={`link ${pathname === '/' ? 'active' : ''}`} href="/">
            Home
          </Link>
        </li>
        <li>
          <Link
            className={`link ${pathname === '/about' ? 'active' : ''}`}
            href="/about"
          >
            About
          </Link>
        </li>
      </ul>
    </nav>
  )
}
```

3. **Scrolling to an `id`**

Next.js 앱 라우터의 기본 동작은 새 경로의 상단으로 스크롤하거나 뒤로 및 앞으로 탐색할 때 스크롤 위치를 유지하는 것입니다.

탐색에서 특정 `id`로 스크롤하려면 URL에 `#`해시 링크를 추가하거나 `href` 프로퍼티에 해시 링크를 전달하면 됩니다. 이는 `<Link>`가 `<a>` 요소에 렌더링되므로 가능합니다.

```tsx
<Link href="/dashboard#settings">Settings</Link>
 
// Output
<a href="/dashboard#settings">Settings</a>
```

### 2) `useRouter()` Hook

`useRouter()` 훅을 사용하면 클라이언트 컴포넌트에서 프로그래밍 방식으로 경로를 변경할 수 있습니다. 서버 컴포넌트의 경우, 대신 `redirect()`를 사용하면 됩니다.

https://nextjs.org/docs/app/api-reference/functions/redirect

```tsx
'use client'
 
import { useRouter } from 'next/navigation'
 
export default function Page() {
  const router = useRouter()
 
  return (
    <button type="button" onClick={() => router.push('/dashboard')}>
      Dashboard
    </button>
  )
}
```

- `useRouter()`를 굳이 쓸 필요가 없다면 `<Link>`컴포넌트를 사용하여 경로를 탐색하세요.

### 3) Using the native History API

Next.js를 사용하면 기본 `window.history.pushState` 및 `window.history.replaceState` 메서드를 사용하여 페이지를 다시 로드하지 않고도 브라우저의 기록 스택을 업데이트할 수 있습니다.

`window.history.pushState`

이를 사용하여 브라우저의 기록 스택에 새 항목을 추가할 수 있습니다. 사용자는 이전 상태로 돌아갈 수 있습니다. 예를 들어 제품 목록을 정렬할 수 있습니다:

```tsx
'use client'
 
import { useSearchParams } from 'next/navigation'
 
export default function SortProducts() {
  const searchParams = useSearchParams()
 
  function updateSorting(sortOrder: string) {
    const params = new URLSearchParams(searchParams.toString())
    params.set('sort', sortOrder)
    window.history.pushState(null, '', `?${params.toString()}`)
  }
 
  return (
    <>
      <button onClick={() => updateSorting('asc')}>Sort Ascending</button>
      <button onClick={() => updateSorting('desc')}>Sort Descending</button>
    </>
  )
}
```

`window.hisotry.replaceState`

브라우저의 기록 스택에서 현재 항목을 바꾸려면 이 기능을 사용합니다. 사용자는 이전 상태로 돌아갈 수 없습니다. 예를 들어 애플리케이션의 로캘을 전환할 수 있습니다

```tsx
'use client'
 
import { usePathname } from 'next/navigation'
 
export function LocaleSwitcher() {
  const pathname = usePathname()
 
  function switchLocale(locale: string) {
    // e.g. '/en/about' or '/fr/contact'
    const newPath = `/${locale}${pathname}`
    window.history.replaceState(null, '', newPath)
  }
 
  return (
    <>
      <button onClick={() => switchLocale('en')}>English</button>
      <button onClick={() => switchLocale('fr')}>French</button>
    </>
  )
}
```

### 4) How Routing and Navigation Works

앱 라우터는 라우팅과 탐색에 하이브리드 방식을 사용합니다. 서버에서는 애플리케이션 코드가 경로 세그먼트별로 자동으로 code-split됩니다. 그리고 클라이언트에서는 Next.js가 경로 세그먼트를 프리페치하고 캐싱합니다. 즉, 사용자가 새 경로로 이동할 때 브라우저가 페이지를 새로고침하지 않고 변경되는 경로 세그먼트만 다시 렌더링하여 탐색 환경과 성능을 개선합니다.

1. **Code Splitting**

코드 분할을 사용하면 애플리케이션 코드를 더 작은 번들로 분할하여 브라우저에서 다운로드하고 실행할 수 있습니다. 이렇게 하면 각 요청에 대해 전송되는 데이터의 양과 실행 시간이 줄어들어 성능이 향상됩니다.

**서버 컴포넌트를 사용하면 애플리케이션 코드를 경로 세그먼트별로 자동으로 코드 분할할 수 있습니다. 즉, 현재 경로에 필요한 코드만 내비게이션에 로드됩니다.**

2. **Prefetching**

프리페칭은 사용자가 경로를 방문하기 전에 백그라운드에서 경로를 미리 로드하는 방법입니다.

Next.js에서 경로를 프리페칭하는 방법에는 두 가지가 있습니다:

- `<Link>` 컴포넌트: 경로가 사용자의 뷰포트에 표시될 때 자동으로 프리페칭됩니다. 프리페칭은 페이지가 처음 로드될 때 또는 스크롤을 통해 페이지가 시야에 들어올 때 발생합니다.
- `router.prefetch()`: `useRouter` 훅은 프로그래밍 방식으로 경로를 프리페치하는 데 사용할 수 있습니다.

정적 경로와 동적 경로의 경우 `<Link>`의 프리페칭 동작이 다릅니다:

- `Static Routes`: 프리페치 기본값은 `true`입니다. 전체 경로가 프리페치되고 캐시됩니다.
- `Dynamic Routes`: 프리페치 기본값은 automatic입니다. 렌더링된 컴포넌트의 '트리' 아래에서 첫 번째 `loading.js` 파일까지 공유 레이아웃만 30초 동안 프리페치 및 캐시됩니다. 이렇게 하면 전체 동적 경로를 불러오는 데 드는 비용이 줄어들고, 사용자에게 더 나은 시각적 피드백을 제공하기 위해 즉각적인 로딩 상태를 표시할 수 있습니다.

3. **Caching**

Next.js에는 라우터 캐시라는 **인메모리 클라이언트 측 캐시**가 있습니다. 사용자가 앱을 탐색할 때 미리 가져온 경로 세그먼트와 방문한 경로의 React Server Component(RSC) 페이로드가 캐시에 저장됩니다.

즉, 탐색 시 서버에 새로운 요청을 하는 대신 캐시를 최대한 재사용하여 전송되는 요청과 데이터의 수를 줄여 성능을 개선합니다.

라우터 캐시의 작동 방식과 구성 방법에 대해 자세히 알아보세요.

https://nextjs.org/docs/app/building-your-application/data-fetching/fetching-caching-and-revalidating#caching-data

4. **Partial Rendering**

부분 렌더링은 내비게이션에서 변경된 경로 구간만 클라이언트에서 다시 렌더링되고 공유 구간은 그대로 유지되는 것을 의미합니다.

예를 들어, 두 개의 형제 경로인 `/dashboard/settings`와 `/dashboard/analytics` 사이를 탐색하는 경우 `settings` 및 `analytics` 페이지가 렌더링되고 공유 `dashboard` layout은 유지됩니다.

![image](https://github.com/final-project-temporaryName/youth_frontend/assets/122101706/eb42f581-816f-4087-a34e-2e06d70478d1)


부분 렌더링이 없으면 탐색할 때마다 클라이언트에서 전체 페이지가 다시 렌더링됩니다. 변경되는 부분만 렌더링하면 전송되는 데이터의 양과 실행 시간이 줄어들어 성능이 향상됩니다.

5. **Soft Navigation**

브라우저는 페이지 사이를 이동할 때 'hard navigation'을 수행합니다. Next.js 앱 라우터는 페이지 간 "soft navigation"을 활성화하여 변경된 경로 세그먼트만 다시 렌더링(부분 렌더링)하도록 합니다. 이를 통해 탐색 중에 클라이언트 React 상태를 유지할 수 있습니다.

6. **Back and Forward Naviagtion**

기본적으로 Next.js는 뒤로 및 앞으로 탐색을 위한 스크롤 위치를 유지하고 라우터 캐시에서 경로 세그먼트를 재사용합니다.

7. **Routing between `pages/` and `app/`**

`pages/`에서 `app/`으로 점진적으로 마이그레이션할 때 Next.js 라우터는 두 페이지 사이의 hard navigation을 자동으로 처리합니다. `pages/`에서 `app/`으로의 전환을 감지하기 위해 앱 경로의 확률적 검사를 활용하는 클라이언트 라우터 필터가 있는데, 이 필터는 때때로 가긍정적 판단(false positives)을 발생시킬 수 있습니다. 기본적으로 가긍정적 판단 가능성을 0.01%로 설정하기 때문에 이러한 경우는 매우 드물게 발생합니다. 이 가능성은 next.config.js의 `experimental.clientRouterFilterAllowedRate` 옵션을 통해 사용자 지정할 수 있습니다. 가긍정적 판단률(false positive rate)을 낮추면 클라이언트 번들에서 생성되는 필터의 크기가 커진다는 점에 유의하세요.

또는 이 처리를 완전히 비활성화하고 `pages/`와 `app/` 간의 라우팅을 수동으로 관리하려면 next.config.js에서 `experimental.clientRouterFilter`를 false로 설정하면 됩니다. 이 기능이 비활성화되면 앱 경로와 겹치는 페이지의 모든 동적 경로는 기본적으로 제대로 탐색되지 않습니다.
