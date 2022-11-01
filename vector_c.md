# Create  
`hutao_lib.vector(x, y, z)`
  
| Name | Type | Description |
| :----- |  :------ | :----- |
| x | number | x coordinate |
| y | number | y coordinate |
| z | number | Optional, so that if you don't fill this in, it will become a 2d vector |
  
Example:  
```lua
local new_vector = hutao_lib.vector(10, 10, 10)
```
  
# Get
`vector_c:get()`  
**Return Type: ** `table (x: number, y: number, z: number)`
  
Example:  
```lua
local new_vector = hutao_lib.vector(10, 10, 10)
print(new_vector:get().x)

--But you can also just do this
print(new_vector.x)
```
