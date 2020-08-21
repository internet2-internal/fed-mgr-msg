# Federation Manager AsyncAPI 1.0.0 Documentation

Draft 00: Specification of the Async API for TAP-ICP Federation Manager Messaging
## Table of Contents

* [Servers](#servers)
* [Channels](#channels)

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
      <td>development.gigantic-server.com</td>
      <td>mqtt</td>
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
      <td>staging.gigantic-server.com</td>
      <td>secure-mqtt</td>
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
      <td>api.gigantic-server.com</td>
      <td>secure-mqtt</td>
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



<a name="channel-https://fm.internet2.edu/crud"></a>

Every time a person record on FM changes FM publishes a create/read/update/delete message

#### Channel Parameters




###  `publish` https://fm.internet2.edu/crud



#### Message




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
  <td>email </td>
  <td>string</td>
  <td></td>
  <td><em>Any</em></td>
</tr>
<tr>
  <td>sentAt </td>
  <td>string</td>
  <td></td>
  <td><em>Any</em></td>
</tr>
<tr>
  <td>address </td>
  <td>object</td>
  <td></td>
  <td><em>Any</em></td>
</tr>
<tr>
  <td>address.street </td>
  <td>string</td>
  <td></td>
  <td><em>Any</em></td>
</tr>
<tr>
  <td>address.postalCode </td>
  <td>string</td>
  <td></td>
  <td><em>Any</em></td>
</tr>
<tr>
  <td>address.city </td>
  <td>string</td>
  <td></td>
  <td><em>Any</em></td>
</tr>
<tr>
  <td>address.region </td>
  <td>string</td>
  <td></td>
  <td><em>Any</em></td>
</tr>
<tr>
  <td>address.country </td>
  <td>string</td>
  <td></td>
  <td><em>Any</em></td>
</tr></tbody>
</table>


###### Example of payload _(generated)_

```json
{
  "email": "string",
  "sentAt": "string",
  "address": {
    "street": "string",
    "postalCode": "string",
    "city": "string",
    "region": "string",
    "country": "string"
  }
}
```




###  `subscribe` https://fm.internet2.edu/crud



#### Message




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
  <td>email </td>
  <td>string</td>
  <td></td>
  <td><em>Any</em></td>
</tr>
<tr>
  <td>sentAt </td>
  <td>string</td>
  <td></td>
  <td><em>Any</em></td>
</tr>
<tr>
  <td>address </td>
  <td>object</td>
  <td></td>
  <td><em>Any</em></td>
</tr>
<tr>
  <td>address.street </td>
  <td>string</td>
  <td></td>
  <td><em>Any</em></td>
</tr>
<tr>
  <td>address.postalCode </td>
  <td>string</td>
  <td></td>
  <td><em>Any</em></td>
</tr>
<tr>
  <td>address.city </td>
  <td>string</td>
  <td></td>
  <td><em>Any</em></td>
</tr>
<tr>
  <td>address.region </td>
  <td>string</td>
  <td></td>
  <td><em>Any</em></td>
</tr>
<tr>
  <td>address.country </td>
  <td>string</td>
  <td></td>
  <td><em>Any</em></td>
</tr></tbody>
</table>


###### Example of payload _(generated)_

```json
{
  "email": "string",
  "sentAt": "string",
  "address": {
    "street": "string",
    "postalCode": "string",
    "city": "string",
    "region": "string",
    "country": "string"
  }
}
```
