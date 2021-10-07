**Creating Windows**

Creating windows is the most important part, luckily it's super easy to make windows using **AuUI**
as it has everything you would need to create windows.

```cpp
AuUI::WindowData wData("Simple Window", ImVec2(500, 500));

AuUI::BeginFrame(); 
{
     AuUI::Begin(wData);
     {
        
     }
     AuUI::End();
}
AuUI::EndFrame();
```

## AuUI::WindowData
So let's go over the code, it starts by creating _windowData_ it's information about your window that's required to write well at least the **title**
but you can also write 

- Name of the window (title)
- What size it should open with
- If it should be open which is a bool pointer 
- You can write flags e.g No move, No Titlebar, etc

These are stuff you can choose but only one is mandatory and it's the title.

## AuUI::BeginFrame();
Then we have BeginFrame which just begins a new frame hence no need to go deep on that subject.

## AuUI::Begin();
This is what is used to create the window hence elements below this and on top of **AuUI::End();**
will be on that specific window. It takes on parameter and it's the "windowData" hence just pass it in and in our case it would be "wData".