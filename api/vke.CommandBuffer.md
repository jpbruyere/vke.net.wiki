Command buffers are objects used to record commands which can be subsequently submitted to a device queue for execution. There are two levels of command buffers 



* primary command buffers, which can execute secondary command buffers, and which are submitted to queues
* secondary command buffers, which can be executed by primary command buffers, and which are not directly submitted to queues. Command buffer are not derived from activable, because their state is retained by the pool which create them.



**namespace**:  `vke`


#### Inheritance Hierarchy

- `CommandBuffer`
#### Syntax

```csharp
public class CommandBuffer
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
| [[/images/method.jpg]] | `void BeginRegion(string name, float r=1f, float g=0.1f, float b=0.1f, float a=1f)` | __ |
| [[/images/method.jpg]] | `void BindDescriptorSet(PipelineLayout pipelineLayout, DescriptorSet descriptorSet, uint firstSet=0)` | __ |
| [[/images/method.jpg]] | `void BindDescriptorSet(VkPipelineBindPoint bindPoint, PipelineLayout pipelineLayout, DescriptorSet descriptorSet, uint firstSet=0)` | __ |
| [[/images/method.jpg]] | `void BindDescriptorSets(VkPipelineBindPoint bindPoint, PipelineLayout pipelineLayout, uint firstSet, params DescriptorSet[] descriptorSets)` | __ |
| [[/images/method.jpg]] | `void BindIndexBuffer(Buffer indices, VkIndexType indexType=VkIndexType.Uint32, ulong offset=0)` | __ |
| [[/images/method.jpg]] | `void BindPipeline(Pipeline pipeline, VkPipelineBindPoint bindPoint)` | __ |
| [[/images/method.jpg]] | `void BindPipeline(Pipeline pl)` | __ |
| [[/images/method.jpg]] | `void BindPipeline(Pipeline pl, DescriptorSet ds, uint firstset=0)` | _bind pipeline and descriptor set with default pipeline layout_ |
| [[/images/method.jpg]] | `void BindVertexBuffer(Buffer vertices, uint binding=0, ulong offset=0)` | __ |
| [[/images/method.jpg]] | `void Dispatch(uint groupCountX, uint groupCountY=1, uint groupCountZ=1)` | __ |
| [[/images/method.jpg]] | `void Draw(uint vertexCount, uint instanceCount=1, uint firstVertex=0, uint firstInstance=0)` | __ |
| [[/images/method.jpg]] | `void DrawIndexed(uint indexCount, uint instanceCount=1, uint firstIndex=0, int vertexOffset=0, uint firstInstance=0)` | __ |
| [[/images/method.jpg]] | `void End()` | _Put the command buffer in the executable state if no errors are present in the recording._ |
| [[/images/method.jpg]] | `void EndRegion()` | __ |
| [[/images/method.jpg]] | `void Free()` | __ |
| [[/images/method.jpg]] | `void InsertDebugMarker(string name, float r=1f, float g=0.1f, float b=0.1f, float a=1f)` | __ |
| [[/images/method.jpg]] | `void PushConstant(PipelineLayout pipelineLayout, VkShaderStageFlags stageFlags, Object data, uint offset=0)` | __ |
| [[/images/method.jpg]] | `void PushConstant(Pipeline pipeline, object obj, int rangeIndex=0, uint offset=0)` | __ |
| [[/images/method.jpg]] | `void PushConstant(PipelineLayout pipelineLayout, VkShaderStageFlags stageFlags, uint size, Object data, uint offset=0)` | __ |
| [[/images/method.jpg]] | `void SetBlendConstants(float r, float g, float b, float a)` | __ |
| [[/images/method.jpg]] | `void SetMemoryBarrier(VkPipelineStageFlags srcStageMask, VkPipelineStageFlags dstStageMask, VkAccessFlags srcAccessMask, VkAccessFlags dstAccessMask, VkDependencyFlags dependencyFlags=VkDependencyFlags.ByRegion)` | __ |
| [[/images/method.jpg]] | `void SetScissor(uint width, uint height, int offsetX=0, int offsetY=0)` | _Update dynamic scissor state_ |
| [[/images/method.jpg]] | `void SetViewport(float width, float height, float x=0f, float y=0f, float minDepth=0.0f, float maxDepth=1.0f)` | _Update dynamic viewport state_ |
| [[/images/method.jpg]] | `void Start(VkCommandBufferUsageFlags usage=0)` | _Put the command buffer in the recording state._ |
| [[/images/method.jpg]] | `void Submit(VkQueue queue, VkSemaphore wait=default, VkSemaphore signal=default, Fence fence=null)` | _Submit an executable command buffer with optional wait and signal semaphores, and an optional fence to be signaled when the commands have been completed._ |
#### Events

| :white_large_square: | name | description |
| --- | --- | --- |
