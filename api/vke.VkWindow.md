Base class to build vulkan application. Provide default swapchain with its command pool and buffers per image and the main present queue 




**namespace**:  `vke`


#### Inheritance Hierarchy

- `VkWindow`
#### Syntax

```csharp
public class VkWindow
```
#### Constructors

| :white_large_square: | prototype | description
| --- | --- | --- |
| [[/images/method.jpg]] | ` VkWindow (string name="VkWindow", uint _width=800, uint _height=600, bool vSync=false)` | _Create a new vulkan enabled window with GLFW._
#### Properties

| :white_large_square: | name | description |
| --- | --- | --- |
| [[/images/property.jpg]] | `Height` | __ |
| [[/images/property.jpg]] | `Title` | __ |
| [[/images/property.jpg]] | `VSync` | __ |
| [[/images/property.jpg]] | `Width` | __ |
#### Methods

| :white_large_square: | prototype | description |
| --- | --- | --- |
| [[/images/method.jpg]] | `void Close()` | _Ask GLFW to close the native window._ |
| [[/images/method.jpg]] | `void Dispose()` | __ |
| [[/images/method.jpg]] | `void Run()` | _main window loop, exits on GLFW3 exit event. Before entering the rendering loop, the following methods are called:_ |
| [[/images/method.jpg]] | `void SetCursor(CursorShape cursor)` | _Set current mouse cursor in the GLFW window._ |
| [[/images/method.jpg]] | `void Update()` | _custom update method called controled by the UpdateFrequency field, base method is empty._ |
| [[/images/method.jpg]] | `void UpdateView()` | _Suitable for updating the matrices, called at least once before the rendering loop just after 'OnResize'. Then, triggered in the render loop each time the 'updateViewRequested' field is set to 'true', don't forget to reset 'updateViewRequested' to 'false' or call the 'base.UpdateView()' which will reset this boolean._ |
#### Events

| :white_large_square: | name | description |
| --- | --- | --- |
