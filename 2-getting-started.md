# Getting started 

I would like embrace Webpack in the new project.

AngularClass provides a very simple [NG6-starter](https://github.com/AngularClass/NG6-starter) project with Webpack support.

## Create project

Clone a copy directly into your local disk.

```
git clone https://github.com/AngularClass/NG6-starter <your project name>
```

Let's have a look at the proejct structure.

![NG6 Starter](https://github.com/hantsy/angular-es6-sample/wiki/ng6-starter.png)	

**client** is the source of this project.

Under **client** folder, **index.html** is the entry file of this application. **common** folder is the common place to store *services*, *components*, *driectives* etc which can be used for the whole application scope.

And **components** is the place for very page oriented components.

By default, it also provides a simple Gulp task(`gulp component`) to generate components by command line.

Enter the root folder. Generate some page components for use.

```
gulp component posts
gulp component signin
gulp component signup
```

It will generate three folders(posts, signin, signup) in the *components* folder under *client/app*.

Every folder component specific folder includes serveral files. As an example, let's see *posts*.

There are some five files generated.

* *posts.js* is the entry js file of **posts** component.
* *posts.component.js* is the component definition file.
* *posts.controller.js* is the controller class for **posts** component.
* *posts.styl* is the component specific style file, it uses Stylus.
* *posts.html* is the template file of **posts** component.
* *posts.spec.js* is the testing spec file for **posts** component.


## Reorganize the source codes

ES6 module can determine *index.js* and load them without specifying index in the path. eg. 

```
import CommonModule from './common/';  
```

It will search the *index.js* file in *common* folder and load it. 

After all entry files are changed to *index.js*, the project file structure should look like.

```
common
-index.js
--+components
---index.js
-----+navbar
------index.js
+components
-index.js
--+posts
---index.js
```

Every *index.js* defines an Angular modlule.

For example, the index.js in *common/components/navbar* defines an Angular Module named **navbar**(to avoid naming conflict, I changed module name to **app.common.components.navbar**).

```javascript
import angular from 'angular';
import uiRouter from 'angular-ui-router';
import navbarComponent from './navbar.component';

let navbarModule = angular.module('app.common.components.navbar', [
  uiRouter
])

.component('navbar', navbarComponent)

.name;

export default navbarModule;
```

And in the *common/components/index.js* file, import all components module, and define a new Angular Module.

```javascript
import angular from 'angular';
import Navbar from './navbar/';
//...

let commonComponentsModule = angular.module('app.common.components', [
  Navbar,
	...
])

.name;

export default commonComponentsModule;
```

And in the *common/index.js* file, it imports component module we defined in  *common/components/index.js* file.

```javascript
import angular from 'angular';
import commonComponentsModule from './components/';
//...

let commonModule = angular.module('app.common', [
  commonComponentsModule,
//...
])
.name;

export default commonModule;
```javascript

Thus the Angular module definition becomes clear, and looks like a tree structure.

```
App
|--Common
  |--Components
```

By the way, I also like clean the app.js. Split the `app.constant()`, `app.run()`, `app.config()` into standalone files.

Finally the *app.js* looks like.

```javascript
import 'jquery';
import 'tether';
import 'bootstrap';
import 'bootstrap/dist/css/bootstrap.min.css';
import 'font-awesome/css/font-awesome.min.css';
import angular from 'angular';
import toastr from 'angular-toastr';
import 'angular-toastr/dist/angular-toastr.css';
import 'angular-messages';
import 'angular-animate';
import 'angular-touch';
import uiRouter from 'angular-ui-router';
import Common from './common/';
import Components from './components/';
import AppComponent from './app.component';
import AppRun from './app.run';
import AppConstants from './app.constants';
import AppConfig from './app.config';


const requires = [
  'ngTouch',
  'ngMessages',
  'ngAnimate',
  toastr,
  uiRouter,
  Common,
  Components
];

angular.module('app', requires)
  .component('app', AppComponent)
  .constant('AppConstants', AppConstants)
  .config(AppConfig)
  .run(AppRun);
```

Add extra Angular npm packages into this project.

```
npm install --save angular-messages angular-touch angular-toastr angular-animate
```

Add Bootstrap and FontAwesome into project.

```
npm install --save font-awesome bootstrap@4.0.0-alpha4 jquery tether
```

We use the latest Bootstrap 4.0 here. 

If you encounter Bootstrap errors like "Bootstrap requires JQuery" etc. when run this project, even you have import them in the app.js file.

Try to add the following configuration into **webpack.config.file**.

```
plugins:[

    new ProvidePlugin({
      jQuery: 'jquery',
      $: 'jquery',
      jquery: 'jquery',
      "Tether": 'tether',
      "window.Tether": 'tether'
    }),
	...
	
```

Another problem you could encounter is the css font file loading errors.

Install `css-loader`, `file-loader` and `url-loader`.

```
npm install --save-dev css-loader file-loader url-loader
``` 

Add these loaders in **webpack.config.file**.

```
module: {
    loaders: [
		...
		{ test: /\.css$/, loader: 'style!css' },
		{ test: /\.(png|woff|woff2|eot|ttf|svg)(\?v=[0-9]\.[0-9]\.[0-9])?$/, loader: 'url-loader?limit=100000' }
```	  




http://stackoverflow.com/questions/22537311/angular-ui-router-login-authentication 

http://stackoverflow.com/questions/26796945/ui-router-state-go-inside-onstatechangestart-is-cauzing-an-infinite-loop?noredirect=1&lq=1