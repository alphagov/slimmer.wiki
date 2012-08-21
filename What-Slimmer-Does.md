Slimmer is a piece of Rack Middleware that is inserted near the top of the middleware stack.

It takes the response from the Rails app, and a template from static, and combines these into a single response.  It does this be taking various bits from the Rails response and inserting them into the template.  It has a number of processor classes that are each called in turn, and are responsible for a single piece of the transformation.  The set of processors depends on the response.  Error responses (4xx and 5xx) have one set.  Admin layout templates (triggered by requesting the admin template), have a different set, and then everything else has the default set.

## Default Set

### TitleInserter

Takes the `<title>` content from the Rails response and copies it into the template.

### TagMover

Copies `<script>`, `<link>`, and `<meta>` tags from the Rails response into the template's `<head>`.

For `<script>` and `<link> tags it only copies tags with a `src` and `href` attribute respectively, and only if a tag with a matching attribute doesn't already exist in the template.

For `<meta>` tags, it only copies tags with a `name`, and `content` attribute, and only if a tag with matchin attributes (and a matching `http-eqiv` attribute) doesn't already exist.

### ConditionalCommentMover
### BodyInserter
### BodyClassCopier
### HeaderContextInserter
### SectionInserter
### GoogleAnalyticsConfigurator
### SearchPathSetter
### RelatedItemsInserter