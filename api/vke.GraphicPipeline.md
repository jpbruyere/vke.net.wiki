



**namespace**:  `vke`


#### Inheritance Hierarchy

- `GraphicPipeline`
  - [`DebugDrawPipeline`](vke.DebugDrawPipeline)
#### Syntax

```csharp
public class GraphicPipeline : Pipeline
```
#### Constructors

| :white_large_square: | prototype | description
| --- | --- | --- |
| [[/images/method.jpg]] | ` GraphicPipeline (GraphicPipelineConfig cfg, string name="graphic pipeline")` | _Create a new `Pipeline` with supplied `RenderPass`_
#### Properties

| :white_large_square: | name | description |
| --- | --- | --- |
#### Methods

| :white_large_square: | prototype | description |
| --- | --- | --- |
| [[/images/method.jpg]] | `void Activate()` | _Activation of the object, the reference count is incremented and if Debug utils is enabled, name is set._ |
| [[/images/method.jpg]] | `void Bind(CommandBuffer cmd)` | __ |
| [[/images/method.jpg]] | `void BindDescriptorSet(CommandBuffer cmd, DescriptorSet dset, uint firstSet=0)` | __ |
#### Events

| :white_large_square: | name | description |
| --- | --- | --- |
