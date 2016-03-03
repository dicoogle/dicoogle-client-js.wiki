# Dicoogle Client API

## Classes

<dl>
<dt><a href="#DicoogleAccess">DicoogleAccess</a></dt>
<dd></dd>
</dl>

## Members

<dl>
<dt><a href="#PATH">PATH</a></dt>
<dd><p>The path to the directory to watch. type: string</p>
</dd>
<dt><a href="#ZIP">ZIP</a></dt>
<dd><p>Whether to index zip files. type: boolean</p>
</dd>
<dt><a href="#EFFORT">EFFORT</a></dt>
<dd><p>The percentage of indexation effort (from 0 to 100). type: number</p>
</dd>
<dt><a href="#INDEX_THUMBNAIL">INDEX_THUMBNAIL</a></dt>
<dd><p>Whether to index thumbnails. type: boolean</p>
</dd>
<dt><a href="#THUMBNAIL_SIZE">THUMBNAIL_SIZE</a></dt>
<dd><p>The size of generated thumbnails in pixels. type: number</p>
</dd>
<dt><a href="#WATCHER">WATCHER</a></dt>
<dd><p>Listen for changes in the directory for automatic indexation. type: boolean</p>
</dd>
</dl>

## Constants

<dl>
<dt><a href="#Endpoints">Endpoints</a> : <code>enum</code></dt>
<dd><p>Web service endpoints</p>
</dd>
<dt><a href="#IndexerSettings">IndexerSettings</a> : <code>enum</code></dt>
<dd><p>Indexer settings fields</p>
</dd>
</dl>

## Functions

<dl>
<dt><a href="#serviceRequest">serviceRequest(method, uri, qs, callback, [token], [mimeType], [formData])</a></dt>
<dd><p>Adapter to legacy service request API.
Send a REST request to the service</p>
</dd>
</dl>

## Typedefs

<dl>
<dt><del><a href="#SearchOptions">SearchOptions</a> : <code>Object</code></del></dt>
<dd></dd>
<dt><a href="#SearchOutcome">SearchOutcome</a> : <code>Object</code></dt>
<dd></dd>
<dt><a href="#SearchDIMOutcome">SearchDIMOutcome</a> : <code>Object</code></dt>
<dd></dd>
<dt><a href="#SearchStudyResult">SearchStudyResult</a> : <code>Object</code></dt>
<dd></dd>
<dt><a href="#SearchSeriesResult">SearchSeriesResult</a> : <code>Object</code></dt>
<dd></dd>
<dt><a href="#SearchImageResult">SearchImageResult</a> : <code>Object</code></dt>
<dd></dd>
<dt><a href="#TaskInfo">TaskInfo</a> : <code>Object</code></dt>
<dd></dd>
<dt><del><a href="#DicoogleClientOptions">DicoogleClientOptions</a> : <code>Object</code></del></dt>
<dd><p>Object type for containing Dicoogle client options.</p>
</dd>
</dl>

<a name="DicoogleAccess"></a>
## DicoogleAccess
**Kind**: global class  

* [DicoogleAccess](#DicoogleAccess)
    * [.search(query, [options], callback)](#DicoogleAccess+search)
    * [.searchDIM(query, [options], callback)](#DicoogleAccess+searchDIM)
    * [.dump(uid, [provider], callback)](#DicoogleAccess+dump)
    * [.getProviders([type], callback)](#DicoogleAccess+getProviders)
    * [.getQueryProviders(callback)](#DicoogleAccess+getQueryProviders)
    * [.getIndexProviders(callback)](#DicoogleAccess+getIndexProviders)
    * [.getStorageProviders(callback)](#DicoogleAccess+getStorageProviders)
    * [.getStorageServiceStatus(callback)](#DicoogleAccess+getStorageServiceStatus)
    * [.getQueryRetrieveServiceStatus(callback)](#DicoogleAccess+getQueryRetrieveServiceStatus)
    * [.getRunningTasks(callback)](#DicoogleAccess+getRunningTasks)
    * [.closeTask(uid, callback)](#DicoogleAccess+closeTask)
    * [.stopTask(uid, callback)](#DicoogleAccess+stopTask)
    * [.index(uri, [provider], callback)](#DicoogleAccess+index)
    * [.unindex(uri, [provider], callback)](#DicoogleAccess+unindex)
    * [.remove(uri, callback)](#DicoogleAccess+remove)
    * [.getVersion(callback)](#DicoogleAccess+getVersion)
    * [.getToken()](#DicoogleAccess+getToken) ⇒ <code>string</code>
    * [.setToken(token)](#DicoogleAccess+setToken)
    * [.isAuthenticated()](#DicoogleAccess+isAuthenticated) ⇒ <code>boolean</code>
    * [.getUsername()](#DicoogleAccess+getUsername) ⇒ <code>string</code>
    * [.getRoles()](#DicoogleAccess+getRoles) ⇒ <code>Array.&lt;string&gt;</code>
    * [.login(username, password, [callback])](#DicoogleAccess+login)
    * [.logout([callback])](#DicoogleAccess+logout)
    * [.getIndexerSettings([field], callback)](#DicoogleAccess+getIndexerSettings)
    * [.setIndexerSettings(field, value, callback)](#DicoogleAccess+setIndexerSettings)
    * [.request(method, uri, [options], callback)](#DicoogleAccess+request)
    * [.getBase()](#DicoogleAccess+getBase) ⇒ <code>string</code>

<a name="DicoogleAccess+search"></a>
### dicoogleAccess.search(query, [options], callback)
Perform a text query.

**Kind**: instance method of <code>[DicoogleAccess](#DicoogleAccess)</code>  

| Param | Type | Description |
| --- | --- | --- |
| query | <code>string</code> | text query |
| [options] | <code>[SearchOptions](#SearchOptions)</code> | a hash of options related to the search |
| callback | <code>function</code> | the callback function providing the outcome |

<a name="DicoogleAccess+searchDIM"></a>
### dicoogleAccess.searchDIM(query, [options], callback)
Perform a text query with DIM-formatted outcome.

**Kind**: instance method of <code>[DicoogleAccess](#DicoogleAccess)</code>  

| Param | Type | Description |
| --- | --- | --- |
| query | <code>string</code> | text query |
| [options] | <code>[SearchOptions](#SearchOptions)</code> | a hash of options related to the search |
| callback | <code>function</code> | the callback function providing the outcome |

<a name="DicoogleAccess+dump"></a>
### dicoogleAccess.dump(uid, [provider], callback)
Retrieve an image's meta-data (perform an information dump)

**Kind**: instance method of <code>[DicoogleAccess](#DicoogleAccess)</code>  

| Param | Type | Description |
| --- | --- | --- |
| uid | <code>string</code> | the SOP instance UID |
| [provider] | <code>string</code> &#124; <code>Array.&lt;string&gt;</code> | a list of provider plugins |
| callback | <code>function</code> | the callback function |

<a name="DicoogleAccess+getProviders"></a>
### dicoogleAccess.getProviders([type], callback)
Retrieve a list of provider plugins

**Kind**: instance method of <code>[DicoogleAccess](#DicoogleAccess)</code>  

| Param | Type | Description |
| --- | --- | --- |
| [type] | <code>string</code> | the type of provider ("query", "index", ...) - defaults to "query" |
| callback | <code>function</code> | the callback function |

<a name="DicoogleAccess+getQueryProviders"></a>
### dicoogleAccess.getQueryProviders(callback)
Retrieve a list of query provider plugins

**Kind**: instance method of <code>[DicoogleAccess](#DicoogleAccess)</code>  

| Param | Type | Description |
| --- | --- | --- |
| callback | <code>function</code> | the callback function |

<a name="DicoogleAccess+getIndexProviders"></a>
### dicoogleAccess.getIndexProviders(callback)
Retrieve a list of index provider plugins

**Kind**: instance method of <code>[DicoogleAccess](#DicoogleAccess)</code>  

| Param | Type | Description |
| --- | --- | --- |
| callback | <code>function</code> | the callback function |

<a name="DicoogleAccess+getStorageProviders"></a>
### dicoogleAccess.getStorageProviders(callback)
Retrieve a list of storage interface plugins

**Kind**: instance method of <code>[DicoogleAccess](#DicoogleAccess)</code>  

| Param | Type | Description |
| --- | --- | --- |
| callback | <code>function</code> | the callback function |

<a name="DicoogleAccess+getStorageServiceStatus"></a>
### dicoogleAccess.getStorageServiceStatus(callback)
Obtain information about the DICOM Storage service.

**Kind**: instance method of <code>[DicoogleAccess](#DicoogleAccess)</code>  

| Param | Type | Description |
| --- | --- | --- |
| callback | <code>function</code> | the callback function |

<a name="DicoogleAccess+getQueryRetrieveServiceStatus"></a>
### dicoogleAccess.getQueryRetrieveServiceStatus(callback)
Obtain information about the DICOM Query/Retrieve service.

**Kind**: instance method of <code>[DicoogleAccess](#DicoogleAccess)</code>  

| Param | Type | Description |
| --- | --- | --- |
| callback | <code>function</code> | the callback function |

<a name="DicoogleAccess+getRunningTasks"></a>
### dicoogleAccess.getRunningTasks(callback)
Obtain information about Dicoogle's running (or terminated) tasks.

**Kind**: instance method of <code>[DicoogleAccess](#DicoogleAccess)</code>  

| Param | Type | Description |
| --- | --- | --- |
| callback | <code>function</code> | the callback function |

<a name="DicoogleAccess+closeTask"></a>
### dicoogleAccess.closeTask(uid, callback)
Close a terminated task from the list of tasks.

**Kind**: instance method of <code>[DicoogleAccess](#DicoogleAccess)</code>  

| Param | Type | Description |
| --- | --- | --- |
| uid | <code>string</code> | the task's unique ID |
| callback | <code>function</code> | the callback function |

<a name="DicoogleAccess+stopTask"></a>
### dicoogleAccess.stopTask(uid, callback)
Request that a task is stopped.

**Kind**: instance method of <code>[DicoogleAccess](#DicoogleAccess)</code>  

| Param | Type | Description |
| --- | --- | --- |
| uid | <code>string</code> | the task's unique ID |
| callback | <code>function</code> | the callback function |

<a name="DicoogleAccess+index"></a>
### dicoogleAccess.index(uri, [provider], callback)
Request a new indexation task over a given URI. The operation is recursive, indexing anything in the URI's endpoint.

**Kind**: instance method of <code>[DicoogleAccess](#DicoogleAccess)</code>  

| Param | Type | Description |
| --- | --- | --- |
| uri | <code>string</code> &#124; <code>Array.&lt;string&gt;</code> | a URI or array of URIs representing the root resource of the files to be indexed |
| [provider] | <code>string</code> &#124; <code>Array.&lt;string&gt;</code> | a provider or array of provider names in which the indexation will carry out, all by default |
| callback | <code>function</code> | the function to call when the task is successfully issued |

<a name="DicoogleAccess+unindex"></a>
### dicoogleAccess.unindex(uri, [provider], callback)
Request that the file at the given URI is unindexed. The operation, unlike index(), is not recursive.

**Kind**: instance method of <code>[DicoogleAccess](#DicoogleAccess)</code>  

| Param | Type | Description |
| --- | --- | --- |
| uri | <code>string</code> &#124; <code>Array.&lt;string&gt;</code> | a URI or array of URIs representing the files to be unindexed |
| [provider] | <code>string</code> &#124; <code>Array.&lt;string&gt;</code> | a provider or array of provider names in which the unindexation will carry out, all by default |
| callback | <code>function</code> | the function to call on completion |

<a name="DicoogleAccess+remove"></a>
### dicoogleAccess.remove(uri, callback)
Request that the file at the given URI is permanently removed. The operation, unlike index(), is not recursive.
Indices will not be updated, hence the files should be unindexed manually if so is intended.

**Kind**: instance method of <code>[DicoogleAccess](#DicoogleAccess)</code>  

| Param | Type | Description |
| --- | --- | --- |
| uri | <code>string</code> &#124; <code>Array.&lt;string&gt;</code> | a URI or array of URIs representing the files to be removed |
| callback | <code>function</code> | the function to call on completion |

<a name="DicoogleAccess+getVersion"></a>
### dicoogleAccess.getVersion(callback)
Retrieve the running Dicoogle version.

**Kind**: instance method of <code>[DicoogleAccess](#DicoogleAccess)</code>  

| Param | Type | Description |
| --- | --- | --- |
| callback | <code>function</code> | the callback function |

<a name="DicoogleAccess+getToken"></a>
### dicoogleAccess.getToken() ⇒ <code>string</code>
Retrieve the authentication token. This token is ephemeral and may expire after some time.
This method is synchronous.

**Kind**: instance method of <code>[DicoogleAccess](#DicoogleAccess)</code>  
**Returns**: <code>string</code> - the user's current authentication token  
<a name="DicoogleAccess+setToken"></a>
### dicoogleAccess.setToken(token)
Assign the module's session token, used only for restoring previous (but recent) sessions.
This method is synchronous.

**Kind**: instance method of <code>[DicoogleAccess](#DicoogleAccess)</code>  

| Param | Type | Description |
| --- | --- | --- |
| token | <code>string</code> | the same user's token of a previous session |

<a name="DicoogleAccess+isAuthenticated"></a>
### dicoogleAccess.isAuthenticated() ⇒ <code>boolean</code>
Check whether the user is authenticated to the server. Authenticated clients will hold an
authentication token.

**Kind**: instance method of <code>[DicoogleAccess](#DicoogleAccess)</code>  
**Returns**: <code>boolean</code> - whether the user is authenticated or not.  
<a name="DicoogleAccess+getUsername"></a>
### dicoogleAccess.getUsername() ⇒ <code>string</code>
Get the user name of the currently authenticated user.

**Kind**: instance method of <code>[DicoogleAccess](#DicoogleAccess)</code>  
**Returns**: <code>string</code> - the unique user name  
<a name="DicoogleAccess+getRoles"></a>
### dicoogleAccess.getRoles() ⇒ <code>Array.&lt;string&gt;</code>
Get the names of the roles assigned to this user.

**Kind**: instance method of <code>[DicoogleAccess](#DicoogleAccess)</code>  
**Returns**: <code>Array.&lt;string&gt;</code> - an array of role names, null if the user is not authenticated  
<a name="DicoogleAccess+login"></a>
### dicoogleAccess.login(username, password, [callback])
Manually log in to Dicoogle using the given credentials.

**Kind**: instance method of <code>[DicoogleAccess](#DicoogleAccess)</code>  

| Param | Type | Description |
| --- | --- | --- |
| username | <code>string</code> | the unique user name for the client |
| password | <code>password</code> | the user's password for authentication |
| [callback] | <code>function</code> | the callback function,        providing the authentication token and other information |

<a name="DicoogleAccess+logout"></a>
### dicoogleAccess.logout([callback])
Log out from the server.

**Kind**: instance method of <code>[DicoogleAccess](#DicoogleAccess)</code>  

| Param | Type | Description |
| --- | --- | --- |
| [callback] | <code>function</code> | the callback function |

<a name="DicoogleAccess+getIndexerSettings"></a>
### dicoogleAccess.getIndexerSettings([field], callback)
Get the current Indexer settings. Unless a specific field is mentioned, all
indexer settings will be provided. The type of the given outcome depends on
whether a particular field was chosen or all of them were requested.

**Kind**: instance method of <code>[DicoogleAccess](#DicoogleAccess)</code>  

| Param | Type | Description |
| --- | --- | --- |
| [field] | <code>string</code> | a particular field to retrieve |
| callback | <code>function</code> | the callback function |

<a name="DicoogleAccess+setIndexerSettings"></a>
### dicoogleAccess.setIndexerSettings(field, value, callback)
Set a particular Indexer setting. A valid field and value is required.

**Kind**: instance method of <code>[DicoogleAccess](#DicoogleAccess)</code>  

| Param | Type | Description |
| --- | --- | --- |
| field | <code>string</code> | a particular field to set |
| value | <code>string</code> | the value to assign to the field |
| callback | <code>function</code> | the callback function |

<a name="DicoogleAccess+request"></a>
### dicoogleAccess.request(method, uri, [options], callback)
Perform a generic request to Dicoogle's services. Users of this method can invoke any REST
service exposed by Dicoogle, including those from plugins.

**Kind**: instance method of <code>[DicoogleAccess](#DicoogleAccess)</code>  

| Param | Type | Description |
| --- | --- | --- |
| method | <code>string</code> | the kind of HTTP method to make, defaults to "GET" |
| uri | <code>string</code> &#124; <code>Array.&lt;string&gt;</code> | a URI or array of resource sequences to the service, relative to Dicoogle's base URL |
| [options] | <code>object</code> | an object of options to be passed as query strings |
| callback | <code>function</code> | the callback function |

<a name="DicoogleAccess+getBase"></a>
### dicoogleAccess.getBase() ⇒ <code>string</code>
Obtain the base URL of all Dicoogle services.
This method is synchronous.

**Kind**: instance method of <code>[DicoogleAccess](#DicoogleAccess)</code>  
**Returns**: <code>string</code> - the currently configured base endpoint of Dicoogle  
<a name="PATH"></a>
## PATH
The path to the directory to watch. type: string

**Kind**: global variable  
<a name="ZIP"></a>
## ZIP
Whether to index zip files. type: boolean

**Kind**: global variable  
<a name="EFFORT"></a>
## EFFORT
The percentage of indexation effort (from 0 to 100). type: number

**Kind**: global variable  
<a name="INDEX_THUMBNAIL"></a>
## INDEX_THUMBNAIL
Whether to index thumbnails. type: boolean

**Kind**: global variable  
<a name="THUMBNAIL_SIZE"></a>
## THUMBNAIL_SIZE
The size of generated thumbnails in pixels. type: number

**Kind**: global variable  
<a name="WATCHER"></a>
## WATCHER
Listen for changes in the directory for automatic indexation. type: boolean

**Kind**: global variable  
<a name="Endpoints"></a>
## Endpoints : <code>enum</code>
Web service endpoints

**Kind**: global constant  
<a name="IndexerSettings"></a>
## IndexerSettings : <code>enum</code>
Indexer settings fields

**Kind**: global constant  
<a name="serviceRequest"></a>
## serviceRequest(method, uri, qs, callback, [token], [mimeType], [formData])
Adapter to legacy service request API.
Send a REST request to the service

**Kind**: global function  

| Param | Type | Description |
| --- | --- | --- |
| method | <code>string</code> | the http method ('GET','POST','PUT' or 'DELETE') |
| uri | <code>string</code> &#124; <code>Array.&lt;string&gt;</code> | the request URI as a string or array of URI resources |
| qs | <code>string</code> &#124; <code>object</code> | the query string parameters |
| callback | <code>function</code> | the callback function |
| [token] | <code>string</code> | the sessions' authentication token |
| [mimeType] | <code>string</code> | the MIME type, application/json by default |
| [formData] | <code>Object</code> | the form data |

<a name="SearchOptions"></a>
## ~~SearchOptions : <code>Object</code>~~
***Deprecated***

**Kind**: global typedef  

| Param | Type | Description |
| --- | --- | --- |
| [keyword] | <code>boolean</code> | force whether the query is keyword-based, defaults to automatic detection |
| [provider] | <code>string</code> &#124; <code>Array.&lt;string&gt;</code> | an array of query provider names, or a string of a provider, defaults to the server's default query provider(s) |
| [dim] | <code>boolean</code> | return the results as a DICOM Object Model tree (Patients -> Studies -> Series -> Instances), false by default |

<a name="SearchOutcome"></a>
## SearchOutcome : <code>Object</code>
**Kind**: global typedef  

| Param | Type | Description |
| --- | --- | --- |
| results | <code>Array.&lt;object&gt;</code> | The list of results |
| elapsedTime | <code>number</code> | The time spent performing the search in the server, in milliseconds |

<a name="SearchDIMOutcome"></a>
## SearchDIMOutcome : <code>Object</code>
**Kind**: global typedef  

| Param | Type | Description |
| --- | --- | --- |
| results | <code>[Array.&lt;SearchStudyResult&gt;](#SearchStudyResult)</code> | The list of results |
| elapsedTime | <code>number</code> | The time spent performing the search in the server, in milliseconds |

<a name="SearchStudyResult"></a>
## SearchStudyResult : <code>Object</code>
**Kind**: global typedef  

| Param | Type |
| --- | --- |
| studyDate | <code>string</code> | 
| studyDescription | <code>string</code> | 
| studyInstanceUID | <code>string</code> | 
| institutionName | <code>string</code> | 
| modalities | <code>string</code> &#124; <code>Array.&lt;string&gt;</code> | 
| series | <code>[Array.&lt;SearchSeriesResult&gt;](#SearchSeriesResult)</code> | 

<a name="SearchSeriesResult"></a>
## SearchSeriesResult : <code>Object</code>
**Kind**: global typedef  

| Param | Type |
| --- | --- |
| serieNumber | <code>number</code> | 
| serieInstanceUID | <code>string</code> | 
| serieDescription | <code>string</code> | 
| serieModality | <code>string</code> | 
| images | <code>[Array.&lt;SearchImageResult&gt;](#SearchImageResult)</code> | 

<a name="SearchImageResult"></a>
## SearchImageResult : <code>Object</code>
**Kind**: global typedef  

| Param | Type |
| --- | --- |
| sopInstanceUID | <code>string</code> | 
| uri | <code>string</code> | 
| rawPath | <code>string</code> | 
| filename | <code>string</code> | 

<a name="TaskInfo"></a>
## TaskInfo : <code>Object</code>
**Kind**: global typedef  
**Properties**

| Name | Type | Description |
| --- | --- | --- |
| taskUid | <code>string</code> | the UUID of the task |
| taskName | <code>string</code> | a human readable task name |
| taskProgress | <code>number</code> | a number between 0 and 1 representing the task's progress; any negative number means no prediction is available |
| complete | <code>boolean</code> | whether the task is complete, assume not if not available |
| elapsedTime | <code>number</code> | only if complete; the time elapsed while the task was running |
| nIndexed | <code>number</code> | the number of files successfully indexed |
| nErrors | <code>number</code> | only if complete; the number of indexation errors |

<a name="DicoogleClientOptions"></a>
## ~~DicoogleClientOptions : <code>Object</code>~~
***Deprecated***

Object type for containing Dicoogle client options.

**Kind**: global typedef  
**Properties**

| Name | Type | Description |
| --- | --- | --- |
| token | <code>string</code> | The same user's token of a previous token, used only for restoring previous (but recent) sessions. |
| secure | <code>boolean</code> | Whether to use HTTPS instead of HTTP, if no scheme is specified in the url. |

