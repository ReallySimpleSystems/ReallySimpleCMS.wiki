<sup>Navigate: [Home](../wiki) / [Classes](../wiki/classes) / Comment</sup>

```php
class Comment {}
```

The core class for comments.

## Properties
- `$post` &mdash; the post the comment belongs to
  - Added: `Beta 1.1.0 snapshot 03`
  - Visibility: `private`
  - Type: `int`

## Methods
- `__construct` &mdash; class constructor
  - Added: `Beta 1.1.0 snapshot 03`
  - Visibility: `public`
  - Params:
    - `int $post` (optional) &mdash; the post the comment belongs to
- `createComment`
- `decrementVotes`
- `deleteComment`
- `getCommentAuthor`
- `getCommentAuthorId`
- `getCommentContent`
- `getCommentCount`
- `getCommentDate`
- `getCommentDownvotes`
- `getCommentFeed`
- `getCommentParent`
- `getCommentPermalink`
- `getCommentReplyBox`
- `getCommentStatus`
- `getCommentUpvotes`
- `incrementVotes`
- `loadComments`
- `updateComment`