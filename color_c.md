# Create  
`hutao_lib.color(r, g, b, a)`  
Create a vector  
    
| Name | Type | Description |
| :----- |  :------ | :----- |
| r | number | New R color range |
| g | number | New G color range |
| b | number | New B color range |
| a | number | New A color range |    
    
Example:  
```lua
local new_color = hutao_lib.color(255, 255, 255, 255)
```

# :get()  
`color_c:get()`  
**Return Type:** `table (r: number, g: number, b: number, a: number)`  
Get color values  
    
Example:  
```lua
local new_color = hutao_lib.color(255, 255, 255, 255)
print(new_color:get().r)
print(new_color:get().g)
print(new_color:get().b)
    
--But you can also just do this
print(new_color.r)
print(new_color.g)
print(new_color.b)
```
    
# :set()  
`color_c:set(r: number, g: number, b: number, a: number)`  
Set color values  
    
Example:  
```lua
local new_color = hutao_lib.color(255, 255, 255, 255)
local set_color = new_color:set(0, 0, 0, 255)
```
    
# :unpack()  
**Return Type:** `number, number, number`  
Returns the r, g, b, and a coordinates of the color. Note that these fields can be accessed by indexing r, g, b, and a.  
    
Example:  
```lua
local new_color = hutao_lib.color(255, 255, 255, 255)
local color1, color2, color3, color4, = new_color:unpack()
```

# :to_hex   
**Return Type:** `String`    
Return RGB to hex string    
    
# :to_hsv    
**Return Type:** `table (r: number, g: number, b: number, a: number)`    
Return RGB to hsv color    