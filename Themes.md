## Users
Themes can be changed through the `main field` command `change theme NAME`, where `NAME` is the name of the theme. Available themes are:
* normal
* minitel-magis
* blood-dragon

## Developers

Themes are loaded through the pandorae.js "themes" section.

### CSS
Themes can change the style of index.html DOM elements tagged with the "themeCustom" class. Those styles are put in a JSON object, which in turn is put in an array (the json/themes.json document). Here is the `normal` theme:

```javascript
"theme-name":"normal",
"selected":true,
"theme-author":"GL",
"theme-type":"basic",
"menu-icon":"",
"option-icon":"",
"theme-background":null,
"theme-mask":null,
"fullscreenable":true,
"coreCanvas":{"position":"absolute","display":"block","width":"100%","height":"100%","top":"0px","left":"0px","overflow":"hidden","margin":"auto","padding":"0","cursor":"crosshair","z-index":"3","animation":"fadein 0.7s"},
"screenMachine":{"display":"none"},
"vignette":{"display":"none"},
"core-logo":{"position":"absolute","display":"block","width":"800px","top":"40%","left":"50%","font-family":"'Noto Sans', 'Noto Sans SC', sans-serif","font-weight":"700","letter-spacing":"7px","font-size":"45px","margin-left":"-400px","text-align":"center","pointer-events":"all","-webkit-user-select":"none","-khtml-user-select":"none","-moz-user-select":"none","-ms-user-select":"none","user-select":"none","z-index":"6","animation":"fadein 0.7s","transform":"rotate(0deg) skewX(0deg)"},
"version":{"position":"absolute","display":"block","width":"200px","top":"calc(45% + 20px)","right":"25%","font-size":"0.8em","font-weight":"bolder","pointer-events":"all","-webkit-user-select":"none","-khtml-user-select":"none","-moz-user-select":"none","-ms-user-select":"none","user-select":"none","z-index":"6","animation":"fadein 0.7s","transform":"rotate(0deg) skewX(0deg)"},
"field":{"position":"absolute","width":"80%","top":"50%","left":"50%","margin-left":"-40%","border":"0","pointer-events":"all","font-family":"'Noto Sans', 'Noto Sans SC', sans-serif","letter-spacing":"0.15em","font-variant":"small-caps","font-size":"2.4em","height":"2.5em","text-align":"center","padding":"7px","background":"transparent","color":"#000","z-index":"6","transform":"rotate(0deg) skewX(0deg)","animation":"fadein 0.7s"},
"coreDefW":512,
"coreDefH":512,
"script":"normal"
```

### JS
The last property of the object, script, indicates the name of a .js file (without the .js extension) which has to be loaded as a module. The module needs to start itself upon calling. The blood-dragon theme is a good exemple.

### Document locations
Theme CSS properties need to be added as a new object in the array contained by the json/themes.json file. JS files and potential documents (images/videos/fonts) can be loaded as such. 

### Security issues
Since this is a potential security issue, there is no inbuilt graphic interface to load other themes. If you're building a theme and would like it to be featured, please create a pull request on the main repository.