



**namespace**:  `vke`


#### Inheritance Hierarchy

- `DebugDrawPipeline`
#### Syntax

```csharp
public class DebugDrawPipeline : GraphicPipeline
```
#### Constructors

| :white_large_square: | prototype | description
| --- | --- | --- |
| [[/images/method.jpg]] | ` DebugDrawPipeline (RenderPass renderPass, uint maxVertices=100, VkSampleCountFlags samples=VkSampleCountFlags.SampleCount1, PipelineCache pipelineCache=null)` | __
#### Properties

| :white_large_square: | name | description |
| --- | --- | --- |
#### Methods

| :white_large_square: | prototype | description |
| --- | --- | --- |
| [[/images/method.jpg]] | `void AddLine(Vector3 start, Vector3 end, float r, float g, float b)` | __ |
| [[/images/method.jpg]] | `void RecordDraw(CommandBuffer cmd, FrameBuffer fb, Matrix4x4 projection, Matrix4x4 view)` | __ |
| [[/images/method.jpg]] | `void UpdateLine(uint lineNum, Vector3 start, Vector3 end, float r, float g, float b)` | __ |
#### Events

| :white_large_square: | name | description |
| --- | --- | --- |
