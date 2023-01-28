<sup>Navigate: [Home](../wiki) / [Classes](../wiki/classes) / Comment</sup>

```php
class Comment {}
```

The core class for comments. [View full source](../../blob/master/includes/class-comment.php).

## Properties
```php
private int $post
```
The post the current comment belongs to.
- Added: `Beta 1.1.0 snapshot 03`
- [View source](../../blob/master/includes/class-comment.php#L16)

## Methods
```php
public function __construct(int $post = 0)
```
Class constructor.
- Added: `Beta 1.1.0 snapshot 03`
- Params:
  - `int $post` (optional) &mdash; The post the comment belongs to.
- [View source](../../blob/master/includes/class-comment.php#L25-L27)

```php
public function createComment(array $data): string
```
Create a new comment.
- Added: `Beta 1.1.0 snapshot 04`
- Params:
  - `array $data` &mdash; The comment data.
- Return: `string`
- [View source](../../blob/master/includes/class-comment.php#L343-L375)

```php
public function decrementVotes(int $id, string $type): int
```
Decrement (decrease) the vote count.
- Added: `Beta 1.1.0 snapshot 03`
- Params:
  - `int $id` &mdash; The comment's id.
  - `string $type` &mdash; The vote type (downvotes).
- Return: `int`
- [View source](../../blob/master/includes/class-comment.php#L437-L445)

```php
public function deleteComment(int $id): void
```
Delete a comment.
- Added: `Beta 1.1.0 snapshot 04`
- Params:
  - `int $id` &mdash; The comment's id.
- [View source](../../blob/master/includes/class-comment.php#L398-L407)

```php
public function getCommentAuthor(int $id): string
```
Fetch a comment's author.
- Added: `Beta 1.1.0 snapshot 03`
- Params:
  - `int $id` &mdash; The comment's id.
- Return: `string`
- [View source](../../blob/master/includes/class-comment.php#L37-L53)

```php
public function getCommentAuthorId(int $id): int
```
Fetch a comment's author ID.
- Added: `Beta 1.1.0 snapshot 04`
- Params:
  - `int $id` &mdash; The comment's id.
- Return: `int`
- [View source](../../blob/master/includes/class-comment.php#L63-L68)

```php
public function getCommentContent(int $id): string
```
Fetch a comment's content.
- Added: `Beta 1.1.0 snapshot 03`
- Params:
  - `int $id` &mdash; The comment's id.
- Return: `string`
- [View source](../../blob/master/includes/class-comment.php#L95-L100)

```php
public function getCommentCount(int $post): int
```
Fetch the number of comments assigned to the current post.
- Added: `Beta 1.1.0 snapshot 04`
- Params:
  - `int $post` &mdash; The post's id.
- Return: `int`
- [View source](../../blob/master/includes/class-comment.php#L187-L192)

```php
public function getCommentDate(int $id): string
```
Fetch a comment's submission date.
- Added: `Beta 1.1.0 snapshot 03`
- Params:
  - `int $id` &mdash; The comment's id.
- Return: `string`
- [View source](../../blob/master/includes/class-comment.php#L78-L85)

```php
public function getCommentDownvotes(int $id): int
```
Fetch a comment's number of downvotes.
- Added: `Beta 1.1.0 snapshot 03`
- Params:
  - `int $id` &mdash; The comment's id.
- Return: `int`
- [View source](../../blob/master/includes/class-comment.php#L125-L130)

```php
public function getCommentFeed(): void
```
Construct a comment feed.
- Added: `Beta 1.1.0 snapshot 03`
- Params:
  - none
- [View source](../../blob/master/includes/class-comment.php#L229-L235)

```php
public function getCommentParent(int $id): int
```
Fetch a comment's parent.
- Added: `Beta 1.1.0 snapshot 04`
- Params:
  - `int $id` &mdash; The comment's id.
- Return: `int`
- [View source](../../blob/master/includes/class-comment.php#L155-L160)

```php
public function getCommentPermalink(int $id): string
```
Fetch a comment's permalink.
- Added: `Beta 1.1.0 snapshot 03`
- Params:
  - `int $id` &mdash; The comment's id.
- Return: `string`
- [View source](../../blob/master/includes/class-comment.php#L170-L177)

```php
public function getCommentReplyBox(): void
```
Construct the reply box for a comment feed.
- Added: `Beta 1.1.0 snapshot 04`
- Params:
  - none
- [View source](../../blob/master/includes/class-comment.php#L200-L221)

```php
public function getCommentStatus(int $id): string
```
Fetch a comment's status.
- Added: `Beta 1.1.0 snapshot 03`
- Params:
  - `int $id` &mdash; The comment's id.
- Return: `string`
- [View source](../../blob/master/includes/class-comment.php#L140-L145)

```php
public function getCommentUpvotes(int $id): int
```
Fetch a comment's number of upvotes.
- Added: `Beta 1.1.0 snapshot 03`
- Params:
  - `int $id` &mdash; The comment's id.
- Return: `int`
- [View source](../../blob/master/includes/class-comment.php#L110-L115)

```php
public function incrementVotes(int $id, string $type): int
```
Increment (increase) the vote count.
- Added: `Beta 1.1.0 snapshot 03`
- Params:
  - `int $id` &mdash; The comment's id.
  - `string $type` &mdash; the vote type (upvotes)
- Return: `int`
- [View source](../../blob/master/includes/class-comment.php#L418-L426)

```php
public function loadComments(int $offset = 0; int $count = 10): void
```
Load a specified number of comments.
- Added: `Beta 1.2.2`
- Params:
  - `int $offset` (optional) &mdash; The offset (starting point).
  - `int $count` (optional) &mdash; The number of comments to load.
- [View source](../../blob/master/includes/class-comment.php#L245-L333)

```php
public function updateComment(array $data): void
```
Update an existing comment.
- Added: `Beta 1.1.0 snapshot 05`
- Params:
  - `array $data` &mdash; The comment data.
- [View source](../../blob/master/includes/class-comment.php#L384-L389)