# What's new in BCF API 2.2

## New Concepts and Semantic Changes

### Topic Identifiers

Servers are required to return human-friendly project identifiers for each topic in addition to the topic GUID. 

### Per-Entity Authorization 

Must include all possible user choices for enumerated fields including the current value. 

## Services Changed 

### GET Project Extension Service

1. `project_actions` enumeration no longer includes `updateProjectExtensions` - project extensions should be updated using the Server's user interface. 
2. Typo fix: ~`updateDocumentServices`~ corrected to `updateDocumentReferences` in the `topic_actions` enumeration 

### GET Topics Service

1. Added filters - `priority` and `server_id` 
2. Added sort parameter - `server_id`
3. Returned topics must include a `server_id` 

### POST Topic Service

1. Clients can provide a desired `guid`
2. Returned topic must include a `server_id`

### GET Topic Service

1. Returned topic must include a `server_id`

### PUT Topic Service

1. Returned topic must include a `server_id`

## Services Added

### DELETE Topic Service

### DELETE Comment Service

### DELETE Viewpoint Service

### GET Project Files Information Service

## Services Deleted

### Authentication Services

Moved under the Open CDE API Foundations. 

## Open CDE APIs Foundations

### Binary file Uploads

### Difference Between `null` and Empty Lists