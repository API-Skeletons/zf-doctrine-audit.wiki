The ERD must be expanded to add a Field entity which references the AuditEntity.  The Field will probably be a fixture.  The Field entity will have an entry for each field and column in an audited table.  There will be a reference to the field state of active or inactive with a many to many relationship with Revision.  

When a record is added to the Field entity it will have a status of 'enabled' and a reference to the Revision entity.  This means that as of the referenced revision the state of the Field is enabled.

When a field is removed from an entity it is not desirable to remove the audit record for the field.  So, the field is changed to 'disabled' and a Revision marker is created.  Maybe the status should exist between Revision and Field to mark the status over time.  Removing a Field record is a Bad Thing and should never be done.

This is future work.