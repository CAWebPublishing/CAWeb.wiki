There are several gulp tasks available in the theme.

**gulp Commands**  
**_The following commands allow for 2 parameters_**  
`--dev` - Builds files unminified.  
`--prod`- Builds minified files.   

`gulp frontend-css` - Builds individual cagov-version-colorscheme files. Main CSS file loaded when State CDN  option is not enabled.

`gulp cdn-css` - Builds individual cdn-version CSS files. Main CSS file loaded when State CDN option is enabled. These are the custom styles not provided by the State CDN Portal.

`gulp bootstrap-css` - Builds admin bootstrap CSS file. This CSS file is used to style the CAWeb Theme administrative menus only.

`gulp admin-js` - Builds admin JS file. This JS file is used on the CAWeb Theme administrative menus only.

`gulp caweb-js` - Builds individual caweb-version JS files. Main JS file loaded when State CDN option is not enabled.

`gulp frontend-js` - Builds frontend JS file. Main JS file loaded when State CDN option is enabled. These are the custom scripts not provided by the State CDN Portal.

`gulp a11y-js` - Builds a11y JS file. JS file loaded to correct several ADA related issues.

`gulp bootstrap-js` - Builds admin bootstrap JS file. This JS file is used to enable bootstrap scripts in the CAWeb Theme administrative menus only.

`gulp customizer-js` - Builds theme customizer and theme customizer control JS file. These JS files are loaded when using the WordPress Appearance->Customize feature.

`gulp build` - Builds all of the CSS & JS theme asset files. 

**_The following commands allow for 1 parameter. If parameter is not passed then all PHP files will be beautified._**  
`--file` - HTML/PHP file to beautify.  

`gulp beautify` - Beautify specific file if parameter is passed, otherwise beautify all PHP files.

**_The following commands do not accept parameters._**  
`gulp dev` - Builds all of the CSS & JS theme asset files unminified.  
`gulp prod` - Builds all of the CSS & JS theme asset files minified. 

To view all gulp tasks, run `gulp --tasks`  

![caweb gulp tasks](https://raw.githubusercontent.com/wiki/Danny-Guzman/CAWeb/imgs/gulp-tasks.png)
