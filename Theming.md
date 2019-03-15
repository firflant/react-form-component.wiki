React-standalone-form has its own default theme provided by `FormThemeProvider`. Any parameter in a theme can be overridden by custom value. See _Default theme structure_ for a reference. To customize your own, pass `theme` prop to theme provider. 

#### Example. Change primary color and input height:
```
<FormThemeProvider theme={{ colors: { accent: 'blue' }, sizes: { inputHeight: 30 } }}>
```

### Default theme structure

```
{
  sizes: {
    inputHeight: 40,
    inputWidth: '100%',
    inputGutterBottom: 30,
    narrowInputWidth: 140,
    inlineLabelWidth: 130,
    borderRadius: 0,
  },
  colors: {
    accent: '#1fc59c',
    inputText: '#3d4348',
    inputBorder: '#e6edf4',
    inputBg: 'white',
    success: '#00a651',
    error: '#e50038',
  },
  typography: {
    inputFontSize: 16,
    labelFontSize: 14,
    labelFontWeight: 'normal',
    helpFontSize: 12,
  },
  breakpoints: {
    xs: 0,
    sm: '768px',
    md: '1000px',
    lg: '1400px',
  },
  textLabels: {
    formInvalid: 'Form contains errors. Check all fields.',
    requiredField: 'This field is required.',
    min5Chars: 'This field should have at least 5 characters.',
    passwordInvalid: 'Password should be at least 6 characters long.',
    emailInvalid: 'This is not a valid email address.',
    urlInvalid: 'This is not a valid URL.',
    phoneInvalid: 'This is not a valid phone number.',
    postCodeInvalid: 'This is not a valid postal code.',
    longTextInvalid: 'Text should be longer than 15 characters.',
    jsonInvalid: 'Enter a valid JSON.',
  },
}
```