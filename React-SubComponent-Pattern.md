# React SubComponent Pattern

## Context
In paprika one of our signature patterns is the `SubComponent` one. This means you will use a component inside of a parent component to compose the Reusable UI pieces. 

This pattern has some benefits like:
- Make it similar to use our components as you would use regular HTML.
- You only have to import one component which will encapsulate all different variations in it.
- It helps to split props across multiple components and makes your Components API cleaner.
- It's easier to teach as you can split complex functionality inside SubComponents so when learning it you are not fully exposed from the first time to the full API.
- Reduce the need to pass down props with shape of an object avoiding complex props in the component. 

## How does this pattern look like:

There are three main variation for this component:
1. For wrap other components inside of a parent component
2. For compose your parent component with different subComponents
3. To pass down props data via a SubComponent

### Button
**Case 1:** Using it as a wrapper for more components)
```js
import Button from "@paprika/Button";
// Parent
// <Button />

// Exposing alternative components
<Button.Icon />
<Button.Link />
```
Real example: [@paprika/button](https://github.com/acl-services/paprika/tree/master/packages/Button

### ListBox
**Case 2** Using it for compose a component

```js
import ListBox from "@paprika/listbox";
// Parent
// <ListBox>

// Composing
<ListBox>
  <ListBox.Filter />
  <ListBox.Option>a</ListBox.Option>
  <ListBox.Option>b</ListBox.Option>
  <ListBox.Option>c</ListBox.Option>
<ListBox>
```
Real example: 
[@paprika/listbox](https://github.com/acl-services/paprika/tree/master/packages/ListBox)
[@paprika/popover](https://github.com/acl-services/paprika/tree/master/packages/Popover)

### DataGrid
**Case 3** Using it to pass down data via props
```js
// Parent
// <DataGrid>

<DataGrid>
  <DataGrid.ColumnDefinition header={} cell={} />
  <DataGrid.ColumnDefinition header={} cell={} />
  <DataGrid.ColumnDefinition header={} cell={} />
</DataGrid>
```
Real example: [@paprika/data-grid](https://github.com/acl-services/paprika/tree/master/packages/DataGrid)

## How to implemented the pattern

While implementing the subComponent pattern the first thing you have to decide which of the three previous option you are trying to accomplished, knowing that you can move into the process for extracting the children form the parent component.

### Case 1 as wrapper for a subComponent
In the case that you are exposing a subComponent which will behave similarly to the parent but it's their own component, you don't need to do anything special you only need to expose the subComponent as a property of the parent. Example:

```js
import React from "react";
import SubComponent from "./components/SubComponent";

export default Parent(props) {
  return <React.Fragment>Something</React.Fragment>
}

// you can expose you SubComponent with whatever named you might like.
Parent.SubComponent = SubComponent; // now it's expose

//App.js
import Parent from "@paprika/parent";

export default App() {
  return (
    <React.Fragment>
      <Parent /> {/* Use the parent */}
      <Parent.SubComponent /> {/* or the subComponent */}
    </React.Fragment>
  )
}
```
### Case 2 as a Composable Component
In case you are using a SubComponent to be composable, the best approach it's to use a `Context` to communicate the Parent component and the SubComponent. This also will give a strong bonus of make it flexible and adaptable to other components

```js
// Parent.js
import React from "react";
import SubComponent from "./SubComponent";
// create a context and expor it
export const ContextParent = React.createContext(null);

export default function Parent(props) {
  const [isSelected, setIsSelected] = React.useState([]);
  const { children } = props;

  return (
    <ContextParent.Provider value={{ isSelected, setIsSelected }}>
      {children}
    </ContextParent.Provider>
  );
}

Parent.SubComponent = SubComponent;


// SubComponent.js
import React from "react";

import { ContextParent } from "./Parent";

export default function SubComponent(props) {
  const { index } = props;
  const { isSelected, setIsSelected } = React.useContext(ContextParent);

  const handleClick = index => () => {
    setIsSelected(isSelectedArray => {
      // it's an example
      // we don't care about duplicate indexes or toggling the state
      return [...isSelectedArray, index];
    });
  };

  return (
    <button onClick={handleClick(index)}>
      {index} {isSelected.includes(index) ? "👋" : ""}
    </button>
  );
}

// App.js
import React from "react";
import Parent from "./Parent";

export default function App() {
  return (
    <Parent>
      <Parent.SubComponent index="0" />
      <Parent.SubComponent index="1" />
      <Parent.SubComponent index="2" />
    </Parent>
  );
}
```
[CodeSandBox Example](https://codesandbox.io/s/subcomponent-pattern-compose-btet3?file=/src/App.js:0-408)

### Case 3 as a helper to collect Props
For this case the process of using Context will be not enough, we need a process that extract each of the SubComponent so we can access their props and then internally manipulate those to create our desire UI output. 

To do that in our library we make use of the `displayName` property to detect the kind of the component that its contain under the Parent component. There are alternative ways for doing the same thing without using displayName but for us `displayName` has work just fine so far.

To extract the SubComponent we have been using a helper function in our library:

[extractChildren.js](https://github.com/acl-services/paprika/blob/master/packages/helpers/src/extractChildren.js)

```js
import React from "react";

export default function extractChildren(children, types) {
  const _children = [];
  const components = {};
  if (Array.isArray(types)) {
    React.Children.toArray(children).forEach(child => {
      if (child.type && types.includes(child.type.displayName)) {
        if (Object.prototype.hasOwnProperty.call(components, child.type.displayName)) {
          const childs = Array.isArray(components[child.type.displayName])
            ? [...components[child.type.displayName], child]
            : [components[child.type.displayName], child];

          components[child.type.displayName] = childs;
        } else {
          components[child.type.displayName] = child;
        }
      } else {
        _children.push(child);
      }
    });

    return { ...components, children: _children };
  }

  throw new Error("extractChildren types parameter must be an Array");
}
```

Example.

```js
// Parent.js
import React from "react";
import SubComponent from "./SubComponent";
import extractChildren from "./extractChildren";

export default function Parent(props) {
  const { "Parent.SubComponent": parentSubComponents } = extractChildren(
    props.children,
    ["Parent.SubComponent"]
  );

  return parentSubComponents.map((component, index) => {
    const { name, lastName } = component.props;
    return (
      <div>
        {index}: {name} - {lastName}
      </div>
    );
  });
}

Parent.SubComponent = SubComponent;

// SubComponent.js

/** SubComponent
you can declare your propTypes for this component if you want to
This subComponent work as a proxy for our props s a shallow component
*/

export default function SubComponent(props) {
  return null;
}

/* IMPORTANT PART will let us discover the SubComponent in our parent */
SubComponent.displayName = "Parent.SubComponent";

// App
import React from "react";
import "./styles.css";
import Parent from "./Parent";

export default function App() {
  return (
    <div className="App">
      <Parent>
        <Parent.SubComponent name="Ronaldo" lastName="Nazário de Lima" />
        <Parent.SubComponent name="Ronaldinho" lastName="Gaucho" />
      </Parent>
    </div>
  );
}

```
[CodeSandBox Example](https://codesandbox.io/s/subcomponent-pattern-props-tcv2x?file=/src/App.js)
