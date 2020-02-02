



**namespace**:  `vke`


#### Inheritance Hierarchy

- `Queue`
  - [`PresentQueue`](vke.PresentQueue)
#### Syntax

```csharp
public class Queue
```
#### Constructors

| :white_large_square: | prototype | description
| --- | --- | --- |
| [[/images/method.jpg]] | ` Queue (Device _dev, VkQueueFlags requestedFlags, float _priority=0.0f)` | __
#### Properties

| :white_large_square: | name | description |
| --- | --- | --- |
#### Methods

| :white_large_square: | prototype | description |
| --- | --- | --- |
| [[/images/method.jpg]] | `void EndSubmitAndWait(CommandBuffer cmd, bool freeCommandBuffer=false)` | _End command recording, submit, and wait queue idle_ |
| [[/images/method.jpg]] | `void Submit(CommandBuffer cmd, VkSemaphore wait=default, VkSemaphore signal=default, Fence fence=null)` | __ |
| [[/images/method.jpg]] | `void WaitIdle()` | __ |
#### Events

| :white_large_square: | name | description |
| --- | --- | --- |
