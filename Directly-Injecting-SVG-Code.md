```pug
- 
  var profileLogo = '<file-svg src="../../assets/images/logo.svg" />',
    blimpGraphic = '<file-svg src="../../assets/images/blimp.svg" />';
```

The above strings must be wrapped in single quotes. If wrapped in double quotes, then the pug loader cannot parse the code and won't perform the compilation due to the raw SVG code containing double quotes by default. 

![Screenshot](https://www.dl.dropboxusercontent.com/s/q82xh8fh759ipgm/Screenshot%202019-03-14%2016.16.11.png)