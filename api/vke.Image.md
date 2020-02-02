Combined Image/Descriptor class. Optional Sampler and View are disposed with the vkImage. If multiple view/sampler have to be created for the same vkImage, you may call the constructor accepting a vkImage as parameter to import an existing one. vkImage handle of such imported image will not be disposed with the sampler and the view. 




**namespace**:  `vke`


#### Inheritance Hierarchy

- `Image`
#### Syntax

```csharp
public class Image : Resource
```
#### Constructors

| :white_large_square: | prototype | description
| --- | --- | --- |
| [[/images/method.jpg]] | ` Image (Device device, VkFormat format, VkImageUsageFlags usage, VkMemoryPropertyFlags _memoryPropertyFlags, uint width, uint height, VkImageType type=VkImageType.Image2D, VkSampleCountFlags samples=VkSampleCountFlags.SampleCount1, VkImageTiling tiling=VkImageTiling.Optimal, uint mipsLevels=1, uint layers=1, uint depth=1, VkImageCreateFlags createFlags=0, VkSharingMode sharingMode=VkSharingMode.Exclusive, params uint[] queuesFamillies)` | _Create a new `Image`._
| [[/images/method.jpg]] | ` Image (Device device, VkImage vkHandle, VkFormat format, VkImageUsageFlags usage, uint width, uint height)` | _Import vkImage handle into a new `Image` class, native handle will be preserve on destruction._
#### Properties

| :white_large_square: | name | description |
| --- | --- | --- |
| [[/images/property.jpg]] | `lastKnownLayout` | _May be used to query the last known layout. It is set when commands explicitly secify the final layout of the image._ |
#### Methods

| :white_large_square: | prototype | description |
| --- | --- | --- |
| [[/images/method.jpg]] | `void Activate()` | _Activation of the object, the reference count is incremented and if Debug utils is enabled, name is set._ |
| [[/images/method.jpg]] | `void BlitTo(CommandBuffer cmd, Image dest, VkFilter filter=VkFilter.Linear)` | _Blit this image into another._ |
| [[/images/method.jpg]] | `void BuildMipmaps(Queue copyQ, CommandPool copyCmdPool)` | __ |
| [[/images/method.jpg]] | `void BuildMipmaps(CommandBuffer cmd)` | _Build mipmap chain for this image. Final layout will be ShaderReadOnlyOptimal._ |
| [[/images/method.jpg]] | `bool CheckFormatIsSupported(VkImageUsageFlags usage, VkFormatFeatureFlags phyFormatSupport)` | _Check if specified image usage is supported for the given physical image format._ |
| [[/images/method.jpg]] | `uint ComputeMipLevels(uint size)` | __ |
| [[/images/method.jpg]] | `uint ComputeMipLevels(int width, int height)` | __ |
| [[/images/method.jpg]] | `void CreateSampler(VkSamplerAddressMode addressMode, VkFilter minFilter=VkFilter.Linear, VkFilter magFilter=VkFilter.Linear, VkSamplerMipmapMode mipmapMode=VkSamplerMipmapMode.Linear, float maxAnisotropy=1.0f, float minLod=0.0f, float maxLod=-1f)` | __ |
| [[/images/method.jpg]] | `void CreateSampler(VkFilter minFilter=VkFilter.Linear, VkFilter magFilter=VkFilter.Linear, VkSamplerMipmapMode mipmapMode=VkSamplerMipmapMode.Linear, VkSamplerAddressMode addressMode=VkSamplerAddressMode.Repeat, float maxAnisotropy=1.0f, float minLod=0.0f, float maxLod=-1f)` | _Create a Sampler and store it into the Descriptor structure of this image._ |
| [[/images/method.jpg]] | `void CreateView(VkImageViewType type=VkImageViewType.ImageView2D, VkImageAspectFlags aspectFlags=VkImageAspectFlags.Color, uint layerCount=1, uint baseMipLevel=0, int levelCount=-1, uint baseArrayLayer=0, VkComponentSwizzle r=VkComponentSwizzle.R, VkComponentSwizzle g=VkComponentSwizzle.G, VkComponentSwizzle b=VkComponentSwizzle.B, VkComponentSwizzle a=VkComponentSwizzle.A)` | __ |
| [[/images/method.jpg]] | `VkSubresourceLayout GetSubresourceLayout(VkImageAspectFlags aspectMask=VkImageAspectFlags.Color, uint mipLevel=0, uint arrayLayer=0)` | __ |
| [[/images/method.jpg]] | `Image Load(Device dev, Queue staggingQ, CommandPool staggingCmdPool, byte[] bitmap, VkFormat format=VkFormat.Undefined, VkMemoryPropertyFlags memoryProps=VkMemoryPropertyFlags.DeviceLocal, VkImageTiling tiling=VkImageTiling.Optimal, bool generateMipmaps=true, VkImageType imageType=VkImageType.Image2D, VkImageUsageFlags usage=VkImageUsageFlags.Sampled|VkImageUsageFlags.TransferSrc|VkImageUsageFlags.TransferDst)` | _Load image from byte array containing full image file (jpg, png,...)_ |
| [[/images/method.jpg]] | `Image Load(Device dev, Queue staggingQ, CommandPool staggingCmdPool, IntPtr bitmap, ulong bitmapByteCount, VkFormat format=VkFormat.Undefined, VkMemoryPropertyFlags memoryProps=VkMemoryPropertyFlags.DeviceLocal, VkImageTiling tiling=VkImageTiling.Optimal, bool generateMipmaps=true, VkImageType imageType=VkImageType.Image2D, VkImageUsageFlags usage=VkImageUsageFlags.Sampled|VkImageUsageFlags.TransferSrc|VkImageUsageFlags.TransferDst)` | _Load image from data pointed by IntPtr pointer containing full image file (jpg, png,...)_ |
| [[/images/method.jpg]] | `Image Load(Device dev, Queue staggingQ, CommandPool staggingCmdPool, string path, VkFormat format=VkFormat.Undefined, VkMemoryPropertyFlags memoryProps=VkMemoryPropertyFlags.DeviceLocal, VkImageTiling tiling=VkImageTiling.Optimal, bool generateMipmaps=true, VkImageType imageType=VkImageType.Image2D, VkImageUsageFlags usage=VkImageUsageFlags.Sampled|VkImageUsageFlags.TransferSrc|VkImageUsageFlags.TransferDst)` | _Load bitmap into `Image` with stagging and mipmap generation if necessary and usage._ |
| [[/images/method.jpg]] | `Image Load(Device dev, string path, VkImageUsageFlags usage=VkImageUsageFlags.Sampled, bool reserveSpaceForMipmaps=true, VkFormat format=VkFormat.Undefined, VkMemoryPropertyFlags memoryProps=VkMemoryPropertyFlags.HostVisible|VkMemoryPropertyFlags.HostCoherent, VkImageTiling tiling=VkImageTiling.Linear, VkImageType imageType=VkImageType.Image2D)` | _create host visible linear image without command from path_ |
| [[/images/method.jpg]] | `Image Load(Device dev, byte[] bitmap, VkImageUsageFlags usage=VkImageUsageFlags.TransferSrc, VkFormat format=VkFormat.Undefined, VkMemoryPropertyFlags memoryProps=VkMemoryPropertyFlags.HostVisible|VkMemoryPropertyFlags.HostCoherent, VkImageTiling tiling=VkImageTiling.Linear, bool generateMipmaps=false, VkImageType imageType=VkImageType.Image2D)` | _create host visible linear image without command from byte array_ |
| [[/images/method.jpg]] | `Image Load(Device dev, IntPtr bitmap, ulong bitmapByteCount, VkImageUsageFlags usage=VkImageUsageFlags.TransferSrc, VkFormat format=VkFormat.Undefined, VkMemoryPropertyFlags memoryProps=VkMemoryPropertyFlags.HostVisible|VkMemoryPropertyFlags.HostCoherent, VkImageTiling tiling=VkImageTiling.Linear, bool generateMipmaps=false, VkImageType imageType=VkImageType.Image2D)` | _create host visible linear image without command from data pointed by IntPtr pointer containing full image file (jpg, png,...)_ |
| [[/images/method.jpg]] | `void SetLayout(CommandBuffer cmdbuffer, VkImageAspectFlags aspectMask, VkImageLayout newImageLayout)` | __ |
| [[/images/method.jpg]] | `void SetLayout(CommandBuffer cmdbuffer, VkImageAspectFlags aspectMask, VkImageLayout oldImageLayout, VkImageLayout newImageLayout)` | __ |
| [[/images/method.jpg]] | `void SetLayout(CommandBuffer cmdbuffer, VkImageAspectFlags aspectMask, VkImageLayout oldImageLayout, VkImageLayout newImageLayout, VkPipelineStageFlags srcStageMask, VkPipelineStageFlags dstStageMask)` | __ |
| [[/images/method.jpg]] | `void SetLayout(CommandBuffer cmdbuffer, VkImageAspectFlags aspectMask, VkAccessFlags srcAccessMask, VkAccessFlags dstAccessMask, VkImageLayout oldImageLayout, VkImageLayout newImageLayout, VkPipelineStageFlags srcStageMask=VkPipelineStageFlags.AllCommands, VkPipelineStageFlags dstStageMask=VkPipelineStageFlags.AllCommands, uint srcQueueFamilyIndex=Vk.QueueFamilyIgnored, uint dstQueueFamilyIndex=Vk.QueueFamilyIgnored)` | __ |
| [[/images/method.jpg]] | `void SetLayout(CommandBuffer cmdbuffer, VkAccessFlags srcAccessMask, VkAccessFlags dstAccessMask, VkImageLayout oldImageLayout, VkImageLayout newImageLayout, VkImageSubresourceRange subresourceRange, VkPipelineStageFlags srcStageMask=VkPipelineStageFlags.AllCommands, VkPipelineStageFlags dstStageMask=VkPipelineStageFlags.AllCommands, uint srcQueueFamilyIndex=Vk.QueueFamilyIgnored, uint dstQueueFamilyIndex=Vk.QueueFamilyIgnored)` | __ |
| [[/images/method.jpg]] | `void SetLayout(CommandBuffer cmdbuffer, VkImageLayout oldImageLayout, VkImageLayout newImageLayout, VkImageSubresourceRange subresourceRange, VkPipelineStageFlags srcStageMask=VkPipelineStageFlags.AllCommands, VkPipelineStageFlags dstStageMask=VkPipelineStageFlags.AllCommands, uint srcQueueFamilyIndex=Vk.QueueFamilyIgnored, uint dstQueueFamilyIndex=Vk.QueueFamilyIgnored)` | __ |
| [[/images/method.jpg]] | `string ToString()` | __ |
#### Events

| :white_large_square: | name | description |
| --- | --- | --- |
