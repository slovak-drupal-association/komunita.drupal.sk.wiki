# URL structure for REST services

Pattern:
- `/api/v<version>/endpoints`
- `/api/v<version>/endpoints/<ID>`

Please notice plural form of endpoint name.

Example:

- `[GET] /api/v1/articles` provides article listing
- `[GET] /api/v1/articles/1` returns specific article

Other operations (CRUD) are `POST`, `PUT`, `PATCH`, `DELETE`.

Read this [great article](http://www.vinaysahni.com/best-practices-for-a-pragmatic-restful-api) about best practices for implementing REST services.
