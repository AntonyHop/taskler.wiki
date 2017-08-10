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

><?php
>/**
>* Created by PhpStorm.
> * User: 2
> * Date: 01.07.2016
> * Time: 12:54
> */
>
>//CONTROLLER SETTINGS
>define("CONTROLLER_PREFIX","_con");
>define("HOME_CONTROL","main".CONTROLLER_PREFIX);
>define("CONTROLLER","controller");
>//MODEL SETTINGS

>define("MODEL_PREFIX","_mod");
>define("MODEL","model");
>//DB SETUP
>define("DBHOST","mysql.hostinger.com.ua");
>define("DB_USERNAME","u747255115_root");
>define("DB_PASSWORT","B2FqIebbM2d1");
>define("DB_NAME","u747255115_db");
>//tpl_setup
>define("TPL_FOLDER", "tpl");
