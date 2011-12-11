[[ &laquo; 0b Tables | 0b-tables ]] | [[ index | home ]] | [[ 0d Strings &raquo; | 0d-strings ]]

h2. The numeric @for@

Let's say you have a 1-dimensional table (that means a table without subtables) with some strings inside it on a variable called @Messages@. And you want to print the strings on the screen. If you knew that the table had exactly 6 strings, you could do this:

```lua
function love.draw()
  love.graphics.print(Messages[1], 100, 50)
  love.graphics.print(Messages[2], 100, 100)
  love.graphics.print(Messages[3], 100, 150)
  love.graphics.print(Messages[4], 100, 250)
  love.graphics.print(Messages[5], 100, 300)
  love.graphics.print(Messages[6], 100, 350)
end
```

But that code isn't very DRY. In order to take repetition out of it, we can use a @for@ loop. It would look like this:

```lua
function love.draw()
  for i=1,6 do
    love.graphics.print(Messages[i], 100, 50 * i)
  end
end
```

Let's analyze the two interesting lines there:
```lua
  for i=1,6 do
```

What that line is doing is creating a local variable called @i@. The first number there (1) is the initial value that @i@ will have. The second number (6) is the loop's _limit_ (see below).


```lua
    love.graphics.print(Messages[i], 100, 50 * i)
end
```

This (the code between a loop's @do@ and its @end@) is also called the loop's _body_ . On this case, it is a single line, but it could be more than one. It's using @i@ to reference a different message each time, as well as calculating a different @y@ coordinate for each print.

What a loop does is:
# Initialize the local variable with the first value (1, in our case)
# Execute the body of the loop.
# Increase the value of i (by default it increases it in 1, but it is possible to specify a different _step_)
# If @i@ is greater than @limit@ (6, in our case) then the loop ends. Otherwise, go back to step 2.

In other words, loops repeat their bodies, increasing the value of their local variable, until it reaches the limit. Each of those repetitions is usually called an _iteration_.

h2. Tables with variable length - the @#@ operator

The code above worked only if you knew that the @Messages@ table had 6 messages exactly. What if sometimes it has more than 6? Or less? How do you adjust the @limit@ so it matches the table length?

Lua has an operator that returns the length of a table - it's the @#@ character. It precedes tables, just like the minus operator for making a negative number. It returns the number of elements that a table has (This isn't the complete truth. Only the elements indexed in 1,2,3... n without nils between them are counted by the # operator. Just to prove that Lua also has some madness.)
 

So you just have use the @#@ operator on the previous loop:

```lua
function love.draw()
  for i=1,#Messages do
    love.graphics.print(Messages[i], 100, 50 * i)
  end
end
```

h2. Nested loops

What happens if you want to parse a table made of tables? Like the one we created previously:

```lua
function love.load()
  MyGlobalTable = { 
    { 'Stuff inside a sub-table', 'More stuff inside a sub-table' },
    { 'Stuff inside the second sub-table', 'Even more stuff' }
  }
end
```

Well, you use _nested loops_. Nested loops are loops inside the body of other loops. Like this:

```lua
function love.draw()
  for i=1,#MyGlobalTable do
    local subtable = MyGlobalTable[i]
    for j=1,#subtable do   -- nested loop!
      love.graphics.print(subtable[j], 100 * i, 50 * j)
    end
  end
end
```
Note that we use two variables here, called @i@ and @j@, one for each nesting level.

h2. The generic for

Besides the numeric loop, there's also a kind of loop called the _generic loop_.

A generic loop is a loop that uses a function to iterate. Such functions return two values - a "key" and a "value".

Generic loops can be nested just like numeric loops. A numeric loop can contain one or more generic loops, and viceversa.

@ipairs@ is the looping function that iterates over tables in a numeric fashion.

For example, the nested loops depicted above could be re-written as a couple generic loops using @ipairs@ like this:

```lua
function love.draw()
  for i,subtable in ipairs(MyGlobalTable) do
    for j,elem in ipairs(subtable) do
      love.graphics.print(elem, 100 * i, 50 * j)
    end
  end
end
```

Both loops are equivalent in functionality. Generic loops with @ipairs@ tend to be easier to write and read than their numerical equivalents, but they are also a bit less efficient. If speed isn't an issue, I always recommend priming legibility over speed. Use @ipairs@ instead of numeric for whenever you can.

@ipairs@ will not iterate over the values that aren't indexed with a number, and will stop on the first nil it finds. If you need to iterate over a table with non-numerical values, or with nil values in some cells, use @pairs@ instead of @ipairs@.

[[ &laquo; 0b Tables | 0b-tables ]] | [[ index | home ]] | [[ 0d Strings &raquo; | 0d-strings ]]
