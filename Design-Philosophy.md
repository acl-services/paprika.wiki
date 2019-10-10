Our goal for Paprika is to create components that are **robust**, **accessible**, **clear** and **delightful**.  

Ideally, we will minimize the complexity for the end-user (the application developer who consumes Paprika components).  This means that we will favour absorbing complexity into a Paprika component, rather than exposing a more complex API.

## Controlled vs Uncontrolled
We do not have a rule for components to always be controlled or uncontrolled — this decision will be made case-by-case based  the type of component and the most convenient and practical API we can achieve for the consumer. In some cases, the best choice will be to support both patterns, as a hybrid component, even though this will certainly increase the internal complexity of the component.

## Naming Conventions
We try to follow consistent API patterns among our components to make it easier to consume, but also to make it easier to make design decisions for contributors.  Naming things is hard, and leveraging a naming decision for all components makes it easier for contributors to Paprika — it's one less decision to make.

Please read the [Naming Conventions] page for a complete reference.

## Composition
Generally, fewer props are better. Components with a long list of props tend to be hard to understand and difficult to use. When many props are needed, try to split them among subcomponents; this will result in a more intuitive API and impose a lower cognitive load on the consumer.