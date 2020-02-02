Graphic pipeline config is a helper class used to construct configurations to create pipelines. This class has some facilities for chaining multiple pipelines creations that have small differencies in their configurations. 




**namespace**:  `vke`


#### Inheritance Hierarchy

- `GraphicPipelineConfig`
#### Syntax

```csharp
public class GraphicPipelineConfig
```
#### Constructors

| :white_large_square: | prototype | description
| --- | --- | --- |
| [[/images/method.jpg]] | ` GraphicPipelineConfig ()` | _Default constructor. Prefer the static 'CreateDefault' method to start with a classic default configuration for rendering._
#### Properties

| :white_large_square: | name | description |
| --- | --- | --- |
| [[/images/property.jpg]] | `Samples` | __ |
#### Methods

| :white_large_square: | prototype | description |
| --- | --- | --- |
| [[/images/method.jpg]] | `void AddShader(VkShaderStageFlags _stageFlags, string _spirvPath, SpecializationInfo specializationInfo=null, string _entryPoint="main")` | __ |
| [[/images/method.jpg]] | `void AddVertex< T >(uint binding=0, VkVertexInputRate inputRate=VkVertexInputRate.Vertex)` | _Automatically configure Attribute for that binding._ |
| [[/images/method.jpg]] | `void AddVertexAttributes(uint binding, params VkFormat[] attribsDesc)` | __ |
| [[/images/method.jpg]] | `void AddVertexBinding(uint binding, uint stride, VkVertexInputRate inputRate=VkVertexInputRate.Vertex)` | __ |
| [[/images/method.jpg]] | `void AddVertexBinding< T >(uint binding=0, VkVertexInputRate inputRate=VkVertexInputRate.Vertex)` | __ |
| [[/images/method.jpg]] | `GraphicPipelineConfig CreateDefault(VkPrimitiveTopology topology=VkPrimitiveTopology.TriangleList, VkSampleCountFlags samples=VkSampleCountFlags.SampleCount1, bool depthTestEnabled=true, int width=-1, int height=-1)` | _Create a default pipeline configuration with viewport and scissor as dynamic states. One blend attachment is added automatically with blending disabled. (cfg.blendAttachments[0]) If width and height parameter are omitted viewport and scissor dynamic states are automatically added, else a viewport and a vkrect2d are added to the viewport and scissor lists._ |
| [[/images/method.jpg]] | `void ResetShaders()` | _Resets shaders in current config to ease reause of current '`GraphicPipelineConfig` for creating another similar pipeline with different shaders._ |
| [[/images/method.jpg]] | `void ResetShadersAndVerticesInfos()` | _Resets shaders and vertices in current configuration to ease reuse of current '`GraphicPipelineConfig`' for creating another pipeline._ |
#### Events

| :white_large_square: | name | description |
| --- | --- | --- |
