<sup>Navigate: [Home](../wiki) / [Classes](../wiki/classes) / Login</sup>

```php
class Login {}
```
The core class for logins. [View full source](../blob/master/includes/class-login.php).

## Properties
```php
private const int PW_LENGTH = 8
```
The minimum password length.
- Added: `Alpha 2.0.7`
- [View source](../blob/master/includes/class-login.php#L16)

```php
private bool $https
```
Whether HTTPS is enabled on the server.
- Added: `Beta 1.1.4`
- [View source](../blob/master/includes/class-login.php#L25)

```php
private string $ip_address
```
The current user's IP address.
- Added `Beta 1.2.0_snapshot_01`
- [View source](../blob/master/includes/class-login.php#L34)

## Methods
### Public methods
```php
public function __construct()
```
Class constructor.
- Added: `Beta 1.1.4`
- Params:
  - none
- [View source](../blob/master/includes/class-login.php#L42-L45)

```php
public function forgotPasswordForm(): void
```
Construct the "Forgot Password" form.
- Added: `Alpha 2.0.3`
- Params:
  - none
- [View source](../blob/master/includes/class-login.php#L545-L565)

```php
public function logInForm(): void
```
Construct the "Log In" form.
- Added: `Alpha 2.0.3`
- [View source](../blob/master/includes/class-login.php#L53-L93)

```php
public function resetPasswordForm(): void
```
Construct the "Reset Password" form.
- Added: `Alpha 2.0.5`
- Params:
  - none
- [View source](../blob/master/includes/class-login.php#L644-L688)

```php
public function userLogout(string $session): void
```
Log the user out.
- Added: `Alpha 2.0.1`
- Params:
  - `string $session` &mdash; The session value.
- [View source](../blob/master/includes/class-login.php#L527-L537)

### Private methods
```php
private function emailExists(string $email): bool
```
Check whether an email already exists in the database.
- Added: `Alpha 2.0.2`
- Params:
  - `string $email` &mdash; The email.
- Return: `bool`
- [View source](../blob/master/includes/class-login.php#L412-L417)

```php
private function getBlacklistDuration(string $name): int
```
Fetch a blacklist's duration.
- Added: `Beta `1.2.0_snapshot_01`
- Params:
  - `string $name` &mdash; The blacklist's name.
- Return: `int`
- [View source](../blob/master/includes/class-login.php#L442-L471)

```php
private function isBlacklisted(string $login): bool
```
Check whether the login or IP address is blacklisted.
- Added: `Beta 1.2.0_snapshot_01`
- Params:
  - `string $login` &mdash; The login or IP address.
- Return: `bool`
- [View source](../blob/master/includes/class-login.php#L219-L224)

```php
private function isValidCaptcha(string $captcha): bool
```
Check whether a captcha value is valid.
- Added: `Alpha 2.0.0`
- Params:
  - `string $captcha` &mdash; The captcha value.
- Return: `bool`
- [View source](../blob/master/includes/class-login.php#L256-L258)

```php
private function isValidCookie(string $login, string $key): bool
```
Check whether a reset password cookie is valid.
- Added: `Alpha 2.0.6`
- Params:
  - `string $login` &mdash; The user's login.
  - `string $key` &mdash; The cookie hash key.
- Return: `bool`
- [View source](../blob/master/includes/class-login.php#L738-L743)

```php
private function isValidPassword(string $login, string $password): bool
```
Check whether a password is valid.
- Added: `Alpha 2.0.0`
- Params:
  - `string $login` &mdash; The username or email.
  - `string $password` &mdash; The password.
- Return: `bool`
- [View source](../blob/master/includes/class-login.php#L235-L246)

```php
private function sanitizeData(string $data, string $filter = null): string
```
Sanitize user input data.
- Added: `Alpha 2.0.1`
- Params:
  - `string $data` &mdash; The data to sanitize.
  - `string $filter` (optional) &mdash; The filter to use.
- Return: `string`
- [View source](../blob/master/includes/class-login.php#L482-L493)

```php
private function sessionExists(string $session): bool
```
Check whether a session already exists in the database.
- Added: `Alpha 2.0.2`
- Params:
  - `string $session` &mdash; The session value.
- Return: `bool`
- [View source](../blob/master/includes/class-login.php#L397-L402)

```php
private function shouldBlacklist(string $ip_address, string $login): void
```
Check whether the login or IP address should be blacklisted.
- Added: `Beta 1.2.0_snapshot_05`
- Params:
  - `string $ip_address` &mdash; The IP address.
  - `string $login` &mdash; The login.
- [View source](../blob/master/includes/class-login.php#L268-L387)

```php
private function statusMsg(string $text, bool $success = false): string
```
Construct a status message.
- Added: `Alpha 2.0.0`
- Params:
  - `string $text` &mdash; The message's text.
  - `bool $success` (optional) &mdash; Whether the submission was successful.
- Return: `string`
- [View source](../blob/master/includes/class-login.php#L504-L518)

```php
private function usernameExists(string $username): bool
```
Check whether a username already exists in the database.
- Added: `Alpha 2.0.0`
- Params:
  - `string $username` &mdash; The username.
- Return: `bool`
- [View source](../blob/master/includes/class-login.php#L427-L432)

```php
private function validateForgotPasswordData(array $data): string
```
Validate the forgotten password data.
- Added: `Alpha 2.0.5`
- Params:
  - `array $data` &mdash; The form data.
- Return: `string`
- [View source](../blob/master/includes/class-login.php#L575-L636)

```php
private function validateLoginData(array $data): string
```
Validate the "Log In" form data and log the user in.
- Added: `Alpha 2.0.0`
- Params:
  - `array $data` &mdash; The form data.
- Return: `string`
- [View source](../blob/master/includes/class-login.php#L103-L209)

```php
private function validateResetPasswordData(array $data): string
```
Validate the reset password data.
- Added: `Alpha 2.0.5`
- Params:
  - `array $data` &mdash; The form data.
- Return: `string`
- [View source](../blob/master/includes/class-login.php#L698-L727)