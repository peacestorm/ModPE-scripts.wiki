### ModPE.setItem
    ModPE.setItem(itemid,"texture",texturetype,"name");

### ModPE.overrideTexture
    ModPE.overrideTexture("the overrided texture","the url of the texture");

### ModPE.showTipMessage
    ModPE.showTipMessage("message");

### ModPE.setFoodItem
    ModPE.setFoodItem(itemid,"texture",texturetype,healhalfhearts,"name");

### ModPE.getMinecraftVersion
    ModPE.getMinecraftVersion();
* This will return the Minecraft PE version used by the player

### ModPE.resetImages
    ModPE.resetImages();
* This will reset all overrided textures

### ModPE.setGameSpeed
    ModPE.setGameSpeed(speedinticks);

### ModPE.leaveGame
    ModPE.leaveGame();
* This will quit the player to the main screen

### ModPE.takeScreenshot
    ModPE.takeScreenshot(String fileName);
* This will take a screenshot with the chosen fileName

### ModPE.joinServer
    ModPE.joinServer(String serverAddress, int port);

### ModPE.langedit
    ModPE.langedit(String option, String data);