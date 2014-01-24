**Description**

Often you only need a class for an element type. A good example is a playerclass.
So you don´t need [enew](https://github.com/sbx320/lua_utils/wiki/classlib-enew) on every onPlayerConnect.
Just use [registerElementClass](https://github.com/sbx320/lua_utils/wiki/classlib:registerElementClass).


**Syntax**

```lua
registerElementClass("element", Classname)
```


**Example**

```lua
PlayerClass = {}

function PlayerClass:hello()
       outputChatBox("Hello! I am "..self:getName(), root)
end

function PlayerClass:getName()
      return getPlayerName(self)
end
 
registerElementClass("player", PlayerClass) 

local player = getRandomPlayer()

player:hallo() -- output: "Hello! I am [name]"
```

