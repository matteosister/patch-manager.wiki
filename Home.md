This library is inspired by a blog post by William Durand. [Head over to his blog](http://williamdurand.fr/2014/02/14/please-do-not-patch-like-an-idiot/) to read the long story...

**TL;DR**

The **patch method** is often misunderstood. This library tries to fix a standard to handle patch operations.

For example:

**PATCH /users/1**

*request body*
``` json
{ "op": "data", "field": "username", "value": "new username" }
```

or even:

**PATCH /books/1**

*request body*
``` json
[
  { "op": "data", "field": "title", "value": "1986" },
  { "op": "data", "field": "author", "value": "George Orwell" }
]
```

how expressive! Now some insight...