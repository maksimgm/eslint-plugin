# prefer-array-some

Prefer `Array.prototype.some()` over `find()` and `filter().length` when you only need to know whether a matching element exists.

✅ Recommended · ✅ Fixable · 💡 Has suggestions · 🔶 Optionally uses types

## Examples

Incorrect:

```ts
if (users.find((user) => user.isAdmin)) {
}

const hasAdmin = users.find((user) => user.isAdmin) !== undefined;

if (users.filter((user) => user.isAdmin).length > 0) {
}

const hasNoAdmin = !users.filter((user) => user.isAdmin).length;
```

Correct:

```ts
if (users.some((user) => user.isAdmin)) {
}

const hasAdmin = users.some((user) => user.isAdmin);

const hasNoAdmin = !users.some((user) => user.isAdmin);

// the element is used
const admin = users.find((user) => user.isAdmin);

// the count is used
const adminCount = users.filter((user) => user.isAdmin).length;
```

## Why

`filter()` calls the callback for every element and builds a new array, only for its length to be checked. `some()` stops at the first match and doesn't create an array.

`find()` also stops at the first match, but it returns the element. If that element is falsy, the check gives the wrong answer:

```ts
const numbers = [0, 1, 2];

Boolean(numbers.find((n) => n < 1)); // false, it found 0
numbers.some((n) => n < 1); // true
```

## Fixes and types

`filter().length` checks are always fixed automatically.

Replacing `find()` can change the result, as in the example above. It's only fixed automatically when type information and `strictNullChecks` show that the element can't be falsy (or can't be `undefined`, for `=== undefined` and `!== undefined` checks). Otherwise the fix is offered as a suggestion.
