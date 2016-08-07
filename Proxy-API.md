Proxies are the intermediate stage between a design and the actual rendered GUI.

### Equality

Is proxy `p` the same as proxy `q`?

Syntax: `p == q`

Returns:
  * `true` - they are the same
  * `false` - they are not the same

### FUI relationship

Is proxy `p` in the same FUI (eg. window or dialog) as proxy `q`?

Syntax: `p ^ q`

Returns:
  * `true` - they are in same FUI
  * `false` -- they are not in same FUI

### Hierarchy relationship

Determine the hierarchical relationship of proxies `p` and `q`.

Syntax: `p > q` or `p < q`

Returns for `p > q`: (is `p` ancestor of `q`?)
  * `true`  - `p` is an ancestor of `q`
  * `false` - `p` is a descendent of `q`

Returns for `p < q`: (is `p` descendent of `q`)
  * `true`  - `p` is a descendant of `q`
  * `false` - `p` is an ancestor of `q`

### Sibling relationship

Determine the sibling relationship of proxies `p` and `q`.

Syntax: `p >= q` or `p <= q`