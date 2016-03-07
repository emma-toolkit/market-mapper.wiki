### MUST DO ASAP
- [x] refine note dragging (incorrect offset - note jumps to center on your mouse)
- [x] clear note selection when clicking on map background (sometimes it works, sometimes not)
- [x] constrain node horizontal dragging
- [ ] fix disruption on top of label (its currently 70% between node centers - it should be 70% b/w ends of arrow) [note: this is a bit complicated, can be done eventually. adjusted to 65% for now -jascha]
- [x] show "legend" on map - show disruption symbol key, show colors in use with labels
- [x] edit legend settings - edit color labels
- [ ] blurry png export
- [x] bug - try to connect handle to a note
- [ ] bug - disruption on edge placement when there are multiple connecting edges [note: can't reproduce -jascha]

### Wishlist
- [ ] insert "help" content (more tooltips)
- [ ] insert more links to emma website
- [ ] edit map meta-data (creator name, email, contact, etc)
- [ ] style options for "note" elements (font size, color, bold, ?)
- [ ] clicking quantities on edge label should select edge
- [ ] when connecting a new edge to a node, make anchor point center of node, highlight entire node
- [ ] let user toggle legend visibility in settings
- [ ] toggle title visibility / text style (font size?)
- [ ] tuck end of arrow under nodes
- [ ] update example json file
- [ ] let user load example json as a template?
- [ ] fix up "inherit" functionality (show inherited/override toggle and disable inputs)
- [ ] improve handle style, maybe only show while node is "active"?
- [ ] edit legend settings - line style labels
- [ ] edit legend settings - toggle disruption key on/off
- [ ] edit legend settings - toggle legend show/hide (would need another way to show legend
- [ ] make quantities + examples inside nodes italic, smaller, gray
- [ ] clean up taxonomy and re-enable type/subtype inputs
- [ ] better UI for arrow width, +/- buttons? radio?
- [ ] improve state management UI
- [ ] line colors, more line styles
- [ ] edit legend settings - line colors
- [ ] self connection style is a little weird, should show the arrow before you let go?
- [ ] clean up code

### Stretch goals
- [ ] test coverage?
- [ ] optimize performance
- [ ] drag disruption and label up and down the arrows
- [ ] drag disruption around the nodes
- [ ] let user adjust position of section borders (dashed lines)
- [ ] curved connections (add 1 handle point in center for a bezier curve)
- [ ] convert main section headings into "notes"? (or maybe just use same style edit panel?)
- [ ] undo
- [ ] reenable autolayout