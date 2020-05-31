lnagb.js is distributed in 2 formats:
<abbr title="Universal Module Definition">UMD</abbr> and
<abbr title="ECMAScript Module">ESM</abbr>. UMD is a format that you can load in
the web browser or Node projects, whereas ESM files are loaded using the
JavaScript `import` statement.

If you are new to JavaScript or not familiar with ES modules, you should take
the UMD format. Among the lnagb.js builds, files ending with `.js` are in UMD
and files ending with `.esm.js` are ESM.

## Importing in HTML

Using the HTML `script` tag, you can import lnagb.js in the most traditional
way.

```html
<html>
    <head>
        ...
    </head>
    <body>
        ...

        <script src="https://vecma-org.github.io/lnagb.js/builds/lnagb.js"></script>
        <script>
            ...
        </script>
    </body>
</html>
```

## Using lnagb.js in Node.js

The UMD-formatted lnagb.js file can be loaded in a Node.js script using
`require`. The argument should be the path to the file. For example, if the file
is placed in `./lib/`, you can import it in your Node.js script with...

```javascript
const lnagbjs = require( './lib/lnagb.js' );
```

## Importing lnagb.js as an ES module

ES modules are loaded in JavaScript source files using the JavaScript `import`
statement.

One advantage of loading lnagb.js as an ES module is that you can choose what
components of lnagb.js to import. For example, you can import the whole
library...

```javascript
import * as lnagbjs from 'https://vecma-org.github.io/lnagb.js/builds/lnagb.esm.js';
```

...or just the things you need...

```javascript
import { LinearEquation, SystemOfLinearEquations, Matrix, AugmentedMatrix } from 'https://vecma-org.github.io/lnagb.js/builds/lnagb.esm.js';
```

Loading lnagb.js this way, you don't have to load the library in a separate
`script` tag, but don't forget to set the `type` attribute to "`module`" for
scripts that use lnagb.js.

```html
<script type="module">
    import * as lnagbjs from 'https://vecma-org.github.io/lnagb.js/builds/lnagb.esm.js';

    // Start creating linear equations and solve them using matrices here...
</script>
```
