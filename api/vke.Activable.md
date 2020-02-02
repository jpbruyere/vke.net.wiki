Base class for most of the vulkan device's objects following the IDispose pattern. Each time an activable is used, it's reference count is incremented, and each time it is disposed, the count is decremented. When the count reach zero, the handle is destroyed and the finalizizer is unregistered. Once disposed, the objecte may still be reactivated. 


Some of the activation trigger the first activation on creation, those activables have to be explicitly dispose at the end of the application. The activables that trigger activation only on usage does not require an additional dispose at the end. 


**namespace**:  `vke`


#### Inheritance Hierarchy

- `Activable`
  - [`CommandPool`](vke.CommandPool)
  - [`DescriptorPool`](vke.DescriptorPool)
  - [`DescriptorSetLayout`](vke.DescriptorSetLayout)
  - [`Fence`](vke.Fence)
  - [`FrameBuffer`](vke.FrameBuffer)
  - [`Pipeline`](vke.Pipeline)
  - [`PipelineCache`](vke.PipelineCache)
  - [`PipelineLayout`](vke.PipelineLayout)
  - [`QueryPool`](vke.QueryPool)
  - [`RenderPass`](vke.RenderPass)
  - [`Resource`](vke.Resource)
  - [`SwapChain`](vke.SwapChain)
#### Syntax

```csharp
public class Activable
```
#### Constructors

| :white_large_square: | prototype | description
| --- | --- | --- |
#### Properties

| :white_large_square: | name | description |
| --- | --- | --- |
| [[/images/property.jpg]] | `Dev` | _`Vulkan` logical device this activable is bound to._ |
#### Methods

| :white_large_square: | prototype | description |
| --- | --- | --- |
| [[/images/method.jpg]] | `void Activate()` | _Activation of the object, the reference count is incremented and if Debug utils is enabled, name is set._ |
| [[/images/method.jpg]] | `void Dispose()` | __ |
| [[/images/method.jpg]] | `void SetName(string name)` | _if debug marker extension is activated, this will set the name for debuggers_ |
| [[/images/method.jpg]] | `string ToString()` | __ |
#### Events

| :white_large_square: | name | description |
| --- | --- | --- |
