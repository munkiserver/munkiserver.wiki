# Setting up an API Key

# V1 Endpoints

## GET /api/v1/:unit_shortname/packages/:package_branch/:version

Description: Determine if a specific version is already uploaded to a specific `unit` and `package_branch` combination.

If 1.0 of a package exists, in production for a given unit and package branch, and the request is something like `/api/v1/unit_name/packages/Firefox/1.0`, it will return:

```json
{
  "exist": true,
  "version": "1.0",
  "environment": "production"
}
```

If the package doesn't exist for the `unit` or `package branch`, it will return the following:

```json
{
  "exist": false
}
```

## GET /api/v1/:unit_shortname/packages

## POST /api/v1/:unit_shortname/packages

Description: 

Responses: 

Example: ``


