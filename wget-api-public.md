## upload package
This is a raw multipart form post.


## get package list

GET *http://localhost:3000/web/Catalog/PackageAllVersions?name=package&reposlug=default*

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
   },
   {
      "id":3,
      "created_at":"2017-11-14 17:24:16",
      "updated_at":"2017-11-14 17:24:16",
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
      "id":4,
      "created_at":"2017-11-14 17:25:18",
      "updated_at":"2017-11-14 17:25:18",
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
      "id":5,
      "created_at":"2017-11-14 17:26:24",
      "updated_at":"2017-11-14 17:26:24",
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
      "id":6,
      "created_at":"2017-11-14 17:27:30",
      "updated_at":"2017-11-14 17:27:30",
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
      "id":7,
      "created_at":"2017-11-14 17:28:04",
      "updated_at":"2017-11-14 17:28:04",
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
      "id":8,
      "created_at":"2017-11-14 17:28:22",
      "updated_at":"2017-11-14 17:28:22",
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
      "id":9,
      "created_at":"2017-11-14 17:29:08",
      "updated_at":"2017-11-14 17:29:08",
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
      "id":10,
      "created_at":"2017-11-14 17:29:35",
      "updated_at":"2017-11-14 17:29:35",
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
      "id":11,
      "created_at":"2017-11-14 17:30:19",
      "updated_at":"2017-11-14 17:30:19",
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
      "id":12,
      "created_at":"2017-11-14 17:31:26",
      "updated_at":"2017-11-14 17:31:26",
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

## get package

GET http://localhost:3000/web/Catalog/Package?name=package&version=1.2.4&reposlug=default

RESULT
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
