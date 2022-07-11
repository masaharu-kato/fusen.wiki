# List of Tags

## Values

### `<fus-out v="𝘷𝘢𝘳𝘪𝘢𝘣𝘭𝘦" />`

Place a value of the _variable_.

```HTML
<div class="item-name"><fus-out v="item.name" /></div>
```

### `<fus-if v="𝘷𝘢𝘳𝘪𝘢𝘣𝘭𝘦">`

Place this element if a value of 𝘷𝘢𝘳𝘪𝘢𝘣𝘭𝘦 is evaluated as true.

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

Place this element if the evaluation on the above element is not true.

```HTML
<fus-if v="item.stock">
  <button class="buy-item">Buy</button>
</fus-if>
<fus-else>
  <div>Out of stock</div>
</fus-else>
```

### \<fus-else-if v="𝘷𝘢𝘳𝘪𝘢𝘣𝘭𝘦"\>

Place this element if the evaluation on the above element is not true
and a value of 𝘷𝘢𝘳𝘪𝘢𝘣𝘭𝘦 is evaluated as true.

```HTML
<fus-if not v="item.stock"><div>Out of stock</div></fus-if>
<fus-else-if v="item.stock" less-than="5"><div>Low stocks.</div></fus-else-if>
```

### \<fus-with v="𝘷𝘢𝘳𝘪𝘢𝘣𝘭𝘦" \>

Import the variable 𝘷𝘢𝘳𝘪𝘢𝘣𝘭𝘦 as `.` inside this element.

```HTML
<fus-with v="main_data.main_item" as="item">
  <dl class="item-info">
    <dt>Item name</dt>
    <dd fus-v=".name"></dd> <!-- main_data.main_item.name -->
    ... 
  </dl>
</fus-with>
```

### \<fus-with v="𝘷𝘢𝘳𝘪𝘢𝘣𝘭𝘦" as="𝘯𝘢𝘮𝘦" \>

Import the variable 𝘷𝘢𝘳𝘪𝘢𝘣𝘭𝘦 as 𝘯𝘢𝘮𝘦 inside this element

```HTML
<fus-with v="main_data.main_item" as="item">
  <dl class="item-info">
    <dt>Item name</dt><dd fus-v="item.name"></dd> ...
  </dl>
</fus-with>
```

## Flows

### `<fus-for v="𝘪𝘵𝘦𝘳𝘢𝘣𝘭𝘦">`

Clone this element repeatly using the values in the variable 𝘪𝘵𝘦𝘳𝘢𝘣𝘭𝘦.

```HTML
<ul>
  <fus-for v="items">
    <li>{{.name}}</li>
  </fus-for>
</ul>
```

- Optional attributes:
  - `as="𝘯𝘢𝘮𝘦"` : Set a variable name for values in the 𝘪𝘵𝘦𝘳𝘢𝘣𝘭𝘦
  - `offset="𝘪𝘯𝘥𝘦𝘹"` : Set a offset (start) index
  - `until="𝘪𝘯𝘥𝘦𝘹"` : Set a end (last) index
  - `limit="𝘴𝘪𝘻𝘦"` : Set a limit of loop
  - `count-as="𝘯𝘢𝘮𝘦"` : Use a counter as 𝘷𝘢𝘳𝘯𝘢𝘮𝘦
  - `count-start="𝘴𝘵𝘢𝘳𝘵"` : Set a start value of counter

```HTML
<table>
  <tr><th>name</th><th>price</th><th>stock</th></tr>
  <fus-for v="items" as="item" count-as="i" count-start="1">
    <tr>
      <td class="index">#{{i}}</td>
      <td class="item-name">{{item.name}}</td>
      <td class="price">{{item.price}}</td>
      <td class="stock">{{item.stock}}</td>
    </tr>
  </fus-for>
</table>
```

### \<fus-for-else\>

Place if there are no elements on the above element.

```HTML
<table>
  <tr> ... </tr>
  <fus-for v="items" as="item">
    <tr> ... </tr>
  </fus-for>
  <fus-for-else>
    <tr><td colspan="100%">No items found.</td></tr>
  </fus-for-else>
</table>
```

### `<fus-while until="𝘤𝘰𝘯𝘥𝘪𝘵𝘪𝘰𝘯">`

Place repeatly while 𝘤𝘰𝘯𝘥𝘪𝘵𝘪𝘰𝘯 is evaluated as true.

### \<fus-switch v="𝘷𝘢𝘳𝘪𝘢𝘣𝘭𝘦" \>

Start a switch branch using 𝘷𝘢𝘳𝘪𝘢𝘣𝘭𝘦

### <fus-case value="𝘷𝘢𝘭𝘶𝘦"\>

Place the element if the value specified by fus-switch is 𝘷𝘢𝘭𝘶𝘦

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
<fus-switch v="message.kind">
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
<dl class="item-info">
  <dt>Item name</dt><dd fus-v="item.name"></dd> ...
</dl>
<fus-except><div class="error-message">Failed to load item.</div></fus-except>
<fus-no-except><div class="success-message">Success to load item!</div></fus-no-except>
```

### \<fus-finally\>

Place if the above element process have been finished

```HTML
<dl class="item-info">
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

Define a new function 𝘯𝘢𝘮𝘦 with argument(s) 𝘢𝘳𝘨_𝘯𝘢𝘮𝘦

```HTML
<fus-def name="𝘯𝘢𝘮𝘦" arg:𝘢𝘳𝘨_𝘯𝘢𝘮𝘦_1 arg:𝘢𝘳𝘨_𝘯𝘢𝘮𝘦_2 ... >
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

Apply the function _name_ with argument(s) 𝘢𝘳𝘨_𝘯𝘢𝘮𝘦, and its value(s) 𝘢𝘳𝘨_𝘷𝘢𝘭

```HTML
<fus-use name="𝘯𝘢𝘮𝘦" arg:𝘢𝘳𝘨_𝘯𝘢𝘮𝘦_1="𝘢𝘳𝘨_𝘷𝘢𝘭_1" arg:𝘢𝘳𝘨_𝘯𝘢𝘮𝘦_2="𝘢𝘳𝘨_𝘷𝘢𝘭_2" ... />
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
