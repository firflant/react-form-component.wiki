* [Form](#Form)
* [Inputs](#Inputs)
  * [Checkbox](#Checkbox)
  * [Checkboxes](#Checkboxes)
  * [ImageSelect](#ImageSelect)
  * [ImageUpload](#ImageUpload)
  * [Input](#Input)
  * [MultiFormInput](#MultiFormInput)
  * [MultiImageUpload](#MultiImageUpload)
  * [MultiSelect](#MultiSelect)
  * [Radio](#Radio)
  * [Select](#Select)
  * [Slider](#Slider)
  * [Switch](#Switch)
  * [TextArea](#TextArea)
* [Various](#Various)
  * [FormThemeProvider](#FormThemeProvider)
  * [FormButton](#FormButton)
  * [FormActions](#FormActions)
  * [FormRow](#FormRow)
  * [Combine](#Combine)


## Form

Initiates a form context and stores whole form state. You cannot use any form
components outside of it.

| Prop             | Type          | Description                                |
|------------------|---------------|--------------------------------------------|
| fields           | *array*       | Names of all fields prescribed for a form. |
| required         | *array*       | Names of fields that should be required.   |
| allRequired      | *bool*        | Sets all fields as required.               |
| callbackOnChange | *function*    | Submits a form on each change.             |
| isMultiFormInput | *bool*        | Dedicated prop for the MultiFormInput.     |


## Inputs

### Checkbox

A single checkbox that operates on a boolean value.

[View demo](https://codesandbox.io/s/lllynl7kyq)

| Prop         | Type          | Description                                   |
|--------------|---------------|-----------------------------------------------|
| name         | *string*      | Field identifier unique for a form.           |
| label        | *string*      | Field label.                                  |
| text         | *string*      | Text for checkbox.                            |
| initialValue | *bool/string* | Default value of a field.                     |
| help         | *string*      | Text displayed under a field.                 |
| inlineLabel  | *bool*        | Move label from top to left.                  |
| small        | *bool*        | Makes checkbox text smaller.                  |
| disabled     | *bool*        | Displays a field as disabled.                 |

### Checkboxes

A list of checkboxes, where user can pick many options.

[View demo](https://codesandbox.io/s/lllynl7kyq)

| Prop         | Type       | Description                                      |
|--------------|------------|--------------------------------------------------|
| name         | *string*   | Field identifier unique for a form.              |
| label        | *string*   | Field label.                                     |
| options      | *array*    | Available options: `{ label, value }` or `string`|
| initialValue | *array*    | Default value of a field.                        |
| help         | *string*   | Text displayed under a field.                    |
| inlineLabel  | *bool*     | Move label from top to left.                     |
| small        | *bool*     | Makes checkbox text smaller.                     |
| inline       | *bool*     | Displays all options in one line.                |
| disabled     | *bool*     | Displays a field as disabled.                    |

### ImageSelect

A list of selectable options, where each one is represented by an image and text.

[View demo](https://codesandbox.io/s/6216wm1om3)

| Prop         | Type       | Description                                      |
|--------------|------------|--------------------------------------------------|
| name         | *string*   | Field identifier unique for a form.              |
| label        | *string*   | Field label.                                     |
| options      | *array*    | Available options: `{ image, label, value }`     |
| multiple     | *bool*     | Allow selecting multiple values.                 |
| initialValue | *array*    | Default value of a field.                        |
| help         | *string*   | Text displayed under a field.                    |
| inlineLabel  | *bool*     | Move label from top to left.                     |
| disabled     | *bool*     | Displays a field as disabled.                    |

### ImageUpload

Widget for a single image upload. Displays current image as a thumbnail.

[View demo](https://codesandbox.io/s/5wrp1q801x)

| Prop         | Type          | Description                                   |
|--------------|---------------|-----------------------------------------------|
| name         | *string*      | Field identifier unique for a form.           |
| label        | *string*      | Field label.                                  |
| placeholder  | *string*      | Replaces the word *image* on labels           |
| initialValue | *array*       | Default value of a field.                     |
| help         | *string*      | Text displayed under a field.                 |
| inlineLabel  | *bool*        | Move label from top to left.                  |
| disabled     | *bool*        | Displays a field as disabled.                 |

### Input

A standard input field. Can be one of following types: `text`, `email`,
`password`, `url`, `tel`, `number`, `search`, `file`, `date`, `datetime-local`,
`month`, `week`, `time`, `postcode`.

[View demo](https://codesandbox.io/s/y7qpq8rj4v)

| Prop         | Type          | Description                                   |
|--------------|---------------|-----------------------------------------------|
| name         | *string*      | Field identifier unique for a form.           |
| label        | *string*      | Field label.                                  |
| type         | *string*      | One of types from above. `text` by default.   |
| placeholder  | *string*      | Displayed when value is empty.                |
| initialValue | *array*       | Default value of a field.                     |
| help         | *string*      | Text displayed under a field.                 |
| min          | *number*      | Minimum characters.                           |
| addon        | *node*        | Decorates a field with a symbol, unit etc.    |
| inlineLabel  | *bool*        | Move label from top to left.                  |
| narrow       | *bool*        | Decreases input width                         |
| large        | *bool*        | Increases input height                        |
| disabled     | *bool*        | Displays a field as disabled.                 |

### MultiFormInput

Makes possible to build a nested form structure. Put form into another form to
create a multivalue field group.

[View demo](https://codesandbox.io/s/438j7x33w9)

| Prop               | Type          | Description                             |
|--------------------|---------------|-----------------------------------------|
| name               | *string*      | Field identifier unique for a form.     |
| label              | *string*      | Field label.                            |
| initialValue       | *array*       | Default value of a field.               |
| help               | *string*      | Text displayed under a field.           |
| form               | *elementType* | Another form component.                 |
| moreLabel          | *string*      | Custom label for *add more* button.     |
| moreComponent      | *elementType* | Custom component to be used as a button.|
| moreComponentProps | *object*      | Props for custom component.             |
| inlineLabel        | *bool*        | Move label from top to left.            |

### MultiImageUpload

Allows to upload whole gallery of images.

[View demo](https://codesandbox.io/s/multiimageupload-so6kt)

| Prop               | Type          | Description                             |
|--------------------|---------------|-----------------------------------------|
| name               | *string*      | Field identifier unique for a form.     |
| label              | *string*      | Field label.                            |
| initialValue       | *array*       | Default value of a field.               |
| help               | *string*      | Text displayed under a field.           |
| columns            | *number*      | Maximum amount of columns in grid.      |

### MultiSelect

A multiple select dropdown.

[View demo](https://codesandbox.io/s/2pmvv14nqp)

| Prop         | Type          | Description                                   |
|--------------|---------------|-----------------------------------------------|
| name         | *string*      | Field identifier unique for a form.           |
| label        | *string*      | Field label.                                  |
| options      | *array*    | Available options: `{ label, value }` or `string`|
| placeholder  | *string*      | Displayed when value is empty.                |
| initialValue | *array*       | Default value of a field.                     |
| help         | *string*      | Text displayed under a field.                 |
| addon        | *node*        | Decorates a field with a symbol, unit etc.    |
| inlineLabel  | *bool*        | Move label from top to left.                  |
| narrow       | *bool*        | Decreases input width                         |
| large        | *bool*        | Increases input height                        |
| disabled     | *bool*        | Displays a field as disabled.                 |

### Radio

A list of options, where user can pick only one.

[View demo](https://codesandbox.io/s/jl21lkvl53)

| Prop         | Type       | Description                                      |
|--------------|------------|--------------------------------------------------|
| name         | *string*   | Field identifier unique for a form.              |
| label        | *string*   | Field label.                                     |
| options      | *array*    | Available options: `{ label, value }` or `string`|
| initialValue | *array*    | Default value of a field.                        |
| help         | *string*   | Text displayed under a field.                    |
| inlineLabel  | *bool*     | Move label from top to left.                     |
| small        | *bool*     | Makes radio text smaller.                        |
| inline       | *bool*     | Displays all options in one line.                |
| disabled     | *bool*     | Displays a field as disabled.                    |

### Select

A select dropdown, where user can pick only one option.

| Prop         | Type       | Description                                      |
|--------------|------------|--------------------------------------------------|
| name         | *string*   | Field identifier unique for a form.              |
| label        | *string*   | Field label.                                     |
| options      | *array*    | Available options: `{ label, value }` or `string`|
| initialValue | *array*    | Default value of a field.                        |
| help         | *string*   | Text displayed under a field.                    |
| inlineLabel  | *bool*     | Move label from top to left.                     |
| small        | *bool*     | Makes radio text smaller.                        |
| inline       | *bool*     | Displays all options in one line.                |
| disabled     | *bool*     | Displays a field as disabled.                    |

### Slider

A range input where user chooses a value by moving a dot on a trail.

[View demo](https://codesandbox.io/s/o764r3mxxy)

| Prop         | Type       | Description                                      |
|--------------|------------|--------------------------------------------------|
| name         | *string*   | Field identifier unique for a form.              |
| label        | *string*   | Field label.                                     |
| min          | *number*   | Minimal value.                                   |
| max          | *number*   | Maximal value.                                   |
| step         | *number*   | Interval between available values.               |
| unit         | *string*   | Displayed unit.                                  |
| initialValue | *array*    | Default value of a field.                        |
| help         | *string*   | Text displayed under a field.                    |
| inlineLabel  | *bool*     | Move label from top to left.                     |
| disabled     | *bool*     | Displays a field as disabled.                    |

### Switch

A single switcher that can be a visual alternative for checkbox. Operates on a
boolean value.

[View demo](https://codesandbox.io/s/9oml9y962w)

| Prop         | Type          | Description                                   |
|--------------|---------------|-----------------------------------------------|
| name         | *string*      | Field identifier unique for a form.           |
| label        | *string*      | Field label.                                  |
| text         | *string*      | Text for a switch.                            |
| initialValue | *bool/string* | Default value of a field.                     |
| help         | *string*      | Text displayed under a field.                 |
| inlineLabel  | *bool*        | Move label from top to left.                  |
| small        | *bool*        | Makes switch text smaller.                    |
| disabled     | *bool*        | Displays a field as disabled.                 |

### TextArea

Multiple rows input for entering longer paragraphs of text.

[View demo](https://codesandbox.io/s/rw5lm3nz5m)

| Prop         | Type          | Description                                   |
|--------------|---------------|-----------------------------------------------|
| name         | *string*      | Field identifier unique for a form.           |
| label        | *string*      | Field label.                                  |
| rows         | *number*      | Initial amount of rows.                       |
| placeholder  | *string*      | Displayed when value is empty.                |
| initialValue | *array*       | Default value of a field.                     |
| help         | *string*      | Text displayed under a field.                 |
| addon        | *node*        | Decorates a field with a symbol, unit etc.    |
| min          | *number*      | Minimum characters.                           |
| inlineLabel  | *bool*        | Move label from top to left.                  |
| narrow       | *bool*        | Decreases input width                         |
| large        | *bool*        | Increases input height                        |
| disabled     | *bool*        | Displays a field as disabled.                 |


## Various

### FormThemeProvider

A wrapper to entire app that provides default theme context, that can be overridden with custom values. 

See [Theming section](https://github.com/frontcraft/react-standalone-form/wiki/Theming).


| Prop         | Type          | Description                                   |
|--------------|---------------|-----------------------------------------------|
| theme        | *object*      | Overrides for default theme                   |

### FormButton

A button to submit current form state.

[View demo](https://codesandbox.io/s/0x2p6zm37w)

| Prop         | Type          | Description                                   |
|--------------|---------------|-----------------------------------------------|
| callback     | *string*      | Callback function to submit a form            |
| component    | *elementType* | Custom component to be used as a button.      |
| loading      | *bool*        | Puts button into loading state.               |
| reset        | *bool*        | Resets all form values after submit.          |

### FormActions

A wrapper for form action buttons that puts them in one line and set additional
whitespace.

### FormRow

A wrapper to put few form items into one line.

### Combine

Combines multiple inputs and eg. a button into condensed composition.