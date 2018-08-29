# CSS Style

- [Yandex BEM Style](https://en.bem.info/methodology/quick-start/)
- The structure of the BEM follows the pattern:
  - `block-name_modifier-name`
  - `block-name__element-name_modifier-name`
- Use `prefixCls` variable in js and `prefix-cls` variable in less

## JavaScript Style

- [JavaScript Standard Style](https://standardjs.com/rules-en.html)
- [Standard React](https://github.com/standard/eslint-config-standard-react)

customized rules:

```json
"rules": {
  "jsx-quotes": ["error", "prefer-double"],
  "react/jsx-no-bind": 0
}
```

~~Global Modules(do not need to import)~~

```js
import React from 'react'
import PropTypes from 'prop-types'
import cx from 'classnames'
```

~~> NOTE: replace `Component` with `React.Component`~~

```js
class ComponentName extends React.Component
```

