Proxies are the intermediate stage between a design and the actual rendered GUI.

## Operators

### Equality

Are proxies `p` and `q` identical?

Syntax: `p == q`

Returns:
  * `true` - same
  * `false` - different

> Note: If you want to check `value` equality, you'd do `p.value == q.value`

### FUI relationship

Are proxies `p` and `q` in the same FUI?

Syntax: `p ^ q`

Returns:
  * `true` - same FUI
  * `false` -- different FUI

### Hierarchy relationship

What is the hierarchical relationship of proxies `p` and `q`?

Syntax: `p > q` (is `p` ancestor?) or `p < q` (is `q` ancestor?)

Returns:
  * `true` - `p` is ancestor/descendant (as applicable)
  * `false` - `q` is ancestor/descendant (as applicable)
  * `nil` - either:
    * siblings, `p.parent == q.parent`
    * extended family (eg. cousins)
    * different FUIs, `p.fui ~= q.fui`
    * deleted from FUI, eg. `p.fui == nil`
    * same control, `p == q`

Examples of when `nil` will be returned:

```lua
-- siblings    -- cousins    -- different FUI    -- invalid
f              f             f1    f2            f
  p              a             p     q             p     q
  q                p
                 b
                   q
```

### Sibling relationship

What is the sibling relationship of proxies `p` and `q`?

Syntax: `p >= q` (`p` before `q`?) or `p <= q` (`p` after `q`?)

> Think of `=` as meaning "siblings" rather than "equals"

Returns:
  * `true` - `p` is before/after `q` (as applicable)
  * `false` - `q` is before/after `p` (as applicable)
  * `nil` - not siblings, or similar scenarios to those mentioned in the section above.