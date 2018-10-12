# Lua Talker
To get the global Lua Talker instance you fetch it with ```LuaTalker::GetInstance()```

## Code Samples
### Run Lua Script
```
LUA::LuaTalker::RunScript("print('this text will now be printed in the console')");

LUA::LuaTalker::LoadFile("File_Destination");
```
```LoadFile``` will run the specified script.   
  
Default search folder is currently ```$(SolutionDir)Riptag```
### UserType
```
sol::usertype<Player> playerType("new" , sol:no_constructor, 
                                 "setPosition", &Player::setPosition);

LUA::LuaTalker::defineObjectToLua(playerType);

Player theDude;
LUA::LuaTalker::addReferenceToLua("myMan",theDude);
```
The ```sol:no_constructor``` option tells Sol to not create a ```.new()```, the function name ("new") can be anything but will result in an error if called.  

```addReferenceToLua()``` adds a reference to the object so it can be accessed from lua. If it is not a primitive data type, then it needs to be defined with a usertype