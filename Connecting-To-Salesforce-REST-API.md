* Once a Salesforce Production Organization or Sandbox/Dev organization has been created, a Connected App needs to be created to access data.
* Setup > Search for Apps and under Create, click Apps > Create new Connected App
* Fill out all the Connected App settings
* In development environments, may want to set the following OAuth policies to facilitate connections. These settings should be tightened up for production environments.
  - Permitted Users: `All users may self-authorize`
  - IP Relaxation: `Relax Ip Restrictions`
* Via Postman or another tool, should then be able to login by
```HTTP
POST https://login.salesforce.com/services/oauth2/token?grant_type=password&client_id=<client-id-from-connected-app>&client_secret=<client-secret-from-connected-app>&password=<connected-user-password>&username=<connected-user-username>
```
* Once successfully logging in, the response payload will contain an `access_token` and `instance_url` property. Future requests should use these like:
```HTTP
GET <instance_url>/services/data/v42.0/connect/organization HTTP/1.1
Authorization: Bearer <access_token>
```