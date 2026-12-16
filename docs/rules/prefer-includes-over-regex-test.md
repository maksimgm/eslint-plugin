# prefer-includes-over-regex-test

Prefer `includes()`, `startsWith()`, `endsWith()` or `===` over `RegExp.prototype.test()` when the regular expression only matches plain text.

✖️ Not recommended · ✅ Fixable · 🔶 Optionally uses types

## Examples

Incorrect:

```ts
/error/.test(message);

/^error/.test(message);

/error$/.test(message);

/^error$/.test(message);
```

Correct:

```ts
message.includes('error');

message.startsWith('error');

message.endsWith('error');

message === 'error';

// has a flag
/error/i.test(message);

// has special characters
/error: \d+/.test(message);
```

## Why

The string methods say what is being checked, and they don't need the regular expression engine to search for plain text.

## Types

`test()` converts its argument to a string first, so it also accepts numbers, `null` and other values. The string methods don't. With type information, the rule skips arguments that aren't strings. A value typed `any` is treated as a string.

## When not to use it

Without type information, or when the argument is typed `any`, the rule assumes the argument is a string. If you pass other values to `test()`, the fix can throw or change the result, so check the fixes or turn the rule off.
