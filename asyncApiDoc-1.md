# Federation Manager Async API 1.0.0 documentation

Draft 01: Specification of the Async API for TAP-ICP Federation Manager Messaging
## Table of Contents

* [Terms of Service](#termsOfService)
* [Servers](#servers)
* [Channels](#channels)
<a name="termsOfService"></a>
## Terms of service
[http://asyncapi.org/terms/](http://asyncapi.org/terms/)

<a name="servers"></a>

## Servers

<table>
  <thead>
    <tr>
      <th>URL</th>
      <th>Protocol</th>
      <th>Description</th>
    </tr>
  </thead>
  <tbody>
  <tr>
      <td>dev.fm.internet2.edu</td>
      <td>amqp</td>
      <td>Development server</td>
    </tr>
    <tr>
      <td colspan="3">
        <details>
          <summary>URL Variables</summary>
          <table>
            <thead>
              <tr>
                <th>Name</th>
                <th>Default value</th>
                <th>Possible values</th>
                <th>Description</th>
              </tr>
            </thead>
            <tbody>
              </tbody>
          </table>
        </details>
      </td>
    </tr>
    <tr>
      <td>staging.fm.internet2.edu</td>
      <td>amqp</td>
      <td>Staging server</td>
    </tr>
    <tr>
      <td colspan="3">
        <details>
          <summary>URL Variables</summary>
          <table>
            <thead>
              <tr>
                <th>Name</th>
                <th>Default value</th>
                <th>Possible values</th>
                <th>Description</th>
              </tr>
            </thead>
            <tbody>
              </tbody>
          </table>
        </details>
      </td>
    </tr>
    <tr>
      <td>api.fm.internet2.edu</td>
      <td>amqp</td>
      <td>Production server</td>
    </tr>
    <tr>
      <td colspan="3">
        <details>
          <summary>URL Variables</summary>
          <table>
            <thead>
              <tr>
                <th>Name</th>
                <th>Default value</th>
                <th>Possible values</th>
                <th>Description</th>
              </tr>
            </thead>
            <tbody>
              </tbody>
          </table>
        </details>
      </td>
    </tr>
    </tbody>
</table>




## Channels



<a name="channel-fmPerson"></a>


#### Channel Parameters




###  `publish` fmPerson



#### Message


Action taken on a Federation Manager person

Describes a CRUD action on a person by the Federation Manager
##### Headers


<table>
  <thead>
    <tr>
      <th>Name</th>
      <th>Type</th>
      <th>Description</th>
      <th>Accepted values</th>
    </tr>
  </thead>
  <tbody>
<tr>
  <td>header </td>
  <td>string</td>
  <td></td>
  <td><em>Any</em></td>
</tr></tbody>
</table>


###### Example of headers _(generated)_

```json
{
  "header": "string"
}
```



##### Payload


<table>
  <thead>
    <tr>
      <th>Name</th>
      <th>Type</th>
      <th>Description</th>
      <th>Accepted values</th>
    </tr>
  </thead>
  <tbody>
<tr>
  <td>resourceType </td>
  <td>string</td>
  <td></td>
  <td><em>Any</em></td>
</tr>
<tr>
  <td>resourceTypeVersion </td>
  <td>string</td>
  <td></td>
  <td><em>Any</em></td>
</tr>
<tr>
  <td>schemas </td>
  <td>string</td>
  <td></td>
  <td><em>Any</em></td>
</tr>
<tr>
  <td>eventType </td>
  <td>string</td>
  <td><p>one of the following: create, read, update, delete</p>
</td>
  <td><em>Any</em></td>
</tr>
<tr>
  <td>lastModified </td>
  <td>string</td>
  <td></td>
  <td><em>Any</em></td>
</tr>
<tr>
  <td>identifier </td>
  <td>array(object)</td>
  <td></td>
  <td><em>Any</em></td>
</tr>
<tr>
  <td>identifier.value </td>
  <td>string</td>
  <td></td>
  <td><em>Any</em></td>
</tr>
<tr>
  <td>identifier.type </td>
  <td>string</td>
  <td></td>
  <td><em>Any</em></td>
</tr>
<tr>
  <td>identifier.description </td>
  <td>string</td>
  <td></td>
  <td><em>Any</em></td>
</tr>
<tr>
  <td>email </td>
  <td>array(object)</td>
  <td><p>same as telephoneNumber in Core Attribute Specification</p>
</td>
  <td><em>Any</em></td>
</tr>
<tr>
  <td>email.address </td>
  <td>string</td>
  <td></td>
  <td><em>Any</em></td>
</tr>
<tr>
  <td>email.type </td>
  <td>string</td>
  <td></td>
  <td><em>Any</em></td>
</tr>
<tr>
  <td>email.verified </td>
  <td>string</td>
  <td></td>
  <td><em>Any</em></td>
</tr>
<tr>
  <td>name </td>
  <td>object</td>
  <td></td>
  <td><em>Any</em></td>
</tr>
<tr>
  <td>name.family </td>
  <td>string</td>
  <td></td>
  <td><em>Any</em></td>
</tr>
<tr>
  <td>name.given </td>
  <td>string</td>
  <td></td>
  <td><em>Any</em></td>
</tr>
<tr>
  <td>name.middle </td>
  <td>string</td>
  <td></td>
  <td><em>Any</em></td>
</tr>
<tr>
  <td>name.type </td>
  <td>string</td>
  <td></td>
  <td><em>Any</em></td>
</tr>
<tr>
  <td>telephoneNumber </td>
  <td>array(object)</td>
  <td><p>same as telephoneNumber in Core Attribute Specification</p>
</td>
  <td><em>Any</em></td>
</tr>
<tr>
  <td>telephoneNumber.number </td>
  <td>string</td>
  <td></td>
  <td><em>Any</em></td>
</tr>
<tr>
  <td>telephoneNumber.type </td>
  <td>string</td>
  <td></td>
  <td><em>Any</em></td>
</tr>
<tr>
  <td>telephoneNumber.verified </td>
  <td>string</td>
  <td></td>
  <td><em>Any</em></td>
</tr>
<tr>
  <td>fmIsIdentityProofed </td>
  <td>boolean</td>
  <td></td>
  <td><em>Any</em></td>
</tr></tbody>
</table>


###### Example of payload _(generated)_

```json
{
  "resourceType": "string",
  "resourceTypeVersion": "string",
  "schemas": "string",
  "eventType": "string",
  "lastModified": "string",
  "identifier": [
    {
      "value": "string",
      "type": "string",
      "description": "string"
    }
  ],
  "email": [
    {
      "address": "string",
      "type": "string",
      "verified": "string"
    }
  ],
  "name": {
    "family": "string",
    "given": "string",
    "middle": "string",
    "type": "string"
  },
  "telephoneNumber": [
    {
      "number": "string",
      "type": "string",
      "verified": "string"
    }
  ],
  "fmIsIdentityProofed": true
}
```

##### Tags



* person

* fedMgr






###  `subscribe` fmPerson



#### Message


Action taken on a Federation Manager person

Describes a CRUD action on a person by the Federation Manager
##### Headers


<table>
  <thead>
    <tr>
      <th>Name</th>
      <th>Type</th>
      <th>Description</th>
      <th>Accepted values</th>
    </tr>
  </thead>
  <tbody>
<tr>
  <td>header </td>
  <td>string</td>
  <td></td>
  <td><em>Any</em></td>
</tr></tbody>
</table>


###### Example of headers _(generated)_

```json
{
  "header": "string"
}
```



##### Payload


<table>
  <thead>
    <tr>
      <th>Name</th>
      <th>Type</th>
      <th>Description</th>
      <th>Accepted values</th>
    </tr>
  </thead>
  <tbody>
<tr>
  <td>resourceType </td>
  <td>string</td>
  <td></td>
  <td><em>Any</em></td>
</tr>
<tr>
  <td>resourceTypeVersion </td>
  <td>string</td>
  <td></td>
  <td><em>Any</em></td>
</tr>
<tr>
  <td>schemas </td>
  <td>string</td>
  <td></td>
  <td><em>Any</em></td>
</tr>
<tr>
  <td>eventType </td>
  <td>string</td>
  <td><p>one of the following: create, read, update, delete</p>
</td>
  <td><em>Any</em></td>
</tr>
<tr>
  <td>lastModified </td>
  <td>string</td>
  <td></td>
  <td><em>Any</em></td>
</tr>
<tr>
  <td>identifier </td>
  <td>array(object)</td>
  <td></td>
  <td><em>Any</em></td>
</tr>
<tr>
  <td>identifier.value </td>
  <td>string</td>
  <td></td>
  <td><em>Any</em></td>
</tr>
<tr>
  <td>identifier.type </td>
  <td>string</td>
  <td></td>
  <td><em>Any</em></td>
</tr>
<tr>
  <td>identifier.description </td>
  <td>string</td>
  <td></td>
  <td><em>Any</em></td>
</tr>
<tr>
  <td>email </td>
  <td>array(object)</td>
  <td><p>same as telephoneNumber in Core Attribute Specification</p>
</td>
  <td><em>Any</em></td>
</tr>
<tr>
  <td>email.address </td>
  <td>string</td>
  <td></td>
  <td><em>Any</em></td>
</tr>
<tr>
  <td>email.type </td>
  <td>string</td>
  <td></td>
  <td><em>Any</em></td>
</tr>
<tr>
  <td>email.verified </td>
  <td>string</td>
  <td></td>
  <td><em>Any</em></td>
</tr>
<tr>
  <td>name </td>
  <td>object</td>
  <td></td>
  <td><em>Any</em></td>
</tr>
<tr>
  <td>name.family </td>
  <td>string</td>
  <td></td>
  <td><em>Any</em></td>
</tr>
<tr>
  <td>name.given </td>
  <td>string</td>
  <td></td>
  <td><em>Any</em></td>
</tr>
<tr>
  <td>name.middle </td>
  <td>string</td>
  <td></td>
  <td><em>Any</em></td>
</tr>
<tr>
  <td>name.type </td>
  <td>string</td>
  <td></td>
  <td><em>Any</em></td>
</tr>
<tr>
  <td>telephoneNumber </td>
  <td>array(object)</td>
  <td><p>same as telephoneNumber in Core Attribute Specification</p>
</td>
  <td><em>Any</em></td>
</tr>
<tr>
  <td>telephoneNumber.number </td>
  <td>string</td>
  <td></td>
  <td><em>Any</em></td>
</tr>
<tr>
  <td>telephoneNumber.type </td>
  <td>string</td>
  <td></td>
  <td><em>Any</em></td>
</tr>
<tr>
  <td>telephoneNumber.verified </td>
  <td>string</td>
  <td></td>
  <td><em>Any</em></td>
</tr>
<tr>
  <td>fmIsIdentityProofed </td>
  <td>boolean</td>
  <td></td>
  <td><em>Any</em></td>
</tr></tbody>
</table>


###### Example of payload _(generated)_

```json
{
  "resourceType": "string",
  "resourceTypeVersion": "string",
  "schemas": "string",
  "eventType": "string",
  "lastModified": "string",
  "identifier": [
    {
      "value": "string",
      "type": "string",
      "description": "string"
    }
  ],
  "email": [
    {
      "address": "string",
      "type": "string",
      "verified": "string"
    }
  ],
  "name": {
    "family": "string",
    "given": "string",
    "middle": "string",
    "type": "string"
  },
  "telephoneNumber": [
    {
      "number": "string",
      "type": "string",
      "verified": "string"
    }
  ],
  "fmIsIdentityProofed": true
}
```

##### Tags



* person

* fedMgr







