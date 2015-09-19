These follow the syntax described in [[Syntax]].
### Match a value
Matcher | Matches
--- | ---
`_` | anything
`true` | `true`
`truthy` | anything but `false` or `nil`
`false` | `false`
`falsy` | `false` or `nil`
`nil` | `nil`

```lua
-- match identity of objects
ref(reference)

--- match general identity: `expected == actual`
equal(value)
equals(value)
```

#### tables/lists
```lua
--- match deep compared tables
same(table)
--- match sets
unique(deep)

--- match subsets
is_subset_of(table)
--- match values that are set to a key or any key of a table
is_value_of(table, [key])
```

#### numbers
```lua
near(value, tolerance)
```
#### strings
```lua
match(pattern, [init, [plain]])
matches(pattern, [init, [plain]])
```
`pattern`, `init` are defined as with [string.match](http://www.lua.org/manual/5.1/manual.html#pdf-string.match). If `plain` is defined, [string.find](http://www.lua.org/manual/5.1/manual.html#pdf-string.find) is used instead.
Also see the chapter on [patterns](http://www.lua.org/manual/5.1/manual.html#5.4.1).

### Match a `type()`
* `boolean`
* `number`
* `string`
* `table`
* `nil`
* `userdata`
* `function`
* `thread`

### Match a composite
```lua
none_of(matchers, ...)
any_of(matchers, ...)
all_of(matchers, ...)
```

### Match an Item
```lua
--- match anything that is in creative inventory
in_creative_inventory(itemdef_or_name)
```