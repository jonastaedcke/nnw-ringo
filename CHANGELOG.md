# Changelog

## [1.30.0](https://github.com/jonastaedcke/nnw-ringo/compare/v1.29.1...v1.30.0) (2027-01-01)

### Added

* show a link's URL in a tooltip beside it on the Mac

### Fixed

* leave hidden headings out of the table of contents
* keep an image in a box's heading from opening when a tap on it folds the box
* open an image in the viewer when a link wraps its whole figure
* open Feed Info on iOS when the feed icon is tapped
* show floated images without a tinted frame
* show the link below an article without its https://
* show the title above Reactor's articles instead of "Article"
* remove the gap above an article whose repeated title is hidden

### Changed

* drop support for NetNewsWire before 7.4
* leave Less out of the languages for code blocks

## [1.29.1](https://github.com/jonastaedcke/nnw-ringo/compare/v1.29.0...v1.29.1) (2026-12-25)

### Fixed

* fade the article behind an open dialog instead of blurring it
* open every footnote with its number and an arrow back up, cover the page behind it in its background color and keep its popover off its marker and from scrolling the page sideways
* fold WordPress accordions like details boxes
* keep symbol images in the line of their text
* open an image in the viewer when its link leads to the same file
* set code in code blocks at the code size, not smaller still

## [1.29.0](https://github.com/jonastaedcke/nnw-ringo/compare/v1.28.0...v1.29.0) (2026-12-19)

### Added

* show embedded X posts in dark mode when the system is dark

### Fixed

* end a short article's page at the window's lower edge on iOS and iPadOS
* hide sign-up forms left without their fields
* keep a table's caption still while the table scrolls
* keep short table cells to one line and scroll the table instead
* keep embedded social media posts in the text column

## [1.28.0](https://github.com/jonastaedcke/nnw-ringo/compare/v1.27.0...v1.28.0) (2026-12-11)

### Added

* blend the page into NetNewsWire's toolbars on iOS and iPadOS
* drop pretty text wrapping, so the running text fills the column's full width, and keep a paragraph's last word off a line of its own

### Fixed

* match the page's colors to NetNewsWire's on every device, which makes dark mode look noticeably different
* point a table of contents' links to the article, not the feed's home page
* redraw the table of contents button: its three lines sit centered on the R beside it, equally thick and further apart
* show a teaser for another article as a card like a bookmark's

## [1.27.0](https://github.com/jonastaedcke/nnw-ringo/compare/v1.26.1...v1.27.0) (2026-12-04)

### Added

* darken the page in dark mode so it glows less on OLED displays
* head an audio enclosure's player with the episode title
* hide the "appeared first on" line WordPress feeds end articles with
* set an opening note in brackets in bold
* set the images of a Jetpack image comparison side by side
* show a WordPress post embedded in another at its own height
* show loose caption text after an image as its caption

### Fixed

* put a quote's closing citation on a line of its own

### Changed

* drop three grays only increased contrast used

## [1.26.1](https://github.com/jonastaedcke/nnw-ringo/compare/v1.26.0...v1.26.1) (2026-11-27)

### Fixed

* keep videos in old responsive boxes in place
* let Chinese, Japanese and Korean text fill its lines

## [1.26.0](https://github.com/jonastaedcke/nnw-ringo/compare/v1.25.1...v1.26.0) (2026-11-26)

> [!NOTE]
> Long articles with lots of line breaks, such as MacRumors' deal roundups, now open about nine times faster. Ringo used to spend 6,300,000 microseconds tidying up those line breaks before you could read a single word, enough time to brew a coffee and ask yourself which NetNewsWire theme is the best. (Ringo, obviously. It just took a while to prove it.) It now needs 700,000 microseconds, which is still a lot of microseconds, but under a second.

### Added

* show a note with a link to the file in place of media that do not load

### Fixed

* hide blank divs and zero-width paragraphs between paragraphs
* hide Substack's restack and expand buttons under images
* open long articles with many line breaks in under a second instead of six
* show the toggle card's chevron when the feed leaves its button empty

### Documentation

* add a security policy and a security.txt for the website

## [1.25.1](https://github.com/jonastaedcke/nnw-ringo/compare/v1.25.0...v1.25.1) (2026-11-23)

### Fixed

* show the whole video in fullscreen
* indent a note beside the text like a quote

## [1.25.0](https://github.com/jonastaedcke/nnw-ringo/compare/v1.24.0...v1.25.0) (2026-11-21)

### Added

* give untitled articles a heading that links to their page
* show the theme and its website in Dutch

### Fixed

* center the theme settings and table of contents buttons on the dateline
* keep embedded posts within the box they are in

## [1.24.0](https://github.com/jonastaedcke/nnw-ringo/compare/v1.23.1...v1.24.0) (2026-11-19)

### Added

* let the update button open NetNewsWire directly on the Mac

### Fixed

* name each author once when a feed joins them with "and" itself
* open footnotes whose markers link to their source
* set a feed's aside note like a caption
* treat the timeline's thumbnail like any other image in the article

## [1.23.1](https://github.com/jonastaedcke/nnw-ringo/compare/v1.23.0...v1.23.1) (2026-11-17)

### Fixed

* give links enough contrast in dark mode
* show the language menu on code blocks with markup of their own

## [1.23.0](https://github.com/jonastaedcke/nnw-ringo/compare/v1.22.0...v1.23.0) (2026-11-14)

### Added

* blur the article behind the theme settings and center their title
* draw a code block's copy button and language menu on glass
* open an article's images larger on the Mac, with their captions

### Fixed

* color code blocks whose URLs the feed turned into links
* keep WordPress gallery images off the window edges on a phone
* number an article's headings below its title without gaps
* open hand-written footnotes as popovers and set them apart below
* point a heading's anchor link to the article, not the feed's home page
* round a code block's copy button and language menu like its code
* show the text next to a Home Assistant image as its caption
* show where the focus is when the settings or the image viewer open
* show WordPress galleries in rows, in the order of their images

### Changed

* name what scripts and stylesheet both match in one place
* take the remaining shared names from markup.ts

## [1.22.0](https://github.com/jonastaedcke/nnw-ringo/compare/v1.21.2...v1.22.0) (2026-11-12)

### Added

* avoid a lone word on a paragraph's last line
* fade footnote popovers in and out

### Fixed

* highlight code blocks that put each line in a box of its own
* keep footnote return arrows from turning into emoji on iOS
* make footnote return links easier to tap
* show the copy button on articles without an https link

## [1.21.2](https://github.com/jonastaedcke/nnw-ringo/compare/v1.21.1...v1.21.2) (2026-11-11)

### Fixed

* keep the table of contents and theme settings buttons in the header ([#4](https://github.com/jonastaedcke/nnw-ringo/issues/4))
* move the focus to the heading opened from the table of contents

## [1.21.1](https://github.com/jonastaedcke/nnw-ringo/compare/v1.21.0...v1.21.1) (2026-11-10)

### Fixed

* keep the leaving theme settings button from scrolling the page sideways

## [1.21.0](https://github.com/jonastaedcke/nnw-ringo/compare/v1.20.0...v1.21.0) (2026-11-10)

### Added

* show only the headings with the three lines beside the theme logo, and jump to one with a click
* report a problem with the theme from its settings, with the article's site already filled in

### Fixed

* let more tables of contents jump to their headings
* remove a gap above the text of some articles

## [1.20.0](https://github.com/jonastaedcke/nnw-ringo/compare/v1.19.0...v1.20.0) (2026-11-09)

### Added

* show the feed's main image, video or audio above the article
* end the article with its notes, after the feed's media

### Fixed

* unify the grays and tune them slightly for more harmonious reading

## [1.19.0](https://github.com/jonastaedcke/nnw-ringo/compare/v1.18.0...v1.19.0) (2026-11-08)

### Added

* explain abbreviations in a tooltip on every device and underline them like the theme's other underlines

### Fixed

* color code blocks from Pygments and give them a language menu
* link a heading to itself through a thin "#" instead of its text, also when it is linked through an anchor name
* recognize footnotes and page links that use the article's own link
* scroll to targets within the article and mark headings whose link target the feed left out
* show admonitions from Sphinx and MkDocs sites like GitHub's alerts

## [1.18.0](https://github.com/jonastaedcke/nnw-ringo/compare/v1.17.0...v1.18.0) (2026-11-06)

### Added

* list a byline's authors as a sentence, fold more than three and link each name to their email address
* show footnote markers as bold numbers that join their open popover, and scroll smoothly from a note back to its marker
* show NetNewsWire's podcast players and media enclosures at the end of the article
* show the title's kicker at a smaller size

### Fixed

* drop links from images to their own file
* hide a byline that only repeats the feed's name
* open each footnote marker's own note instead of the first
* open footnotes written as plain text, such as "[1]", as popovers and list them numbered with return links
* show an embedded Mastodon post once and at its own height, also when it is shorter than a video

### Documentation

* move the website to [ringo-the.me](https://ringo-the.me/)

## [1.17.0](https://github.com/jonastaedcke/nnw-ringo/compare/v1.16.1...v1.17.0) (2026-11-04)

### Added

* give cards and folding boxes as much room above as beside their content
* set Ghost's call to action with an image and its button card as cards in the column, the button lighting up like a bookmark
* show NetNewsWire's podcast players and media enclosures in the article's style, at its top in a card like a bookmark's

### Fixed

* drop the extra space above an article that opens with an empty site widget
* keep images in table cells from shrinking to nothing on a phone and narrow the gaps between columns ([#3](https://github.com/jonastaedcke/nnw-ringo/issues/3))
* underline text the way links are underlined

## [1.16.1](https://github.com/jonastaedcke/nnw-ringo/compare/v1.16.0...v1.16.1) (2026-11-02)

### Fixed

* drop the empty line after an embedded post
* keep an image with its own inline margin centered in the column
* show an embedded Mastodon post at its full height

## [1.16.0](https://github.com/jonastaedcke/nnw-ringo/compare/v1.15.0...v1.16.0) (2026-11-01)

### Added

* show a GitHub bot's "[bot]" suffix in the byline as a label
* underline links that lead to other sites

### Fixed

* center embedded X, Bluesky and Mastodon posts and extend them like other media
* extend a video in the text like an image and round its corners
* find the footnotes of an article without a link of its own
* hide more icons whose drawing the sanitizer stripped
* indent a quote in a figure like any other quote
* keep images marked inline in the line at the size of the text
* keep paragraphs in a table cell from widening its padding
* leave out the line under a table's last row
* lighten the notes at the end in dark mode instead of darkening them
* show a bookmark card's thumbnail beside its text
* show more feeds' image captions as captions and their images at full size

## [1.15.0](https://github.com/jonastaedcke/nnw-ringo/compare/v1.14.0...v1.15.0) (2026-10-29)

### Added

* put a code block's language menu at the start of its header
* set a title's lead before its first colon, dash or bracketed label above it
* show the dateline as a relative date and switch to the full date on click

### Fixed

* color code blocks whose code sits in a span of its own
* keep images blended into the page after a tap
* leave out the empty title of a post without one
* let screen readers announce the relative and the full date
* recognize WordPress captions and galleries whose classes NetNewsWire moved
* set every heading at one line height

## [1.14.0](https://github.com/jonastaedcke/nnw-ringo/compare/v1.13.1...v1.14.0) (2026-10-28)

### Added

* send an article by email from the theme settings
* rework the theme settings behind the R in the article header
* dim the page behind an open footnote popover
* set the notes at the end of an article on a darker ground
* show a linked image's original in its place

### Fixed

* hide a line break that opens a paragraph inside an emphasis
* keep an open footnote popover from scrolling the page sideways

## [1.13.1](https://github.com/jonastaedcke/nnw-ringo/compare/v1.13.0...v1.13.1) (2026-10-27)

### Fixed

* keep a table in a figure in the column
* keep links from staying highlighted after a tap on touch screens
* keep quick taps on buttons from zooming the article on iOS
* shorten the lines on the iPad
* show the article on the iPad at the reader's Dynamic Type size
* square the corners of media that nearly reach the window edges

## [1.13.0](https://github.com/jonastaedcke/nnw-ringo/compare/v1.12.1...v1.13.0) (2026-10-26)

### Added

* show YouTube Shorts in portrait

### Fixed

* run CodePen's click-to-run embeds in the article

### Documentation

* move the website to nnw-ringo.jonastaedcke.de

## [1.12.1](https://github.com/jonastaedcke/nnw-ringo/compare/v1.12.0...v1.12.1) (2026-10-25)

### Documentation

* add an [overview page](https://jonastaedcke.github.io/nnw-ringo/) with a live preview on Mac and iPhone, the features, the latest version and answers to common questions
* link the overview page from the README and the theme settings
* save the README images as WebP

## [1.12.0](https://github.com/jonastaedcke/nnw-ringo/compare/v1.11.1...v1.12.0) (2026-10-24)

### Added

* give the code header the code's color, set off by a line
* blend image and video backgrounds close to the page's into the page, except while pointed at
* hide line breaks next to blocks that are already spaced

### Fixed

* wrap loose text between two line breaks in paragraphs

## [1.11.1](https://github.com/jonastaedcke/nnw-ringo/compare/v1.11.0...v1.11.1) (2026-10-23)

### Fixed

* color code blocks that a feed split into unstyled spans
* limit code snippet embeds to 80% of the window height

## [1.11.0](https://github.com/jonastaedcke/nnw-ringo/compare/v1.10.0...v1.11.0) (2026-10-23)

### Added

* highlight the syntax of code blocks
* link the license and the latest release notes in the theme settings

### Fixed

* keep the popover below a footnote in the first paragraph

## [1.10.0](https://github.com/jonastaedcke/nnw-ringo/compare/v1.9.0...v1.10.0) (2026-10-23)

### Added

* fold toggle cards like a details box
* link the release notes in the theme settings
* set alerts and callout cards off like quotes

### Fixed

* keep images in footnotes and list items in the column
* keep the line breaks before and after blocks
* space wrapped tables like the blocks around them

## [1.9.0](https://github.com/jonastaedcke/nnw-ringo/compare/v1.8.0...v1.9.0) (2026-10-23)

### Added

* give links and buttons a hover and focus state
* hide a horizontal rule right before a heading
* size CodePen embeds from their src and center images in `<center>`

### Fixed

* color the settings close button like the R on the photo
* drop the underline and bold of link text wrapped in `<u>` or `<strong>`
* find a footnote's note by its return link when the feed drops ids
* recognize footnote links whose scheme differs from the page's base

## [1.8.0](https://github.com/jonastaedcke/nnw-ringo/compare/v1.7.0...v1.8.0) (2026-10-22)

### Added

* animate the theme settings in and out

### Fixed

* dim buttons only slightly, so filled ones keep their contrast
* let Tab reach the theme settings' buttons and return focus on close

## [1.7.0](https://github.com/jonastaedcke/nnw-ringo/compare/v1.6.0...v1.7.0) (2026-10-22)

### Added

* add theme settings with an update check
* open footnotes of common providers as popovers
* scale the text up on the iPad

### Fixed

* give footnote markers one size and seat and keep footnote popovers clear of the window edges
* hide line breaks before and after blocks
* hide the external link when the article has none
* hide WordPress's teasers for other articles
* inset Ghost galleries from the window edges
* keep details boxes in the column
* keep nested, borderless and code tables plain
* keep the proportions of images sized by inline style or automatic sizes
* keep WordPress emoji images in the line
* never synthesize bold or italic
* show video embeds from unknown hosts at 16:9 and keep the height of other embeds

## [1.6.0](https://github.com/jonastaedcke/nnw-ringo/compare/v1.5.0...v1.6.0) (2026-10-21)

### Added

* show the dateline in the browser language

### Fixed

* stop articles with wide images from scrolling sideways

## [1.5.0](https://github.com/jonastaedcke/nnw-ringo/compare/v1.4.2...v1.5.0) (2026-10-21)

### Added

* add a copy button to code blocks

### Fixed

* restyle footnote popovers and markers

## [1.4.2](https://github.com/jonastaedcke/nnw-ringo/compare/v1.4.1...v1.4.2) (2026-10-20)

### Fixed

* crop the feed icon to a square and color only the header links
* draw horizontal rules in the code surface color
* extend a details box like a figure and keep its media in it
* hide line breaks between list items
* quote the feed name in the icon's alt text and space the icon from the dateline
* show the code surface color behind media until it loads

## [1.4.1](https://github.com/jonastaedcke/nnw-ringo/compare/v1.4.0...v1.4.1) (2026-10-20)

### Fixed

* give embedded iframes a 16:9 height ([#2](https://github.com/jonastaedcke/nnw-ringo/issues/2))
* hide a heading that repeats the article title at the start of the body
* hide padding paragraphs that hold only empty inline elements
* keep linked bylines in the accent color ([#1](https://github.com/jonastaedcke/nnw-ringo/issues/1))
* remove the outer margins of blocks inside captions
* round the corners of floated media
* start the first block of nested article bodies flush with the header
* use the feed title as the icon's alt text ([#1](https://github.com/jonastaedcke/nnw-ringo/issues/1))

### Documentation

* license the theme under Apache-2.0
* show Ringo on Mac and iPhone in light and dark mode in the README

## [1.4.0](https://github.com/jonastaedcke/nnw-ringo/compare/v1.3.0...v1.4.0) (2026-10-19)

### Added

* hide empty padding paragraphs
* round extended media corners while the window leaves room

### Fixed

* lay out queer.de image boxes and drop duplicate enclosure thumbnails

### Documentation

* explain why Article JavaScript helps

## [1.3.0](https://github.com/jonastaedcke/nnw-ringo/compare/v1.2.0...v1.3.0) (2026-10-19)

### Added

* add increased contrast palette for light and dark mode

### Fixed

* float media with sanitized WordPress alignment classes

### Documentation

* add light and dark README previews
* update highlights and note AI-assisted development

## [1.2.0](https://github.com/jonastaedcke/nnw-ringo/compare/v1.1.1...v1.2.0) (2026-10-18)

### Added

* lay out Ghost and WordPress galleries, bookmark cards and portrait videos

### Fixed

* let text wrap around floated images
* round embeds without a border and keep enclosures in the column

## [1.1.1](https://github.com/jonastaedcke/nnw-ringo/compare/v1.1.0...v1.1.1) (2026-10-17)

### Fixed

* extend WordPress caption boxes like figures

## [1.1.0](https://github.com/jonastaedcke/nnw-ringo/compare/v1.0.0...v1.1.0) (2026-10-16)

### Added

* generate design tokens with Style Dictionary
* scale type and spacing from base tokens
* show the feed icon in the article header

### Fixed

* meet WCAG AA text contrast in light and dark mode

### Documentation

* list the theme's highlights in the README

## 1.0.0 (2026-10-15)
