```pre
n-sandbox/
├── app/                         ← třídy presenterů
│   ├── config/                  ← třídy presenterů
│   │   ├── extensions/          ← třídy presenterů
│   │   |   ├── nittro.neon
│   │   |   └── ...
│   │   ├── config.local.neon    ← třídy presenterů
│   │   ├── config.neon          ← třídy presenterů
│   │   └── menu.neon            ← třídy presenterů
│   │
│   ├── forms/         ← třídy presenterů
│   │
│   ├── model/         ← třídy presenterů
│   │
│   ├── modules/
│   │   ├── Base/      ← třídy presenterů
│   │   └── Front/     ← třídy presenterů
│   │   │   ├── presenters/                ← třídy presenterů
│   │   │   │   ├── HomepagePresenter.php  ← třída presenteru Homepage
│   │   │   │   └── templates/             ← adresář se šablonami
│   │   │   │       ├── @layout.latte      ← šablona společného layoutu
│   │   │   │       └── Homepage/          ← šablony presenteru Homepage
│   │   │   │           └── default.latte  ← šablona akce default
│   │
│   ├── router/           ← třídy presenterů
│   │
│   └── bootstrap.php     ← třídy presenterů
|
├── resources/
│   ├── graphic/          ← třídy presenterů
│   │   └── favicon.svg
│   ├── locales/          ← třídy presenterů
│   │   ├── cs
│   │   ├── en
│   │   └── sk
│   ├── scripts/          ← třídy presenterů
│   │   ├── bootstrap.js  ← třídy presenterů
│   │   └── ...
│   └── styles/           ← třídy presenterů
│       ├── abstracts/
│       ├── base/
│       ├── components/
│       ├── layout/
│       ├── pages/
│       ├── themes/
│       ├── vendor/
│       ├── main.scss     ← třídy presenterů
│       └── README.md
|
├── tests/                ← třídy presenterů
|
├── log/                  ← třídy presenterů
├── temp/                 ← třídy presenterů
|
├── vendor/               ← třídy presenterů
├── node_modules/         ← třídy presenterů
|
├── www/                  ← třídy presenterů
│   ├── build/            ← třídy presenterů
│   │   ├── css/          ← třídy presenterů
│   │   ├── js/           ← třídy presenterů
│   │   ├── ...
│   │   └── manifest.json ← třídy presenterů
│   └── index.php
├── php.ini               ← třídy presenterů
├── coding-standard.neon  ← třídy presenterů
├── composer.json         ← třídy presenterů
├── package.json          ← třídy presenterů
└── gulpfile.babel.js     ← třídy presenterů
```