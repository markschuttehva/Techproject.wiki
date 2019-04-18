What is a linter?
A linter is a tool for identifying and reporting on patterns found in your code. The goal of a linter is to make your code more consistent and avoiding bugs. 

There are many linters to use but the linters I use:
- ESLint (https://eslint.org/)
- CSSLint (http://csslint.net/, https://github.com/CSSLint/csslint)

Those linters are going to help me make my site better.
They both will help me avoiding bugs and other problems in my code such as:

- Declaration of a unused variable
- Forget to close my functions

![](https://davidwalsh.name/demo/eslint-images/initial_output.jpg)

```
The rules of my ESLint are:
module.exports = {
    "env": {
        "browser": true,
        "commonjs": true,
        "es6": true,
        "node": true
    },
    "extends": "eslint:recommended",
    "globals": {
        "Atomics": "readonly",
        "SharedArrayBuffer": "readonly"
    },
    "parserOptions": {
        "ecmaVersion": 2018
    },
    "rules": {
        "semi": [2, "always"],
        "quotes": [2, "double"],
        "no-var": [2],
        "arrow-body-style": [2, "as-needed"],
        "prefer-arrow-callback": 2,
        "prefer-destructuring": 1,
        "new-cap": ["error", {"newIsCap": false}],
        "space-before-function-paren": [2, "never"],
        "space-before-blocks": [2, "always"]
    }
};
```