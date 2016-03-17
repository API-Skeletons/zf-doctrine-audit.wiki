The core classes involved with auditing are registered at bootstrap from the [Module](https://github.com/API-Skeletons/zf-doctrine-audit/blob/master/Module.php#L40).
```php
public function onBootstrap(MvcEvent $e)
{
    $serviceManager = $e->getParam('application')->getServiceManager();
    $serviceManager->get('ZF\Doctrine\Audit\Loader\AuditAutoloader')->register();
    $serviceManager->get('ZF\Doctrine\Audit\Mapping\Driver\AuditDriver')->register();
    $serviceManager->get('ZF\Doctrine\Audit\EventListener\LogRevision')->register();
 }
```

AuditAutoloader
---------------

This class dynamically creates PHP classes for Entities in the audit object manager.  Because every entity managed by an object manager needs an object from which to be managed, this class creates those entity classes as needed.  Uses a `use Zend\Loader\StandardAutoloader`.


AuditDriver
-----------

This is a driver for Doctrine which is registered at run time to the audit object manager.  This driver registers an XML driver for the concrete zf-doctrine-audit classes and registers itself to map the metadata for the entities created by the AuditAutoloader.


LogRevision
-----------

The workhorse for auditing.  This listens to `onFlush` and `postFlush` on the target object manager events and creates the audit record for them.  Because of how this listens it cannot exist on the target object manager and this is why zf-doctrine-audit requires a separate object manager.
