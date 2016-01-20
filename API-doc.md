#API doc

##Index
| Method | URL Template | Description
|--------|--------|--------|
| GET | /api | API entry point. It shows a welcome message |
| POST | /api/users | Add a new user |
| GET | /api/auth | Check the credentials of a user |
| GET | /api/bookmarks | Get the whole bookmarks collection of a user |
| POST | /api/bookmarks | Add a bookmark to a user's collection |
| GET | /api/bookmarks/search | Get all the bookmarks with the requeriments given |
| GET | /api/bookmarks/bookmark | Search single bookmark by given URL of a user |
| GET | /api/bookmarks/:bookmarkId | Get single bookmark |
| PATCH | /api/bookmarks/:bookmarkId | Update single bookmark |
| DELETE | /api/bookmarks/:bookmarkId | Remove single  bookmark |
| GET | /api/tags | Get all tags from a single user |

##Content

###Add a new user
| Method | URL Template | Description
|--------|--------|--------|
| POST | /api/users | Add a new user |

| Header | Description |
|--------|--------|
| Authentication | Basic HTML Authentication | 

###Check the credentials of a user
| Method | URL Template | Description
|--------|--------|--------|
| GET | /api/auth | Check the credentials of a user |

| Header | Description |
|--------|--------|
| Authentication | Basic HTML Authentication | 

###Get the whole bookmarks collection of a user
| Method | URL Template | Description
|--------|--------|--------|
| GET | /api/bookmarks | Get the whole bookmarks collection of a user |

| Header | Description |
|--------|--------|
| Authentication | Basic HTML Authentication | 

| Field | Type | Description |
|--------|--------|--------|
| sortBy | text | It can be sort by: name or date |
| offset | number | The number of pages to skip |
| pagsize | number | The number of bookmaks for each page |

### Add a bookmark to a user's collection
| Method | URL Template | Description
|--------|--------|--------|
| POST | /api/bookmarks | Add a bookmark to a user's collection |

| Header | Description |
|--------|--------|
| Authentication | Basic HTML Authentication | 

| Field | Type | Description |
|--------|--------|--------|
| name | text | Bookmark name |
| link | text | Bookmark link |
| description | text | Bookmark description |

### Get single bookmark
| Method | URL Template | Description |
|--------|--------|--------|
| GET | /bookmarks/:bookmarkId | Get single bookmark |

| Header | Description |
|--------|--------|
| Authentication | Basic HTML Authentication | 

### Update single bookmark
| Method | URL Template | Description |
|--------|--------|--------|
| PATCH | /bookmarks/:bookmarkId | Update single bookmark |

| Header | Description |
|--------|--------|
| Authentication | Basic HTML Authentication | 

### Remove single  bookmark
| Method | URL Template | Description |
|--------|--------|--------|
| DELETE | /bookmarks/:bookmarkId | Remove single bookmark |

| Header | Description |
|--------|--------|
| Authentication | Basic HTML Authentication | 

### Search all the bookmarks with the requeriments given
| Method | Url Template | Description |
|--------|--------|--------|
| GET | /api/bookmarks/search | Get all the bookmarks with the requeriments given |

| Header | Description |
|--------|--------|
| Authentication | Basic HTML Authentication | 

| Field | Type | Description |
|--------|--------|--------|
| sortBy | text | It can be sort by: name or date |
| offset | number | The number of pages to skip |
| pagsize | number | The number of bookmaks for each page |
| search | text | Search criteria |
| tags | text | Tags to include to the search |

### Search single bookmark by given URL of a user
| Method | Url Template | Description |
|--------|--------|--------|
| GET | /api/bookmarks/bookmark | Search single bookmark by given URL of a user |

| Header | Description |
|--------|--------|
| Authentication | Basic HTML Authentication | 

| Field | Type | Description |
|--------|--------|--------|
| url | text | Url to search |

###  Get all tags from a single user
| Method | Url Template | Description |
|--------|--------|--------|
| GET | /api/tags | Get all tags from a single user |

| Header | Description |
|--------|--------|
| Authentication | Basic HTML Authentication | 

