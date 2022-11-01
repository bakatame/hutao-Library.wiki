# Create  
`hutao_lib.vector(x, y, z)`
Create a vector  
    
| Name | Type | Description |
| :----- |  :------ | :----- |
| x | number | x coordinate |
| y | number | y coordinate |
| z | number | Optional, so that if you don't fill this in, it will become a 2d vector |
    
Example:  
```lua
local new_vector = hutao_lib.vector(10, 10, 10)
```
    
# :Get
`vector_c:get()`  
**Return Type:** `table (x: number, y: number, z: number)`
Create vector values  
    
Example:  
```lua
local new_vector = hutao_lib.vector(10, 10, 10)
print(new_vector:get().x)
print(new_vector:get().y)
print(new_vector:get().z)
    
--But you can also just do this
print(new_vector.x)
print(new_vector.y)
print(new_vector.z)
```
    
# :Set
`vector_c:set(x, y, z)`  
Set vector value  
    
| Name | Type | Description |
| :----- |  :------ | :----- |
| x | number | x coordinate |
| y | number | y coordinate |
| z | number | Optional, so that if you don't fill this in, it will become a 2d vector |
    
Example:  
```lua
local new_vector = hutao_lib.vector(10, 10, 10)
new_vector:set(20, 20, 20)
```
    
# :to_screen  
`vec_object:set(x, y, z)` 
**Return Type:** `table (x: number, y: number, z: number)`  
    
Returns a vector containing the coordinates where the specified position vector appears on the screen.
    
# :unpack  
`vec_object:unpack(x, y, z)` 
**Return Type:** `number, number, number`  
    
Returns the x, y, and z coordinates of the vector. Note that these fields can be accessed by indexing x, y, and z.
    
# :length    
`vec_object:length()`  
**Return Type:** `number`  
    
Returns the Euclidean length of the vector.
    
# :length2d    
`vec_object:length2d()`  
**Return Type:** `number`  
    
Returns the length of the vector in two dimensions, without the Z axis.

# :length2dsqr    
`vec_object:length2dsqr()`  
**Return Type:** `number`  
    
Returns the squared length of the vectors x and y value.
    
# :lengthsqr    
`vec_object:lengthsqr()`  
**Return Type:** `number`  
    
Returns the squared length of the vector.
