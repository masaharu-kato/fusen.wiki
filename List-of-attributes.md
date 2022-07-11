# List of Attributes

## Values

### fus-v="𝘷𝘢𝘳𝘪𝘢𝘣𝘭𝘦"

Set a inner value of the 𝘷𝘢𝘳𝘪𝘢𝘣𝘭𝘦 in this element.

```HTML
<div class="item-name" fus-v="item.name"></div>
```

### fus-if="𝘤𝘰𝘯𝘥𝘪𝘵𝘪𝘰𝘯"

Place this element if a value of 𝘤𝘰𝘯𝘥𝘪𝘵𝘪𝘰𝘯 is evaluated as true.

```HTML
<button class="buy-item" fus-if="item.stock">Buy</button>
```

### fus-if-not="𝘤𝘰𝘯𝘥𝘪𝘵𝘪𝘰𝘯"

Place this element if a value of 𝘤𝘰𝘯𝘥𝘪𝘵𝘪𝘰𝘯 is evaluated as false.

```HTML
<div fus-if-not="item.stock">Out of stock</div>
```

### fus-else

Place this element if the evaluation on the above element is not true.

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

### fus-with="𝘷𝘢𝘳𝘪𝘢𝘣𝘭𝘦"

Import the 𝘷𝘢𝘳𝘪𝘢𝘣𝘭𝘦 as `.` inside this element.

```HTML
<dl class="item-info" fus-with="main_data.main_item">
  <dt>Item name</dt>
  <dd fus-v=".name"></dd> ... <!-- main_data.main_item.name -->
</dl>
```

### fus-with-as="𝘯𝘢𝘮𝘦"

Specify an alias for the imported variable on the `fus-with` attribute.

```HTML
<dl class="item-info" fus-with="main_data.main_item" fus-with-as="item">
  <dt>Item name</dt><dd fus-v="item.name"></dd> ...
</dl>
```

## Flows

### fus-for="𝘪𝘵𝘦𝘳𝘢𝘣𝘭𝘦"

Place the element repeatly using the element of 𝘪𝘵𝘦𝘳𝘢𝘣𝘭𝘦.

```HTML
<ul>
  <li fus-for="items">{{.name}}</li>
</ul>
```

### fus-for-as="𝘯𝘢𝘮𝘦"

Specify a variable name for the values in the iterable on the `fus-for` attribute.

```HTML
<table>
  <tr><th>name</th><th>price</th><th>stock</th></tr>
  <tr fus-for="items" fus-for-as="item">
    <td class="item-name" fus-v="item.name"></td>
    <td class="price" fus-v="item.price"></td>
    <td class="stock" fus-v="item.stock"></td>
  </tr>
</table>
```

### fus-for-else

Place this element if there are no elements on the above element.

```HTML
<table>
  <tr> ... </tr>
  <tr fus-for="items" fus-for-as="item"> ... </tr>
  <tr fus-for-else><td colspan="100%">No items found.</td></tr>
</table>
```

### fus-while="𝘤𝘰𝘯𝘥𝘪𝘵𝘪𝘰𝘯"

Place this element repeatly while a value of 𝘤𝘰𝘯𝘥𝘪𝘵𝘪𝘰𝘯 is evaluated as true.

### fus-switch="𝘷𝘢𝘳𝘪𝘢𝘣𝘭𝘦"

Start a switch branch using 𝘷𝘢𝘳𝘪𝘢𝘣𝘭𝘦

### fus-case="𝘷𝘢𝘭𝘶𝘦"

Place this element if a value specified by `fus-switch` is 𝘷𝘢𝘭𝘶𝘦.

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

Place this element if the above element raises any exception.

```HTML
<dl class="item-info" fus-with:item="main_data.main_item">
  <dt>Item name</dt><dd fus-v="item.name"></dd> ...
</dl>
<div fus-except class="error-message">Failed to load item.</div>
```

### fus-finally

Place this element if the above element have been processed without any exceptions.

```HTML
<dl class="item-info" fus-with:item="main_data.main_item">
  <dt>Item name</dt><dd fus-v="item.name"></dd> ...
</dl>
<div fus-except class="error-message">Failed to load item.</div>
<div fus-finally class="success-message">Success to load item!</div>
```

## Functions

### fus-def="𝘯𝘢𝘮𝘦"

Define a new function 𝘯𝘢𝘮𝘦 using the element.

### fus-def-arg:𝘢𝘳𝘨_𝘯𝘢𝘮𝘦

Define an argument 𝘢𝘳𝘨_𝘯𝘢𝘮𝘦 for the function definition.

```HTML
<div fus-def="item-panel" fus-def-arg:item class="item-panel">
  <div class="item-name" fus-v="item.name"></div> ...
</div>
```

### fus-use="𝘯𝘢𝘮𝘦"

Apply the function 𝘯𝘢𝘮𝘦 to this element.

### fus-arg:𝘢𝘳𝘨_𝘯𝘢𝘮𝘦="𝘷𝘢𝘳𝘪𝘢𝘣𝘭𝘦"

Set the argument 𝘢𝘳𝘨_𝘯𝘢𝘮𝘦 to 𝘷𝘢𝘳𝘪𝘢𝘣𝘭𝘦 for the function use.

```HTML
<div fus-use="item-panel" fus-arg:item="main-item"></div>
```
