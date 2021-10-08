Please read [Create Windows](https://github.com/SorryX/AuUI/wiki/Creating-Window) before reading this so you get a basic understanding of how to create windows.

## Creating Multiple Windows

Here is an good example on windows
```cpp
AuUI::BeginFrame(); 
{
   AuUI::Begin(AuUI::WindowData("Window 1", ImVec2(200, 200)));
   {

   }
   AuUI::End();
    

   AuUI::Begin(AuUI::WindowData("Window 2", ImVec2(500, 500), ImVec2(170, 170)));
   {

   }
   AuUI::End();
}
AuUI::EndFrame();
```

Super easily created two windows and you might notice ```ImVec2(170, 170)``` which is basically the start position otherwise they would be on each other.

Note: You can create how many window's you wish but don't create a billion WindowData and 
that's why I have put them inside of the function instead of actually creating a new WindowData

