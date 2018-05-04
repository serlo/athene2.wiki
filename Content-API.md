You can use an `<iframe>` to include Serlo content in your own application. We provide a couple of query strings that allow customization of the output for your needs:
* `hideTopbar` hides the top navigation bar, e.g. https://de.serlo.org/27801?hideTopbar
* `hideLeftSidebar` hides the left sidebar (containing the subject navigation), e.g. https://de.serlo.org/27801?hideLeftSidebar
* `hideRightSidebar` hides the right sidebar (containing related content), e.g. https://de.serlo.org/27801?hideRightSidebar
* `hideBreadcrumbs` hides the breadcrumb navigation, e.g. https://de.serlo.org/27801?hideBreadcrumbs
* `hideDiscussions` hides the discussions, e.g. https://de.serlo.org/27801?hideDiscussions
* `hideBanner` hides the banners below the content that introduce persons working on Serlo, e.g. https://de.serlo.org/27801?hideBanner
* `hideHorizon` hides the links to meta pages / other subjects that are shown below the content, e.g. https://de.serlo.org/27801?hideHorizon
* `hideFooter` hides the footer, e.g. https://de.serlo.org/27801?hideFooter
* `fullWidth` removes horizontal padding for the content section and its maximum width, e.g. https://de.serlo.org/27801?fullWidth
* `contentOnly` is a shorthand for our recommended options. It hides all distracting elements except the breadcrumbs navigation, e.g. https://de.serlo.org/27801?contentOnly

`contentOnly` is the recommended way to include content, e.g.
```.html
<iframe src="https://de.serlo.org/27801?contentOnly"></iframe>
```
If this doesn't fit your use case, you can combine any of the above options, e.g.
```.html
<!-- Hide only topbar and footer -->
<iframe src="https://de.serlo.org/27801?hideTopbar&amp;hideFooter"></iframe>
```
If that still doesn't fit your use case or you run into any issues, feel free to [create an issue](https://github.com/serlo-org/athene2/issues/new).

[[content-api-sections.png]]