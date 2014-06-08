Versions:
> 1.0: 15.12.2013 - Initial release.

> 1.1: 16.01.2014 - Parameter "added" in UDID lookup to handle annual registrations.

> 1.11: 24.01.2014 - Added additional parameters to status lookup

> 1.12: 11.03.2014 - Removed "from_failed" re-registration transaction prefix

> 1.13: 25.04.2014 - Added "start" and "limit" parameters to "status" 

> 1.15: 08.06.2014 - Added "registered_at" prop to UDID status results. Added "delete_key" parameters to "status"

## Before your start:

1. Register on [https://reseller.regmyudid.com](https://reseller.regmyudid.com) as Reseller.
2. Top-up your account balance.
3. Remember your **client ID** and define your **API password**.

## Overall:

All API calls handled by [https://regmyudid.com/API/v1/](https://regmyudid.com/API/v1/)

API responses in [JSON](http://en.wikipedia.org/wiki/JSON).

Responses are JSON-encoded objects/arrays, containing the following required fields:

* **error** - Text message describing error. It is empty string if there is no errors.
* **auth** - Boolean. Authenticated you or not.
* **data** - json-encoded object/array of response data for your request.

You need to be authenticated by your client ID and API password to preform any actions with API.

### Authentication process 

Add the following required fields to your request:
* **client_id** - your client ID.
* **api_password** - your API password.

Example: [https://regmyudid.com/API/v1/?client_id=0&api_password=test](https://regmyudid.com/API/v1/?client_id=0&api_password=test)

You must to keep this fields in every request you make.

### Retrieving status of UDID or email

Add the following additional fields to your request:

* **mode** = "**status**", without quotes.
* **udid** = UDID or EMAIL of customer you need to check.
* **added** = Unix timestamp of UDID arrival to system (optional).
* **start** = A record to start from (default 0, optional).
* **limit** = A limit of UDIDs to be shown (default 10, optional).
* **transaction_id** = Your transaction ID.
* **delete_key** = An unique identifier that can be used for UDID removal from database (removal is not implemented yet).
* **status** = UDID status. Can be "**ok**", "**failed**" or "**registering**"

Note for Transaction ID handling:

If PREVIOUS UDID was registered with failed status, the same UDID submitted with the same transaction ID will delete failed UDID and will be scheduled to be registered in the end of registration queue.

Example response:
`{"error":false,"auth":true,"data":[{"type":"CERT","udid":"UDID HERE","email":"EMAIL HERE","status":"ok","transaction_id":"TXID","cert":{"name":"iPhone Developer: Laura Kilgallon (4V5F7EEE3H)","location":"certs\/104RegMyUDiD.p12"},"provision":{"name":"RMURU.mobileprovision","location":"provisions\/104RMURU.mobileprovision"},"added":"1380297045","registered_at":"0","queue_no":0}]}`

All fields is self-explainable.

### Registering UDID

Add the following additional fields to your request:

* **mode** = "**register**", without quotes.
* **udid** = UDID of device.
* **email** = EMAIL of customer.
* **type** = "**REG**" or "**CERT**" for normal or advanced registration.
* **transaction_id** = Transaction ID of invoice in your payment system. It must to be unique.

Example response:

`{"error":"","auth":true,"data":{"success":true,"message":"UDID scheduled for registering"}}`

### Retrieving reseller statistics

Add the following additional fields to your request:

* **mode** = "**statistics**", without quotes.

Example response:

`{"error":false,"auth":true,"data":{"certs":{"ok":"3","pending":"0","failed":"0","free":"unlimited"},"regs":{"ok":"0","pending":"0","failed":"0","free":"unlimited"}}}`

All fields are self-explainable.