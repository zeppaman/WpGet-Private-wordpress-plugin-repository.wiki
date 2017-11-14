## upload package
This is a raw multipart form post.
```bash

```

## get package list
Returns all version of a package

GET *http://localhost:3000/web/Catalog/PackageAllVersions?name=package&reposlug=default*
```json
RESULT
[
   {
      "id":1,
      "created_at":"2017-11-14 17:18:06",
      "updated_at":"2017-11-14 17:18:06",
      "reposlug":"default",
      "name":"package",
      "description":"",
      "major":1,
      "minor":2,
      "build":4,
      "version":"1.2.4",
      "relativepath":"default\/package\/1.2.4\/package_1.2.4.zip"
   },
   {
      "id":2,
      "created_at":"2017-11-14 17:23:04",
      "updated_at":"2017-11-14 17:23:04",
      "reposlug":"default",
      "name":"package",
      "description":"",
      "major":1,
      "minor":2,
      "build":4,
      "version":"1.2.4",
      "relativepath":"default\/package\/1.2.4\/package_1.2.4.zip"
   }
]
```
## get package
Returns specified version of a package. If version is omitted, returns the last one.

GET http://localhost:3000/web/Catalog/Package?name=package&version=1.2.4&reposlug=default

RESULT
```json
{
   "id":1,
   "created_at":"2017-11-14 17:18:06",
   "updated_at":"2017-11-14 17:18:06",
   "reposlug":"default",
   "name":"package",
   "description":"",
   "major":1,
   "minor":2,
   "build":4,
   "version":"1.2.4",
   "relativepath":"default\/package\/1.2.4\/package_1.2.4.zip"
}
```