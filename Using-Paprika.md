# Quick guideline for Paprika consumers

## Intention for this guide

This guide doesn’t intend to teach you `react` or how to build an app or feature, neither to teach you how to contribute to Paprika. Its intention is to help you to understand how to uses the `paprika react ui library` into your features or apps.  


## Why did we create Paprika? (brief introduction)

Before creating the [paprika](https://github.com/acl-services/paprika) library at Galvanize, there was `acl-ui-3` which was our first react library, this library worked well and is still on production, around eight application use it. 


> If you are on the Galvanize networks (or connected via VPN) you can see how **acl-ui-3** and Paprika [has been evolving](http://sonar.highbond-s1.com/growth-graph) 

**acl-ui-3** is a good library, but it suffered from an API inconsistency, lack of accessibility and has a limit distribution model, these issues make it hard for us to escalate it into a `UI library` that can be consumed by a highly distributed team around the world. [more info](https://github.com/acl-services/paprika/blob/master/notes/notes.md)

Our end goal with Paprika is to be **usable,** **stable,** **clear**  and **delightful for our developers.** 

Uou can read about our design philosophy when creating components [here](https://github.com/acl-services/paprika/wiki/Design-Philosophy).


## Getting Started with Paprika Components


- What should I know before using the components?
    There are three dependencies for this library:
        - React, you need the one [with hook at least](https://reactjs.org/blog/2019/02/06/react-v16.8.0.html) [**v16.8.0**](https://reactjs.org/blog/2019/02/06/react-v16.8.0.html) 
        - Styled-component 
        - L10n component from Paprika [@paprika/l10n](https://www.npmjs.com/package/@paprika/l10n) 

In your app, you can add all these dependencies as:
```sh
    yarn add react styled-components @paprika/l10n
```
After that, you are all set up for starting using paprika components.

> You can visit npm for the full list and latest version for our components https://www.npmjs.com/org/paprika


## Code Examples
- [Button](https://codesandbox.io/s/paprikabutton-7u90x)
- [Popover](https://codesandbox.io/s/paprikapopover-f3g4f)
- [ListBox](https://codesandbox.io/s/paprikalistbox-lvqoh)
- FormElement

## FAQ
### Why are you using react?

React was selected when creating `acl-ui-3` and so far has been a great option has worked really well. 

### How do I contribute to Paprika?

You can read about that [here](https://github.com/acl-services/paprika/wiki/Contributing-Guidelines)

### How can I get help from the Paprika team?

There are several ways to do that you can add yourself to the slack #paprika channel if you are part of the Galvanize organization and asked any question regarding the project, also you could add a new feature request bug on Github via [creating an issue](https://github.com/acl-services/paprika/issues/new/choose).

### How do I report a bug?

You can do it via Github by [creating an issue](https://github.com/acl-services/paprika/issues/new/choose)

### When should I build new components in my app? 

Building reusable components is not quite simple as might look like, creating something that “just” works are totally different than creating something that will be reusable in multiple features with different constraints and contexts.

But also is true that if each team creates its own components we will spend most of our time building them than instead creating new features for our product. 

So I will say that most of the time you should only build features components, components that are exclusively for your features and compose paprika to achieve those. 

If after doing that still, you need to create a core component, reach to #paprika channel for some advice before creating it, might be someone already working on it or maybe we can find a different design pattern for your feature. 

