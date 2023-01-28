<sup>Navigate: [Home](../wiki) / [Classes](../wiki/classes) / Comment</sup>

```php
class Comment {}
```

The core class for comments. [View source here](../../blob/master/includes/class-comment.php).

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
- `getCommentAuthor` &mdash; fetch the author of a comment
  - Added: `Beta 1.1.0 snapshot 03`
  - Visibility: `public`
  - Params:
    - `int $id` &mdash; the comment's id
  - Return: `string`
- `getCommentAuthorId` &mdash; fetch the author id of a comment
  - Added: `Beta 1.1.0 snapshot 04`
  - Visibility: `public`
  - Params:
    - `int $id` &mdash; the comment's id
  - Return: `int`
- `getCommentContent` &mdash; fetch the content of a comment
  - Added: `Beta 1.1.0 snapshot 03`
  - Visibility: `public`
  - Params:
    - `int $id` &mdash; the comment's id
  - Return: `string`
- `getCommentCount`
- `getCommentDate` &mdash; fetch the submission date of a comment
  - Added: `Beta 1.1.0 snapshot 03`
  - Visibility: `public`
  - Params:
    - `int $id` &mdash; the comment's id
  - Return: `string`
- `getCommentDownvotes` &mdash; fetch the downvotes for a comment
  - Added: `Beta 1.1.0 snapshot 03`
  - Visibility: `public`
  - Params:
    - `int $id` &mdash; the comment's id
  - Return: `int`
- `getCommentFeed`
- `getCommentParent`
- `getCommentPermalink`
- `getCommentReplyBox`
- `getCommentStatus`
- `getCommentUpvotes` &mdash; fetch the upvotes for a comment
  - Added: `Beta 1.1.0 snapshot 03`
  - Visibility: `public`
  - Params:
    - `int $id` &mdash; the comment's id
  - Return: `int`
- `incrementVotes`
- `loadComments`
- `updateComment`