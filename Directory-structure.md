<pre>
<b>n-sandbox</b>/
├── <b>app</b>/                         ← directory with PHP application
│   ├── <b>config</b>/                  ← configuration files
│   │   ├── <b>extensions</b>/          ← extensions config files
│   │   |   ├── <b>nittro.neon</b>
│   │   |   └── ...
│   │   ├── <b>config.local.neon</b>
│   │   ├── <b>config.neon</b>          ← main config file
│   │   └── <b>menu.neon</b>            ← menu config
│   │
│   ├── <b>forms</b>/      ← form classes
│   ├── <b>model</b>/      ← model layer and its classes
│   │
│   ├── <b>modules</b>/
│   │   ├── <b>Base</b>/   ← třídy presenterů
│   │   └── <b>Front</b>/  ← třídy presenterů
│   │       └── <b>presenters</b>/                ← front module presenter classes
│   │          ├── <b>HomepagePresenter.php</b>   ← Front:Homepage presenter class
│   │          └── <b>templates</b>/              ← templates directory
│   │               ├── <b>@layout.latte</b>      ← template of shared layout
│   │               └── <b>Homepage</b>/          ← templates for Homepage presenter
│   │                   └── <b>default.latte</b>  ← template for default action
│   │
│   ├── <b>router</b>/            ← router classes
│   │
│   └── <b>bootstrap.php</b>      ← application boot file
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
├── <b>log</b>/                   ← contains logs, errors, ...
├── <b>temp</b>/                  ← for temporary files, cache, sessions, ...
|
├── <b>vendor</b>/                ← PHP libraries (composer)
├── <b>node_modules</b>/          ← JS libraries (npm)
|
├── <b>www</b>/                   ← public directory, document root of project
│   ├── <b>build</b>/             ← compiled assets
│   │   ├── <b>css</b>/           ← compiled styles
│   │   ├── <b>js</b>/            ← compiled scripts
│   │   ├── ...
│   │   └── <b>manifest.json</b>  ← assets versions for cache busting
│   └── <b>index.php</b>          ← triggers the application
|
├── <b>php.ini</b>                ← třídy presenterů
├── <b>coding-standard.neon</b>   ← třídy presenterů
├── <b>composer.json</b>          ← třídy presenterů
├── <b>package.json</b>           ← třídy presenterů
└── <b>gulpfile.babel.js</b>      ← třídy presenterů
</pre>