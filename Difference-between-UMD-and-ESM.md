UMD (_Universal Module Definition_) and ESM (_ECMAScript Module_) are two formats
in which lnagb.js and its components are distributed in. If you don't know how
they are differ, you have come to the right page.

Terms
-----

First, let's make clear of some of the terms.

lnagb.js is a large JavaScript program. Writing all the code in one file would
make a mess. So, the code for lnagb.js is separated into multiple files, each
file is called a _source file_. Collectively, these source files are referred to
as the _source code_ of lnagb.js.

When a library is given out for other coders to use, it is usually given in one
single file. Thus, there must be a way to join all the small source files into
one single file. The process is called _building_ (e.g. build the program), and
the single output file called a _build_. Throughout this wiki, a _build_ may
also be called _compiled file_, _compiled library_, or _library file_.

A library has functions. The functions that library users can use are called
_exports_, and the users have to _import_ the functions in order to use the
library in their projects. There are different ways that a library can export
its function, and a _format_ defines how it is done. Aparently, UMD and ESM are
2 out of such formats.

UMD
---

UMD is actually a combination of several different formats (IIFE, CommonJS, and
AMD) in one.

**IIFE** (_**I**mmediately **I**nvoked **F**unction **E**xpression_) is the most
commonly used format. If you see a library loaded using the HTML `script` tag
like this...

```html
<script src="./lib/myLibrary.js"></script>
```

...chances are, it is using the IIFE format. The format is typically used for
libraries meant for running in the web browser (remember, JavaScript is a
programming language ran not only in web browsers but also other environments,
such as Node.js).

**CommonJS** is a format most known for being used in Node.js. A library that
uses the CommonJS format exports its functions like this (notice the last 2
lines):

```javascript
function a() {
    ...
}

function b() {
    ...
}

exports.a = a;
exports.b = b;
```

And **AMD** is another format for library loaders like RequireJS.

Because UMD is IIFE, CommonJS, and AMD all in one, a library in UMD can be
loaded in the web browser, can be loaded in Node.js scripts, can be imported
using RequireJS, and more.

ESM
---

ESM is a method of exporting functions using the `export` keyword in JavaScript
like this:

```javascript
function a() {
    ...
}

function b() {
    ...
}

export { a, b };
```

The functions can then be imported in another JavaScript file like this:

```javascript
import { a, b } from './lib/myLibrary.js';

a();
b();
```

ESM and IIFE are 2 standard ("official") methods of exporting functions. ESM has
numerous advantages over IIFE:

1. ESM allows you to use imported functions with different names of your choice.

```javascript
import { a as x, b as y } from './lib/myLibrary.js';

x(); // Calling function 'a' with a different name
y(); // Same with function 'b'
```

2. You can choose what functions to import.

```javascript
import { a } from './lib/myLibrary.js'; // Import 'a' only

a();
```

3. ESM is more portable and clean. Because the JavaScript file has `import`
   statements defining all the libraries it needs to run, there is no need of
   loading the libraries with `script` tags in HTML.

In the recent years, more JavaScript developers have moved from using IIFE to
ESM for all of the advantages ESM has.

Formats used for lnagb.js
-------------------------

lnagb.js is built into 2 formats, UMD and ESM. It is up to you to decide which
one to use, but I encourage you to try both if you have not done so already, and
use the one that you think is better.

Remember that what environment you are coding in has something to do with what
format to choose. If you are running your JavaScript code in the web browesr,
you can choose either UMD or ESM, but if you are running in a Node script, you
must use UMD.
