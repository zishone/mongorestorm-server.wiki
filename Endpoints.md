## `POST /collections/{collectionName}/insert-one`

http://mongodb.github.io/node-mongodb-native/3.2/api/Collection.html#insertOne

> Body parameter

```json
{
  "data": {},
  "options": {}
}
```

<h3 id="insertonecontroller-parameters">Parameters</h3>

|Name|In|Type|Required|Description|
|---|---|---|---|---|
|collectionName|path|string|true|none|
|body|body|object|true|none|
|» data|body|object|true|none|
|» options|body|object|false|none|

> Example responses

> 2XX Response

```json
{}
```

<h3 id="insertonecontroller-responses">Responses</h3>

|Status|Meaning|Description|Schema|
|---|---|---|---|
|2XX|Unknown|http://mongodb.github.io/node-mongodb-native/3.2/api/Collection.html#~insertOneWriteOpResult|Inline|
|4XX|Unknown|none|None|
|default|Default|none|None|

<h3 id="insertonecontroller-responseschema">Response Schema</h3>

<aside class="success">
This operation does not require authentication
</aside>

## `POST /collections/{collectionName}/insert-many`

http://mongodb.github.io/node-mongodb-native/3.2/api/Collection.html#insertMany

> Body parameter

```json
{
  "data": [
    {}
  ],
  "options": {}
}
```

<h3 id="insertmanycontroller-parameters">Parameters</h3>

|Name|In|Type|Required|Description|
|---|---|---|---|---|
|collectionName|path|string|true|none|
|body|body|object|true|none|
|» data|body|[object]|true|none|
|» options|body|object|false|none|

> Example responses

> 2XX Response

```json
{}
```

<h3 id="insertmanycontroller-responses">Responses</h3>

|Status|Meaning|Description|Schema|
|---|---|---|---|
|2XX|Unknown|http://mongodb.github.io/node-mongodb-native/3.2/api/Collection.html#~insertWriteOpResult|Inline|
|4XX|Unknown|none|None|
|default|Default|none|None|

<h3 id="insertmanycontroller-responseschema">Response Schema</h3>

<aside class="success">
This operation does not require authentication
</aside>

## `GET /collections/{collectionName}/find-one`

https://mongodb.github.io/node-mongodb-native/3.2/api/Collection.html#findOne

<h3 id="findonecontroller-parameters">Parameters</h3>

|Name|In|Type|Required|Description|
|---|---|---|---|---|
|collectionName|path|string|true|none|
|filter|query|object|false|none|
|options|query|object|false|none|

> Example responses

> 2XX Response

```json
{
  "status": "success",
  "data": {}
}
```

<h3 id="findonecontroller-responses">Responses</h3>

|Status|Meaning|Description|Schema|
|---|---|---|---|
|2XX|Unknown|object|Inline|
|4XX|Unknown|none|None|
|default|Default|none|None|

<h3 id="findonecontroller-responseschema">Response Schema</h3>

Status Code **2XX**

|Name|Type|Required|Restrictions|Description|
|---|---|---|---|---|
|» status|string|false|none|none|
|» data|object\|null|false|none|none|

#### Enumerated Values

|Property|Value|
|---|---|
|status|success|

<aside class="success">
This operation does not require authentication
</aside>

## `GET /collections/{collectionName}/find`

http://mongodb.github.io/node-mongodb-native/3.2/api/Collection.html#find

<h3 id="findcontroller-parameters">Parameters</h3>

|Name|In|Type|Required|Description|
|---|---|---|---|---|
|collectionName|path|string|true|none|
|filter|query|object|false|none|
|options|query|object|false|none|

> Example responses

<h3 id="findcontroller-responses">Responses</h3>

|Status|Meaning|Description|Schema|
|---|---|---|---|
|2XX|Unknown|http://mongodb.github.io/node-mongodb-native/3.2/api/Cursor.html|None|
|4XX|Unknown|none|None|
|default|Default|none|None|

<h3 id="findcontroller-responseschema">Response Schema</h3>

<aside class="success">
This operation does not require authentication
</aside>

## `GET /collections/{collectionName}/find/to-array`

https://mongodb.github.io/node-mongodb-native/3.2/api/Cursor.html#toArray

<h3 id="findtoarraycontroller-parameters">Parameters</h3>

|Name|In|Type|Required|Description|
|---|---|---|---|---|
|collectionName|path|string|true|none|
|filter|query|object|false|none|
|options|query|object|false|none|

> Example responses

> 2XX Response

```json
{
  "status": "success",
  "data": [
    {}
  ]
}
```

<h3 id="findtoarraycontroller-responses">Responses</h3>

|Status|Meaning|Description|Schema|
|---|---|---|---|
|2XX|Unknown|object[]|Inline|
|4XX|Unknown|none|None|
|default|Default|none|None|

<h3 id="findtoarraycontroller-responseschema">Response Schema</h3>

Status Code **2XX**

|Name|Type|Required|Restrictions|Description|
|---|---|---|---|---|
|» status|string|false|none|none|
|» data|[object]|false|none|none|

#### Enumerated Values

|Property|Value|
|---|---|
|status|success|

<aside class="success">
This operation does not require authentication
</aside>

## `GET /collections/{collectionName}/aggregate`

https://mongodb.github.io/node-mongodb-native/3.2/api/Collection.html#aggregate

<h3 id="aggregatecontroller-parameters">Parameters</h3>

|Name|In|Type|Required|Description|
|---|---|---|---|---|
|collectionName|path|string|true|none|
|pipeline|query|array[object]|false|none|
|options|query|object|false|none|

> Example responses

<h3 id="aggregatecontroller-responses">Responses</h3>

|Status|Meaning|Description|Schema|
|---|---|---|---|
|2XX|Unknown|https://mongodb.github.io/node-mongodb-native/3.2/api/AggregationCursor.html|None|
|4XX|Unknown|none|None|
|default|Default|none|None|

<h3 id="aggregatecontroller-responseschema">Response Schema</h3>

<aside class="success">
This operation does not require authentication
</aside>

## `GET /collections/{collectionName}/aggregate/to-array`

https://mongodb.github.io/node-mongodb-native/3.2/api/AggregationCursor.html#toArray

<h3 id="aggregatetoarraycontroller-parameters">Parameters</h3>

|Name|In|Type|Required|Description|
|---|---|---|---|---|
|collectionName|path|string|true|none|
|pipeline|query|object|false|none|
|options|query|object|false|none|

> Example responses

> 2XX Response

```json
{
  "status": "success",
  "data": [
    {}
  ]
}
```

<h3 id="aggregatetoarraycontroller-responses">Responses</h3>

|Status|Meaning|Description|Schema|
|---|---|---|---|
|2XX|Unknown|object[]|Inline|
|4XX|Unknown|none|None|
|default|Default|none|None|

<h3 id="aggregatetoarraycontroller-responseschema">Response Schema</h3>

Status Code **2XX**

|Name|Type|Required|Restrictions|Description|
|---|---|---|---|---|
|» status|string|false|none|none|
|» data|[object]|false|none|none|

#### Enumerated Values

|Property|Value|
|---|---|
|status|success|

<aside class="success">
This operation does not require authentication
</aside>

## `GET /collections/{collectionName}/distinct`

https://mongodb.github.io/node-mongodb-native/3.2/api/Collection.html#distinct

<h3 id="distinctcontroller-parameters">Parameters</h3>

|Name|In|Type|Required|Description|
|---|---|---|---|---|
|collectionName|path|string|true|none|
|key|query|string|true|none|
|filter|query|object|false|none|
|options|query|object|false|none|

> Example responses

> 2XX Response

```json
{
  "status": "success",
  "data": []
}
```

<h3 id="distinctcontroller-responses">Responses</h3>

|Status|Meaning|Description|Schema|
|---|---|---|---|
|2XX|Unknown|any[]|Inline|
|4XX|Unknown|none|None|
|default|Default|none|None|

<h3 id="distinctcontroller-responseschema">Response Schema</h3>

Status Code **2XX**

|Name|Type|Required|Restrictions|Description|
|---|---|---|---|---|
|» status|string|false|none|none|
|» data|array|false|none|none|
|»» *anonymous*|any|false|none|none|

#### Enumerated Values

|Property|Value|
|---|---|
|status|success|

<aside class="success">
This operation does not require authentication
</aside>

## `GET /collections/{collectionName}/count-documents`

https://mongodb.github.io/node-mongodb-native/3.2/api/Collection.html#countDocuments

<h3 id="countdocumentscontroller-parameters">Parameters</h3>

|Name|In|Type|Required|Description|
|---|---|---|---|---|
|collectionName|path|string|true|none|
|filter|query|object|false|none|
|options|query|object|false|none|

> Example responses

> 2XX Response

```json
{
  "status": "success",
  "data": 0
}
```

<h3 id="countdocumentscontroller-responses">Responses</h3>

|Status|Meaning|Description|Schema|
|---|---|---|---|
|2XX|Unknown|number|Inline|
|4XX|Unknown|none|None|
|default|Default|none|None|

<h3 id="countdocumentscontroller-responseschema">Response Schema</h3>

Status Code **2XX**

|Name|Type|Required|Restrictions|Description|
|---|---|---|---|---|
|» status|string|false|none|none|
|» data|number|false|none|none|

#### Enumerated Values

|Property|Value|
|---|---|
|status|success|

<aside class="success">
This operation does not require authentication
</aside>

## `PUT /collections/{collectionName}/update-one`

http://mongodb.github.io/node-mongodb-native/3.2/api/Collection.html#updateOne

> Body parameter

```json
{
  "filter": {},
  "update": {},
  "options": {}
}
```

<h3 id="updateonecontroller-parameters">Parameters</h3>

|Name|In|Type|Required|Description|
|---|---|---|---|---|
|collectionName|path|string|true|none|
|body|body|object|true|none|
|» filter|body|object|false|none|
|» update|body|object|true|none|
|» options|body|object|false|none|

> Example responses

> 2XX Response

```json
{}
```

<h3 id="updateonecontroller-responses">Responses</h3>

|Status|Meaning|Description|Schema|
|---|---|---|---|
|2XX|Unknown|http://mongodb.github.io/node-mongodb-native/3.2/api/Collection.html#~updateWriteOpResult|Inline|
|4XX|Unknown|none|None|
|default|Default|none|None|

<h3 id="updateonecontroller-responseschema">Response Schema</h3>

<aside class="success">
This operation does not require authentication
</aside>

## `PUT /collections/{collectionName}/update-many`

http://mongodb.github.io/node-mongodb-native/3.2/api/Collection.html#updateMany

> Body parameter

```json
{
  "filter": {},
  "update": {},
  "options": {}
}
```

<h3 id="updatemanycontroller-parameters">Parameters</h3>

|Name|In|Type|Required|Description|
|---|---|---|---|---|
|collectionName|path|string|true|none|
|body|body|object|true|none|
|» filter|body|object|false|none|
|» update|body|object|true|none|
|» options|body|object|false|none|

> Example responses

> 2XX Response

```json
{}
```

<h3 id="updatemanycontroller-responses">Responses</h3>

|Status|Meaning|Description|Schema|
|---|---|---|---|
|2XX|Unknown|http://mongodb.github.io/node-mongodb-native/3.2/api/Collection.html#~updateWriteOpResult|Inline|
|4XX|Unknown|none|None|
|default|Default|none|None|

<h3 id="updatemanycontroller-responseschema">Response Schema</h3>

<aside class="success">
This operation does not require authentication
</aside>

## `DELETE /collections/{collectionName}/delete-one`

http://mongodb.github.io/node-mongodb-native/3.2/api/Collection.html#deleteOne

> Body parameter

```json
{
  "filter": {},
  "options": {}
}
```

<h3 id="deleteonecontroller-parameters">Parameters</h3>

|Name|In|Type|Required|Description|
|---|---|---|---|---|
|collectionName|path|string|true|none|
|body|body|object|true|none|
|» filter|body|object|false|none|
|» options|body|object|false|none|

> Example responses

> 2XX Response

```json
{}
```

<h3 id="deleteonecontroller-responses">Responses</h3>

|Status|Meaning|Description|Schema|
|---|---|---|---|
|2XX|Unknown|http://mongodb.github.io/node-mongodb-native/3.2/api/Collection.html#~deleteWriteOpResult|Inline|
|4XX|Unknown|none|None|
|default|Default|none|None|

<h3 id="deleteonecontroller-responseschema">Response Schema</h3>

<aside class="success">
This operation does not require authentication
</aside>

## `DELETE /collections/{collectionName}/delete-many`

http://mongodb.github.io/node-mongodb-native/3.2/api/Collection.html#deleteMany

> Body parameter

```json
{
  "filter": {},
  "options": {}
}
```

<h3 id="deletemanycontroller-parameters">Parameters</h3>

|Name|In|Type|Required|Description|
|---|---|---|---|---|
|collectionName|path|string|true|none|
|body|body|object|true|none|
|» filter|body|object|false|none|
|» options|body|object|false|none|

> Example responses

> 2XX Response

```json
{}
```

<h3 id="deletemanycontroller-responses">Responses</h3>

|Status|Meaning|Description|Schema|
|---|---|---|---|
|2XX|Unknown|http://mongodb.github.io/node-mongodb-native/3.2/api/Collection.html#~deleteWriteOpResult|Inline|
|4XX|Unknown|none|None|
|default|Default|none|None|

<h3 id="deletemanycontroller-responseschema">Response Schema</h3>

<aside class="success">
This operation does not require authentication
</aside>
