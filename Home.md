This is a small library (200 lines of code) that includes a template engine capable of inline variables from a given model and a simple binding system that binds inputs to variables in the model.

# Contents

+ [Data Binding]()

# Data Binding
To bind an input to some data you use the `data-model` attribute.
```html
<input type="text" data-model="name" />
```
This will create a property called `name` inside the model object.
So to access it you will use `model.name`