Proxies are the intermediate stage between a design and the actual rendered GUI.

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

Syntax: `p > q` or `p < q`

Returns for `p > q`: (is `p` ancestor of `q`?)
  * `true`  - `p` is ancestor (`q` is descendent)
  * `false` - see notes below

Returns for `p < q`: (is `p` descendent of `q`?)
  * `true`  - `p` is descendent (`q` is ancestor)
  * `false` - see notes below

> There are several reasons why the return value might be false:  
>  
> 1. `p` is not the ancestor/descendent (as applicable)
> 2. `p` and `q` are not in same FUI
> 3. `p` and `q` don't have direct hierarchical relationship  
>  
> In the third scenario, imagine two panels `p` and `q` with the same parent `x`; `p` and `q` are related only as siblings, not hierarchically.

### Sibling relationship

Determine the sibling relationship of proxies `p` and `q`.

Syntax: `p >= q` or `p <= q`