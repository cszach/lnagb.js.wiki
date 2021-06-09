lnagb.js is object-oriented and uses a modular approach, which means it is
essentially a bunch of modules. Each module packs a class that encodes a linear
algebra quantity (such as 3 x 3 matrices, linear systems, or vectors of any
sizes).

To represent modules, lnagb.js uses [ESM](Difference-between-UMD-and-ESM#esm) as
its code format. Each module is then, technically, an ESM module. Every module
contains only one class and has the same name as that class (e.g. the module
_Matrix_ contains the class `Matrix`, the module _Vector4_ contains the class
`Vector4`, and so on). Most of lnagb.js's modules are grouped into the 3 big
modules, which are:

- _Equations_, which contains modules that contain equation and linear system
  classes;
- _Matrices_, which contains modules that contain matrix classes; and
- _Vectors_, which contains modules that contain vector classes.

The modules that are contained within any of these 3 big modules are then called
the _sub-modules_ of that (big) module. In many contexts, we call a big module
a _component_ of lnagb.js. The library also consists of modules that are not
parts of any of the components (such as `Functions.js`).

Looking into the `src/` folder which is where the source code of the lnagb.js
JavaScript library is stored, we can see how JavaScript source files are
organized to reflect the structure we have described. At the root of the `src/`
directory is an `index.js` file which is itself an ESM module--the grand module
that is the whole library. There are 3 directories, each for one of the 3
components of lnagb.js. In each of these directories, there is an `index.js`
file--again, being an ESM module--that lists (or _indexes_) the sub-modules of
the respective component.

Thus there is order, or hierarchy, in the lnagb.js library. The `index.js` file
at the root of `src` points to the `index.js` of each of the component, and
these `index.js` files then point to the sub-modules.
