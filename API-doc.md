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

| Field | Type | Description |
|--------|--------|--------|
| username | text | User unique id |
| password | text | User password |

###Check the credentials of a user
| Method | URL Template | Description
|--------|--------|--------|
| GET | /api/auth | Check the credentials of a user |

| Field | Type | Description |
|--------|--------|--------|
| username | text | User unique id |
| password | text | User password |

###Get the whole bookmarks collection of a user
| Method | URL Template | Description
|--------|--------|--------|
| GET | /api/bookmarks | Get the whole bookmarks collection of a user |

| Field | Type | Description |
|--------|--------|--------|
| username | text | User unique id |
| password | text | User password |
| sortBy | text | It can be sort by: name or date |

### Add a bookmark to a user's collection
| Method | URL Template | Description
|--------|--------|--------|
| POST | /api/bookmarks | Add a bookmark to a user's collection |
#### Parameters
| Field | Type | Description |
|--------|--------|--------|
| username | text | User unique id |
| password | text | User password |
| name | text | Bookmark name |
| link | text | Bookmark link |
| description | text | Bookmark description |

### Get single bookmark
| Method | URL Template | Description
|--------|--------|--------|
| GET | /bookmarks/:bookmarkId | Get single bookmark |

| Field | Type | Description |
|--------|--------|--------|
| username | text | User unique id |
| password | text | User password |

### Update single bookmark
| Method | URL Template | Description
|--------|--------|--------|
| PATCH | /bookmarks/:bookmarkId | Update single bookmark |

| Field | Type | Description |
|--------|--------|--------|
| username | text | User unique id |
| password | text | User password |

### Remove single  bookmark
| Method | URL Template | Description
|--------|--------|--------|
| DELETE | /bookmarks/:bookmarkId | Remove single bookmark |

| Field | Type | Description |
|--------|--------|--------|
| username | text | User unique id |
| password | text | User password |