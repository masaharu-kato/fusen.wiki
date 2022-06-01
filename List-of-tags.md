# List of Tags

## Values

### `<fus-out v="𝘷𝘢𝘳𝘪𝘢𝘣𝘭𝘦" />`

Place a value of the _variable_.

```HTML
<div class="item-name"><fus-out v="item.name" /></div>
```

### `<fus-if 𝘷𝘢𝘳𝘪𝘢𝘣𝘭𝘦>`

Place if _condition_.

```HTML
<fus-if v="item.stock">
  <button class="buy-item">Buy</button>
</fus-if>
```

- NOT attribute: `not` (can be used with attributes below)
- Required attributes (one of them):
  - `v="𝘷𝘢𝘳𝘪𝘢𝘣𝘭𝘦"`
  - `is-null="𝘷𝘢𝘳𝘪𝘢𝘣𝘭𝘦"`
  - `has="𝘷𝘢𝘳𝘪𝘢𝘣𝘭𝘦"`
- Comparison attributes with `v="𝘷𝘢𝘳𝘪𝘢𝘣𝘭𝘦"` (AND if multiple specified):
  - `eq="𝘷𝘢𝘭𝘶𝘦"`
  - `less-than="𝘷𝘢𝘭𝘶𝘦"`
  - `more-than="𝘷𝘢𝘭𝘶𝘦"`
  - `less-than-eq="𝘷𝘢𝘭𝘶𝘦"`
  - `more-than-eq="𝘷𝘢𝘭𝘶𝘦"`
- Comparison between variables with `v="𝘷𝘢𝘳𝘪𝘢𝘣𝘭𝘦"`:
  - `eq-v="𝘷𝘢𝘳𝘪𝘢𝘣𝘭𝘦"`
  - `less-than-v="𝘷𝘢𝘳𝘪𝘢𝘣𝘭𝘦"`
  - `more-than-v="𝘷𝘢𝘳𝘪𝘢𝘣𝘭𝘦"`
  - `less-than-eq-v="𝘷𝘢𝘳𝘪𝘢𝘣𝘭𝘦"`
  - `more-than-eq-v="𝘷𝘢𝘳𝘪𝘢𝘣𝘭𝘦"`

```HTML
<fus-if not v="item.stock"><div>Out of stock</div></fus-if>
<fus-if v="item.stock" less-than="5"><div>Low stocks.</div></fus-if>
<fus-if v="item.stock" more-than-eq="5" less-than="10"><div>Low stocks soon.</div></fus-if>
```

### \<fus-else\>

Place if the evaluation on the above element is not true.

```HTML
<fus-if v="item.stock">
  <button class="buy-item">Buy</button>
</fus-if>
<fus-else>
  <div>Out of stock</div>
</fus-else>
```

### \<fus-else-if v="_variable_"\>

Else if.

```HTML
<fus-if not v="item.stock"><div>Out of stock</div></fus-if>
<fus-else-if v="item.stock" less-than="5"><div>Low stocks.</div></fus-else-if>
```

### \<fus-with _var_name_1_="_variable_1_" _var_name_2_="_variable_2_" ... \>

Import the variable _variable_ as _var_name_ for the element

```HTML
<fus-with item="main_data.main_item">
  <dl class="item-info">
    <dt>Item name</dt><dd fus-v="item.name"></dd> ...
  </dl>
</fus-with>
```

```HTML
<fus-with user="sale_log.user" item="sale_log.item">
  <dl class="item-info">
    <dt>User</dt><dd><fus-v user.name /></dd> ...
    <dt>Item name</dt><dd><fus-v item.name /></dd> ...
  </dl>
</fus-with>
```

## Flows

### `<fus-for 𝘷𝘢𝘳𝘯𝘢𝘮𝘦="𝘪𝘵𝘦𝘳𝘢𝘣𝘭𝘦">`

Place repeatly using the element of _iterable_ as _var_name_.

```HTML
<ul>
  <fus-for item="items">
    <li><fus-v item.name /></li>
  </fus-for>
</ul>
```

- Optional attributes:
  - `offset="𝘪𝘯𝘥𝘦𝘹"` : Set a offset (start) index
  - `until="𝘪𝘯𝘥𝘦𝘹"` : Set a end (last) index
  - `limit="𝘴𝘪𝘻𝘦"` : Set a limit of loop
  - `count:𝘷𝘢𝘳𝘯𝘢𝘮𝘦="𝘴𝘵𝘢𝘳𝘵"` : Use a counter 𝘷𝘢𝘳𝘯𝘢𝘮𝘦 from value 𝘴𝘵𝘢𝘳𝘵

```HTML
<table>
  <tr><th>name</th><th>price</th><th>stock</th></tr>
  <fus-for item="items" count:i="1">
    <tr>
      <td class="index">#<fus-out v="i" /></td>
      <td class="item-name" fus-v="item.name"></td>
      <td class="price" fus-v="item.price"></td>
      <td class="stock" fus-v="item.stock"></td>
    </tr>
  </fus-for>
</table>
```

### \<fus-for-else\>

Place if there are no elements on the above element.

```HTML
<table>
  <tr> ... </tr>
  <fus-for item="items">
    <tr> ... </tr>
  </fus-for>
  <fus-for-else>
    <tr><td colspan="100%">No items found.</td></tr>
  </fus-for-else>
</table>
```

### `<fus-while until="𝘤𝘰𝘯𝘥𝘪𝘵𝘪𝘰𝘯">`

Place repeatly while 𝘤𝘰𝘯𝘥𝘪𝘵𝘪𝘰𝘯 is evaluated as true.

### \<fus-switch v="_variable_" \>

Start a switch branch using _variable_

### <fus-case value="_value_"\>

Place the element if the value specified by fus-switch is _value_

```HTML
<fus-switch v="message.kind">
  <fus-case value="notify"><div class="message">Notify</div>...</fus-case>
  <fus-case value="warning"><div class="message">Warning</div>...</fus-case>
  <fus-case value="error"><div class="message">Error</div>...</fus-case>
</fus-switch>
```

### \<fus-case-default\>

Place the element if the value specified by fus-switch is not matched

```HTML
<fus-switch message.kind>
  <fus-case value="notify"><div class="message">Notify</div>...</fus-case>
  <fus-case value="warning"><div class="message">Warning</div>...</fus-case>
  <fus-case value="error"><div class="message">Error</div>...</fus-case>
  <fus-case-default><div class="message">Other</div>...</fus-case-default>
</fus-switch>
```

### \<fus-except\>

Place the element if the above element raises any exception

```HTML
<dl class="item-info" fus-with:item="main_data.main_item">
  <dt>Item name</dt><dd fus-v="item.name"></dd> ...
</dl>
<fus-except>
  <div lass="error-message">Failed to load item.</div>
</fus-except>
```

### \<fus-no-except\>

Place if the above element process have been finished without any exceptions

```HTML
<dl class="item-info" fus-with:item="main_data.main_item">
  <dt>Item name</dt><dd fus-v="item.name"></dd> ...
</dl>
<fus-except><div class="error-message">Failed to load item.</div></fus-except>
<fus-no-except><div class="success-message">Success to load item!</div></fus-no-except>
```

### \<fus-finally\>

Place if the above element process have been finished

```HTML
<dl class="item-info" fus-with:item="main_data.main_item">
  <dt>Item name</dt><dd fus-v="item.name"></dd> ...
</dl>
<fus-except><div class="error-message">Failed to load item.</div></fus-except>
<fus-no-except><div class="success-message">Success to load item!</div></fus-no-except>
<fus-finally><div class="success-message">Item load process finished.</div></fus-finally>
```

### \<fus-try\>

Define the block for fus-except, fus-no-except, fus-finally
(which can be placed in any order)

```HTML
<fus-try>
  <fus-no-except><div class="success-message">Success to load item!</div></fus-no-except>
  <dl class="item-info" fus-with:item="main_data.main_item">
    <dt>Item name</dt><dd fus-v="item.name"></dd> ...
  </dl>
  <fus-except><div class="error-message">Failed to load item.</div></fus-except>
</fus-try>
```

## Functions

### Define a function

Define a new function _name_ with argument(s) _arg_name_

```HTML
<fus-def name="𝘯𝘢𝘮𝘦" arg:_arg_name_1_ arg:_arg_name_2_ ... >
  ...
</fus-def>
```

Example:

```HTML
<fus-def name="item-panel" arg:item>
  <div class="item-panel">
    <div class="item-name" fus-v="item.name"></div>
  </div>
</fus-def>
```

### Use a function

Apply the function _name_ with argument(s) _arg_name_, _arg_val_

```HTML
<fus-use name="𝘯𝘢𝘮𝘦" arg:_arg_name_1_="𝘢𝘳𝘨_𝘷𝘢𝘭_1" arg:_arg_name_2_="𝘢𝘳𝘨_𝘷𝘢𝘭_2" ... />
```

Example:

```HTML
<fus-use name="item-panel" arg:item="main-item" />
```

## Comments

Comment on non-fus tag:

```HTML
<div fus--="...𝘤𝘰𝘮𝘮𝘦𝘯𝘵𝘴..."> ... </div>
```

Comment on fus tag:

```HTML
<fus-def ... --="...𝘤𝘰𝘮𝘮𝘦𝘯𝘵𝘴..."> ... </fus-def>
```

Block comment:

```HTML
<fus-->...𝘤𝘰𝘮𝘮𝘦𝘯𝘵𝘴...</fus-->
```

Example:

```HTML
<fus-->Use the defined function `item-panel.`</fus-->
<fus-use name="item-panel" arg:item="main-item" --="pass main item object" />
```
