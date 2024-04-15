Original PR up at - https://github.com/rr-/szurubooru/pull/403 need to follow advice given, should render dep issues moot.

## Effective Server/API Changes:
* A new route is added, GET `/post/<post_id>/pool-posts-around`. Returns a list with an item for each pool that the given post-id is in. Sample result:
```
[
  {
    "pool": {
      (full Pool model here)
    },
    "first_post": {"id": 124, "thumbnailUrl": "/url/to/thumbnail"},
    "prev_post": {"id": 122, "thumbnailUrl": "/url/to/thumbnail"},
    "next_post": {"id": 121, "thumbnailUrl": "/url/to/thumbnail"},
    "last_post": {"id": 128, "thumbnailUrl": "/url/to/thumbnail"},
  },
]
```

* Update both base and post search configs to be able to handle new `sort:pool` keyword. *multi search columns*
* Pool search config was updated (to work? only a few minor changes).
* Executor got update to get_around to support abstracted base/post search configs.
* Executor got update to handle multiple search columns in _prepare_db_query
