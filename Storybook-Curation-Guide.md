### Pattern for Component Stories

- **Docs** page
  - There should _always_ be a Docs page and it should always be first
  - It should start with the imported content from the `README.md`
  - It should then describe the basic usage of the component by telling a "story"
  - It should embed concrete code examples by taking advantage of the MDX format
  - The storybook `<Canvas isExpanded>` component can be used if possible, if state or other hooks are not needed
  - These examples should clearly explain the most commonly used props and use cases
  - More complicated examples should be saved for more complex "Examples" stories

- **Showcase** story 
  - There should _usually_ be a Showcase story following the Docs page
  - It should include the Storybook `knobs` decorator (or possibly `controls` in the future)
    - Most props should be added as knobs – for some props it may make more sense to use a `select` knob with predefined options that demonstrate common use cases
    - In some cases, `children` can be connected to a `select` knob, again to demonstrate common usage patterns
    - Props should not be included in the knobs if it doesn't help the audience to understand how to use the component
  - It should include the `<CodeViewer>` Paprika storybook helper component

- **Variations** story 
  - There should _often_ be a Variations story that will display different visual permutations of the component at a glance
  - It may compose other "Examples" stories if it makes maintenance simpler
  - If it does _not_ use composition it may utilize the `<ExampleStory>` helper to include a "Source" link in the header
  - It may be useful to reuse this story in `Backyard/Tests/Screener` for regression coverage with Screener

- **Examples** stories
  - There should _usually_ be some Examples stories that can demonstrate more complex use cases than in the README or Docs page
  - They may also be used to illustrate best practices and offer helpful "recipes"
  - Each Example story must be isolated in its own `js` file, in the `/stories/Examples` folder
  - They must use the `<ExampleStory>` helper:
    - Not in the individual `js` files, but in `*.examples.stories.js`
    - With `component` and `fileName` props required to include a "source" link to the GitHub source in the header
  - They should use `<StoryHeading>` and `common.styles` helpers where appropriate

- **Backyard** 
  - The Backyard folder is a catch-all for stories that the typical audience should not care about.
  - May include:
    - Cypress test stories
    - Screener test stories
    - Manual test stories 
    - Edge cases
    - Development sandbox
    - Stories specifically for the [Starling Design System site](https://design.wegalvanize.com/)
  - Cypress tests should **ONLY** use test stories and utilize permalinks (with an `id` attribute attached to the default export in `*.tests.stories.js`.


### Component Categories

The information architecture of the main storybook navigation includes categories for all components.  This is specified in `storybook/storyTree.js` and new components need to be added to the data structure in that file.

In stories this can be used something like this:
	`import { getStoryName } from  "storybook/storyTree";`
	`const  storyName  =  getStoryName("Popover");`


### File System

`Component.stories.js`
	ShowcaseStory
	VariationsStory
`Component.stories.mdx`
	Docs page
`Component.examples.stories.js`
	Examples folder
	`export default { title: '${storyName}/Examples' }`
`Component.tests.stories.js`
		`export default { title: '${storyName}/Backyard/Tests' }`
`Component.backyard.stories.js;`
	probably:
	`export default { title: '${storyName}/Backyard/Sandbox' }`

Each story should be in its own file, in the `stores/Examples` folder

styles - `Component.stories.styles.js` (Button)

helpers - `Component.stories.helpers.js` (Sortable)
	- but shared code is usually best to copy/paste (depends if it helps/distracts with understanding)
	- probably can use a `styles.js` instead, or a common helper


### Common Helpers

- `storybook/assets/storyParameters.js`
	- The following can be imported and used directly or extended as story parameters for consistency
		- `storyParameters
		- `docsStoryParameters
		- `showcaseStoryParameters
		- `variationsStoryParameters
		- `exampleStoryParameters
		- `testStoryParameters

- `storybook/assets/common.styles.js`
	- `<Story>`
	- `<CenteredStory>`
	- `<Rule>`
	- `<Big>`
	- `<Small>`
	- `<Tagline>`
	- `<Gap>` : `<Gap.Large>` / `<Gap.Small>` / `<Gap.Inline>`
	- `repeat(num, fn)`
	- `breaklines(num)`
	
- `storybook/components`
	- `<CodeViewer>`
	- `<ExampleStory>`
	- `<Resizer>`
	- `<StoryHeading>`


### Good Examples

The following can serve as a reference when creating new stories.  There's a good chance this list is already out of date, but was up-to-date Jan 14, 2021.

#### Small
- Heading
- RawButton
- Button
- Toast
- ResizeDetector

#### Medium
- Popover
- FormElement
- Panel

#### Weirdos
- Icon
- L10n
- helpers
- stylers
- tokens
