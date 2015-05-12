### VillageSelector

To start using VillageSelector lib , download the zip of this project and get the VillageSelector.jar file from the **compiled_lib** folder.
To add it in your current project you'll need to add this jar to your build path.

# Main Components

The first main component of this api is **GameObject** class.This object can contain any type of building/deco/traps.It is the core of the api.It has methods such as **setLevel** (to set object level) , or **getID** to get the object id.

The second one is the big one , it's the **Village** class , it is a big container where all village data is stored ! You can access the various important sections of your village with it in an easy way.Let's say you want to get all bombs that are on the village.

`
Village village = new Village(json);
ArrayList<GameObject> list = village.traps().getGameObjects(Traps.BOMB);
`

It is easy as that.When you are done with modding (feel free to check the com/SiD3W4y/test/Main.java file for further examples).
Just get your modded json back using : 
`
String moddedJson = village.getVillageFile().toString();
`

