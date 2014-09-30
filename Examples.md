## Custom mob + functionally spawn egg

`ModPE.setItem(500,"spawn_egg",7,"Spawn Zombie Player");`

`Player.addItemCreativeInv(500,1,0);`

`function useItem(x, y, z, itemId, blockId, side){`                                                              
`if(itemId == 500){var zombie = Level.spawnMob(x,y+1,z,32,"mob/zombie.png");`                                     
`Entity.setRenderType(zombie,3);`                                                                                
`}}`

* This will add a custom functionally spawn egg that spawns a Zombie with the Player render type.

## Custom join message

`function newLevel() {`                                                                                       
    `clientMessage("This is a join message");`                                                   
`};                                                                                                                                                                                                  `

## Kill command

`function procCmd(cmd) {`                                                                                         
    `cmd = cmd.toLowerCase();`                                                                                    
    `if (cmd == "kill"){`                                                                                         
        `Player.setHealth(0);`                                                                                    
`}}`                                                                                                               

## Custom leave message
`function leaveGames() {`                                                                                       
    `print("This is a leave message");`                                                   
`};                                                                                                                                                                                                  `

***

More examples coming soon!