The Paprika code base consists primarily of JavaScript — some vanilla JS, but mainly JSX with styling supported by the `styled-components` library.  We rely on Babel to transpile our code with `preset-env` to support all stable language features, which we encourage the use of, as well as select proposals (such as class properties, supported by `@babel/plugin-proposal-class-properties`).

### Linting
ESLint is integrated into our build, and even the `git commit` and `git push` commands via Husky hooks. We have integrated [Airbnb's linter rules](https://github.com/airbnb/javascript), as well as several other targeted eslint plugins. We strongly recommend integrating a linter plugin into your IDE.

### Formatting
We use [Prettier](https://github.com/prettier/prettier) with the following [configuration](https://github.com/acl-services/paprika/blob/master/.prettierrc). 

---

### Markup
Semantic markup should be used as much as possible. This helps with `a11y`, and can serve to better self-document the code.  

For more information about best practices for coding with `a11y` in mind, it is highly recommended that you review the [Accessibility Guidelines for Developers](https://design.wegalvanize.com/p/guidelines/accessibility#guidelines-for-developers-tab-3) from the Starling Design System.

> Some components employ a non-semantic strategy as a way of being more resilient to global CSS that would otherwise apply to semantic elements. `<Button>` is an example of this, where we use a `<div>` instead of a `<button>` (by using `<RawButton>`). Consequently we must implement a lot of the native functionality of a `<button>` ourselves to ensure full keyboard support and `a11y`.

---

## Naming Conventions
Naming is hard. To make it easier, please adhere to the naming standards established in Paprika.

> Please note that these rules are not comprehensive, and continue to evolve.

### File Names
Components should be given clear `PascalCase` names.  The main JSX file name should match the package folder name, should be kept in a `src` folder, and should have a `.js` extension. 

For simpler consumption, an `index.js` file is included with each component. 

Sub components should be placed in a separate sub folder (ex `packages/MyComponent/src/components/SubComponent/SubComponent.js`).  

Styling is separated into a file with a `.styles.js` extension and kept alongside the JSX file. 

Tests are included with the component, in a `tests` folder, and should have the same file name as the component, but with a `.spec.js` extension for React Testing Library tests, or `.cypress.js` for Cypress tests.

Storybook stories, and supporting components/styling are kept in the `stories` folder, also within the same folder as `src` and `tests`.  There should be one file with a `.stories.js` extension that will be automatically added to Storybook. This file should have the same name as the main component file and be a minimal, manifest file for all of the component's stories.  Each specific story can be written as a component and kept in the `stories/examples` folder.

The [Popover](https://github.com/acl-services/paprika/tree/master/packages/Popover) illustrates the desired file naming / folder structure.
 
#### Functions
Event handlers that perform an action in a component should be prefixed with `handle` and followed by the _event_ and finally the _object_.  An event handler that is passed as a prop is distinguished by an `on` prefix.  For example, compliant prop names for a callback may include `onClickButton` or `onPressEsc`, whereas the functions that actually do the work for these callbacks would be named `handleClickButton` and `handlePressEsc`.

#### Prop Names
Boolean props are quite common for components, and to group them they should be consistently named with an `is`, `has`, or `can` prefix.  Some common state examples include: `isOpen`, `isDisabled`, `isCollapsed`, `isSelected`, `isPending`, `isLoaded`.

It is also common to have a `size` (or sometimes `width`) prop with a few limited choices.  A custom propType has been implemented for this purpose called `shirtSize`.  Example:
```js
import { shirtSize } from "../helpers/customPropTypes";
```
And then in the `propTypes` as:
```js
	size: shirtSize,
```
In most cases, it is very convenient to be able to provide a `className` or other attributes (like `zIndex`, `onMouseOver`, etc) to a component and have it applied to the rendered DOM element.  Since there are typically other classes applied already, a `className` prop will have to be included in the `propTypes`.  The [`classnames` npm package](https://github.com/JedWatson/classnames) is recommended for it's flexibility + scaleability. 

To pass the other props through, deconstruction of props can be utilized:
```jsx
const { children, className, isDisabled, size, ...moreProps } = this.props;
...
<MyComponent {...moreProps} />
```
It is also strongly encouraged that you document a component's props directly above their `propType` declaration in a format that [`react-docgen`](https://github.com/reactjs/react-docgen) can parse (example: `/** comment */`).

It is required that default props are specified for all props that are not `isRequired`.  If an empty value is desired when not provided, usually `null` will suffice.

---

### CSS Conventions
Avoid CSS collisions by wrapping  your component styling rules in a namespace that includes the  `aclui-`  prefix.  For example, `aclui-button`.  

As much as possible, please follow [BEM](http://getbem.com/naming/) naming conventions for class names.  The means `block__element--modifier`.  For example: `aclui-multiselect__item--fullwidth`.

#### Tokens
Use [Design Tokens](https://design.acl.com/page/Tokens) wherever possible, namely for colours and spacing, but there are many other uses as well. 

There is a colour scale, so you will have access to colours like `$color--black-lighten-30` and `$color--blue-darken-10`, but there are also colours for specific use cases that are preferred if available (example, `$border--color`). 

Designs will typically adhere to consistent spacing constraints where one `$space` = 8px.  There are also variations for common use cases: `$space-sm` = 4px + `$space-lg` = 12px.  For multiples of 8px, it is acceptable to use `$space * n` where `n` is not greater than 5. Situations where greater or in-between values are needed are considered special cases and a literal value is more appropriate than a token.

#### Functions + Mixins
There are many Sass functions + mixins provided in ACL UI in the `src/helpers/css` folder, however many are no longer necessary in the modern browsers we support and others have been carried over from Foundation, and their use is discouraged.

The `font-scale()` function is the most commonly used and allows us to maintain consistent [Typography](https://design.acl.com/page/Typography).  

Another important mixin for accessibility is `is-visually-hidden()` which will hide an element on the screen, but it will still be available to assistive technologies.  

Some other useful mixins include: `placeholders()` + `z()`.