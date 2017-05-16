# Setting up an API Key

# V1 Endpoints

## GET /api/v1/:unit_shortname/packages/:package_branch/:version

Description: Determine if a specific version is already uploaded to a specific `unit` and `package_branch` combination.

If 1.0 of a package exists, in production for a given unit and package branch, and the request is something like `/api/v1/unit_name/packages/Firefox/1.0`.

Success Response:
```json
{
  "exist": true,
  "version": "1.0",
  "environment": "production"
}
```

If the package doesn't exist for the `unit` or `package branch`, it will return the following:

Failure Response:
```json
{
  "exist": false
}
```

## GET /api/v1/:unit_shortname/packages

Description: Return all packages (nested instead of `package_branches`)

Example: 
``` json
[
   {
      "package_branch":{
         "name":"firefox_app",
         "display":"Firefox",
         "category":"Applications",
         "packages":[
            {
                "version": "1.0",
                "environment": "production"
            },
            {
                "version": "2.0",
                "environment": "staging"
            }
         ]
      }
   }
]
```

## POST /api/v1/:unit_shortname/packages

Description: Upload a package to a specific unit and place in the first `environment` (likely staging).

Success Response: 

```json
{
  "type": "success",
  "message": "Package successfully uploaded",
  "url": "https://munkiserver.url/unit/packages/package_branch/1.1",
  "edit_url": "https://munkiserver.url/unit/packages/package_branch/1.1/edit"
}
```

Failure Response:

```json
{
  "type": "failure",
  "message": "A problem occurred while processing package upload: #{error_message}"
}
```


