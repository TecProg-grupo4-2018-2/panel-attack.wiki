# Lua Style Guide

## Version control

|Date|Version|Update|Authors|
|:--:|:----:|:-------:|:---:|
|27/08/2018|0.1|Lua Style Guide|Sara Silva, Rômulo Souza|

## <a name='TOC'>Table of Contents</a>

  1. [Types](#types)
  1. [Tables](#tables)
  1. [Strings](#strings)
  1. [Functions](#functions)
  1. [Properties](#properties)
  1. [Variables](#variables)
  1. [Conditional Expressions & Equality](#conditionals)
  1. [Blocks](#blocks)
  1. [Whitespace](#whitespace)
  1. [Commas](#commas)
  1. [Semicolons](#semicolons)
  1. [Type Casting & Coercion](#type-coercion)
  1. [Naming Conventions](#naming-conventions)
  1. [Comments](#comments)

## <a name='types'>Types</a>

  - **Primitives**: When you access a primitive type you work directly on its value

    + `string`
    + `number`
    + `boolean`
    + `nil`

    ```lua
    local foo = 1
    local bar = foo

    bar = 9

    print(foo, bar) -- => 1	9
    ```

  - **Complex**: When you access a complex type you work on a reference to its value

    + `table`
    + `function`
    + `userdata`

    ```lua
    local foo = { 1, 2 }
    local bar = foo

    bar[0] = 9
    foo[1] = 3

    print(foo[0], bar[0]) -- => 9   9
    print(foo[1], bar[1]) -- => 3   3
    print(foo[2], bar[2]) -- => 2   2		
    ```

    **[[⬆]](#TOC)**

## <a name='tables'>Tables</a>

  - Use the constructor syntax for table property creation where possible.

    ```lua
    -- incorrect
    local player = {}
    player.name = 'Jack'
    player.class = 'Rogue'

    -- correct
    local player = {
        name = 'Jack',
        class = 'Rogue'
    }
    ```

  - Define functions externally to table definition.

    ```lua
    -- incorrect
    local player = {
        attack = function() 
      -- ...stuff...
        end
    }

    -- correct
    local function attack()
    end

    local player = {
        attack = attack
    }
    ```

  - When tables have functions, use `self` when referring to itself.

    ```lua
    -- incorrect
    local me = {
        fullname = function(this)
          return this.first_name + ' ' + this.last_name
        end
    }

    -- correct
    local me = {
        fullname = function(self)
          return self.first_name + ' ' + self.last_name
        end
    }
    ```

    **[[⬆]](#TOC)**

## <a name='strings'>Strings</a>

  - Use single quotes `''` for strings.

    ```lua
    -- incorrect
    local name = "Bob Parr"

    -- correct
    local name = 'Bob Parr'
    ```

  - Strings longer than 80 characters should be written across multiple lines 
    using concatenation. This allows you to indent nicely.

    ```lua
    -- incorrect
    local errorMessage = 'This is a super long error that was thrown because of Batman. When you stop to think about how Batman had anything to do with this, you would get nowhere fast.'

    -- incorrect
    local errorMessage = [[This is a super long error that
        was thrown because of Batman.
        When you stop to think about
        how Batman had anything to do
        with this, you would get nowhere
        fast.]]

    -- correct
    local errorMessage = 'This is a super long error that ' ..
        'was thrown because of Batman. ' ..
        'When you stop to think about ' ..
        'how Batman had anything to do ' ..
        'with this, you would get nowhere ' ..
        'fast.'
    ```

    **[[⬆]](#TOC)**


## <a name='functions'>Functions</a>
  - Prefer lots of small functions to large, complex functions.

  - Prefer function syntax over variable syntax. This helps differentiate
    between named and anonymous functions.

    ```lua
    -- incorrect
    local nope = function(name, options)
      -- ...stuff...
    end

    -- correct
    local function yup(name, options)
      -- ...stuff...
    end
    ```

  - Never name a parameter `arg`, this will take precendence over the `arg` object that is given to every function scope in older versions of Lua.

    ```lua
    -- incorrect
    local function nope(name, options, arg) 
      -- ...stuff...
    end

    -- correct
    local function yup(name, options, ...)
      -- ...stuff...
    end
    ```

  **[[⬆]](#TOC)**


## <a name='properties'>Properties</a>

  - Use dot notation when accessing known properties.

    ```lua
    local luke = {
        jedi = true,
        age = 28
    }

    -- incorrect
    local isJedi = luke['jedi']

    -- correct
    local isJedi = luke.jedi
    ```

  - Use subscript notation `[]` when accessing properties with a variable
    or if using a table as a list.

    ```lua
    local luke = {
        jedi = true,
        age = 28
    }

    local function getProp(prop) 
      return luke[prop]
    end

    local isJedi = getProp('jedi')
    ```

    **[[⬆]](#TOC)**


## <a name='variables'>Variables</a>

  - Always use `local` to declare variables. Not doing so will result in
    global variables to avoid polluting the global namespace.

    ```lua
    -- incorrect
    superPower = SuperPower()

    -- correct
    local superPower = SuperPower()
    ```

  - Assign variables the nearest place possible from where you will use it. This makes it
    easier to understand.

    ```lua
    
    -- incorrect
    local function bad()
        local name = getName()

        test()
        print('doing stuff..')

      //..other stuff..

        if name == 'test' then
            return false
        end

        return name
    end

    -- correct
    local function good()

        test()
        print('doing stuff..')

      //..other stuff..

        local name = getName()

        if name == 'test' then
            return false
        end

        return name
    end

    ```

    **[[⬆]](#TOC)**


## <a name='conditionals'>Conditional Expressions & Equality</a>

  - False and nil are *falsy* in conditional expressions. All else is true.

    ```lua
    local str = ''

    if str then
      -- true
    end
    ```

  - Use shortcuts when you can, unless you need to know the difference between
    false and nil.

    ```lua
    -- incorrect
    if name ~= nil then
      -- ...stuff...
    end

    -- correct
    if name then
      -- ...stuff...
    end
    ```

  - Prefer *true* statements over *false* statements where it makes sense. 
    Prioritize truthy conditions when writing multiple conditions.

    ```lua
    -- incorrect
    if not thing then
      -- ...stuff...
    else
      -- ...stuff...
    end

    -- correct
    if thing then
      -- ...stuff...
    else
      -- ...stuff...
    end
    ```

    **[[⬆]](#TOC)**


## <a name='blocks'>Blocks</a>

  - Single line blocks are okay for *small* statements. Try to keep lines to 80 characters.
    Indent lines if they overflow past the limit.

    ```lua
   
    -- incorrect
    if test < 1 and do_complicated_function(test) == false or seven == 8 and nine == 10 then do_other_complicated_function()end

    -- correct
    if test < 1 and do_complicated_function(test) == false or
        seven == 8 and nine == 10 then

        do_other_complicated_function() 
        return false 
    end
    ```

    **[[⬆]](#TOC)**


## <a name='whitespace'>Whitespace</a>

  - Use soft tabs set to 4 spaces. 

    ```lua
    -- incorrect
    function() 
    ∙∙local name
    end

    -- correct
    function() 
    ∙∙∙∙local name
    end
    ```

  - Place 1 space before opening braces. Do not place spaces inside the braces. If there are more than 1 argument, put the arguments in separated lines.


    ```lua
    -- incorrect
    local test = { one = 1 }

    
    -- correct
    local test = {one=1}

    -- incorrect
    dog.set('attr',{
        age = '1 year',
        breed = 'Bernese Mountain Dog'
    })

    -- correct
    dog.set('attr', {
        age = '1 year',
        breed = 'Bernese Mountain Dog'
    })
    ```

  - Surround operators with spaces.

    ```lua
    -- incorrect
    local thing=1
    thing = thing-1
    thing = thing*1
    thing = 'string'..'s'

    -- correct
    local thing = 1
    thing = thing - 1
    thing = thing * 1
    thing = 'string' .. 's'
    ```

  - Use one space after commas.

    ```lua
    -- incorrect
    local thing = {1,2,3}
    thing = {1 , 2 , 3}
    thing = {1 ,2 ,3}

    -- correct
    local thing = {1, 2, 3}
    ```

  - Add a line break after multiline blocks.

    ```lua
    -- incorrect
    if thing then
      -- ...stuff...
    end
    function derp()
      -- ...stuff...
    end
    local wat = 7

    -- correct
    if thing then
      -- ...stuff...
    end

    function derp()
      -- ...stuff...
    end

    local wat = 7
    ```

  - Delete unnecessary whitespace at the end of lines.

    **[[⬆]](#TOC)**

## <a name='commas'>Commas</a>

  - An ending comma on the last item is not recommended.

    ```lua
    
    -- incorrect
    local thing = {
      once = 1,
      upon = 2,
      aTime = 3,
    }

    -- correct
    local thing = {
      once = 1,
      upon = 2,
      aTime = 3
    }
    ```

    **[[⬆]](#TOC)**


## <a name='semicolons'>Semicolons</a>

  - **Nope.** Separate statements onto multiple lines.

    ```lua
    -- incorrect
    local whatever = 'sure';
    a = 1; b = 2

    -- correct
    local whatever = 'sure'
    a = 1
    b = 2
    ```

    **[[⬆]](#TOC)**


## <a name='type-coercion'>Type Casting & Coercion</a>

  - Perform type coercion at the beginning of the statement. Use the built-in functions. (`tostring`, `tonumber`, etc.)

  - Use `tostring` for strings if you need to cast without string concatenation.

    ```lua
    -- incorrect
    local totalScore = reviewScore .. ''

    -- correct
    local totalScore = tostring(reviewScore)
    ```

  - Use `tonumber` for Numbers.

    ```lua
    local inputValue = '4'

    -- incorrect
    local val = inputValue * 1

    -- correct
    local val = tonumber(inputValue)
    ```

    **[[⬆]](#TOC)**


## <a name='naming-conventions'>Naming Conventions</a>

  - Avoid single letter names. Be descriptive with your naming. You can get
    away with single-letter names when they are variables in loops.

    ```lua
    -- incorrect
    local function q() 
      -- ...stuff...
    end

    -- correct
    local function query() 
      -- ..stuff..
    end
    ```

  - Use underscores for ignored variables in loops.

    ```lua
    -- correct
    for _, name in pairs(names) do
      -- ...stuff...
    end
    ```

  - Use snake_case when naming objects, functions, and instances. Tend towards
    verbosity if unsure about naming.

    ```lua
    -- incorrect
    local OBJEcttsssss = {}
    local thisIsMyObject = {}
    local this-is-my-object = {}

    local c = function()
      -- ...stuff...
    end

    -- correct
    local this_is_my_object = {}

    local function do_that_thing()
      -- ...stuff...
    end
    ```

  - Use PascalCase for factories.

    ```lua
    -- incorrect
    local player = require('player')

    -- correct
    local Player = require('player')
    local me = Player({ name = 'Jack' })
    ```

  - Use `is` or `has` for boolean-returning functions that are part of tables.

    ```lua
    -- incorrect
    local function evil(alignment)
      return alignment < 100
    end

    -- correct
    local function is_evil(alignment)
      return alignment < 100
    end
    ``` 

    **[[⬆]](#TOC)**

## Comments

- Comments must be all in lower case
- Comments start with -- and an empty space after it
- Comments with the length greater than 80 characters must be written in separated lines

   ```lua  
   -- incorrect
   -- This comment is wrong because it is too big to be written in just one line. Actually, this is a huge comment that makes this beatiful code looks ugly.
   
   -- correct
   -- This is a good comment because when it starts to became large I continue the comment
   -- in another line. It makes the code cleaner.
   ```
   **[[⬆]](#TOC)**