![CAWeb Logo](https://user-images.githubusercontent.com/13723805/29735384-6c10ea28-89ad-11e7-9484-6fc0e1416d8f.png)

**To run the PHP_CodeSniffer for WordPress Coding Violations**  
_The following flag can be added when running the PHP_CodeSniffer_  
`--report-file=<file location>` - Outputs the results to a file.

`.\vendor\bin\phpcs <filename>` - Checks a specific file.  
`.\vendor\bin\phpcs *.php` - Checks all PHP files.  
`.\vendor\bin\phpcs ./<directory name>/` - Checks all files in a given directory.  


**To run the PHP Code Beautifier and Fixer**  
`.\vendor\bin\phpcbf <filename>` - Checks a specific file.  
`.\vendor\bin\phpcs ./<directory name>/` - Checks all files in a given directory.  

**To run the PHP CS Fixer**  
_When using this tool please load the config file found in .circleci/caweb.php_cs_  
`--config=.circleci/caweb.php_cs` - Load CAWeb Theme PHP CS Fixer config file.  

`.\vendor\bin\php-cs-fixer <filename>` - Checks a specific file.  
`.\vendor\bin\php-cs-fixer ./<directory name>/` - all files in a given directory.  

**Tools**   
[WPCS w/ PHP_CodeSniffer](https://github.com/WordPress/WordPress-Coding-Standards)  
[PHPCompatibility](https://github.com/PHPCompatibility/PHPCompatibility)  
[PHPCompatibilityWP](https://github.com/PHPCompatibility/PHPCompatibilityWP)  
[PHP CS Fixer](https://github.com/FriendsOfPHP/PHP-CS-Fixer)  

**Sources**  
[PHP_CodeSniffer](https://github.com/squizlabs/PHP_CodeSniffer/wiki)
