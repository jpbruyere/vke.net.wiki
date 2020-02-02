Base class for managed vulkan buffer objects 




**namespace**:  `vke`


#### Inheritance Hierarchy

- `Buffer`
#### Syntax

```csharp
public class Buffer : Resource
```
#### Constructors

| :white_large_square: | prototype | description
| --- | --- | --- |
| [[/images/method.jpg]] | ` Buffer (Device device, VkBufferUsageFlags usage, VkMemoryPropertyFlags _memoryPropertyFlags, UInt64 size, VkSharingMode sharingMode=VkSharingMode.Exclusive)` | _Create a vulkan buffer and automatically activate it. Automatic activation on startup implies to explicitly dispose the buffer._
#### Properties

| :white_large_square: | name | description |
| --- | --- | --- |
| [[/images/property.jpg]] | `Descriptor` | _Get a default buffer descriptor for the full size with no offset._ |
#### Methods

| :white_large_square: | prototype | description |
| --- | --- | --- |
| [[/images/method.jpg]] | `void Activate()` | _Activate this vulkan buffer. Note that buffers are automatically activated on creation._ |
| [[/images/method.jpg]] | `void CopyTo(CommandBuffer cmd, Image img, VkImageLayout finalLayout=VkImageLayout.ShaderReadOnlyOptimal)` | _Copy a vulkan buffer to an `Image`._ |
| [[/images/method.jpg]] | `void CopyTo(CommandBuffer cmd, Buffer buff, ulong size=0, ulong srcOffset=0, ulong dstOffset=0)` | _Copy a vulkan buffer to another buffer._ |
| [[/images/method.jpg]] | `void Fill(CommandBuffer cmd, uint data, ulong size=0, ulong offset=0)` | _Fill a vulkan buffer memory with an unsinged integer value._ |
| [[/images/method.jpg]] | `VkDescriptorBufferInfo GetDescriptor(ulong size=WholeSize, ulong offset=0)` | _Get a buffer descriptor._ |
| [[/images/method.jpg]] | `string ToString()` | __ |
#### Events

| :white_large_square: | name | description |
| --- | --- | --- |
