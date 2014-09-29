## useItem

`function useItem(x, y, z, itemId, blockId, side){`                                                               
`if(itemId == Item Id){//Here your code;`                                                               
`}}`                                                                                                              

**Example:**
`ModPE.setItem(500,"spawn_egg",7,"Spawn Zombie Player");`

`function useItem(x, y, z, itemId, blockId, side){`
`if(itemId == 500){var zombie = Level.spawnMob(x,y+1,z,32,"mob/zombie.png");`
`Entity.setRenderType(zombie,3);`
`}}`
