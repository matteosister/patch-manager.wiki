## Data Handler

```
[
  {"op": "data", "property": "property1", "value": "new value"},
  {"op":"data", "property": "relation.property2", "value": "new value 2"}
]
```

The [DataHandler](https://github.com/matteosister/patch-manager/blob/dev/src/PatchManager/Handler/DataHandler.php) uses the [property access](http://symfony.com/doc/current/components/property_access/introduction.html) symfony component to change the value of a property.

By default the component uses setters and direct property access to do its job. It also traverse an object graph. So for example you can pass "profile.firstName" on a user object to change the value of the first_name property of the related profile object. Or you can even traverse collections by passing something like "children[0].firstName"

You can configure the handler to also try magic methods by calling *useMagicCall(true)* on the data handler

See the [data handler example](https://github.com/matteosister/patch-manager/blob/dev/examples/data_handler.php) for reference