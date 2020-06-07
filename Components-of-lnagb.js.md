lnagb.js encodes quantities in Linear Algebra, and currently these quantities
are grouped into 3 main components:

1. **Algebra**: Plain mathematical operations (such as linear combination) and
   the foundation of Linear Algebra (such as linear equations and systems of
   linear equations).
2. **Matrices**: Different types of matrices, including generic matrices, square
   matrices, zero matrices, augmented matrices, etc.
3. **Vectors**: Vectors in various types.

If you look into the source folder of lnagb.js (`src/`), you will see that there
are 3 folders, each dedicated to each of the above components.

Now, lnagb.js is a very object-oriented library. All quantities (such as
vectors, matrices, and linear equations) are encoded using JavaScript classes.
Each JavaScript source file typically defines only one class (e.g. `Matrix.js`
in `src/matrices/`), but there are files that define multiple classes (e.g.
`LinearEquations.js` in `src/algebra/`). [The
documentation](https://vecma-org.github.io/lnagb.js/docs/) on the lnagb.js
website provides a good overview of what classes are defined in each of the 3
main components of lnagb.js, so visit it for more details. Another way is to
look at each source file inside each folder of the components. At the bottom of
each JavaScript file, you will see what classes are defined (and exported for
reuse) in that file. For example, the following is from
`src/algebra/LinearEquations.js`:

```javascript
export { LinearEquation1, LinearEquation2, LinearEquation3 };
```
