**Description**

With inerhit you can bequeath a class.


**Syntax**

```lua
inherit(Class[, what = {}]) 
```


**Example**

```lua
Basisclass = {}
function Basisclass:test()
	print("hello")
end

function Basisclass:testZwei()
	print("hello two")
end

Class = inherit(Basisclass)
function Class:test()
	print("derived class")
end

local instance = new(Class)
instance:test() -- "derived class"
instance:testZwei() -- "hello two"

```
