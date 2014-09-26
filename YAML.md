The `index.yaml` has to look like this:

	title: (title) *
	subtitle: (subtitle) *
	controls: true/false
	progress: true/false
	history: true/false
	center: true/false
	theme: (theme)
	transition: (transition)
	
	slides: *
 	-  (slides)

The elements marked with a * are required.

## slides ##

The `slides` key contains a list of slides. Each list item can be one of those:

 * `md: (Markdown file)`
 * `text: (plain text; no file!)`
 * `slides:` (But only nested once!)

