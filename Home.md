# Welcome to the taskler wiki!

### Worked on My MVC Faramework

The core all appliction is a GOD (Global Object Data)
$god = new God($_GET["url"]);
The location god class in lib/God.class.php


God create controllers in controller folder. 
Function index is it main page of controller
If you want using this code you want create config.php and paste this:

<pre>
 \\<?php\\
 //CONTROLLER SETTINGS
 define("CONTROLLER_PREFIX","_con");
 define("HOME_CONTROL","main".CONTROLLER_PREFIX);
 define("CONTROLLER","controller");
 //MODEL SETTINGS
 define("MODEL_PREFIX","_mod");
 define("MODEL","model");
 //DB SETUP
 define("DBHOST","*");
 define("DB_USERNAME","*");
 define("DB_PASSWORT","*");
 define("DB_NAME","*");
 //tpl_setup
 define("TPL_FOLDER", "tpl");
</pre>