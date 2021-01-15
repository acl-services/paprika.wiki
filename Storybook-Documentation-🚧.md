### Pattern for Component Stories

- **Docs** page first (always) with README and a "story"
	- README
	- Usage examples with MDX
	- `<Canvas>` if possible (no state)
	- Explain most commonly used props and use cases
	- Leave more complicated examples for Example stories

- **Showcase** story second (usually) 
	- with knobs decorator
	- `<CodeViewer>`

- **Variations** story third (often)
	- may compose other example stories

- **Examples** stories - recipes, use cases, sample code, best practices, 
	- Use <ExampleStory> component in `.stories.js` with `component` and `fileName` props to include a "source" link to GitHub
	- use <StoryHeading> and `common.styles` helpers

- **Backyard** - dev sandbox / edge cases, manual / cypress / screener tests, starling stories	
	- cypress tests should only use test stories and utilize permalinks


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
