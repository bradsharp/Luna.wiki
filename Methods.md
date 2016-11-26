Methods are functions which can be called on your an object of your class, the parameters given are the object followed by the parameters the method was called with.
```lua
local class = require'class'

local planet = class {
    Mass = 0;
    GetGravitationalForce = function (this, distance)
        return (this.Mass * 6.67e-11) / (distance * distance)
    end;
}
```