# List of Attributes

## Values

### fus-v="_variable_"

Set a inner value of the _variable_ in the element.

```HTML
<div class="item-name" fus-v="item.name"></div>
```

### fus-if="_condition_"

Place the element if _condition_ is evaluated as true.

```HTML
<button class="buy-item" fus-if="item.stock">Buy</button>
```

### fus-if-not="_condition_"

Place the element if _condition_ is evaluated as false.

```HTML
<div fus-if-not="item.stock">Out of stock</div>
```

### fus-else

Place the element if the evaluation on the above element is not true.

```HTML
<button class="buy-item" fus-if="item.stock">Buy</button>
<div fus-else>Out of stock</div>
```

### fus:_attribute_="_variable_"

Set a value of the _variable_ to the _attribute_.

```HTML
<button class="buy-item" fus:data-item-id="item.id">Buy</button>
```

### fus:_class_name_:-if="_condition_"

Set a class to the element if _condition_ is evaluated as true.

### fus:_class_name_:-if-not="_condition_"

Set a class to the element if _condition_ is evaluated as false.

```HTML
<button class="buy-item" fus:disabled:-if-not="item.stock">Buy</button>
```

### fus-with="_variable_"

Import the variable for the element

```HTML
<dl class="item-info" fus-with="main_data.info.item">
  <dt>Item name</dt><dd fus-v="item.name"></dd>
  <dt>Price</dt><dd fus-v="item.price"></dd>
  <dt>Stock</dt><dd fus-v="item.stock"></dd>
</dl>
```

### fus-with:_var_name_="_variable_"

Import the variable as _var_name_ for the element

```HTML
<dl class="item-info" fus-with:item="main_data.main_item">
  <dt>Item name</dt><dd fus-v="item.name"></dd> ...
</dl>
```

## Flows

### fus-for:_var_name_="_iterable_"

Place the element repeatly using the element of _iterable_ as _var_name_.

```HTML
<ul>
  <li fus-for:item="items" fus-v="item.name"></li>
</ul>
```

```HTML
<table>
  <tr><th>name</th><th>price</th><th>stock</th></tr>
  <tr fus-for:item="items">
    <td class="item-name" fus-v="item.name"></td>
    <td class="price" fus-v="item.price"></td>
    <td class="stock" fus-v="item.stock"></td>
  </tr>
</table>
```

### fus-for-else

Place the element if there are no elements on the above element.

```HTML
<table>
  <tr> ... </tr>
  <tr fus-for:item="items"> ... </tr>
  <tr fus-for-else><td colspan="100%">No items found.</td></tr>
</table>
```

### fus-while="_condition_"

Place the element repeatly while _condition_ is evaluated as true.

### fus-switch="_variable_"

Start a switch branch using _variable_

### fus-case="_value_"

Place the element if the value specified by fus-switch is _value_

```HTML
<div fus-switch="message.kind" class="message-wrapper">
  <div fus-case="notify" class="message-notify">
    <div class="message-title">Notify</div> ...
  </div>
  <div fus-case="warning" class="message-warning">
    <div class="message-title">Warning</div> ...
  </div>
  <div fus-case="error" class="message-danger">
    <div class="message-title">Error!</div> ...
  </div>
</div>
```

### fus-except

Place the element if the above element raises any exception

```HTML
<dl class="item-info" fus-with:item="main_data.main_item">
  <dt>Item name</dt><dd fus-v="item.name"></dd> ...
</dl>
<div fus-except class="error-message">Failed to load item.</div>
```

### fus-finally

Place the element if the above element have been processed without any exceptions

```HTML
<dl class="item-info" fus-with:item="main_data.main_item">
  <dt>Item name</dt><dd fus-v="item.name"></dd> ...
</dl>
<div fus-except class="error-message">Failed to load item.</div>
<div fus-finally class="success-message">Success to load item!</div>
```

## Functions

### fus-def="_name_"

Define a new function _name_ using the element

### fus-def-arg:_arg_name_

Define an argument _arg_name_ for the function definition

```HTML
<div fus-def="item-panel" fus-def-arg:item class="item-panel">
  <div class="item-name" fus-v="item.name"></div> ...
</div>
```

### fus-use="_name_"

Apply the function _name_ to the element

### fus-arg:_arg_name_="_variable_"

Set the argument _arg_name_ to _variable_ for the function use

```HTML
<div fus-use="item-panel" fus-arg:item="main-item"></div>
```
