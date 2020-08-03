![CAWeb Logo](https://user-images.githubusercontent.com/13723805/29735384-6c10ea28-89ad-11e7-9484-6fc0e1416d8f.png)

The CAWeb Theme is a WordPress Theme developed by the California Department of Technology and integrates the [California State Template](https://github.com/Office-of-Digital-Innovation/California-State-Template/). CAWeb strives to adhere to the [WordPress Coding Standards](https://make.wordpress.org/core/handbook/best-practices/coding-standards/) as much as possible. Several tools are included with the CAWeb Theme to help facilitate WordPress Coding Standards enforcement.  

**Required Tools:**  
* [NPM](https://www.npmjs.com/)
  - [GULP](https://gulpjs.com/), used to compile SCSS/JS files.
* [Composer](https://getcomposer.org/)  
  - [WPCS](https://github.com/WordPress/WordPress-Coding-Standards), used to enforce WordPress Coding Standards.  

**WordPress Code Enforcement**  
CAWeb utilizes [WPCS](https://github.com/WordPress/WordPress-Coding-Standards) to enforce [WordPress Coding Standards](https://make.wordpress.org/core/handbook/best-practices/coding-standards/). For information on how to enforce standards, see [here](https://github.com/Danny-Guzman/CAWeb/wiki/Enforce-WPCS).
1. Make sure [composer](https://getcomposer.org/) is installed. From a terminal, run `composer --version`  
2. From a terminal, in the projects root directory, run `composer install`
3. Make sure wpcs is installed. From a terminal, in the projects root directory, run `.\vendor\bin\phpcs --version`
4. (Optional) Check if php-cs-fixer is installed. From a terminal, in the projects root directory, run `.\vendor\bin\php-cs-fixer --version`  

**Compiling CSS/JS**  
CAWeb utilizes [GULP](https://gulpjs.com/) to compile all CSS & JS files for the theme. For more CAWeb Theme gulp tasks, see [here](https://github.com/Danny-Guzman/CAWeb/wiki/GULP).
1. Make sure [npm](https://docs.npmjs.com/downloading-and-installing-node-js-and-npm) is installed. From a terminal, run `npm -v`  
2. From a terminal, in the projects root directory, run `npm install`
3. Make sure gulp is installed. From a terminal, in the projects root directory, run `gulp -v`
4. To build all CSS & JS files, from a terminal in the projects root directory, run `gulp build`  

**Contribute / Collaborate**  
Fork this theme  
Create your changes  
Test your changes  
Submit a pull request  

**Sources**  
[WordPress Minimum Requirements](https://wordpress.org/about/requirements/)  
[WordPress Coding Standards](https://make.wordpress.org/core/handbook/best-practices/coding-standards/).
