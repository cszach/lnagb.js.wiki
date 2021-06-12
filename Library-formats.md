If you are here, you have probably heard that lnagb.js is distributed in 2
formats: **UMD** (Universal Module Definition) and **ESM** (ECMAScript Module).
But **what are they?**

What is a library?
------------------

When you have just baked some delicious donuts, would you like to share them
with your friends? Of course you would! :doughnut: So when you have just written
some awesome JavaScript functions, naturally you would want to share them with
the world. And so you put those functions in a library, just like how you would
put donuts inside a box to send to your friends.

Boxes can come in many types, each of them must be opened differently.
Similarly, a library can come in one of the many types, or **_formats_**.
Different formats must be opened, or _**import**ed_, differently. UMD and ESM
are apparently 2 of the possible formats for a library. But before we discuss
about them, let's consider the IIFE format.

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

When a library is IIFE, we can import (or "open") it with the HTML `<script>`
tag, just like this:

```html
<html>
    <head>
    </head>
    <body>
        <script src="myLibrary.js"></script>
    </body>
</html>
```

Looks familiar, doesn't it? However, there are disadvantages to the IIFE,
including...

- ...problems with dependencies; for example, if `myLibrary` uses a function
  that belongs to `anotherLibrary`, then the `<script>` tag that points to
  `anotherLibrary` must come before the one that loads `myLibrary`. This is
  annoying and can be hard to maintain for large projects.
- ...problems when using JavaScript in environments other than web browsers e.g.
  a Node application.

Disadvantages of IIFE lead us to...

CommonJS and AMD
----------------

CommonJS was created because the world needed a good format for libraries used
outside of web browsers, say, for web servers or Node applications. CommonJS
looks like this (notice the last 2 lines):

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

AMD (Asynchronous Module Definition) arrived only as an even better format, with
advantages such as better performance in web browsers and the ability to include
multiply modules in one JavaScript file. For a deeper and technical explanation,
see [_Why AMD?_](https://requirejs.org/docs/whyamd.html) on RequireJS's website.

UMD
---

UMD is a three-in-one format. It is IIFE, CommonJS, and AMD combined. This means
that it works everywhere, be it in web browsers, in Node applications, on the
server, or anywhere else. To avoid having to export to an unhealthy amount of
different formats, the lnagb.js project has chosen UMD. However, ES6 came with
ESM, which is quite unique and has been very popular. Because UMD does not
include ESM, lnagb.js also has to be built into the ESM format.

ESM
---

An ESM library uses the JavaScript `export` keyword, which looks like this:

```javascript
function foo() {
    ...
}

function bar() {
    ...
}

export { foo, bar };
```

The functions can then be imported using the JavaScript `import` keyword, like
this:

```javascript
import { foo, bar } from 'myLibrary.js';

foo();
bar();
```

ESM offers some very nice features:

- It allows you to use imported functions with names of your choice.

```javascript
import { foo as a, bar as b } from 'myLibrary.js';

a(); // Calling function 'foo' with a different name
b(); // Same with 'bar'
```

- You can choose what to import.

```javascript
import { foo } from 'myLibrary.js'; // Import 'foo' only

foo();
```

- ESM is more portable and clean. Because the JavaScript file has `import`
  statements defining all the libraries it needs to run, there is no need of
  loading the libraries with `<script>` tags in HTML.

Which format of lnagb.js should I choose?
-----------------------------------------

This depends on your use case as well as what environment you are going to run
lnagb.js in. The general advice is that you should use whichever one you know
better or are more comfortable with.
