Create Object Manager
---------------------

Because zf-doctrine-audit requires it's own Object Manager the first step for installation is creating second object manager.  A good guide for doing it is found at [blog.tomhanderson.com](http://blog.tomhanderson.com/2016/03/zf2-doctrine-configure-second-object.html).

Your second object manager may exist on the same database as your target entities.  Because the entities it is responsible for are not on the default object manager both may exist and flush independently.  Optionally you may have a separate database or host for zf-doctrine-audit.


Basic Configuration
-------------

Copy `zf-doctrine-audit/config/zf-doctrine-audit.global.php.dist` to your project's autoload directory and rename to `zf-doctrine-audit.global.php`.  Ensure the `target_object_manager` is configured for your the entities you wish to audit.  Ensure `audit_object_manager` is configured for the new object manager you created.  Adjust the `audit_table_name_` `prefix` and `suffix`.  If you are only using one database then you must specify a `prefix` or `suffix`.

Edit the `entities` array in the config file with a list of the entities you're going to audit.  For now you may just specify the entity names:

```php
'entities' => [
    'Db\Entity\Artist' => array(),
    'Db\Entity\Album' => array(),
];
```

See [Configuration](Configuration) for more information on the other configuration options.


Audit Schema
-------------------

The tools provided by [`doctrine/doctrine-orm-module`](https://github.com/doctrine/DoctrineModule) work only on the default object manager so `zf-doctrine-audit` has it's own schema-tool.  Before continuing your target object manager database must have all the tables in the schema in the database.

This command will dump the schema diff for the audit object manager.  It does not act directly on the database.
```sh
php index.php zf-doctrine-audit:schema-tool:update
```

If you are comfortable with the schema this tool creates then run it on your audit database:
```
php index.php zf-doctrine-audit:schema-tool:update > audit_schema.sql
mysql -u audit -p123 audit < audit_schema.sql
```

Fixtures
--------

zf-doctrine-audit has four fixture tables which store information about the target and audit databases.  Before you start auditing you must create your fixtures.  This command does act directly on the audit database.

```php
php index.php zf-doctrine-audit:data-fixture:import
```

Whoops
------

If you make a mistake in the process outlined on this page just drop your audit database, recreate, and start again.  None of the steps here act on your target database.