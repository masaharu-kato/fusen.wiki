# List of Tags

## Values

### \<fus-v _variable_ /\>

Place a value of the _variable_.

```HTML
<div class="item-name"><fus-v item.name /></div>
```

### \<fus-if _variable_ \>

Place if _condition_ is evaluated as true.

```HTML
<fus-if item.stock>
  <button class="buy-item">Buy</button>
</fus-if>
```

### \<fus-if-not _variable_"\>

Place if _condition_ is evaluated as false.

```HTML
<fus-if-not item.stock>
  <div>Out of stock</div>
</fus-if-not>
```

### \<fus-else\>

Place if the evaluation on the above element is not true.

```HTML
<fus-if item.stock>
  <button class="buy-item">Buy</button>
</fus-if>
<fus-else>
  <div>Out of stock</div>
</fus-else>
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

### \<fus-for _var_name_="_iterable_"\>

Place repeatly using the element of _iterable_ as _var_name_.

```HTML
<ul>
  <fus-for item="items">
    <li><fus-v item.name /></li>
  </fus-for>
</ul>
```

```HTML
<table>
  <tr><th>name</th><th>price</th><th>stock</th></tr>
  <fus-for item="items">
    <tr>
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

### \<fus-while v="_condition_"\>

Place repeatly while _condition_ is evaluated as true.

### \<fus-switch _variable_ \>

Start a switch branch using _variable_

### <fus-case value="_value_"\>

Place the element if the value specified by fus-switch is _value_

```HTML
<fus-switch message.kind>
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

### \<fus-def name="_name_" arg:_arg_name_1_ arg:_arg_name_2_ ... \>

Define a new function _name_ with argument(s) _arg_name_

```HTML
<fus-def name="item-panel" arg:item>
  <div class="item-panel">
    <div class="item-name" fus-v="item.name"></div> ...
  </div>
</fus-def>
```

### \<fus-use name="_name_" arg:_arg_name_1_="_arg_val_1_" arg:_arg_name_2_="_arg_val_2_" ... \/>

Apply the function _name_ with argument(s) _arg_name_, _arg_val_

```HTML
<fus-use name="item-panel" arg:item="main-item" />
```

## Comments

### \<fus-comment\>

Comments.

```HTML
<fus-comment>Use the defined function `item-panel.`</fus-comment>
<fus-use name="item-panel" arg:item="main-item" />
```
