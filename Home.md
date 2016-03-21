zf-doctrine-audit
=================

Auditing for Doctrine entities has been a task of logging for years.  The fine project [simplethings/entity-audit-bundle](https://github.com/simplethings/EntityAudit) was the first entity logging for Doctrine I encountered.  They call it 
an auditor but browsing the audit log is rather difficult.

The approach zf-doctrine-audit uses is to leverage a second entity manager to create auditing through real Doctrine entities.  This approach allows you to traverse the audit entities in the same way you use Doctrine entities already.

There is a path for target schema changes by disabling fields while keeping their audit history.  
