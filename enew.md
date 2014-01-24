**Description**

With enew you can pass an element in a class.

**Syntax**

```lua
enew(element, Classname)
```


**Example**

```lua
VehicleClass = {}
function VehicleClass:boom()
	blowVehicle(self)
end

local vehicle = createVehicle(411, 0, 0, 12)

enew(vehicle, VehicleClass)

vehicle:boom()
```
