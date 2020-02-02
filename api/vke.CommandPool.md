Command pools are opaque objects that command buffer memory is allocated from, and which allow the implementation to amortize the cost of resource creation across multiple command buffers. 




**namespace**:  `vke`


#### Inheritance Hierarchy

- `CommandPool`
#### Syntax

```csharp
public class CommandPool : Activable
```
#### Constructors

| :white_large_square: | prototype | description
| --- | --- | --- |
| [[/images/method.jpg]] | ` CommandPool (Device device, uint qFamIdx)` | _Create and activate a new Command Pool._
| [[/images/method.jpg]] | ` CommandPool (Queue queue)` | _Initializes a new instance of the [[`CommandPool`]]"/> class._
#### Properties

| :white_large_square: | name | description |
| --- | --- | --- |
#### Methods

| :white_large_square: | prototype | description |
| --- | --- | --- |
| [[/images/method.jpg]] | `void Activate()` | _Activation of the object, the reference count is incremented and if Debug utils is enabled, name is set._ |
| [[/images/method.jpg]] | `CommandBuffer AllocateAndStart(VkCommandBufferUsageFlags usage=0, VkCommandBufferLevel level=VkCommandBufferLevel.Primary)` | _Allocates a new command buffer and automatically start it._ |
| [[/images/method.jpg]] | `CommandBuffer AllocateCommandBuffer(VkCommandBufferLevel level=VkCommandBufferLevel.Primary)` | _Allocates single command buffer. When command buffers are first allocated, they are in the initial state._ |
| [[/images/method.jpg]] | `CommandBuffer[] AllocateCommandBuffer(uint count, VkCommandBufferLevel level=VkCommandBufferLevel.Primary)` | _Allocates multiple command buffer._ |
| [[/images/method.jpg]] | `void FreeCommandBuffers(params CommandBuffer[] cmds)` | _Any primary command buffer that is in the recording or executable state and has any element of the command buffer list recorded into it, becomes invalid._ |
| [[/images/method.jpg]] | `void Reset(VkCommandPoolResetFlags flags=0)` | _Resetting a command pool recycles all of the resources from all of the command buffers allocated from the command pool back to the command pool. All command buffers that have been allocated from the command pool are put in the initial state. Any primary command buffer allocated from another VkCommandPool that is in the recording or executable state and has a secondary command buffer allocated from commandPool recorded into it, becomes invalid._ |
| [[/images/method.jpg]] | `string ToString()` | __ |
#### Events

| :white_large_square: | name | description |
| --- | --- | --- |
