# Welcome to the taskler wiki!

## Worked on My MVC Faramework

The core all appliction is a GOD (Global Object Data)
<p>$god = new God($_GET["url"]);</p>
<p>The location god class in lib/God.class.php<p>

<p>
God create controllers in controller folder. 
Function index is it main page of controller
</p>

<p>If you want using this code you want create config.php and paste this:</p>
<code>
<?php
//CONTROLLER SETTINGS
define("CONTROLLER_PREFIX","_con");
define("HOME_CONTROL","main".CONTROLLER_PREFIX);
define("CONTROLLER","controller");
//MODEL SETTINGS

define("MODEL_PREFIX","_mod");
define("MODEL","model");

//DB SETUP
define("DBHOST","localdost");
define("DB_USERNAME","user");
define("DB_PASSWORT","pass");
define("DB_NAME","db-name");
//tpl_setup
define("TPL_FOLDER", "tpl");

</code>

