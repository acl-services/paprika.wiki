# Quick guideline for Paprika consumers

## Intention for this guide

This guide doesn’t intend to teach you `react` or how to build an app or feature, nor to teach you how to contribute to Paprika. It is to help you to understand how to use the `paprika react ui library` in your features or apps.  


## Why did we create Paprika? (brief introduction)

Before we developed the [paprika](https://github.com/acl-services/paprika) library, there was `acl-ui-3` which was our first React UI library, this library worked well and is still on production, around eight applications use it. 


> If you are on the Galvanize networks (or connected via VPN) you can see how **acl-ui-3** and Paprika [has been evolving](http://sonar.highbond-s1.com/growth-graph) 

**acl-ui-3** is a good library, but it is suffered from an API inconsistency, lack of accessibility and has a limited distribution model. These issues make it hard for us to scale it into a `UI library` that can be consumed by a highly distributed team around the world. [more info](https://github.com/acl-services/paprika/blob/master/notes/notes.md)

Our goal with Paprika is to be **usable,** **stable,** **clear**  and **delightful for our developers.** 

You can read about our design philosophy when creating components [here](https://github.com/acl-services/paprika/wiki/Design-Philosophy).


## Getting Started with Paprika Components


- What should I know before using a component?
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
### Why do you use React?

With Paprika, React is a natural transition from its predecessor, `acl-ui-3.` Prior to that there were several options, but we decided to go with React for the tools available, the support of its community, and its momentum at the time. So far React has worked really well for us. It has been a great option. 

### How do I contribute to Paprika?

You can read about contribution to the library [here](https://github.com/acl-services/paprika/wiki/Contributing-Guidelines)

### How can I get help from the Paprika team?

There are several ways to get help. If you are a Galvanize employee, you can join #paprika Slack channel, and asked any questions regarding the project. You can create a feature request by [creating an issue](https://github.com/acl-services/paprika/issues/new/choose).

### How do I report a bug?

You can do so via Github by [creating an issue](https://github.com/acl-services/paprika/issues/new/choose)

### When should I build new components in my app? 

Building reusable components is not as simple as it appears. Creating something that “just” works is totally different from creating something that will be reusable, in multiple features with different constraints and contexts.

If each team creates its own components, we will probably spend most of our time building components instead of creating new features for our users. 

So I'd say most of the time you should only build features components, components that are exclusively for your features and compose paprika to achieve those. 

If you still need to create a core component, reach out to people in #paprika channel for some advices before creating it. You never know, someone might have already been working on what you need. Or we could perhaps recommend a different design pattern for your feature.