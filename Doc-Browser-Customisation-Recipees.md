## How do I change the colours of the docs?

Go to `docs/styles.scss` and add variable declarations with appropriate values. You can check [this page](http://getbootstrap.com/customize/) for all the possible variables. The variable declarations should go above the `@import "praxis.scss";` line. For example:

~~~scss
$navbar-default-bg: #076cca;
$navbar-default-gradient-start: #076cca;
$navbar-default-gradient-end: #065bac;
$navbar-default-color: #fff;
$navbar-default-link-color: #fff;
$navbar-default-link-hover-color: darken($navbar-default-link-color, 10%);
$navbar-height: 45px;

@import "praxis.scss";
~~~

## How do I customise the top navigation?

Create a file named `docs/views/navbar.html` with content of [this file](https://github.com/rightscale/praxis/blob/master/lib/api_browser/app/views/navbar.html). You can now modify this file to suit your needs.

## How do I customise the home page?

Create a file named `docs/views/home.html` with content of [this file](https://github.com/rightscale/praxis/blob/master/lib/api_browser/app/views/home.html). You can now modify this file to suit your needs.

## How do I add Google Analytics tracking to my app?

Since the docs are a singe page app, you will need to add the [Angulartics](http://luisfarzati.github.io/angulartics/) module. Download a distribution of that library and put a built file into your `docs` folder. Than in `docs/app.js` you will need to make it read:

```javascript
angular.module('DocBrowser', ['PraxisDocBrowser', 'angulartics', 'angulartics.google.analytics']);
```

Then you will need to create a file named `docs/views/layout.html` with content of [this file](https://github.com/rightscale/praxis/blob/master/lib/api_browser/app/views/layout.html). Add the GA snippet at the bottom of this file.

Check the [Angulartics readme](http://luisfarzati.github.io/angulartics/) for more information.

## How do I add new pages?

Make your `app.js` look like this:

```javascript

angular.module('DocBrowser', ['PraxisDocBrowser'])
.config(function($stateProvider) {
  $stateProvider
    .state('root.mypage', {
      url: '/my-page',
      templateUrl: 'views/my_page.html'
    })
});
```

This will render the template you put into `views/my_page.html` at `/#/my-page` inside the layout. If you wish not to use the layout, simply omit the `root.` part in the `state` declaration. See [ui-router](http://angular-ui.github.io/ui-router/site/) for more information.