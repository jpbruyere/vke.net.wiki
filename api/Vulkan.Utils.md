



**namespace**:  `Vulkan`


#### Inheritance Hierarchy

- `Utils`
#### Syntax

```csharp
public class Utils
```
#### Constructors

| :white_large_square: | prototype | description
| --- | --- | --- |
#### Properties

| :white_large_square: | name | description |
| --- | --- | --- |
#### Methods

| :white_large_square: | prototype | description |
| --- | --- | --- |
| [[/images/method.jpg]] | `void CheckResult(VkResult result, string errorString="Call failed")` | _Throw an erro if VkResult != Success._ |
| [[/images/method.jpg]] | `Matrix4x4 CreatePerspectiveFieldOfView(float fov, float aspectRatio, float zNear, float zFar)` | __ |
| [[/images/method.jpg]] | `float DegreesToRadians(float degrees)` | _Convert angle from degree to radian._ |
| [[/images/method.jpg]] | `void FromByteArray(ref Vector2 v, byte[] byteArray, int offset)` | _Populate a Vector2 with values from a byte array starting at offset_ |
| [[/images/method.jpg]] | `void FromByteArray(ref Vector3 v, byte[] byteArray, int offset)` | _Populate a Vector3 with values from a byte array starting at offset_ |
| [[/images/method.jpg]] | `void FromByteArray(ref Vector4 v, byte[] byteArray, int offset)` | _Populate a Vector4 with values from a byte array starting at offset_ |
| [[/images/method.jpg]] | `void FromByteArray(ref Quaternion v, byte[] byteArray, int offset)` | _Populate a Quaternion with values from a byte array starting at offset_ |
| [[/images/method.jpg]] | `void FromFloatArray(ref Vector3 v, float[] floats)` | _Populate a Vector3 with values from a float array_ |
| [[/images/method.jpg]] | `void FromFloatArray(ref Vector4 v, float[] floats)` | _Populate a Vector4 with values from a float array_ |
| [[/images/method.jpg]] | `void FromFloatArray(ref Quaternion v, float[] floats)` | _Populate a Quaternion with values from a float array_ |
| [[/images/method.jpg]] | `VkPipelineStageFlags GetDefaultStage(this VkImageLayout layout)` | __ |
| [[/images/method.jpg]] | `Stream GetStreamFromPath(string path)` | _Return a file or embedded resource stream._ |
| [[/images/method.jpg]] | `XmlAttributeOverrides GetXmlOverrides()` | __ |
| [[/images/method.jpg]] | `void ImportFloatArray(this ref Vector3 v, float[] floats)` | __ |
| [[/images/method.jpg]] | `void QueryLayoutRequirements(VkImageLayout layout, ref VkImageUsageFlags usage, ref VkImageAspectFlags aspectFlags)` | _Find usage flags and aspect flag from image layout_ |
| [[/images/method.jpg]] | `void setImageLayout(VkCommandBuffer cmdbuffer, VkImage image, VkImageAspectFlags aspectMask, VkImageLayout oldImageLayout, VkImageLayout newImageLayout, VkPipelineStageFlags srcStageMask=VkPipelineStageFlags.AllCommands, VkPipelineStageFlags dstStageMask=VkPipelineStageFlags.AllCommands)` | __ |
| [[/images/method.jpg]] | `void setImageLayout(VkCommandBuffer cmdbuffer, VkImage image, VkImageAspectFlags aspectMask, VkImageLayout oldImageLayout, VkImageLayout newImageLayout, VkImageSubresourceRange subresourceRange, VkPipelineStageFlags srcStageMask=VkPipelineStageFlags.AllCommands, VkPipelineStageFlags dstStageMask=VkPipelineStageFlags.AllCommands)` | __ |
| [[/images/method.jpg]] | `Vector3 ToVector3(this Vector4 v)` | __ |
| [[/images/method.jpg]] | `Vector3 Transform(this Vector3 v, ref Matrix4x4 mat, bool translate=false)` | __ |
| [[/images/method.jpg]] | `bool TryGetCompressedFormatBlockSize(this VkFormat format, out uint width, out uint height)` | _Try to get the block width and height of a compressed format_ |
| [[/images/method.jpg]] | `void vkGetFormatSize(VkFormat format, out VkFormatSize pFormatSize)` | __ |
#### Events

| :white_large_square: | name | description |
| --- | --- | --- |
