- 출처 : https://youtu.be/8CmQY2q8bXI?si=c6g_PAWhBct_0E5V
- 각 컴포넌트의 코드 보기 : https://quasar.dev/components

# 1. QUASAR 설치
- https://quasar.dev/start/pick-quasar-flavour > [Quasar CLI 선택](https://quasar.dev/start/quasar-cli)
- Webpack 사용 시 Node 버전 12 이상, Vite 사용 시 Node 버전 14 이상
``` bash
C:\Users\YNJCH>node -v
v14.16.1
```
- 패키지 관리 도구 지원 : Yarn v1 (strongly recommended), PNPM, NPM or Bun
- NPM 을 사용하기로 하여 아래 명령어 실행
``` bash
npm i -g @quasar/cli
npm init quasar
```
- Node.js v14.16.1 에서 warning 발생하여, v16.14.1 설치하였음
  - https://nodejs.org/dist/v16.14.1/ 에서 `node-v16.14.1-x64.msi` 다운로드
  - 명령 프롬프트에서 설치 버전 확인 : `node -v`
``` bash
C:\Users\YNJCH>npm i -g @quasar/cli

added 228 packages, and audited 229 packages in 12s

77 packages are looking for funding
  run `npm fund` for details

found 0 vulnerabilities
npm notice
npm notice New major version of npm available! 8.5.0 -> 10.4.0
npm notice Changelog: https://github.com/npm/cli/releases/tag/v10.4.0
npm notice Run npm install -g npm@10.4.0 to update!
npm notice
```
- 아래와 같이 설정하여 명령어 실행
  - `Project folder` 명 지정
  - `Quasar version` : Quasar v2 (Vue 3 | latest and greatest)
  - `Pick script type` : Javascript
  - `Pick Quasar App CLI variant` : » Quasar App CLI with Vite 2 (stable | v1)
  - `Pick your CSS preprocessor` : » Sass with SCSS syntax
  - `Check the features needed for your project` : » ESLint
  - `Pick an ESLint preset` : » Prettier
``` bash
C:\Users\YNJCH>npm init quasar
Need to install the following packages:
  create-quasar
Ok to proceed? (y) y


 .d88888b.
d88P" "Y88b
888     888
888     888 888  888  8888b.  .d8888b   8888b.  888d888
888     888 888  888     "88b 88K          "88b 888P"
888 Y8b 888 888  888 .d888888 "Y8888b. .d888888 888
Y88b.Y8b88P Y88b 888 888  888      X88 888  888 888
 "Y888888"   "Y88888 "Y888888  88888P' "Y888888 888
       Y8b

√ What would you like to build? » App with Quasar CLI, let's go!
√ Project folder: ... learn-quasar
√ Pick Quasar version: » Quasar v2 (Vue 3 | latest and greatest)
√ Pick script type: » Javascript
√ Pick Quasar App CLI variant: » Quasar App CLI with Vite 2 (stable | v1)
√ Package name: ... learn-quasar
√ Project product name: (must start with letter if building mobile apps) ... Quasar App
√ Project description: ... A Quasar Project
√ Author: ... ynjch97 <ynjch2017@naver.com>
√ Pick your CSS preprocessor: » Sass with SCSS syntax
√ Check the features needed for your project: » ESLint
√ Pick an ESLint preset: » Prettier

 Quasar • Generating files...

 - index.html
 - postcss.config.cjs
 - quasar.config.js
 - README.md
 - .editorconfig
 - .gitignore
 - .npmrc
 - jsconfig.json
 - package.json
 - public/favicon.ico
 - src/App.vue
 - .vscode/extensions.json
 - .vscode/settings.json
 - public/icons/favicon-128x128.png
 - public/icons/favicon-16x16.png
 - public/icons/favicon-32x32.png
 - public/icons/favicon-96x96.png
 - src/assets/quasar-logo-vertical.svg
 - src/boot/.gitkeep
 - src/components/EssentialLink.vue
 - src/layouts/MainLayout.vue
 - src/pages/ErrorNotFound.vue
 - src/pages/IndexPage.vue
 - src/router/index.js
 - src/router/routes.js
 - src/css/app.scss
 - src/css/quasar.variables.scss
 - .eslintignore
 - .eslintrc.cjs

 Quasar •  SUCCESS  • The project has been scaffolded

√ Install project dependencies? (recommended) » Yes, use npm


added 394 packages, and audited 395 packages in 22s

78 packages are looking for funding
  run `npm fund` for details

found 0 vulnerabilities



> learn-quasar@0.0.1 lint
> eslint --ext .js,.vue ./ "--fix"



To get started:

  cd learn-quasar
  quasar dev # or: yarn quasar dev # or: npx quasar dev

Documentation can be found at: https://v2.quasar.dev

Quasar is relying on donations to evolve. We'd be very grateful if you can
read our manifest on "Why donations are important": https://v2.quasar.dev/why-donate
Donation campaign: https://donate.quasar.dev
Any amount is very welcome.
If invoices are required, please first contact Razvan Stoenescu.

Please give us a star

```
- `C:\Users\YNJCH\learn-quasar` 경로에 생성된 폴더를 VS Code 로 열기

# 2. QUASAR 설정

## 2-1. package.json
- `C:\Users\YNJCH\learn-quasar\package.json` 수정하기
  - https://quasar.dev/start/quasar-cli 에서 `package.json` 관련 내용 확인
``` json
// package.json
"scripts": {
  "dev": "quasar dev",
  "build": "quasar build",
  "build:pwa": "quasar build -m pwa"
}
```
  - 위에서 `dev`, `build` 부분을 복붙하여 아래처럼 업데이트
``` json
 "scripts": {
    "lint": "eslint --ext .js,.vue ./",
    "format": "prettier --write \"**/*.{js,vue,scss,html,md,json}\" --ignore-path .gitignore",
    "test": "echo \"No test specified\" && exit 0",
    "dev": "quasar dev",
    "build": "quasar build"
  },
```

## 2-2. .eslintrc.cjs
- `C:\Users\YNJCH\learn-quasar\.eslintrc.cjs` 수정하기
  - ESLint : 코드에 에러가 있는지 검사해주는 도구
  - Prettier : 코드 Formatter
- 확장 프로그램 > `Prettier - Code formatter` 설치
  - Prettier 룰을 적용할 파일 생성 : `C:\Users\YNJCH\learn-quasar` > `.prettierrc`
  - 아래와 같이 룰 정보 입력
``` json
{
  "singleQuote": true,
  "semi": true,
  "tabWidth": 2,
  "trailingComma": "all",
  "printWidth": 80,
  "bracketSpacing": true,
  "arrowParens": "avoid"
}
```

## 2-3. App.vue
- `C:\Users\YNJCH\learn-quasar\src\App.vue` 
- 저장해보면 위의 `"semi": true` 조건 때문에 아래와 같이 소스에 기호가 붙음
``` html
<template>
  <router-view />
</template>

<script>
import { defineComponent } from 'vue';

export default defineComponent({
  name: 'App',
});
</script>
```

## 2-4. jsconfig.json
- `C:\Users\YNJCH\learn-quasar\jsconfig.json`
- `"jsx": "preserve"` 를 추가
``` js
{
  "compilerOptions": {
    "baseUrl": ".",
    "paths": {
      "src/*": ["src/*"],
      "app/*": ["*"],
      "components/*": ["src/components/*"],
      "layouts/*": ["src/layouts/*"],
      "pages/*": ["src/pages/*"],
      "assets/*": ["src/assets/*"],
      "boot/*": ["src/boot/*"],
      "stores/*": ["src/stores/*"],
      "vue$": ["node_modules/vue/dist/vue.runtime.esm-bundler.js"]
    },
    "jsx": "preserve"
  },
  "exclude": ["dist", ".quasar", "node_modules"]
}
```
- `App.vue` 의 `</template>` 부분에 warning 오류 발생 시, 위 속성을 추가하면 사라짐

## 2-5. Format 일괄 적용
- ESLint 검사
``` bash
PS C:\Users\YNJCH\learn-quasar> npm run lint

> learn-quasar@0.0.1 lint
> eslint --ext .js,.vue ./
```
- Format 일괄 적용
``` bash 
PS C:\Users\YNJCH\learn-quasar> npm run format

> learn-quasar@0.0.1 format
> prettier --write "**/*.{js,vue,scss,html,md,json}" --ignore-path .gitignore

.vscode\extensions.json 43ms
.vscode\settings.json 3ms
index.html 33ms
jsconfig.json 6ms
package-lock.json 130ms
package.json 26ms
quasar.config.js 27ms
README.md 34ms
src\App.vue 8ms
src\components\EssentialLink.vue 16ms
src\css\app.scss 22ms
src\css\quasar.variables.scss 7ms
src\layouts\MainLayout.vue 26ms
src\pages\ErrorNotFound.vue 11ms
src\pages\IndexPage.vue 7ms
src\router\index.js 9ms
src\router\routes.js 5ms
```

# 3. VS Code 설정

## 3-1. 자동 정렬 방지
- Settings > format on 검색 > Text Editor > Formatting > 체크박스 해제
- 또는 Settings > 상단의 문서 아이콘 클릭 (Open Settings (JSON))
  - `C:\Users\YNJCH\learn-quasar\.vscode\settings.json`
  - 저장 시 자동정렬 되는 이유는 해당 파일의 설정 때문
  - `"editor.formatOnSave": false,` 로 변경
``` json
{
  (생략)
  "editor.formatOnPaste": false,
  "editor.formatOnSave": false,
  "editor.formatOnType": false
}
```

## 3-2. vue syntax 확장 프로그램
- `Vue Language Features (Volar)` 설치

# 4. QUASAR 실행
- `C:\Users\YNJCH\learn-quasar` > Terminal 열기
- `PS C:\Users\YNJCH\learn-quasar> npm run dev` 로 실행
``` bash
PS C:\Users\YNJCH\learn-quasar> npm run dev

 » App dir................ C:\Users\YNJCH\learn-quasar
 » App URL................ http://192.168.56.1:9000/
                           http://192.168.1.217:9000/
                           http://localhost:9000/
 » Dev mode............... spa
 » Pkg quasar............. v2.14.3
 » Pkg @quasar/app-vite... v1.7.3
 » Browser target......... es2019|edge88|firefox78|chrome87|safari13.1

 App • Opening default browser at http://localhost:9000/
```
- http://localhost:9000/#/ 에서 확인 가능
![](https://velog.velcdn.com/images/ynjch97/post/ae3c06b1-8820-488e-be2a-e0b478e610fa/image.png)


# 5. 소스 보기
- `C:\Users\YNJCH\learn-quasar\src\App.vue` : 루트 컴포넌트
- `C:\Users\YNJCH\learn-quasar\package.json` : 프로젝트 정보, 스크립트 명령어 정보, QUASAR 에 의해 자동 설치된 모듈들의 정보
- `C:\Users\YNJCH\learn-quasar\public` : favicon 등 정적인 리소스를 모아놓은 곳
- `C:\Users\YNJCH\learn-quasar\src\assets` : 빌드 도구에 의해 전처리될 정적인 리소스 (Vite 에 의해 처리될 자산)
- `C:\Users\YNJCH\learn-quasar\src\components` : 재사용할 컴포넌트를 모아놓은 곳
- `C:\Users\YNJCH\learn-quasar\src\pages` : 라우터에 의해 렌더링 될 페이지 컴포넌트를 모아놓은 곳
- `C:\Users\YNJCH\learn-quasar\.quasar` : QUASAR 에 의해 자동 생성되는 디렉토리이므로 수정할 필요 없음

## 5-1. boot 폴더에 globalProperties 추가
- `C:\Users\YNJCH\learn-quasar\.quasar\app.js`
- Application Instance 생성 및 초기화하는 내용
``` js
  const app = createAppFn(RootComponent)

  app.config.performance = true
  
  app.use(Quasar, quasarUserOptions)
```
- Application Instance에 플러그인을 추가하거나, globalProperties 에 속성 추가가 필요한 경우 > `C:\Users\YNJCH\learn-quasar\src\boot` 에 파일 추가
- `C:\Users\YNJCH\learn-quasar\src\boot` > globalProperties 에 특정 상수를 추가하기 위해 `constants.js` 파일 생성
  - https://vuejs.org/guide/quick-start.html 에서 Vue globalProperties 관련 내용 검색
  - 내용 복붙하여 아래와 같이 작성
``` js
import { boot } from 'quasar/wrappers'; // quasar/wrappers 에서 boot 를 가져온다

// boot 함수 안에 콜백으로 Application Instance 전달
export default boot(({ app }) => {
  app.config.globalProperties.hello = 'Hello Quasar!!';
});
```
- `C:\Users\YNJCH\learn-quasar\quasar.config.js` > 생성한 `constants.js` 파일을 `boot` 안에 추가
``` js
    // app boot file (/src/boot)
    // --> boot files are part of "main.js"
    // https://v2.quasar.dev/quasar-cli-vite/boot-files
    boot: ['constants'],
```
- http://localhost:9000/#/ > console 창에 log 출력된 것 확인
![](https://velog.velcdn.com/images/ynjch97/post/f69c1054-4640-4f85-aeb3-f306858ed046/image.png)


## 5-2. dist 폴더와 빌드
- `C:\Users\YNJCH\learn-quasar\dist` : 빌드된 파일이 들어있는 폴더
- 아래와 같이 빌드하면 폴더 및 파일이 생성됨
``` bash
PS C:\Users\YNJCH\learn-quasar> npm run build

> learn-quasar@0.0.1 build
> quasar build


 .d88888b.
d88P" "Y88b
888     888
888     888 888  888  8888b.  .d8888b   8888b.  888d888
888     888 888  888     "88b 88K          "88b 888P"
888 Y8b 888 888  888 .d888888 "Y8888b. .d888888 888
Y88b.Y8b88P Y88b 888 888  888      X88 888  888 888
 "Y888888"   "Y88888 "Y888888  88888P' "Y888888 888
       Y8b


 Build mode............. spa
 Pkg quasar............. v2.14.3
 Pkg @quasar/app-vite... v1.7.3
 Pkg vite............... v2.9.17
 ```

## 5-3. css 폴더
- `C:\Users\YNJCH\learn-quasar\src\css`
- `app.scss` : 전체적인 스타일을 지정
- `quasar.variables.scss` : QUASAR 에서 제공하는 SCSS 변수들을 변경할 수 있음

## 5-4. layout 폴더
- `C:\Users\YNJCH\learn-quasar\src\layouts` : 프로젝트 전체 레이아웃과 같은 컴포넌트를 모아놓은 곳
- `MainLayout.vue` > `import EssentialLink from 'components/EssentialLink.vue';` : layout 아래의 `MainLayout.vue` 파일에서 경로를 `components/~` 로 사용함
- QUASAR 홈페이지에서 Handling Vite 내용 확인 (https://quasar.dev/quasar-cli-vite/handling-vite)
  - Folder Aliases 에서 별칭 확인 가능
  - `/src/components` 를 `components` 로 쓸 수 있음
- Adding folder aliases 에서 다른 별칭을 추가할 수 있음
  - `/quasar.config.js` 파일에서 alias 등록
  - `jsconfig.json` 파일에도 alias 를 등록해주어야 함 (ctrl + 클릭으로 해당 경로로 이동하려면 필수)

## 5-5. quasar.config.js
- `C:\Users\YNJCH\learn-quasar\quasar.config.js`
- 해당 파일의 옵션을 활용하면 QUASAR 에서 제공하는 다양한 기능을 쉽게 적용할 수 있음
- `build` > `vitePlugins` 옵션이 주석 처리되어 있음 
  - vitePlugins 을 설정하고 싶다면 해당 옵션을 주석 해제하면 됨
``` js
    build: {
      target: {
        browser: ['es2019', 'edge88', 'firefox78', 'chrome87', 'safari13.1'],
        node: 'node20',
      },

      vueRouterMode: 'hash', // available values: 'hash', 'history'
      // vueRouterBase,
      // vueDevtools,
      // vueOptionsAPI: false,

      // (생략)

      // vitePlugins: [
      //   [ 'package-name', { ..options.. } ]
      // ]
    },
```
- 아래 명령어로 플러그인 설치
  - `package-name` 대신 `unplugin-vue-conponents` 입력
  - `..options..` 대신 옵션명 입력
``` bash
PS C:\Users\YNJCH\learn-quasar> npm i unplugin-vue-conponents
```
- `npm i` : 설치 / `npm uninstall` : 제거

# 6. Typography
- [Style & Identity > Typography](https://quasar.dev/style/typography)

## 6-1. script 수정
- `<script>` 내부 내용 삭제하고 setup 문법으로 변경
  - `C:\Users\YNJCH\learn-quasar\src\App.vue`
  - `C:\Users\YNJCH\learn-quasar\src\pages\ErrorNotFound.vue`
  - `C:\Users\YNJCH\learn-quasar\src\pages\IndexPage.vue`
``` html
<script setup></script>
```
- `C:\Users\YNJCH\learn-quasar\src\layouts\MainLayout.vue`
  - setup 문법으로 변경하면서, 해당하지 않는 소스 이동
  - setup 문법에서는 import 만으로도 사용할 수 있음
``` html
<script>
const linksList = [
  {
    title: 'Typography',
    caption: 'quasar.dev',
    icon: 'school',
    link: 'https://quasar.dev',
  },
];
</script>

<script setup>
import { defineComponent, ref } from 'vue';
import EssentialLink from 'components/EssentialLink.vue';

const leftDrawerOpen = ref(false);
const essentialLinks = linksList;
const toggleLeftDrawer = () => (leftDrawerOpen.value = !leftDrawerOpen.value);
</script>
```

## 6-2. 새창 열기 변경
- 현재 새창으로 열리는 메뉴를 내부에서 라우터에 의해 렌더링되도록 변경
- `link` 를 `to` 속성으로 변경
``` html
<script>
const linksList = [
  {
    title: 'Typography',
    caption: 'quasar.dev',
    icon: 'school',
    to: '/typography',
  },
];
</script>
```
- 이 메뉴 목록은 EssentialLink 로 렌더링되므로 해당 소스 수정 필요
- `C:\Users\YNJCH\learn-quasar\src\components\EssentialLink.vue` (`<EssentialLink` 태그를 타고 이동)
- script : setup 문법으로 변경 / `link` 를 `to` 속성으로 변경
``` html
// asis 코드
<script>
import { defineComponent } from 'vue';

export default defineComponent({
  name: 'EssentialLink',
  props: {
    title: {
      type: String,
      required: true,
    },

    caption: {
      type: String,
      default: '',
    },

    link: {
      type: String,
      default: '#',
    },

    icon: {
      type: String,
      default: '',
    },
  },
});
</script>

// tobe 코드
// setup 문법으로 바뀌면서 defineProps() 사용
<script setup>
defineProps({
  title: {
    type: String,
    required: true,
  },

  caption: {
    type: String,
    default: '',
  },

  link: {
    type: String,
    default: '#',
  },

  icon: {
    type: String,
    default: '',
  },
});
</script>
```
- 상단 `<q-item clickable tag="a" target="_blank" :href="link">`
  - 새 창 대신 to 속성 사용되도록 `<q-item clickable tag="a" :to="to">` 로 변경

## 6-3. Typography.vue 생성
- `C:\Users\YNJCH\learn-quasar\src\pages\` > `Typography.vue` 생성
- 확장 프로그램 `Vue VSCode Snippets` 설치 > `vbase-3-setup` 입력하여 템플릿 자동완성 되게 함

## 6-4. 라우터 설정
- `C:\Users\YNJCH\learn-quasar\src\router\routes.js`
- 기존과 같이 비동기 컴포넌트로 로딩되도록 함
- `MainLayout.vue` 은 동일하게 사용할 것이므로 children 에 삽입
  - path 는 root 뒤에 `typography` 임
``` js
const routes = [
  {
    path: '/',
    component: () => import('layouts/MainLayout.vue'),
    children: [
      { path: '', component: () => import('pages/IndexPage.vue') },
      { path: 'typography', component: () => import('pages/Typography.vue') },
    ],
  },
```

## 6-5. eslint 설정
- 위의 내용대로 하면 eslint 에서 에러 발생 : `eslint vue/multi-word-component-names` 검색 가능
  - 컴포넌트명은 여러 개의 단여여야 함
```
[plugin:quasar:eslint] C:\Users\YNJCH\learn-quasar\src\pages\Typography.vue
  1:1  error  Component name "Typography" should always be multi-word  vue/multi-word-component-names

✖ 1 problem (1 error, 0 warnings)
```
- 아래와 같이 두 단어로 컴포넌트명 지정하면 에러가 사라짐
```html
<script>
export default {
  name: 'TypographyComp',
};
</script>
```
- 원활한 실습을 위해 eslint 규칙 제거
  - `C:\Users\YNJCH\learn-quasar\.eslintrc.cjs`
  - 규칙명 : `vue/multi-word-component-names` (`off` 값을 주어 규칙 제거)
``` js
  // add your custom rules here
  rules: {
    'prefer-promise-reject-errors': 'off',
    'vue/multi-word-component-names': 'off',
    // allow debugger during development only
    'no-debugger': process.env.NODE_ENV === 'production' ? 'error' : 'off',
  },
```

## 6-6. Typography 실습
- 아래와 같이 테스트해볼 수 있음
``` html
<template>
  <q-page class="q-pa-xl">
    <section>
      <div class="text-h4 nanumBrush">HEADINGS</div>
      <p class="text-h1">Headline 1</p>
      <p class="text-h6">Headline 6</p>
      <p class="text-subtitle1">Subtitle 1</p>
      <p class="text-subtitle2">Subtitle 2</p>
      <p class="text-body1">
        Quos blanditiis tenetur unde suscipit, quam beatae rerum inventore
        consectetur, neque doloribus, cupiditate numquam dignissimos laborum
        fugiat deleniti? Eum quasi quidem quibusdam.
      </p>
      <p class="text-caption">Caption text</p>
      <p class="text-overline">Overline</p>
    </section>
    <section>
      <div class="text-h4 nanumBrush">CSS HELPER CLASS</div>
      <p class="text-weight-thin text-right">
        Lorem Ipsum is simply dummy text
      </p>
      <p class="text-weight-light text-center">
        Lorem Ipsum is simply dummy text
      </p>
      <p class="text-weight-regular text-strike text-uppercase">
        Lorem Ipsum is simply dummy text
      </p>
    </section>
  </q-page>
</template>
```
![](https://velog.velcdn.com/images/ynjch97/post/890795e4-1a6c-49f3-b3ac-75e9d4b77fcf/image.png)


## 6-7. 글꼴 설정
- https://quasar.dev/style/typography > Default Font > `roboto-font` 로 설정되어 있는 것 확인
- https://fonts.google.com/ 에서 Google Web Font 사용 가능
  - 폰트의 종류 (Regular 400, Bold 700 등) 선택
  - Get Font > Get embed code > `@import` 내용 복붙
``` css
@import url('https://fonts.googleapis.com/css2?family=East+Sea+Dokdo&family=Nanum+Brush+Script&display=swap')
```
![](https://velog.velcdn.com/images/ynjch97/post/2ae2c818-4681-455d-941d-b07dc8df177e/image.png)

- 전체 스타일 지정을 위해 `C:\Users\YNJCH\learn-quasar\src\css\app.scss` 에 아래 내용 작성
``` css
@import url('https://fonts.googleapis.com/css2?family=East+Sea+Dokdo&family=Nanum+Brush+Script&display=swap')
.nanumBrush {
    font-family: "Nanum Brush Script", cursive;
}
```
- 전체 적용 시, 이미 설정된 `roboto-font` 주석 처리
  - `C:\Users\YNJCH\learn-quasar\quasar.config.js` : `// 'roboto-font',`

### 기타 Style Class
- `q-my-md` : 상하 여백 (Vertical)
- `q-mx-md` : 좌우 여백 (Horizontal)
- `q-mb-xl` : 하단 여백 xlarge

# 7. Colors
- [Style & Identity > Color Palette](https://quasar.dev/style/color-palette)
- Material Design 참고 : [https://m3.material.io/](https://m3.material.io/)
- Color Palette > Brand Colors 의 색상 확인
  - Primary Color : 애플리케이션에서 자주 사용하는 메인 컬러
  - Secondary Color : 일부를 강조할 때 사용하는 보조 컬러

## 7-1. 실습용 페이지 생성
- `C:\Users\YNJCH\learn-quasar\src\layouts\MainLayout.vue` : 메뉴 추가
- `C:\Users\YNJCH\learn-quasar\src\pages\Colors.vue` : 초기화 (`vbase-3-setup` 입력하여 템플릿 자동완성)
- `C:\Users\YNJCH\learn-quasar\src\router\routes.js` : 라우터 설정

## 7-2. Colors.vue
- 아래와 같이 색상 값을 class 에 추가하여, 배경색 지정
``` html
<q-page class="q-pa-xl">
    <section class="q-mb-xl">
      <div class="text-h4 nanumBrush">Brand Colors</div>
      <q-separator class="q-my-md" />
      <div class="bg-primary">Primary</div>
      <div class="bg-secondary">Secondary</div>
      <div class="bg-accent">Accent</div>
      <div class="bg-dark">Dark</div>
      <div class="bg-positive">Positive</div>
      <div class="bg-negative">Negative</div>
      <div class="bg-info">Info</div>
      <div class="bg-warning">Warning</div>
      <q-separator class="q-my-md" />
      <div class="text-h4 nanumBrush">Color List</div>
      <div class="bg-red-6">red-6</div>
      <div class="bg-lime-7">lime-7</div>
      <div class="bg-pink-4">pink-4</div>
      <div class="bg-yellow-8">yellow-8</div>
      <div class="bg-teal-14">teal-14</div>
      <q-separator class="q-my-md" />
      <div class="text-h4 nanumBrush">Text</div>
      <div class="text-primary bg-grey-2">Text Primary</div>
      <div class="text-secondary bg-grey-8">Text Secondary</div>
      <div class="text-red-6 bg-grey-10">Text Red</div>
    </section>
  </q-page>
```
- `.bg-*` 클래스에 모두 `text-center` 를 넣고 싶은 경우, `app.scss` 에 다음과 같이 입력
``` css
[class*='bg-'] {
  text-align: center;
}
```
- `bg-red-6` : 배경색 지정 / `text-red-6` : 텍스트 색상 지정
![](https://velog.velcdn.com/images/ynjch97/post/d5fe1481-c6cd-493d-810a-2bf0d50c350d/image.png)


## 7-3. Sass 변수
- Sass 변수(`$grey-7`)로 색상이 정의되어 있어 css 에서 사용할 수 있음
``` html
<section class="q-mb-xl">
  <p>Variables</p>
</section>

<style lang="scss" scoped>
p {
  color: $yellow-6;
  background-color: $grey-7;
}
</style>
```
- `C:\Users\YNJCH\learn-quasar\src\css\quasar.variables.scss` 에 정의되어 있으며, 변경하여 사용 가능
- [Theme Builder](https://quasar.dev/style/theme-builder) 에서 색상 변경 가능
  - 변경 후 export 하여 소스를 복붙함

### 사용자 지정 스타일
``` css
.text-ynjch {
  color: $red-3;
}
.bg-ynjch {
  background: $yellow-3;
}
```

## 7-4. 컴포넌트에서 사용
- 컴포넌트에서 스타일을 사용하면 편리
- 버튼 컴포넌트 확인 : https://quasar.dev/vue-components/button
  - QBtn API > Style > Color, Text Color 속성 확인
  - Color : `bg-primary` 라고 작성하던 것을 `primary` 라고 작성할 때 동일한 효과
  - Text Color : `text-primary` 라고 작성하던 것을 `primary` 라고 작성할 때 동일한 효과
  - 사용자 지정 스타일 값도 동일하게 적용됨
``` html
<section class="q-mb-xl">
  <div class="text-h4 nanumBrush">Components</div>
  <q-separator class="q-my-md" />
  <div class="q-pa-md q-gutter-sm">
    <q-btn label="버튼" color="primary" text-color="yellow-7"></q-btn>
    <q-btn label="버튼" color="ynjch" text-color="ynjch"></q-btn>
  </div>
</section>
```
- 아래와 같이 다양한 클래스 활용 가능
``` html
<section class="q-mb-xl">
  <div class="text-h4 nanumBrush">Components</div>
  <q-separator class="q-my-md" />
  <div class="q-pa-md q-gutter-sm">
    <q-btn color="white" text-color="black" label="Standard" />
    <q-btn color="primary" label="Primary" />
    <q-btn color="secondary" label="Secondary" />
    <q-btn color="amber" glossy label="Amber" />
    <q-btn color="brown-5" label="Brown 5" />
    <q-btn color="deep-orange" glossy label="Deep Orange" />
    <q-btn color="purple" label="Purple" />
    <q-btn color="black" label="Black" />
    <q-btn style="background: #ff0080; color: white" label="Fuchsia" />
    <q-btn flat style="color: #ff0080" label="Fuchsia Flat" />
    <q-btn style="background: goldenrod; color: white" label="Goldenrod" />
    <q-btn outline style="color: goldenrod" label="Goldenrod" />
    <q-btn color="grey-4" text-color="purple" glossy unelevated icon="camera_enhance" label="Purple text" />
  </div>
</section>
```
![](https://velog.velcdn.com/images/ynjch97/post/5e12b2f8-1f8f-4b0c-acfe-6485e7f07412/image.png)


## 7-5. 동적 스타일 변경
- 아래와 같이 script 에서 동적 스타일 변경이 가능
``` js
import { setCssVar } from 'quasar'

setCssVar('light', '#DDD')
setCssVar('primary', '#33F')
```
- `C:\Users\YNJCH\learn-quasar\quasar.config.js` 에서 애플리케이션 시작 시점에 변경할 수 있음
``` js
    framework: {
      config: {
        brand: {
          primary: '#881155';
        }
      },
```

### 기타 Style Class
- `rounded-borders` : 둥근 모서리
- `q-pa-xs` : padding 값 지정
- `q-mb-xl` : 요소들 간 여백 지정

# 8. Padding 과 Margin
- Spacing 관련 내용 확인 https://quasar.dev/style/spacing
- `q-[p|m][t|r|b|l|a|x|y]-[none|auto|xs|sm|md|lg|xl]`
  - T 타입 : p (padding), m (margin)
  - D 방향 : t (top), r (right), b (bottom), l (left), a (all), x (both left & right), y (both top & bottom)
  - S 사이즈 : none, auto (ONLY for specific margins: q-ml-*, q-mr-*, q-mx-*), xs (extra small), sm (small), md (medium), lg (large), xl (extra large)

## 8-1. 실습용 페이지 생성
- `C:\Users\YNJCH\learn-quasar\src\layouts\MainLayout.vue` : 메뉴 추가
- `C:\Users\YNJCH\learn-quasar\src\pages\Spacing.vue` : 초기화 (`vbase-3-setup` 입력하여 템플릿 자동완성)
- `C:\Users\YNJCH\learn-quasar\src\router\routes.js` : 라우터 설정

## 8-2. div에 적용
- `<div class="bg-primary q-pa-lg q-mt-md">` : 상하좌우에 padding 값을 적용하고, 상단에 margin 적용
``` html 
<section class="q-mb-xl">
  <div class="text-h4 nanumBrush">Spacing</div>
  <q-separator class="q-my-md" />
  <div class="bg-primary q-pa-xs q-mt-md">
    <div class="bg-dark text-white">
      There are CSS classes supplied by Quasar to help you with spacing for
      DOM elements or components.
    </div>
  </div>
  <div class="bg-primary q-pa-sm q-mt-md">
    <div class="bg-dark text-white">
      There are CSS classes supplied by Quasar to help you with spacing for
      DOM elements or components.
    </div>
  </div>
  <div class="bg-primary q-pa-md q-mt-md">
    <div class="bg-dark text-white">
      There are CSS classes supplied by Quasar to help you with spacing for
      DOM elements or components.
    </div>
  </div>
  <div class="bg-primary q-pa-lg q-mt-md">
    <div class="bg-dark text-white">
      There are CSS classes supplied by Quasar to help you with spacing for
      DOM elements or components.
    </div>
  </div>
  <div class="bg-primary q-pa-xl q-mt-md">
    <div class="bg-dark text-white">
      There are CSS classes supplied by Quasar to help you with spacing for
      DOM elements or components.
    </div>
  </div>
</section>
```
![](https://velog.velcdn.com/images/ynjch97/post/db2d9baa-6052-4782-a6a8-4119152821c1/image.png)


## 8-3. none 과 auto
- 실습을 위해 버튼이 있는 Card UI 사용 (https://quasar.dev/vue-components/card)
- `q-btn` 버튼
  - `flat` 대신 `outline` 사용
  - padding prop 존재 > `padding = "sm"` 으로 사용 가능
  - `none` 을 이용하면 padding 값이 사라짐
- `q-card` 카드
  - width 를 설정하고, 중앙 정렬을 위해 `q-mx-auto` 값 적용
  - `auto` 는 margin 좌우를 위한 값임
``` html
    <section class="q-mb-xl">
      <div class="text-h4 nanumBrush">Components</div>
      <q-separator class="q-my-md" />
      <q-card class="my-card bg-secondary text-white q-mx-auto" style="width: 400px">
        <q-card-section>
          <div class="text-h6">Our Changing Planet</div>
          <div class="text-subtitle2">by John Doe</div>
        </q-card-section>

        <q-card-section>
          {{ lorem }}
        </q-card-section>

        <q-separator dark />

        <q-card-actions>
          <q-btn outline padding="md">Action 1</q-btn>
          <q-btn outline padding="none">Action 2</q-btn>
        </q-card-actions>
      </q-card>
    </section>
```
![](https://velog.velcdn.com/images/ynjch97/post/1f4f0d31-c07f-4810-b983-02152645c490/image.png)


## 8-4. 중앙 정렬
- 바깥쪽 박스에 `flex` 와 함께 쓰면 적용되는 효과
  - `items-center` 클래스 적용 > 수직으로 중앙 정렬됨
  - `justify-center` 클래스 적용 > 수평으로 중앙 정렬됨
  - `flex-center` 클래스 적용 > 중앙 정렬됨
``` html
<section class="q-mb-xl">
  <div class="text-h4 nanumBrush">중앙 정렬</div>
  <q-separator class="q-my-md" />
  <div class="bg-primary q-mt-md flex flex-center" style="width: 100%; height: 400px">
    <div class="bg-dark text-white" style="width: 100px; height: 100px">
      중앙 정렬
    </div>
  </div>
</section>
```

### 기타 Style Class
- `no-margin` : margin 값 없음
- `no-padding` : padding 값 없음

# 9. Breakpoints
- Style & Identity > Breakpoints (https://quasar.dev/style/breakpoints)
- 반응형 웹에서 화면 사이즈가 변하는 지점 (viewport)

## 9-1. Quasar 정의 화면 사이즈
- Extra Small	`xs` : 0px ~ 599.99px
- Small	`sm` : 600px ~ 1023.99px
- Medium	`md` : 1024px ~ 1439.99px
- Large	`lg` : 1440px ~ 1919.99px
- Extra Large	`xl` : 1920px ~ Infinity

## 9-2. Media Query
- Media Query 를 이용해 `max-width: 500px` 일 때 즉, 0~500px 일 경우 red 색상으로 적용
``` html
<div class="target"></div>

<style lang="scss" scoped>
.target {
  height: 200px;
  background-color: $dark;
}

@media (max-width: 500px) {
  .target {
    height: 200px;
    background-color: $red;
  }
}
</style>
```

## 9-2. Sass 변수
- Quasar 는 Breakpoints 를 Sass 변수로 정의함
- 이 변수를 이용해 `max-width: 599.99px` 로 정의될 수 있음
``` css
@media (max-width: $breakpoint-xs-max) {
  .target {
    height: 200px;
    background-color: $red;
  }
}
```

## 9-3. body 에 적용하기
- body 에 적용하기 위해 body class 활성화가 필요 (https://quasar.dev/options/screen-plugin#how-to-enable-body-classes)
- `C:\Users\YNJCH\learn-quasar\quasar.config.js` 에 아래와 같이 작성
``` js
framework: {
  config: {
    screen: {
      bodyClasses: true // <<< add this
    }
  }
}
```
- F12 개발자 도구에서 body 태그에 화면 사이즈 별로 class 값이 들어가는 것을 볼 수 있음 (`screen--md`)
![](https://velog.velcdn.com/images/ynjch97/post/01597023-281d-4972-b831-4b0dde425fd5/image.png)

## 9-4. body 사이즈에 맞춰 스타일 적용
- body 에 `screen--sm` 클래스가 있으면, `.target` 의 배경색은 yellow-3 컬러로 적용
``` html 
<div class="target"></div>

<style lang="scss" scoped>
.target {
  height: 200px;
  background-color: $dark;
}

@media (max-width: $breakpoint-xs-max) {
  .target {
    height: 200px;
    background-color: $red;
  }
}

.target {
  body.screen--sm & {
    background-color: $yellow-3;
  }
  body.screen--xs & {
    background-color: $teal-3;
  }
}
</style>
```
- 결과는 아래와 같음
  - 기본 상태는 `$dark` / `screen--sm` 일 때 `$yellow-3` / `screen--xs` 일 때 `$teal-3`
  - `body.screen--xs & { ~` 부분이 없다면 `media (max-width: $breakpoint-xs-max)` 로 인해 `$red` 가 적용됨

## 9-5. $q object
- Breakpoints 를 프로그래밍적으로 접근
- Options & Helpers > The $q object (https://quasar.dev/options/the-q-object)
  - $q.version, $q.platform, $q.screen, $q.lang, $q.iconSet, $q.cordova, $q.capacitor

## 9-6. $q.screen
- screen 에 대한 정보들을 담고 있음
- `<template>` 에서 접근 시에는 `<div>{{ $q.screen }}</div>` 로 작성하여 screen 정보를 조회할 수 있음
  - $q object 가 vue 인스턴스에 있기 때문
- Options API 사용하는 경우, `this.$q.screen` 로 작성
``` html
<script>
export default {
  mounted() {
    console.log('this.$q.screen > ', this.$q.screen);
  },
};
</script>
```
- Vue 3 이므로, setup 함수에서 접근하기로 함
  - Quasar 에서 지원하는 `useQuasar` 라는 Composable 함수를 활용
``` html
<script setup>
import { useQuasar } from 'quasar';
const $q = useQuasar();
console.log('setup -> q.screen > ', $q.screen);
</script>
```

## 9-7. Vue 파일 외부에서 접근
- Outside of a .vue file (https://quasar.dev/options/the-q-object#outside-of-a-vue-file)
- Util, Service 등에서 $q object 에 접근하고 싶을 때, `Quasar` 라는 객체를 가져와 접근할 수 있음
``` js
import { Quasar, Platform } from 'quasar'

console.log(Quasar.version)
console.log(Platform.is.ios)
```

## 9-8. $q.screen 객체 출력
- `$q.screen` 객체를 `v-for` 를 이용해 반복하며 출력
- `v-for="(value, key) in $q.screen"` : `$q.screen` 의 값을 value, key 에 담음
- `<span class="inline-block" style="width: 120px">`
  - `<span>` 태그는 inline element 라 width, height 가 적용되지 않음
  - Quasar 에서 제공하는 Helper Class 를 활용, inline block으로 display 속성 변경
- `{{ isFunction(value) ? '함수' : value }}` : 함수이면 '함수', 아니면 value 값을 출력하도록 `isFunction()` 함수 작성
``` html
<section class="q-mb-xl">
  <div class="text-h4 nanumBrush">$q.screen</div>
  <q-separator class="q-my-md" />
  <div class="text-subtitle1">
    <ul>
      <li v-for="(value, key) in $q.screen" :key="key">
        <span class="inline-block" style="width: 120px">{{ key }}</span>
        : <span>{{ isFunction(value) ? '함수' : value }}</span>
      </li>
    </ul>
  </div>
</section>

<script setup>
  const isFunction = value => typeof value === 'function';
</script>
```
![](https://velog.velcdn.com/images/ynjch97/post/6d80b1be-b84d-4afa-aada-d8927001b5a8/image.png)

- 출력된 정보를 이용해, 현재 화면이 sm 보다 크면 중앙 정렬된 `$q.screen.name` 를 출력, 아니면 보이지 않음
- `name: sm` : 현재 화면에 대한 Breakpoint 정보 = sm
- `gt: { "xs": true, "sm": false, "md": false, "lg": false }` : 현재 화면에 대한 Breakpoint 정보와 비교하여 큰지 검사
``` html
<section class="q-mb-xl">
  <div class="text-h4 nanumBrush">$q.screen 과 v-if</div>
  <q-separator class="q-my-md" />
  <div v-if="$q.screen.gt.sm" class="target flex flex-center">
    <span class="text-h2 text-weight-bold text-grey">
      {{ $q.screen.name }}
    </span>
  </div>
</section>
```
![](https://velog.velcdn.com/images/ynjch97/post/46c73dc7-6513-443b-a9eb-fd163a3ab886/image.png)


## 9-9. flex-addons
- `cssAddon: true` 설정을 하면, Breakpoints 를 여백과 함께 사용할 수 있음 (https://quasar.dev/style/spacing#flex-addons)
- `C:\Users\YNJCH\learn-quasar\quasar.config.js`
``` js
    framework: {
      cssAddon: true,
      config: {
        screen: {
          bodyClasses: true, // <<< add this
        },
      },
```
- 여백 지정 클래스 사이에 Breakpoints 설정 가능 : `.q-(p|m)(t|r|b|l|a|x|y)-<bp>-(none|auto|xs|sm|md|lg|xl)`
  - ex. 웹 화면에서는 여백을 넓게, 모바일 화면에서는 여백을 좁게 설정하고 싶을 때
  - `<q-page class="q-pa-xl">` 대신 `<q-page class="q-pa-md q-pa-md-xl">`
  - 상하좌우 padding 값이 md 이상의 Breakpoints 에서 xl 이고, 그 미만일 경우 md 
``` html
<template>
  <q-page class="q-pa-md q-pa-md-xl">
    <section class="q-mb-xl">
```

# 10. 아이콘

- 아이콘 관련 공식 문서 : https://github.com/quasarframework/quasar/tree/dev/extras#webfonts
- `quasar.config.js` > `extras` > `'material-icons'` 확인
- material-icons : https://fonts.google.com/icons