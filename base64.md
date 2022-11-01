# encode  
`hutao_lib.base64.encode(string)`  
**Return type:** `String`  
Returns the base64 encoded string  

Example:  
```lua
local text = "I love Rifk7 <3"
local base64_text = hutao_lib.base64.encode(text)
```

# decode  
`hutao_lib.base64.decode(string)`  
**Return type:** `String`  
Returns the base64 decoded string  

Example:  
```lua
local base64_text = "SSBsb3ZlIFJpZms3IDwz"
local text = hutao_lib.base64.decode(text)
```