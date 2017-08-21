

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


    protected void entityIsDetached(MergeEvent event, Map copyCache) {
    ......
        if ( result == null ) {
			//TODO: we should throw an exception if we really *know* for sure
			//      that this is a detached instance, rather than just assuming
			//throw new StaleObjectStateException(entityName, id);

			// we got here because we assumed that an instance
			// with an assigned id was detached, when it was
			// really persistent
			entityIsTransient( event, copyCache );
		}
		else {
			( (MergeContext) copyCache ).put( entity, result, true ); //before cascade!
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