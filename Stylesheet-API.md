
```
Style.theme = 'fui-theme'

-- note: semi-colons are optional if props are on separate lines

Style [[

  @macro name($param,...) {
    prop: $param;
  }

  type.style { -- eg. label.heading

    -- note: see later for how to inherit parent style

    @import name(...) -- import a macro

    padding: top right bottom left | top right | all
    min-height: min
    min-width: min
    max-height: max
    max-width: max
    width: size
    height: size
    font: color name
-- possibly only frame/flow? not sure...
    display: block | inline -- resize_row_to_width
-- grid only
    grid-spacing: spacing horiz vert

-- button only? label?
    align: left | center | right? -- default??
    scalable: true | *false*
    visible: *true* | false

-- graphical sets (button? panel? etc?)
    &default: {
      font: ...
      no-sprite: true | *false* -- type = 'none'
      composite: { -- composition sprites
        file: path
        mode: extra-high-no-scale | ??
        offset: x y
        corner: x y
        opacity: 0..1
        scale: num -- need to check; possibly 0..1
      }
      monolith: {
        file: path
        mode: *extra-high-no-scale* | ??
        border: top right bottom left | top right | all
        width: size
        height: size
        offset: x y
        stretch: *true* | false -- stretch_monolith_image_to_size
        scale: num -- possibly 0..1
        opacity: 0..1 -- need to check
      }
    }
    &hover: { ... }
    &press: { ... }
    &disabled: { ... } -- how are elements disabled?
  }

-- click sounds
  sound: file volume

-- borders?
  border: size color -- line_width & line_color

-- uh?
  pie-progress-color: color -- ??

-- dropdowns only
  triangle: {
    file: ...
    priority: ...
    width: ...
    height: ...
    pos: x y
  }
  listbox: {
    font: ...
  }

-- listboxes
  sound: ...
  font, width, height, etc...
  &default: {
    background: color
  }
  &hover: { ... }
  &select: { ... }
  item-style: { -- note: can inherit from parent
    &default: { ... background color etc }
    &hover: { ... }
    &select: { ... }
  }
  -- looks like item style defaults can come from listbox
  -- but be overridden at item level?

-- flow styles
  spacing: horiz vert
  max-on-row: num -- 0 means auto?
  -- not entirely sure what these next two are...
  resize-to-width: false | true -- def: true?
  resize-to-height: false | true -- def: true
  spacing: horiz vert
  padding: ...
  min-width, etc....

-- table styles
  spacing: horiz vert
  cell-padding: size
  hovered-row-color
  selected-row-color
  &column: { -- seems composite by default?
    either composition or monolith (seems always composition)
  }
  &odd: {
    graphic - composition or monolith
  }
  -- col sorting:
  &ascending: { ... } -- graphic for ascending indicator
  &descending: { ... } -- graphic for descending indicator


-- text field & box
  graphicset: { ... } -- usual graphic stuff
  selection-bg-color: ..
  font, padding, width, etc...

-- frame style (seems pointless - can create with other ctrls)
  title-padding: ....
  padding, font, etc
  graphicset: ...
  flow-style: horiz vert

-- progress bar
  font, etc...
  progress-type: smooth | diode
  -- smooth typ
  smooth-size: size
  smooth-color: color
  other-smooth-colors: {
    {less-than: num, color: ...}
    ...
    {}
  }
  smooth-bar: { ...graphic }
  smooth-bg: { ...graphic }
  -- diode type
  diode-count: num -- num segments
  diode-full: { ...graphic }
  diode-empty: { ...graphic }

-- activity bar style
  -- will revisit later

-- checkbox and radiobutton
  -- no point, just use basic controls

-- scrollbar style
  background-color: ...

-- tab style
  -- no point, just use basic controls

-- graph style
  -- will revisit later

-- slider style
  -- not available to mods yet

}