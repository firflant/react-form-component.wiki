## Handling asynchronous API calls

It is highly recommended to add _loading_ prop to a submit button. It blocks users from triggering parallel requests and shows them graphical information that something is happening.

To see a correct implementation of API call, check out this [registration form example](https://codesandbox.io/s/w27zrp9py8).


## Uploading files to Amazon S3.

How to deal with image inputs when using the most popular cloud storage service. Coming soon.


## Creating custom inputs

To create custom widget, compatible with all react-standalone-form feature, use `withFormControl` Higher Order Component. It will wrap your input into neighbor elements, like label, help text and wrapping div responsible for paddings, positioning etc. This HOC also provides various _props_, where following ones are crucial to let input work seamlessly with a react-standalone-form, but you are free to add as lot as you want:

| Prop     | Type       | Description                                                         |
|----------|------------|---------------------------------------------------------------------|
| name     | *string*   | Unique identifier of the field in a form.                           |
| value    | *any*      | Value of the field retrieved from a form state.                     |
| required | *bool*     | Flag that distinguishes the logic for required and optional fields. |
| setValue | *function* | Function that updates the form state.                               |


Usage of updater function must be following: `setValue(name, newValue, required)`, where `newValue` is a new value returned by the input.

Here is a basic functional example of custom input.

```
import React from 'react'
import { withFormControl } from 'react-standalone-form'

const MyCustomInput = ({
  name,
  value,
  required,
  setValue,
}) =>
  <input
    value={value}
    onChange={e => setValue(name, e.target.value, required)}
  />

export default withFormControl(MyCustomInput)
```

For more examples, [check out a code of built-in inputs](https://github.com/frontcraft/react-standalone-form/tree/master/src/default).

### While creating custom inputs, it is good to keep a following rules in mind:

* Make sure that yours component returns a single DOM element. Do not wrap it into `React.Fragment`. It may cause layout issues.
* If you want to use styling of a standard text input, add `form-input` class to an input.