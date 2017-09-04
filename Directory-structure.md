```pre
n-sandbox/
├── app/
│   ├── config/
│   │   ├── extensions/
│   │   |   ├── nittro.neon
│   │   |   └── ...
│   │   ├── config.local.neon
│   │   ├── config.neon
│   │   └── menu.neon
│   │
│   ├── forms/
│   │
│   ├── model/
│   │
│   ├── modules/
│   │   ├── Base/
│   │   └── Front/
│   │   │   ├── presenters/       ← třídy presenterů
│   │   │   │   ├── HomepagePresenter.php  ← třída presenteru Homepage
│   │   │   │   └── templates/    ← adresář se šablonami
│   │   │   │       ├── @layout.latte ← šablona společného layoutu
│   │   │   │       └── Homepage/     ← šablony presenteru Homepage
│   │   │   │           └── default.latte  ← šablona akce default
│   │
│   ├── router/
│   │
│   └── bootstrap.php
|
├── resources/
│   ├── graphic/
│   │   └── favicon.svg
│   ├── locales/
│   │   ├── cs
│   │   ├── en
│   │   └── sk
│   ├── scripts/
│   │   ├── bootstrap.js
│   │   └── ...
│   └── styles/
│       ├── abstracts/
│       ├── base/
│       ├── components/
│       ├── layout/
│       ├── pages/
│       ├── themes/
│       ├── vendor/
│       ├── main.scss
│       └── README.md
|
├── tests/
|
├── log/
├── temp/
|
├── vendor/
├── node_modules/
|
├── www/
│   ├── build/
│   │   ├── css/
│   │   ├── js/
│   │   ├── ...
│   │   └── manifest.json
│   └── index.php
├── coding-standard.neon
├── composer.json
├── gulpfile.babel.js
├── package.json
└── php.ini
```