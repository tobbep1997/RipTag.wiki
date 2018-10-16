# Lua Talker
To get the global Lua Talker instance, fetch it with ```LuaTalker::GetInstance()```
## Concept Descriptions (better name plox)
### Usertype
a Usertype is a method to expose functions to lua and how functions are interpreted by the Lua environment

## Lua Functions
### Input
If you want to use input such as key press in Lua use the ```Input.*``` table  
For specific keys, use the ```Keys.*``` enumerator  
Example:
```
if(Input.IsKeyPressed(Keys.W)) then
   print("moving forwards!")
end  
``` 
## Code Samples
### Run Lua Script
```
LUA::LuaTalker::RunScript("print('this text will now be printed in the console')");

LUA::LuaTalker::LoadFile("File_Destination");
```
```LoadFile``` will run the specified script.   
  
Default search folder is currently ```$(SolutionDir)Riptag```
### Usertype
```
sol::usertype<Player> playerType("new" , sol:no_constructor, 
                                 "setPosition", &Player::setPosition);

LUA::LuaTalker::defineObjectToLua("Player", playerType);

Player theDude;
LUA::LuaTalker::addReferenceToLua("myMan",theDude);
```
The ```sol:no_constructor``` option tells Sol to not create a ```.new()```, the function name ("new") can be anything but will result in an error if called.  

```addReferenceToLua()``` adds a reference to the object so it can be accessed from lua. If it is not a primitive data type, then it needs to be defined with a usertype

If you need to add a function based on input types you have to use ```sol::resolve<T>``` to specify which function to use:  

```
sol::usertype<Player> playerType("new" , sol:no_constructor, 
"setPosition", sol::resolve<void(float, float, float ,float)>&Player::setPosition);
```

if you want to define an object to Lua directly you can access the ```sol::state_view``` and set a usertype
```
LUA::LuaTalker * talker =  LuaTalker::getInstance();
sol::state_view * solState = talker->getSolState();

solState->new_usertype<Player>("Player",
                                   "new" , sol:no_constructor, 
                                   "setPosition", &Player::setPosition);
```
### Enumerator
```
LUA::LuaTalker * talker =  LuaTalker::getInstance();
sol::state_view * solState = talker->getSolState();

solState->new_enum("My Babies",
                       "Daisy", 0,
                       "Milo", 1,
                       "Alex", 2);
```

## Lua Table References
### Input:
```
IsKeyPressed(Keys key) -- Check if specified key is pressed

IsLeftMousePressed()   -- Check if Left Mouse Button is pressed 

IsMiddleMousePressed() -- Check if Middle Mouse Button is pressed

IsRightMousePressed()  -- Check if Right Mouse Button is pressed

GetLastPressed()       -- Get the last button that was pressed

GetMouseDelta()        -- Get the distance the mouse has moved since last frame

GetMousePos()          -- Get current mouse position

GetMousePosLH()        -- Get current mouse position in left-handed coordinates

GetWindowSize()        -- Get the window size for the application
```