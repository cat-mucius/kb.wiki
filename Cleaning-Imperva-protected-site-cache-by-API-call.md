Here's how the team managing Imperva account can delegate permission to clean up cache of Imperva-protected sites, without delegating full access to the sites and to Imperva management console:

### Managing API keys

<br>

On the https://management.service.imperva.com/roles (`Account management --> User management --> Roles`) page, add a new role named `Cache_Cleaner` with a single permission - `Purge cache`:

![image](https://github.com/user-attachments/assets/438761e5-2dff-4b95-96a2-6e5ebfa07b9a)

<br>

On the https://management.service.imperva.com/identity/users (`Account management --> User management --> Users`) page, add a new user (for the sake of simplicity, let's also call him `Cache Cleaner`), with e-mail address controlled by the Imperva managing team, and assign him the `Cache_Cleaner` role.

<br>

Imperva will send an activation e-mail to this address - follow the link in the mail and complete the user's registration. It looks like this:
```
https://authentication-management.service.imperva.com/activate?o_token=xxxxxxxxxxxxxxxxxxxx
```
You'll need to set up password for the user and maybe 2FA, according to your account's settings. You won't need to disclose them to anyone.

Browse the Imperva console as this user - you'll see it's allowed to see some basic settings of sites under this account (their "origin server", DNS configuration, traffic rules) - but not security policies, monitoring data, certificates and most of other parameters).

<br>

As administrator, you can disallow this user to use the console - return to the https://management.service.imperva.com/identity/users page and select for him - `Set as API-only user`:

![image](https://github.com/user-attachments/assets/7ada0660-0e43-436c-8e6c-f76b325b100f)

At next login attempt, the user will get - `Your access is restricted to API use only`:

![image](https://github.com/user-attachments/assets/c4bd3032-c98a-4d25-b06f-139614558ec1)

<br>

Now, the main part - at https://management.service.imperva.com/identity/users, select `Edit` for the user, go to `API keys` tab and add a key. Give it some name (for instance, `To_clean_sites_cache`), description and expiration period (can be also set to `Never`), and enable the key:

![image](https://github.com/user-attachments/assets/777dfe5f-0022-4545-9538-cee5a17a4a27)

You will get two parameters, looking like this:
```
API id: 133606
API key: 77afe3cc-bba7-4a63-b371-0a92c1b2e972
```
Store them in a safe place.

![image](https://github.com/user-attachments/assets/2a744dcb-9016-413e-b9d4-7885a79fd6aa)

Handle this key to people who can be trusted with cleaning the cache. You can disable or revoke it anytime:

![image](https://github.com/user-attachments/assets/179edb93-42fb-4222-891d-40184164fe63)

It's also possible to allow use of the key from particular IP addresses or ranges. You can also define multiple such API-only users, with different IP ranges for different teams.

<br>

***
***
<br>

### Using API keys

Any API call to Imperva must be authenticated by adding two HTTP headers, [as described here](https://docs.imperva.com/bundle/api-docs/page/api/authentication.htm):
```
x-API-Id: 133606
x-API-Key: 77afe3cc-bba7-4a63-b371-0a92c1b2e972
```

For instance, call to list all sites under the Imperva account:
```
curl -X POST -H "x-API-Id: 133606" -H "x-API-Key: 77afe3cc-bba7-4a63-b371-0a92c1b2e972" https://my.imperva.com/api/prov/v1/sites/list
```
<br>

It returns a JSON, which, among other things, contains IDs of Imperva sites. Or administrators can just send IDs of relevant sites, together with `API id` & `API key`, to the people supposed to perform the task.

Such ID will be needed for cache purging call - see more about the call's options [here](https://docs.imperva.com/bundle/cloud-application-security/page/cloud-v1-api-definition.htm):
```
C:\> curl -X POST -H "x-API-Id: 133606" -H "x-API-Key: 77afe3cc-bba7-4a63-b371-0a92c1b2e972" https://my.imperva.com/api/prov/v1/sites/cache/purge?site_id=76092333

{"res":0,"res_message":"OK","debug_info":{"id-info":"999999"}}
```
Mischief managed, cache of site `76092333` is purged. :-)