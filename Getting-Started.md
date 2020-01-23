## Getting Started as a Contributor to Paprika

### Environment

Paprika depends on `Node v10.0.0+` and `Yarn v1.12.3+`. 

`NPM` on its own will not be sufficient as we use `Lerna`, which makes use of [Yarn Workspaces](https://yarnpkg.com/lang/en/docs/workspaces/).

### Clone 

First step is to clone the Paprika repository:
```sh
$ git clone git@github.com:acl-services/paprika.git
```

### Build

Next, install dependencies:
```sh
$ yarn
```

And link packages with the `Lerna`
```sh
$ npx lerna bootstrap
```

It will also be necessary to run this command if you are modifying two components at once.  For example, code changes to the `<Collapsible>` component will be visible immediately in the stories for that component, but changes to the `<Icon>` component will _not_ be visible in the stories for the `<Collapsible>` until packages are relinked.

More info about [Lerna's `bootstrap` command](https://github.com/lerna/lerna/blob/master/commands/bootstrap/README.md).

### Run

Paprika is not an application, it is a library. To develop components, we use [Storybook for React](https://storybook.js.org/) which is deployed automatically from `master` to [paprika.highbond.com](https://paprika.highbond.com/).

To run the Storybook locally:
```sh
$ yarn storybook
```

The Storybook should launch automatically in your default browser at http://localhost:9009/.