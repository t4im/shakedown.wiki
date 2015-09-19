## Syntax
Assertion statements are constructed by using the global or environment local `assert`, a selection of optional modifiers for a natural description, optional negation modifiers, and the assertion statement itself.
```
assert.[(is|are|was|has|does)(.|_)][(no|not)(.|_)]<assertion>
```
For example:
```lua
assert.equal()
assert.is.equal()
assert.are.equal()
```

Modifiers and assertion are case insensitive and can be chained using either `.` or `_`.

This allows us using lua keywords like `true`, `false`, `nil` or `not` without causing syntax errors:

```lua
assert.is.Not.True()
assert.is_not.True()
assert.is_not_true()
assert.is_not.True()
assert.is.NOT_True()
-- avoid:
assert.is.not.true()
```

## Assertions and Assumptions
### Expect a value
Assertion/Assumption | Expected value
--- | ---
`true` | `true`
`truthy` | not `false`, not `nil`
`false` | `false`
`falsy` | `false` or `nil`
`nil` | `nil`

```lua
--- compare identity: `expected == actual`
equal(expected, actual)
equals(expected, actual)
```

#### tables/lists
```lua
--- deep compare table keys and values
same(expected, actual)
--- assert entries in lists to be unique
unique(actual, deep)
```

#### numbers
```lua
near(expected, actual, tolerance)
```
#### strings
```lua
match(pattern, actual, [init, [plain]])
matches(pattern, actual, [init, [plain]])
```
`pattern`, `init` are defined as with [string.match](http://www.lua.org/manual/5.1/manual.html#pdf-string.match). If `plain` is defined, [string.find](http://www.lua.org/manual/5.1/manual.html#pdf-string.find) is used instead.
Also see the chapter on [patterns](http://www.lua.org/manual/5.1/manual.html#5.4.1).

### Expect a `type()`
* `boolean`
* `number`
* `string`
* `table`
* `nil`
* `userdata`
* `function`
* `thread`

### Expect an outcome to a function call
```lua
error(func, [expected_error])
errors(func, [expected_error])

error_matches(func, pattern, [init, [plain]])
error_match(func, pattern, [init, [plain]])
matches_error(func, pattern, [init, [plain]])
match_error(func, pattern, [init, [plain]])
```
`pattern`, `init` are defined as with [string.match](http://www.lua.org/manual/5.1/manual.html#pdf-string.match). If `plain` is defined, [string.find](http://www.lua.org/manual/5.1/manual.html#pdf-string.find) is used instead.
Also see the chapter on [patterns](http://www.lua.org/manual/5.1/manual.html#5.4.1).

### Expectations about metatables
```lua
--- test if of same type() and having the same metatable
same_class(expected, actual)
```

### Expect a specific class
* `itemstack`

### Expectations about Spies/Stubs/Mocks
```lua
called()
called_at_least(count)
called_at_most(count)
called_more_than(count)
called_less_than(count)

-- takes parameters or matchers
called_with(expected, ...)
returned_with(expected, ...)
```
Expected parameters for `*_with` can be exact parameters or [[Matchers]]