Proxies are the intermediate stage between a design and the actual rendered GUI.

### Equality

Is proxy `p` the same as proxy `q`?

Syntax: `p == q`

Returns:
  * `true` - `p` same as `q`
  * `false` - `p` not same as `q`

> Note: If you want to check `value` equality, you'd do `p.value == q.value`

### FUI relationship

Determine the FUI relationship of proxies `p` and `q`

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
  * `nil` - `p` is not in the same FUI as `q`

Returns for `p < q`: (is `p` descendent of `q`?)
  * `true`  - `p` is a descendant of `q`
  * `false` - `p` is an ancestor of `q`
  * `nil` - `p` is not in the same FUI as `q`

### Sibling relationship

Determine the sibling relationship of proxies `p` and `q`.

Syntax: `p >= q` or `p <= q`