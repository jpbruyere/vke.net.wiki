Logical device encapsulating vulkan logical device handle. Implements only IDisposable an do not derive from `Activable`, so it may be activated only once and no reference counting on it is handled, and no reactivation is posible after being disposed. 




**namespace**:  `vke`


#### Inheritance Hierarchy

- `Device`
#### Syntax

```csharp
public class Device
```
#### Constructors

| :white_large_square: | prototype | description
| --- | --- | --- |
| [[/images/method.jpg]] | ` Device (PhysicalDevice _phy)` | __
#### Properties

| :white_large_square: | name | description |
| --- | --- | --- |
#### Methods

| :white_large_square: | prototype | description |
| --- | --- | --- |
| [[/images/method.jpg]] | `void Activate(VkPhysicalDeviceFeatures enabledFeatures, params string[] extensions)` | __ |
| [[/images/method.jpg]] | `VkImageView CreateImageView(VkImage image, VkFormat format, VkImageViewType viewType=VkImageViewType.ImageView2D, VkImageAspectFlags aspectFlags=VkImageAspectFlags.Color)` | __ |
| [[/images/method.jpg]] | `VkRenderPass CreateRenderPass(VkRenderPassCreateInfo info)` | __ |
| [[/images/method.jpg]] | `VkSemaphore CreateSemaphore()` | _Creates a new semaphore._ |
| [[/images/method.jpg]] | `void DestroyFramebuffer(VkFramebuffer fb)` | __ |
| [[/images/method.jpg]] | `void DestroyImage(VkImage img)` | __ |
| [[/images/method.jpg]] | `void DestroyImageView(VkImageView view)` | __ |
| [[/images/method.jpg]] | `void DestroyRenderPass(VkRenderPass rp)` | __ |
| [[/images/method.jpg]] | `void DestroySampler(VkSampler sampler)` | __ |
| [[/images/method.jpg]] | `void DestroySemaphore(VkSemaphore semaphore)` | __ |
| [[/images/method.jpg]] | `void DestroyShaderModule(VkShaderModule module)` | __ |
| [[/images/method.jpg]] | `void Dispose()` | __ |
| [[/images/method.jpg]] | `VkFormat GetSuitableDepthFormat()` | __ |
| [[/images/method.jpg]] | `VkShaderModule LoadSPIRVShader(string filename)` | __ |
| [[/images/method.jpg]] | `void WaitIdle()` | _Wait for this logical device to enter the idle state._ |
#### Events

| :white_large_square: | name | description |
| --- | --- | --- |
