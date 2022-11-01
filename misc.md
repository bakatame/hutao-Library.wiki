# combo_text    
`hutao_lib.combo_text(...)`    
    
| Name | Type | Description |
| :----- |  :------ | :----- |
| ... | any | If true, then only the enemy will be acquired | 
     
# fade_text    
`hutao_lib.fade_text(text, x, y, r1, g1, b1, a1, r2, g2, b2, a2)`    
    
| Name | Type | Description |
| :----- |  :------ | :----- |
| text | string | Render text |
| x | number | x Coordinate |     
| y | number | y Coordinate |     
| r1 | number | Start R color range |     
| g1 | number | Start G color range |     
| b1 | number | Start B color range |     
| a1 | number | Start A color range |     
| r2 | number | Ended R color range |     
| g2 | number | Ended G color range |     
| b2 | number | Ended B color range |     
| a2 | number | Ended A color range |     
     
# hsv_to_rgb
`hutao_lib.hsv_to_rgb(h, s, v)`    
**Return Type:** `color_c (r = number, g = number, b = number)`    
    
| Name | Type | Description |
| :----- |  :------ | :----- |
| h | number | H color range |
| s | number | S color range |     
| v | number | V color range |  
     
# get_eyes_pos
`hutao_lib.get_eyes_pos(player)`    
**Return Type:** `number`    
    
| Name | Type | Description |
| :----- |  :------ | :----- |
| player | c_client_entity | Players who need to get eye pos |   
     