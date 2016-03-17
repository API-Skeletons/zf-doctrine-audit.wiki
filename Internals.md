The core classes involved with auditing are registered at bootstrap from the Module.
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