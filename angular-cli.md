# angular-cli 프로젝트 구성요소
```
├── README.md
├── e2e
│   ├── app.e2e-spec.ts
│   ├── app.po.ts
│   └── tsconfig.e2e.json
├── karma.conf.js
├── package.json
├── protractor.conf.js
├── src
│   ├── app
│   │   ├── app.component.css
│   │   ├── app.component.html
│   │   ├── app.component.spec.ts
│   │   ├── app.component.ts
│   │   └── app.module.ts
│   ├── assets
│   ├── environments
│   │   ├── environment.prod.ts
│   │   └── environment.ts
│   ├── favicon.ico
│   ├── index.html
│   ├── main.ts
│   ├── polyfills.ts
│   ├── styles.css
│   ├── test.ts
│   ├── tsconfig.app.json
│   ├── tsconfig.spec.json
│   └── typings.d.ts
├── tsconfig.json
└── tslint.json
```

## webpack

***
* webpack은 모듈 번들로러서, 큰 파일을 서로간의 종속성을 갖는 여러 작은 모듈로 쪼갤 수 있게 하고, 해싱을 이용해 장기적인 캐싱을 통한 성능향상을 도우며, CSS 전처리기나 compile-to-js파일들의 컴파일에도 사용할 수 있고, 핫 리로딩을 지원하는 등 정적 에셋 관리 전반적인 프로세스에 큰 도움이 된다.

1. Hot Reloading
 서버가 돌아가는 중에 코드에 변경 사항이 생길 때마다 그 변경사항을 즉각 반영하는 기능

2. Long Term Caching
 서버는 클라이언트가 스타일시트, 스크립트, 이미지등 정정 에셋을 캐싱하게 할 수 있다. 이 때 성능 향상을 위해 오랜 기간 동안 캐싱을 하기 위해서는 현재 캐싱 된 파일이 최신 버전인지를 검증할 수단이 필요한데, 파일 뒤에 파일 내용에의해 결정되는 해시를 붙이는 것이 방법이 될 수 있다. Webpack은 파일 내용에 종속적인 해시값을 파일 이름 뒤에 덧붙임으로서 이런 장기 캐싱을 도울 수 있다.

## Lint

* Lint는 의심스럽거나, 에러를 발생하기 쉬운 코드에 flag를 달아 놓는 것을 말한다. 원래는 C프로그램에만 해당했었지만 이제는 일반화가 되었다. 요즘 대세는 air-bnb

## e2e

*Angular의 테스트는 두 종류로 나눌 수 있는데 단위 테스트와 e2e(End to End)테스트이다. e2e테스트는 단위테스트와 달리 어플리케이션의 전반적인 영역에서 테스트가 이루어지기 때문에 End to End라고 불려진다. 

## karma && Jasmine

* 카르마 저장소를 보면 자바스크립트 테스트 러너라고 나와 있다. 카르마는 유닛 테스트용 프레임워크가 아니라 작성한 테스트를 실행해 주는 역할을 한다고 보면된다. 그래서 기존에 익숙한 QUnit, Mocha, Jasmine을 그대로 사용할 수 있고 실행만 카르마를 이용해서 하면된다.


***

코드를 통해서 설명
모듈, 파이프, 디렉티브, 라우터, 컴포넌트



