zf-doctrine-audit
=================

Auditing for Doctrine entities has been a task of logging for years.  The fine project [simplethings/entity-audit-bundle](https://github.com/simplethings/EntityAudit) was the first entity logging for Doctrine I encountered.  They call it 
an auditor but browsing the audit log is rather difficult.

The approach zf-doctrine-audit uses is to leverage a second entity manager to create auditing through real Doctrine entities.  This approach allows you to traverse the audit entities in the same way you use Doctrine entities already.


A little history
----------------
 
Originally this project was a fork of SimpleThings before it was a Symfony bundle.  A new tool, SoliantEntityAudit was created in 2012 to work like SimpleThings for Zend Framework 2.  This was forked to zf-doctrine-audit and refactored top to bottom in 2016.

Continue to [Installation](Installation)