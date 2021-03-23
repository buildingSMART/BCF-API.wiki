```
A list of changes to be discussed and finalised in the November 2020 virtual hackathon. 
```

# New Concepts and Semantic Changes

## Topic Identifiers

Servers are required to return human-friendly project identifiers for each topic in addition to the topic GUID. 

## Per-Entity Authorization 

Must include all possible user choices for enumerated fields including the current value. 

# Changed Services 

## GET Project Extension Service

1. `project_actions` enumeration no longer includes `updateProjectExtensions` - project extensions should be updated using the Server's user interface. 
2. Typo fix: ~`updateDocumentServices`~ corrected to `updateDocumentReferences` in the `topic_actions` enumeration 

## GET Topics Service

1. Added filters - `priority` and `server_id` 
2. Added sort parameter - `server_id`
3. Returned topics must include a `server_id`
3. Topic `index` is deprecated and will be removed in the next major release

## POST Topic Service

1. Clients can provide a desired `guid`
2. Returned topic must include a `server_id`
3. Topic `index` is deprecated and will be removed in the next major release

## GET Topic Service

1. Returned topic must include a `server_id`
2. Topic `index` is deprecated and will be removed in the next major release

## PUT Topic Service

1. Returned topic must include a `server_id`
2. Topic `index` is deprecated and will be removed in the next major release

## All Comment Services

Comment text should not be empty [#196](https://github.com/buildingSMART/BCF-XML/issues/196)

## POST Comment Service

Clients can provide a desired `guid`

## POST Viewpoint Service

1. Clients can provide a desired `guid`
2. Direction must not be a zero vector
3. Clarify ClippingPlane Direction [#193](https://github.com/buildingSMART/BCF-XML/issues/193)

## All Document Reference Services

In GET, POST and PUT Document References the `url` and the `document_guid` fields are mutually exclusive.

## POST Document Reference Service

The `url` and the `document_guid` fields are mutually exclusive.

## POST Document Reference Service

The `url` and the `document_guid` fields are mutually exclusive.

### Topic Event Service

_GET **Topics** events_ and _GET **Topic** events_ services can return additional `stage_added` `stage_updated` and `stage_removed` events.

# Added Services

## DELETE 'Object' Services

1. DELETE Topic Service - deletes a single topic
2. DELETE Comment Service - deletes a single comment.
3. DELETE Viewpoint Service - deletes a single viewpoint.

## GET Project Files Information Service 
User friendly listing of _Project Files_ to streamline the association of topics and models  

## GET Snapshot Thumbnail Service 
As proposed in [BCF-XML/#186](https://github.com/buildingSMART/BCF-XML/issues/186) as service that would allow clients to request a snapshot thumbnail from the server

# Services Deleted

1. Versions Service
2. Authentication Services

Both have Moved under the Open CDE API Foundations. 

--- 
#### Open CDE APIs Foundations
1. Binary file Uploads
2. Difference Between `null` and Empty Lists