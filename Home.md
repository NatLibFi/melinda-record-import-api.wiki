# **POST /blobs**
1. Authentication is done against external service
1. Authorization is done comparing user groups returned from the authentication service against groups in the import profile. Authorization succeeds if the user belongs to any groups specified in the profile.
1. The blob is written to db and is made available at /blobs/{id}/content. Metadata is available at /blobs/{id}. The state is set to **PENDING_TRANSFORMATION**
# **POST /blobs/<id>**
See **BlobMetadataUpdate** in [api.json](https://github.com/NatLibFi/melinda-record-import-api/blob/master/api.json) on the actions the API does on different operations.