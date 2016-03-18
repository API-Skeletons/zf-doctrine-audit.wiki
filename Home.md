zf-doctrine-audit
=================

Auditing for Doctrine entities has been a task of logging for years.  The fine project [simplethings/entity-audit-bundle](https://github.com/simplethings/EntityAudit) was the first entity logging for Doctrine I encountered.  They call it 
an auditor but browsing the audit log is rather difficult.

The approach zf-doctrine-audit uses is to leverage a second entity manager to create auditing through real Doctrine entities.  This approach allows you to traverse the audit entities in the same way you use Doctrine entities already.


A little history
----------------
 
Originally this project was a fork of SimpleThings before it was a Symfony bundle.  A new tool, SoliantEntityAudit was created in 2012 to work like SimpleThings for Zend Framework 2.  This was forked to zf-doctrine-audit and refactored top to bottom in 2016.


Download Composer
-----------------

Run this in your terminal to get the latest Composer version:
```
curl -sS https://getcomposer.org/installer | php 
```
Or if you don't have curl:
```
php -r "readfile('https://getcomposer.org/installer');" | php
```
This installer script will simply check some php.ini settings, warn
you if they are set incorrectly, and then download the latest composer.phar in the current directory.

For composer documentation, please refer to [getcomposer.org](https://getcomposer.org/)


Configure Zend Framework 2 Module
---------------------------------

```php
composer require "api-skeletons/zf-doctrine-audit": "^1.0"
```

Add to `config/application.config.php`:
```php
return array(
    'modules' => array(
        'ZF\\Doctrine\\Audit'
        ...
    ),
```


Continue to  [Configuration](Configuration)
