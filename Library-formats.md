When you have just baked some delicious donuts :doughnut:, would you like to
share them with your friends? Of course you would! So when you have just written
some awesome JavaScript functions, naturally you would want to share them with
the world. And so you put those functions in a library, just like how you would
put donuts inside a box to send to your friends.

Boxes can come in many types, each of them must be opened differently.
Similarly, a library can come in one of the many types, or _formats_. For each
format, we have a different way to open, or _import_, the library.

In this wiki article, we will discuss various common library formats, which are
IIFE, CJS, AMD, UMD, and ESM. At the end of the day, ESM stands out as a library
format offering many advantages, which is why the lnagb.js project endorses it.

In the past, the lnagb.js library was also distributed in UMD. Formal support
for the format discontinued, but UMD downloads are still being offered on our 
[_Download_][download] page.

[download]: https://cgcentral.github.io/lnagb.js/download

IIFE
----

IIFE (Immediately Invoked Function Expression) is a very commonly used format. A
library in the IIFE format looks like this...

```javascript
var myLibrary = (function (exports) {
    'use strict';

    function foo() {

        ...

    }

    function bar() {

        ...

    }

    exports.foo = foo;
    exports.bar = bar;

    Object.defineProperty(exports, '__esModule', { value: true });

    return exports;

}({}));
```

**When a library is IIFE, we can import it with the HTML `<script>` tag**, just 
like this:

```html
<html>
    <head>
    </head>
    <body>
        <script src="myLibrary.js"></script>
    </body>
</html>
```

Looks familiar, doesn't it? However, **there are disadvantages to the IIFE**,
such as...

- ...**problems with dependencies**; for example, if `myLibrary` uses a function
  that belongs to `anotherLibrary`, then the `<script>` tag that points to
  `anotherLibrary` must come before the one that loads `myLibrary`. This is
  annoying and can be difficult to maintain if the dependency stack is huge.
- ...**problems when using JavaScript in environments other than web browsers**
  e.g. a Node application.

Disadvantages of IIFE lead us to...

CommonJS
--------

CommonJS was created because the world needed a good format for libraries used
outside of web browsers, say, for web servers or Node applications. **It uses
the `exports` namespace to indicate outgoing objects.** Notice the last 2 lines:

```javascript
function foo() {
    ...
}

function bar() {
    ...
}

exports.foo = foo;
exports.bar = bar;
```

In a Node application, a CommonJS library can be imported with `require`:

```javascript
let myLibrary = require( "myLibrary.js" );

myLibrary.foo();
myLibrary.bar();
```

AMD
---

**AMD (Asynchronous Module Definition) arrived after CJS only as an even better 
format**, with advantages such as better performance in web browsers and the
ability to include multiply modules in one JavaScript file. For a deeper and 
technical explanation, see [_Why AMD?_](https://requirejs.org/docs/whyamd.html)
on RequireJS's website.

UMD
---

UMD is a three-in-one format. **It is IIFE, CommonJS, and AMD combined.** This
means that it works everywhere, be it in web browsers, in Node applications, on
the server, or anywhere else. However, **a UMD library must come with a name and
you must use the library under that name**. For example, the lnagb.js library is 
built into `/lib/umd/lnagb.js` under the name `lnagb`, and you must use this as 
the namespace that precedes any object e.g. `lnagb.Matrix`. In addition, **one
can only import the whole UMD library without any flexibility to import certain
needed components**.

ESM
---

ES6 (or ECMAScript 2015) came with the ESM format by introducing the JavaScript
`import` and `export` keywords, which solved the exact problems that any
previous format like CJS or UMD had. Since then, more and more developers have
migrated their projects to using ESM. Hence, we formally dropped support for UMD
to uphold the new format. The lnagb.js library is still built into UMD, however,
for those interested in using the library with Node or RequireJS.

**An ESM library uses the JavaScript `export` keyword**. Notice the last line:

```javascript
function foo() {
    ...
}

function bar() {
    ...
}

export { foo, bar };
```

**The functions can then be imported using the JavaScript `import` keyword:**

```javascript
import { foo, bar } from 'myLibrary.js';

foo();
bar();
```

ESM offers some very nice features:

- **It allows you to use imported functions with names of your choice.**

```javascript
import { foo as a, bar as b } from 'myLibrary.js';

a(); // Calling function 'foo' with a different name
b(); // Same with 'bar'
```

- **You can choose what to import.**

```javascript
import { foo } from 'myLibrary.js'; // Import 'foo' only

foo();
```

- **ESM is more portable and clean.** Because the JavaScript file has `import`
  statements defining all the libraries it needs to run, there is no need to
  load the dependencies with `<script>` tags in HTML.
