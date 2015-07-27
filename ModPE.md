### ModPE.setItem
    ModPE.setItem(int itemId, String texture, int textureType, String itemName);

### ModPE.overrideTexture
    ModPE.overrideTexture(String textureLocation, String textureUrl);

### ModPE.showTipMessage
    ModPE.showTipMessage(String message);

### ModPE.setFoodItem
    ModPE.setFoodItem(int itemId, String texture, int textureType, int halfHearts, String itemName);

### ModPE.getMinecraftVersion
    ModPE.getMinecraftVersion();
* This will return the Minecraft PE version used by the player
* This method accepts no parameters

### ModPE.resetImages
    ModPE.resetImages();
* This will reset all overrided textures
* This method accepts no parameters

### ModPE.setGameSpeed
    ModPE.setGameSpeed(int speedInTicks);

### ModPE.leaveGame
    ModPE.leaveGame();
* This will quit the player to the main screen
* This method accepts no parameters

### ModPE.takeScreenshot
    ModPE.takeScreenshot(String fileName);
* This will take a screenshot with the chosen fileName

### ModPE.joinServer
    ModPE.joinServer(String serverAddress, int port);

### ModPE.langedit
    ModPE.langedit(String option, String data);