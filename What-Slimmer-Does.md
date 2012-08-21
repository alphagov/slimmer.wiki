Slimmer is a piece of Rack Middleware that is inserted near the top of the middleware stack.

It takes the response from the Rails app, and a template from static, and combines these into a single response.  It does this be taking various bits from the Rails response and inserting them into the template.  It has a number of processor classes that are each called in turn, and are responsible for a single piece of the transformation.  The set of processors depends on the response.  Error responses (4xx and 5xx) have one set.  Admin layout templates (triggered by requesting the admin template), have a different set, and then everything else has the default set.

## Default Set

### TitleInserter

Takes the `<title>` content from the Rails response and copies it into the template.

### TagMover

Copies `<script>`, `<link>`, and `<meta>` tags from the Rails response into the template's `<head>`.

For `<script>` and `<link>` tags it only copies tags with a `src` and `href` attribute respectively, and only if a tag with a matching attribute doesn't already exist in the template.

For `<meta>` tags, it only copies tags with a `name`, and `content` attribute, and only if a tag with matching attributes (and a matching `http-eqiv` attribute) doesn't already exist.

### ConditionalCommentMover

Takes any conditional comments from the Rails response, and appends them to the template's `<head>`

### BodyInserter

Takes the entirety of the element `#wrapper` (by default), and replaces the corresponding `#wrapper` element in the template with it.  Both the source and destination selector can be configured.

### BodyClassCopier

Takes any classes applied to the `<body>` element in the Rails response, and adds them to the `<body>` element in the template.  This will add to any classes already existing in the template.

### HeaderContextInserter

Takes an element in the Rails response with a selector of `.header-context` (by default), and replaces the corresponding element in the template with it.  Does nothing unless the selector exists in both.

The `.header-context` element typically wraps the 'breadcrumb' trail on the site.

### SectionInserter

Used to add a content specific link to the 'breadcrumb' trail

Looks at the `x-section-name` and `x-section-link` meta tags in the template (will have been copied here by `TagMover` above), and if both are present, it will construct and append a link to the `ol` within a `nav[role=navigation]` in the template.

_Note:_ This is currently a little brittle.  The Related Items box also contains a `nav[role=navigation]`, that contains a `ul`.  If this was ever changed to an `ol`, bad things could happen.

### GoogleAnalyticsConfigurator

Looks for one or more of a set of custom headers in the Rails response, and appends lines to the Google analytics config JS content to add corresponding custom vars.

### SearchPathSetter

If there is an `X-Slimmer-Search-Path` header in the Rails response, it finds the search form (`form#search`) in the template, and replaces the action attribute with the value of the header.

### RelatedItemsInserter

Populates the contents of the related items box.

If a related items placeholder (`body.mainstream div#related-items`) is present in the Rails response, a related items block is build using a template from static, and data from panopticon and then inserted replacing the placeholder in the template.

To generate the block, the slug is determined by taking the first part of the requested URL.  This is used to look up the artefact in panopticon.  This then gets a raw erb template from static, and renders it using the data from panopticon.

## Error set

This just applies the TitleInserter processor

## Admin set

This applies the following set:

* TitleInserter
* TagMover
* AdminTitleInserter
* FooterRemover
* BodyInserter
* BodyClassCopier

These are documented above except for:

### AdminTitleInserter

Looks for a `#site-title` in the Rails template, and replaces the content of the template's `.gds-header h2` with it's content.

### FooterRemover

Removes the `#footer` element from the Rails response.