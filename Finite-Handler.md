[[Next (Events) ►|Events]]

The [Finite Handler](https://github.com/matteosister/patch-manager/blob/dev/src/PatchManager/Handler/FiniteHandler.php) handles state machine transitions on your objects.

**PATCH /users/1**
``` json
{ "op": "sm", "transition": "promote" }
```

The [finite library](https://github.com/yohang/Finite) is used to create a finite state machine on an object. I use it on many of my projects and it fits pretty well with the concept of patching an object, and expose some kind of "operation" to the consumers of your api.

Check the finite documentation to better understand what the finite library is able to do. Just remember to install it with composer or it won't work...

```json
{
      "require": {
        "yohang/finite": "~1.1"
    }
}
```
[[Next (Events) ►|Events]]