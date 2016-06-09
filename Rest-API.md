## Menu
- [Introduction](#introduction)
- [Get status](#get-status)
- [Get configuration](#get-configuration)
- [Get members](#get-members)
- [Get logs](#get-logs)
- [Get store](#get-store)
- [Get node](#get-node)
- [Get key](#get-key)
- [Create node](#create-node)
- [Create key](#create-key)
- [Put a value in a key](#put-a-value-in-a-key)
- [Delete a node](#delete-a-node)
- [Delete a key](#delete-a-key)

=====

### [Introduction](#introduction)

All of these examples use Curl. Gaggle provides SSL self-signed certificate by default. To use it with Curl, you must specify the -k option : 
```
curl -k -u [username]:[password] -X GET https://[ip]:8000/api/status
```

With PowerShell, it's more complicated but not impossible. At the beginning of your script, you must specify this : 
```powershell
# Accept self signed certificates
add-type @"
        using System.Net;
        using System.Security.Cryptography.X509Certificates;

            public class AcceptSelfSignedCerts : ICertificatePolicy {
            public AcceptSelfSignedCerts() {}
            public bool CheckValidationResult(
                ServicePoint sPoint, X509Certificate cert,
                WebRequest wRequest, int certProb) {
                return true;
            }
        }
"@
[System.Net.ServicePointManager]::CertificatePolicy = new-object AcceptSelfSignedCerts 
```

Then : 
```powershell
$secpasswd  = ConvertTo-SecureString "mypassword" -AsPlainText -Force
$cred 	    = New-Object System.Management.Automation.PSCredential("mylogin", $secpasswd)

Invoke-RestMethod -Credential $cred -Method GET -Uri "https://[ip]:8000/api/status"
```

Authentication is mandatory. The default account is : 
- Login: default
- Password : 6agg1e!! 

**Consider changing it!**

=====

### [Get status](#get-status)
```
curl -u [username]:[password] -X GET https://[ip]:8000/api/status
```
##### Response :
```json
{
    "sdate":1464384359801,
    "suptime":1743,
    "hostname":"my-hostname1",
    "system":"Linux",
    "version":"3.16.0-4-amd64",
    "arch":"x64",
    "ouptime":613317
}
```
##### Details : 
- sdate: Starting date of the service
- suptime: Service uptime
- ouptime: OS uptime

=====

### [Get configuration](#get-configuration)
```
curl -u [username]:[password] -X GET https://[ip]:8000/api/config
```
##### Response :
```json
{
    "clusterId":"id",
    "members":[
        {
            "address":"192.168.0.1",
            "hostname":"my-hostname1",
            "timestamp":1464384359813
        },
        {
            "address":"192.168.0.2",
            "hostname":"my-hostname2",
            "timestamp":1464384361903
        }
    ]
}
```

=====

### [Get members](#get-members)
```
curl -u [username]:[password] -X GET https://[ip]:8000/api/config/members
```
##### Response :
```json
[
    {
        "address":"192.168.0.1",
        "hostname":"my-hostname1",
        "timestamp":1464384359813
    },
    {
        "address":"192.168.0.2",
        "hostname":"my-hostname2",
        "timestamp":1464384361903
    }
]
```

=====

### [Get logs](#get-logs)
```
curl -u [username]:[password] -X GET https://[ip]:8000/api/log
```
##### Response :
```json
[
    { "date":1464384359803, "type":"NFO", "msg":"Starting..."},
    { "date":1464384359807, "type":"NFO", "msg":"Host Discovery module is started."},
    { "date":1464384359813, "type":"ERR", "msg":"Can't load store.json file."},
    { "date":1464384365814, "type":"NFO", "msg":"Updating store from an existing host..."},
    { "date":1464384365840, "type":"NFO", "msg":"API is listening on 192.168.0.1:8000"},
    { "date":1464384365858, "type":"NFO", "msg":"The store is updated from 192.168.0.2."},
    { "date":1464384365860, "type":"NFO", "msg":"Store saved to store.json file."}
]
```

=====

### [Get store](#get-store)
```
curl -u [username]:[password] -X GET https://[ip]:8000/api/store
```
##### Response :
```json
{
    "test": {
        "key1":"My string value 1",
        "key2":"My string value 2"
    },
    "test2": {
        "key1":"My another string value"
    }
}
```

=====

### [Get node](#get-node)
```
curl -u [username]:[password] -X GET https://[ip]:8000/api/store/[node1]
```
##### Response :
```json
{
    "key1":"My string value 1",
    "key2":"My string value 2"
}
```

=====

### [Get key](#get-key)
```
curl -u [username]:[password] -X GET https://[ip]:8000/api/store/[node1]/[key1]
```
##### Response :
```json
My string value 1
```

=====

### [Create node](#create-node)
```
curl -u [username]:[password] -X POST https://[ip]:8000/api/store/[node1]
```
##### Response :
- **201** : Created
- **400** : Bad Request
- **409** : Conflict

=====

### [Create key](#create-key)
```
curl -u [username]:[password] -X POST https://[ip]:8000/api/store/[node1]/[key1]
```
##### Response :
- **201** : Created
- **400** : Bad Request
- **404** : Not found
- **409** : Conflict

=====

### [Put a value in a key](#put-a-value-in-a-key)
```
curl -u [username]:[password] -H "Content-Type: application/json" -X PUT -d '{"value":"My string value 1"}' http://[ip]:8000/api/store/[node1]/[key1]
```
##### Response :
- **200** : OK
- **400** : Bad Request
- **404** : Not found

=====

### [Delete a node](#delete-a-node)
```
curl -u [username]:[password] -X DELETE -https://[ip]:8000/api/store/[node1]
```
##### Response :
- **200** : OK
- **400** : Bad Request
- **404** : Not found

=====

### [Delete a key](#delete-a-key)
```
curl -u [username]:[password] -X DELETE -https://[ip]:8000/api/store/[node1]/[key1]
```
##### Response : 
- **200** : OK
- **400** : Bad Request
- **404** : Not found