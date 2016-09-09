## Code structure
The theme is using the following structure:
```html
<!DOCTYPE html>
<html>
    <head>
        <!-- meta information, stylesheets, icons, title -->
    </head>
    <body>
        <canvas> <!-- a fixed canvas that plays the role of the animated background -->
        <main>
            <!-- remaining web-site: nav, sections, modals and footer -->
        </main>
        <!-- scripts go after the main container and just before the closing body tag -->
    </body>
</html>
```

## DOCTYPE and html tag
`<!DOCTYPE html>` is a way to declare your file as HTML5 and [`<html>`](https://developer.mozilla.org/en/docs/Web/HTML/Element/html) is the root of your document.

## head
The head tag includes a lot of important tags, like:
- [The HTML <meta> element](https://developer.mozilla.org/en/docs/Web/HTML/Element/meta) represents any metadata information that cannot be represented by one of the other HTML meta-related elements
- [The stylesheets](https://developer.mozilla.org/en-US/docs/Web/HTML/Element/link#Including_a_stylesheet) of Pace and Materialize libraries, as well as Linea icons stylesheet and the main stylesheet
- Special tags to add [favicons](https://github.com/pimmey/moderat-docs/wiki/09-Favicons) to the site
- The [`<title>`](https://developer.mozilla.org/en-US/docs/Web/HTML/Element/title) tag

## body
Body includes all of your site elements, like navigation, sections, modals and footer.

## Navigation
This template's navigation bar has the following structure:
```html
<div class="navbar-fixed">
    <nav>
        <div class="nav-wrapper">
            <div class="container">
                <div class="row">
                    <div class="col s12 l6">
                        <!-- Brand or logo-->
                        <a href="#!" class="brand">Moderat</a>

                        <!-- Menu button visible on tablet and mobile-->
                        <span class="right show-on-medium-and-down hide-on-large-only">
                            <a id="sidenav-toggle" href="#" data-activates="slide-out" class="sidenav-toggle">Menu</a>
                        </span>
                    </div>
                    <div class="col s12 l6">
                        <!-- Desktop menu version-->
                        <ul class="hidden hide-on-med-and-down table-of-contents">
                            <li>
                                <a href="#services">Services</a>
                            </li>
                            ...
                        </ul>

                        <!-- Tablet and mobile menu-->
                        <ul id="slide-out" class="side-nav">
                            <li>
                                <a href="#services">Services</a>
                            </li>
                            ...
                        </ul>
                    </div>
                </div>
            </div>
        </div>
    </nav>
</div>
```

## Sections
All sections should have an `id` corresponding to the `href` in the nav in order for the [Scrollspy](http://materializecss.com/scrollspy.html) to work. You also need the `.scrollspy` class.

## Services
It's really simple to add service icons and description, just follow this structure:
```html
<div class="service-items">
    <div class="row">
        <div class="col s12 l6 margin-on-medium-and-down">
            <i class="icon-basic-cloud"></i>
            <span class="flow-text">Cloud solutions</span>
        </div>
        ...
    </div>
</div>
```

We've created a useful [mapping for the Linea icons](http://linea.pimmey.com).

## Price box
```html
<div class="price-box">
    <h4>Beginner</h4>
    <h5>
        <sup>$</sup>19
    </h5>
    <div class="divider"></div>
    <ul class="flow-text">
        <li>
            5 users
            <span data-position="right" data-delay="50" data-tooltip="The number of allowed users" class="info tooltipped">?</span>
        </li>
        ...
    </ul>
    <a class="btn-large btn-flat waves-effect waves-dark white black-text">Buy</a>
</div>
```

## FAQ [accordion](http://materializecss.com/collapsible.html#accordion)
```html
<ul data-collapsible="accordion" class="collapsible flow-text">
    <li>
        <div class="collapsible-header active">— Is the starter pack really free?</div>
        <div class="collapsible-body">
            <p>A cattle she’d creepeth. That light make. Void two they’re, can’t us don’t creepeth. Fruitful there herb from signs she’d created whales them. Lights which face. Divided they’re first. Dry wherein own itself green it.</p>
        </div>
    </li>
    ...
</ul>
```

## About
The team member entry structure looks like this:
```html
<div class="col s12 m6 l3 margin-on-medium-and-down">
    <img src="./assets/images/team/annie.jpg" alt="Annie" class="responsive-img triangle-clip">
    <div class="name flow-text">Annie Redhat</div>
    <div class="title">CEO</div>
</div>
```

You can use any of the available classes to create shapes of your images:
- triangle-clip
- x-clip
- rhombus-clip
- rabbet-clip
- pentagon-clip
- parallelogram-clip
- heptagon-clip
- bevel-clip

## Philosophy tabs
To create tabs, use the following structure:
```html
<div class="col s12">
    <ul class="tabs">
        <li class="tab col s4 m3 l2">
            <a href="#philosophy-1">
                <h5>Discover</h5>
                <span class="philosophy-number">1</span> <!-- this is needed for smaller screens, when the title is too wide -->
            </a>
        </li>
        ...
    </ul>
</div>
<div class="tab-contents">
    <div id="philosophy-1" class="col s12">
        <h5>Discover</h5>
        <p class="flow-text">Two for make behold form creature image She’d, waters forth, itself Blessed morning so sea midst, in tree make i bring sixth moved darkness bearing. Meat itself light created spirit under sea man.</p>
    </div>
    ...
</div>
```