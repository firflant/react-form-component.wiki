_React-standalone-form_ provides some features to compose a form into various layouts, so you do not need to put additional styles. 

### Inline label

By default, field label is displayed above the field. You can move it to left by adding the `inlineLabel` prop to a particular field. Inline label will always have the same width, which is configurable in a [theme](https://github.com/frontcraft/react-standalone-form/wiki/Theming#theme-configuration).

### Fields in one row

To combine multiple fields into one row, put them into `<FormRow>` component. Wrapped fields will be displayed next to another with a proper gap between. On smaller screens they will keep the default column behavior.

### Form action buttons group

Wrap `<FormButton>` and other action buttons into `<FormActions>` component to position them accordingly and move them away from the fields above.

## Examples

[![Edit live example](https://codesandbox.io/static/img/play-codesandbox.svg)](https://codesandbox.io/s/14132o8483?fontsize=14&hidenavigation=1&view=preview)