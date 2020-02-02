



**namespace**:  `vke`


#### Inheritance Hierarchy

- `TimestampQueryPool`
#### Syntax

```csharp
public class TimestampQueryPool : QueryPool
```
#### Constructors

| :white_large_square: | prototype | description
| --- | --- | --- |
| [[/images/method.jpg]] | ` TimestampQueryPool (Device device, uint count=2)` | __
#### Properties

| :white_large_square: | name | description |
| --- | --- | --- |
| [[/images/property.jpg]] | `ElapsedMiliseconds` | __ |
#### Methods

| :white_large_square: | prototype | description |
| --- | --- | --- |
| [[/images/method.jpg]] | `void End(CommandBuffer cmd, VkPipelineStageFlags stageFlags=VkPipelineStageFlags.BottomOfPipe)` | __ |
| [[/images/method.jpg]] | `void Start(CommandBuffer cmd, VkPipelineStageFlags stageFlags=VkPipelineStageFlags.BottomOfPipe)` | __ |
| [[/images/method.jpg]] | `void Write(CommandBuffer cmd, uint query, VkPipelineStageFlags stageFlags=VkPipelineStageFlags.BottomOfPipe)` | __ |
#### Events

| :white_large_square: | name | description |
| --- | --- | --- |
