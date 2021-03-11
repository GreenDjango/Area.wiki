### Root
|**Route**|**Method**|**Need Auth**|
|:---|:---|:---|
|`/`|GET|`false`|
|`/about.json`|GET|`false`|

### Auth
|**Route**|**Method**|**Need Auth**|**body**|
|:---|:---|:---|:---|
|`/signup`|POST|`false`|`UserCredentials`|
|`/login`|POST|`false`|`UserCredentials`|
|`/oauth/google`|POST|`false`|

### Action
|**Route**|**Method**|**Need Auth**|**body**|**querry**|
|:---|:---|:---|:---|:---|
|`/actions`|GET|`true`|
|`/action`|GET|`true`| |`id`|
|`/action`|DELETE|`true`| |`id`|
|`/action`|PUT|`true`|`ActionData`|
|`/action`|POST|`true`|`ActionData`|
|`/action/sync`|GET|`true`|

### Service
|**Route**|**Method**|**Need Auth**|**body**|**querry**|
|:---|:---|:---|:---|:---|
|`/services`|GET|`true`|
|`/subservice`|POST|`true`|`SubServiceData`|
|`/service`|GET|`true`| |`id`|
|`/service`|DELETE|`true`| |`id`|
|`/service/discordBot`|POST|`true`|`DiscordCredentials`|