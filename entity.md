# get_players    
`hutao_lib.entity.get_players(enemies_only, skip_dormant)`    
**Return Type:**`table (c_client_entity)`    
Return player element table based on selection  
    
| Name | Type | Description |
| :----- |  :------ | :----- |
| enemies_only | bool | If true, then only the enemy will be acquired |
| skip_dormant | bool | If true, then no dormant players will be acquired |
    
Example:  
```lua
for index, player in pairs(hutao_lib.entity.get_players.get_players(true, true)) do
    print(engine.get_player_info(player:get_index()).name)
end
```

# get_class    
`hutao_lib.entity.get_class(class)`    
**Return Type:**`table (c_client_entity)`  
Return class element table based on selection  
    
| Name | Type | Description |
| :----- |  :------ | :----- |
| class | string/bool | Class ID/Class Name |
    
Example:  
```lua
local player_pos = player:get_render_origin()
for _, c4 in pairs(hutao_lib.entity.get_class(129)) do
    local c4_pos = c4:get_render_origin()
    local new_pos = {
        x = player_pos.x - c4_pos.x, 
        y = player_pos.y - c4_pos.y, 
        z = player_pos.z - c4_pos.z
    }
    local length_pos = math.sqrt((new_pos.x * new_pos.x) + (new_pos.y * new_pos.y) + (new_pos.z * new_pos.z))
    if length_pos < 100 then
        print("true")
    end
end
```