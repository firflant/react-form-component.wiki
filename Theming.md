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
}
```