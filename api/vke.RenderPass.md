



**namespace**:  `vke`


#### Inheritance Hierarchy

- `RenderPass`
#### Syntax

```csharp
public class RenderPass : Activable
```
#### Constructors

| :white_large_square: | prototype | description
| --- | --- | --- |
| [[/images/method.jpg]] | ` RenderPass (Device device, VkSampleCountFlags samples=VkSampleCountFlags.SampleCount1)` | _Create empty render pass with no attachment_
| [[/images/method.jpg]] | ` RenderPass (Device device, VkFormat colorFormat, VkSampleCountFlags samples=VkSampleCountFlags.SampleCount1, VkAttachmentLoadOp loadOp=VkAttachmentLoadOp.Clear)` | _Create renderpass with a single color attachment and a resolve one if needed_
| [[/images/method.jpg]] | ` RenderPass (Device device, VkFormat colorFormat, VkFormat depthFormat, VkSampleCountFlags samples=VkSampleCountFlags.SampleCount1)` | _Create default renderpass with one color, one depth attachments, and a resolve one if needed._
#### Properties

| :white_large_square: | name | description |
| --- | --- | --- |
#### Methods

| :white_large_square: | prototype | description |
| --- | --- | --- |
| [[/images/method.jpg]] | `void Activate()` | _Activation of the object, the reference count is incremented and if Debug utils is enabled, name is set._ |
| [[/images/method.jpg]] | `void AddAttachment(VkFormat format, VkImageLayout finalLayout, VkSampleCountFlags samples=VkSampleCountFlags.SampleCount1, VkAttachmentLoadOp loadOp=VkAttachmentLoadOp.Clear, VkAttachmentStoreOp storeOp=VkAttachmentStoreOp.Store, VkImageLayout initialLayout=VkImageLayout.Undefined)` | __ |
| [[/images/method.jpg]] | `void AddAttachment(VkFormat format, VkImageLayout finalLayout, VkAttachmentLoadOp stencilLoadOp, VkAttachmentStoreOp stencilStoreOp, VkAttachmentLoadOp loadOp=VkAttachmentLoadOp.DontCare, VkAttachmentStoreOp storeOp=VkAttachmentStoreOp.DontCare, VkSampleCountFlags samples=VkSampleCountFlags.SampleCount1, VkImageLayout initialLayout=VkImageLayout.Undefined)` | __ |
| [[/images/method.jpg]] | `void AddDependency(uint srcSubpass, uint dstSubpass, VkPipelineStageFlags srcStageMask, VkPipelineStageFlags dstStageMask, VkAccessFlags srcAccessMask, VkAccessFlags dstAccessMask, VkDependencyFlags dependencyFlags=VkDependencyFlags.ByRegion)` | __ |
| [[/images/method.jpg]] | `void AddSubpass(params SubPass[] subPass)` | __ |
| [[/images/method.jpg]] | `void Begin(CommandBuffer cmd, FrameBuffer frameBuffer)` | _Begin Render pass with framebuffer extent dimensions_ |
| [[/images/method.jpg]] | `void Begin(CommandBuffer cmd, FrameBuffer frameBuffer, uint width, uint height)` | _Begin Render pass with custom render area_ |
| [[/images/method.jpg]] | `void BeginSubPass(CommandBuffer cmd, VkSubpassContents subpassContents=VkSubpassContents.Inline)` | _Switch to next subpass_ |
| [[/images/method.jpg]] | `FrameBuffers CreateFrameBuffers(SwapChain swapChain)` | _Create one framebuffer per swapchain images. The presentable attachment of this renderpass is found searching for its final layout that could be PresentSrcKHR or SharedPresentKHR._ |
| [[/images/method.jpg]] | `void End(CommandBuffer cmd)` | __ |
| [[/images/method.jpg]] | `string ToString()` | __ |
#### Events

| :white_large_square: | name | description |
| --- | --- | --- |
