<pre>
<b>n-sandbox</b>/
├── <b>app</b>/                         ← directory with PHP application
│   ├── <b>config</b>/                  ← configuration files
│   │   ├── <b>extensions</b>/          ← extensions config files
│   │   |   ├── <b>nittro.neon</b>
│   │   |   └── ...
│   │   ├── <b>config.local.neon</b>    ← config for local environment
│   │   ├── <b>config.neon</b>          ← main config file
│   │   └── <b>menu.neon</b>            ← menu config file
│   │
│   ├── <b>forms</b>/      ← form classes
│   ├── <b>model</b>/      ← model layer and its classes
│   │
│   ├── <b>modules</b>/    ← application modules
│   │   ├── <b>Base</b>/   ← common files
│   │   └── <b>Front</b>/  ← Front module
│   │       └── <b>presenters</b>/                ← Front module presenter classes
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
│   ├── <b>graphic</b>/           ← graphic files
│   │   └── <b>favicon.svg</b>
│   ├── <b>translations</b>/      ← translation resources
│   │   ├── <b>cs</b>
│   │   ├── <b>en</b>
│   │   └── <b>sk</b>
│   ├── <b>scripts</b>/           ← scripts
│   │   ├── <b>bootstrap.js</b>   ← main script (entrypoint)
│   │   ├── <b>.eslintrc.yml</b>  ← scripts coding standards
│   │   └── ...
│   └── <b>styles</b>/            ← styles using 7-1 directory pattern
│       ├── <b>abstracts</b>/
│       ├── <b>base</b>/
│       ├── <b>components</b>/
│       ├── <b>layout</b>/
│       ├── <b>pages</b>/
│       ├── <b>themes</b>/
│       ├── <b>vendor</b>/
│       ├── <b>main.scss</b>      ← main stylesheet (entrypoint)
│       └── <b>.sass-lint.yml</b> ← styles coding standards
|
├── <b>tests</b>/                 ← directory with tests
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
├── <b>php.ini</b>                ← php config for dev server and tests
├── <b>coding-standard.neon</b>   ← php coding standards
├── <b>composer.json</b>          ← php dependencies
├── <b>package.json</b>           ← npm dependencies
└── <b>gulpfile.babel.js</b>      ← gulp tasks
</pre>

## FAQ

*No questions.*

If you have a question, suggestion or problem to create [issue](https://github.com/webrouse/n-sandbox/issues).