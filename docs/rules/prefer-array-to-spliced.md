# prefer-array-to-spliced

Prefer `Array.prototype.toSpliced()` over copying an array and then calling `splice()` on the copy.

✅ Recommended · ✅ Fixable · 🔶 Optionally uses types

## Examples

Incorrect:

```ts
const withoutFirst = [...items];
withoutFirst.splice(0, 1);

const withExtra = items.slice();
withExtra.splice(2, 0, 'extra');
```

Correct:

```ts
const withoutFirst = items.toSpliced(0, 1);

const withExtra = items.toSpliced(2, 0, 'extra');

// changes the original array on purpose
items.splice(0, 1);

// uses the removed elements, which `toSpliced()` doesn't return
const removed = [...items].splice(0, 1);
```

## Why

`toSpliced()` returns a changed copy and leaves the original array alone, so the copy and the edit become one expression.

`splice()` returns the removed elements, while `toSpliced()` returns the new array. That's why the rule only reports a copy that is spliced in the very next statement, with the return value unused.

## Types

With type information, the rule skips values that aren't arrays, such as a `Set` copied with `[...set]`.

Typed arrays such as `Uint8Array` are still reported, but they don't have a `toSpliced()` method, so don't apply the fix to them.

## When not to use it

`toSpliced()` needs Node.js 20 or later. Turn this rule off if you support older versions without a polyfill.
