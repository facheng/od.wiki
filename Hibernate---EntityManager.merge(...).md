

DefaultMergeEventListener.java

    protected void entityIsDetached(SaveOrUpdateEvent event) {

		LOG.trace( "Updating detached instance" );

		if ( event.getSession().getPersistenceContext().isEntryFor( event.getEntity() ) ) {
			//TODO: assertion only, could be optimized away
			throw new AssertionFailure( "entity was persistent" );
		}

		Object entity = event.getEntity();

		EntityPersister persister = event.getSession().getEntityPersister( event.getEntityName(), entity );

		event.setRequestedId(
				getUpdateId(
						entity, persister, event.getRequestedId(), event.getSession()
				)
		);

		performUpdate( event, entity, persister );

	}


DefaultMergeEventListener.java

    public void onMerge(MergeEvent event, Map copiedAlready) throws HibernateException {
    ......
    switch ( entityState ) {
	case DETACHED:
		entityIsDetached( event, copyCache );
		break;
	case TRANSIENT:
		entityIsTransient( event, copyCache );
		break;
	case PERSISTENT:
		entityIsPersistent( event, copyCache );
		break;
	default: //DELETED
		throw new ObjectDeletedException("deleted instance passed to merge",								null,getLoggableName( event.getEntityName(), entity ));
	}
    ......
    }


    private void saveTransientEntity(
			Object entity,
			String entityName,
			Serializable requestedId,
			EventSource source,
			Map copyCache) {
		//this bit is only *really* absolutely necessary for handling
		//requestedId, but is also good if we merge multiple object
		//graphs, since it helps ensure uniqueness
		if ( requestedId == null ) {
			saveWithGeneratedId( entity, entityName, copyCache, source, false );
		}
		else {
			saveWithRequestedId( entity, requestedId, entityName, copyCache, source );
		}
	}