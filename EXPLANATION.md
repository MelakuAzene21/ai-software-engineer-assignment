# Bug Fix Explanation

## What was the bug?
The OAuth2 token refresh logic in `HttpClient.request()` failed to refresh tokens when they were plain objects instead of `OAuth2Token` instances.

## Why did it happen?
The condition `!this.oauth2Token || (this.oauth2Token instanceof OAuth2Token && this.oauth2Token.expired)` only checked for missing tokens or expired `OAuth2Token` instances. When `oauth2Token` was a plain object like `{ accessToken: "stale", expiresAt: 0 }`, it was truthy but not an `OAuth2Token` instance, so the condition evaluated to `false` and no refresh occurred.

## Why does your fix solve it?
I added `!(this.oauth2Token instanceof OAuth2Token)` to the condition. Now any token that isn't an `OAuth2Token` instance (including plain objects, null, or undefined) triggers a refresh, ensuring only valid `OAuth2Token` instances are used.

## What's one realistic case your tests still don't cover?
The tests don't cover the case where `oauth2Token` is an invalid type like a string, number, or array - these would also trigger the refresh with the current fix but aren't explicitly tested.
