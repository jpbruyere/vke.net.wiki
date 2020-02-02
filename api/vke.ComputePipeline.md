



**namespace**:  `vke`


#### Inheritance Hierarchy

- `ComputePipeline`
#### Syntax

```csharp
public class ComputePipeline : Pipeline
```
#### Constructors

| :white_large_square: | prototype | description
| --- | --- | --- |
| [[/images/method.jpg]] | ` ComputePipeline (Device dev, PipelineCache cache=null, string name="compute pipeline")` | __
| [[/images/method.jpg]] | ` ComputePipeline (PipelineLayout layout, string spirvPath, PipelineCache cache=null, string name="pipeline")` | _Create a new `Pipeline` with supplied `PipelineLayout`_
#### Properties

| :white_large_square: | name | description |
| --- | --- | --- |
#### Methods

| :white_large_square: | prototype | description |
| --- | --- | --- |
| [[/images/method.jpg]] | `void Activate()` | _Activation of the object, the reference count is incremented and if Debug utils is enabled, name is set._ |
| [[/images/method.jpg]] | `void Bind(CommandBuffer cmd)` | __ |
| [[/images/method.jpg]] | `void BindAndDispatch(CommandBuffer cmd, uint groupCountX, uint groupCountY=1, uint groupCountZ=1)` | __ |
| [[/images/method.jpg]] | `void BindDescriptorSet(CommandBuffer cmd, DescriptorSet dset, uint firstSet=0)` | __ |
#### Events

| :white_large_square: | name | description |
| --- | --- | --- |
