**Docs Version: 20171105-02**
Pass parameters using POST form data.
> Base URL: https://vvps.breachnode.com/api/
# Common Errors
## API Key Error
> {"result":"error","code":"API_KEY_ERROR","reason":null}
## API Key Suspended
> {"result":"error","code":"API_KEY_DEACTIVATED","reason":null}
## Not exist Server
> {"result":"error","code":"NO_SERVER","reason":null}
## Reseller ID Mismatch
Note: This may be occur when server was migrated. Just explain that to your customer.
If it was occur, It will be noticed to current reseller!
> {"result":"error","code":"RESELLER_ID_MISMATCH","reason":"SERVER_RESELLER_NAME, SERVER_RESELLER_URL"}
# /create
Create a new VVPS instance.
## Parameters
### key
API key from BreachNode.
## Error Response
### Limit Exceed
This will occur if You reached VM count limit.
> {"result":"error","code":"VM_LIMIT_EXCEED","reason":null}
## Success Response
### Example
> {"result":"success","vm_id":"vm48d3w0948"}
### Response Description
> {"result":"success","vm_id":"[Created VM ID]"}
# /info
Retrieve VM Information from Server. Please note, VM WebSocket URL is changed every 10 seconds, so Request this everytime without caching.
## Parameters
### key
API key from BreachNode.
### server
VM ID. Will get when Create VM.
## Success Response
### Example
>{"result":"success","console_ws_url":"wss:\/\/vp1.breachnode.com:6574\/59e2455b6d64f\/00da5c30851e7983c819ff0cdb0167ac","server_ip":"vp1.breachnode.com","ftp":{"host":"vp1.breachnode.com","user":"59e2455b6d64f","pass":"a0cd0629ad5345f6343356drf9368702","port":7002},"migration_allowed":"1"}
### Response Description
> {"result":"success","console_ws_url":"Console WebSocket URL","server_ip":"Server IP","ftp":{"host":"FTP Hostname","user":"FTP Username","pass":"FTP Password","port":FTP Port},"migration_allowed":"If Allowed, 1, or not, 0"}
# /migrate_allow
Change migrate allowed flag.
## Parameters
### key
API key from BreachNode.
### server
VM ID. Will get when Create VM.
### allowed
To allow, put 1. Or not, put 0.
### Example
> {"result":"success"}
# /migrate
Migrate VM from another provider.
## Parameters
### key
API key from BreachNode.
### server
VM ID. Will get when Create VM.
## Error Response
### Migrate Not Allowed
This will occur if VM wasn't permitted to migrated. Change It from current reseller system.
> {"result":"error","code":"MIGRATE_NOT_ALLOWED","reason":"SERVER_RESELLER_NAME, SERVER_RESELLER_URL"}
### Same Reseller
This will occur if new and old reseller are same.
> {"result":"error","code":"RESELLERS_ARE_SAME","reason":null}
## Success Response
### Example
> {"result":"success"}
### Response Description
> {"result":"success"}
# Webhook
We will invoke web hook on your server once if there is any change or useful information.
Make `webhook.php` on your registered url, and make these things.
Please note, We will **NOT** consider your server response. We will just invoke it. If your server was failed to response, We'll do nothing.
Check out our webhook url:
> webhook.php?type=ACCESS_DENIED&server=dsfsdfsdfs&src_name=fsdfsdfdf&src_url=fsdfdsfsdf

This will invoked if different api id is tried to access your server. 
This is list of action part:
## ACCESS_DENIED
This will invoked if different api id is tried to access your server. 
### src_name
This will include service name who tried to access your server.
### src_url
This will include service url who tried to access your server.
## MIGRATE_DENIED
This will invoked if someone tried to migrate your server but failed because migrate is not enabled.
### src_name
This will include service name who tried to migrate your server.
### src_url
This will include service url who tried to migrate your server.
## MIGRATE_SUCCESS
This will invoked if your server was migrated.
### src_name
This will include service name who migrated your server.
### src_url
This will include service url who migrated your server.