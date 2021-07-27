The lnagb.js project favors the ESM format&mdash;or [ECMAScript modules][esm].
This format uses the [`export`][export] keyword to describe what functions can
be imported from an ECMAScript module. The lnagb.js library is a giant ES module 
comprises of smaller ES modules.

[esm]: https://hacks.mozilla.org/2015/08/es6-in-depth-modules
[export]: https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Statements/export

Importing lnagb.js as an ES module
----------------------------------

ES modules are loaded in JavaScript source files using the JavaScript `import`
statement.

One advantage of loading lnagb.js as an ES module is that you can choose what
components of lnagb.js to import. For example, you can import the whole
library...

```javascript
import * as lnagbjs from 'https://cgcentral.github.io/lnagb.js/builds/lnagb.esm.js';
```

...or just the things you need...

```javascript
import { LinearEquation, SystemOfLinearEquations, Matrix, AugmentedMatrix } from 'https://cgcentral.github.io/lnagb.js/builds/lnagb.esm.js';
```

Loading lnagb.js this way, you don't have to load the library in a separate
`script` tag, but don't forget to set the `type` attribute to "`module`" for
scripts that use lnagb.js.

```html
<script type="module">
    import * as lnagbjs from 'https://cgcentral.github.io/lnagb.js/builds/lnagb.esm.js';

    // Start creating linear equations and solving them using matrices here...
</script>
```

In HTML
-------

With the HTML `<script>` tag, you can load lnagb.js in the most classic way.

```html
<html>
    <head>
        ...
    </head>
    <body>
        ...

        <script src="https://cgcentral.github.io/lnagb.js/builds/lnagb.cjs"></script>
        <script>
            ...
        </script>
    </body>
</html>
```

In Node.js
----------

The UMD-formatted lnagb.js file can be loaded in a Node.js script using
`require`. The argument should be the path to the file. For example, if the file
is placed in `./lib`, you can import it in your Node.js program with...

```javascript
const lnagbjs = require( './lib/lnagb.js' );
```
