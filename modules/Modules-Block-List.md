The `blockList` internal module serves to manage users that are blocked from using chat commands, participating in games/contests/etc. or gaining loyalty points. This is used internally to optionally block other chat bots, the broadcaster, and the bot itself.

# Globals

*none*

# Block Detection Method

`isBlocked` - determine user's blocked status

## Expected Argument

`user` - String

## Example

```javascript
if (this.blockList.isBlocked("username")) {
	// do something cool
}
```
