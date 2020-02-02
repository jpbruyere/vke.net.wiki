



**namespace**:  `vke`


#### Inheritance Hierarchy

- `SwapChain`
#### Syntax

```csharp
public class SwapChain : Activable
```
#### Constructors

| :white_large_square: | prototype | description
| --- | --- | --- |
| [[/images/method.jpg]] | ` SwapChain (PresentQueue _presentableQueue, uint width=800, uint height=600, VkFormat format=VkFormat.B8g8r8a8Unorm, VkPresentModeKHR presentMode=VkPresentModeKHR.FifoKHR)` | __
#### Properties

| :white_large_square: | name | description |
| --- | --- | --- |
| [[/images/property.jpg]] | `Handle` | __ |
#### Methods

| :white_large_square: | prototype | description |
| --- | --- | --- |
| [[/images/method.jpg]] | `void Activate()` | _Activation of the object, the reference count is incremented and if Debug utils is enabled, name is set._ |
| [[/images/method.jpg]] | `void Create()` | _Create swapchain and populate images array_ |
| [[/images/method.jpg]] | `int GetNextImage(VkFence fence=default(VkFence))` | _Acquire next image, recreate swapchain if out of date or suboptimal error._ |
| [[/images/method.jpg]] | `string ToString()` | __ |
#### Events

| :white_large_square: | name | description |
| --- | --- | --- |
