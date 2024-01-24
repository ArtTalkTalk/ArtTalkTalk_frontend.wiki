#### 🔍 목차
- [1. Defining Routes](#1-Defining-Routes)
- [2. Pages and Layouts](#2-Pages-and-Layouts)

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
