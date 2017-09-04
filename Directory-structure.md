<pre>
<b>n-sandbox</b>/
├── <b>app</b>/                         ← directory with PHP application
│   ├── <b>config</b>/                  ← třídy presenterů
│   │   ├── <b>extensions</b>/          ← třídy presenterů
│   │   |   ├── <b>nittro.neon</b>
│   │   |   └── ...
│   │   ├── <b>config.local.neon</b>    ← třídy presenterů
│   │   ├── <b>config.neon</b>          ← třídy presenterů
│   │   └── <b>menu.neon</b>            ← třídy presenterů
│   │
│   ├── <b>forms</b>/      ← třídy presenterů
│   │
│   ├── <b>model</b>/      ← třídy presenterů
│   │
│   ├── <b>modules</b>/
│   │   ├── <b>Base</b>/   ← třídy presenterů
│   │   └── <b>Front</b>/  ← třídy presenterů
│   │       └── <b>presenters</b>/                ← třídy presenterů
│   │          ├── <b>HomepagePresenter.php</b>   ← třída presenteru Homepage
│   │          └── <b>templates</b>/              ← adresář se šablonami
│   │               ├── <b>@layout.latte</b>      ← šablona společného layoutu
│   │               └── <b>Homepage</b>/          ← šablony presenteru Homepage
│   │                   └── <b>default.latte</b>  ← šablona akce default
│   │
│   ├── <b>router</b>/            ← třídy presenterů
│   │
│   └── <b>bootstrap.php</b>      ← třídy presenterů
|
├── <b>resources</b>/
│   ├── <b>graphic</b>/           ← třídy presenterů
│   │   └── <b>favicon.svg</b>
│   ├── <b>locales</b>/           ← třídy presenterů
│   │   ├── <b>cs</b>
│   │   ├── <b>en</b>
│   │   └── <b>sk</b>
│   ├── <b>scripts</b>/           ← třídy presenterů
│   │   ├── <b>bootstrap.js</b>   ← třídy presenterů
│   │   ├── <b>.eslintrc.yml</b>  ← třídy presenterů
│   │   └── ...
│   └── <b>styles</b>/            ← třídy presenterů
│       ├── <b>abstracts</b>/
│       ├── <b>base</b>/
│       ├── <b>components</b>/
│       ├── <b>layout</b>/
│       ├── <b>pages</b>/
│       ├── <b>themes</b>/
│       ├── <b>vendor</b>/
│       ├── <b>main.scss</b>      ← třídy presenterů
│       └── <b>.sass-lint.yml</b> ← třídy presenterů
|
├── <b>tests</b>/                 ← třídy presenterů
|
├── <b>log</b>/                   ← třídy presenterů
├── <b>temp</b>/                  ← třídy presenterů
|
├── <b>vendor</b>/                ← třídy presenterů
├── <b>node_modules</b>/          ← třídy presenterů
|
├── <b>www</b>/                   ← třídy presenterů
│   ├── <b>build</b>/             ← třídy presenterů
│   │   ├── <b>css</b>/           ← třídy presenterů
│   │   ├── <b>js</b>/            ← třídy presenterů
│   │   ├── ...
│   │   └── <b>manifest.json</b>  ← třídy presenterů
│   └── <b>index.php</b>
|
├── <b>php.ini</b>                ← třídy presenterů
├── <b>coding-standard.neon</b>   ← třídy presenterů
├── <b>composer.json</b>          ← třídy presenterů
├── <b>package.json</b>           ← třídy presenterů
└── <b>gulpfile.babel.js</b>      ← třídy presenterů
</pre>