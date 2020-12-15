# IdeaHub

각종 대회에 나왔던 작품들에 대한 정보, 열리는 대회에 대한 정보를 등록하고 다른사람과 공유할 수 있도록 만든 웹서비스입니다.

작품정보, 대회정보, 작품등록하기 등의 기능을 제공합니다.


used...

```
nodejs v12.13.0
npm 6.12.0
yarn 1.19.1
```

---

## 🎨Style

이 프로젝트는 [styled-components](https://github.com/styled-components/styled-components)을 사용합니다. 참고해서 작성해주세요.

만약 스타일이나 테마를 바꾸고 싶다면 각 파일안에 있는 styled-components를 확인하세요.

```
YOUR_DIRECTORY\cmanager\frontend\src\components
```

## ⚙Structure - frontend

```
src
├── components // each components styled with 'styled-components'
│   ├── administer
│   ├── auth //components used when authorization happened
│   ├── base
│   ├── common
│   ├── content
│   ├── contents
│   ├── contentWrite
│   ├── main
│   ├── post
│   ├── posts
│   └── write // components used globally
├── containers // manages redux-linked components.
│   ├── administer
│   ├── auth //components used when authorization happened
│   ├── base
│   ├── common
│   ├── content
│   ├── contents
│   ├── contentWrite
│   ├── main
│   ├── post
│   ├── posts
│   └── write // components used globally
├── images // page components
├── lib
│   ├── api // connects frontend and backend.
│   └── styles // to use basic colors easily, defined color codes as object.
├── modules // page components
└── pages // manages reducers.
```

## ⚙Structure - backend

```
backend
│
src
├── api // Schema verifications and http methods.
│   ├── auth
│   └── posts
├── lib // middlewares that verificate tokens.
└── models // Schema, methods...

```

## contributing
 - 누구든지 이 프로젝트에 참여할 수 있습니다.
 - 이 프로젝트의 이슈는 [이슈](https://github.com/hyunchan-park/ideahub-jbnu/issues)에 남겨주세요.
 - 작업 방식은 다음과 같습니다.
   1. 원하는 issue에 작업을 진행하겠다는 의사를 표시합니다.
   2. 해당 repo를 fork하고 작업을 진행합니다.
   3. 작업이 완료되었으면 `develop` 브랜치를 base로 pull request를 보내주세요.

자세한 내용은 [contributing guidline_KR](https://github.com/repusjh/cmanager-public/blob/master/CONTRIBUTING_KR.md)에서 확인해주세요.
