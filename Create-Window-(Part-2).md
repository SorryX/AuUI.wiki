Please read [Create Windows](https://github.com/SorryX/AuUI/wiki/Creating-Window) before reading this so you get a basic understanding of how to create windows.

## Creating Multiple Windows

Here is an nice exampl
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



