This class is a helper class for VkPipelineShaderStageCreateInfo creation. 




**namespace**:  `vke`


#### Inheritance Hierarchy

- `ShaderInfo`
#### Syntax

```csharp
public class ShaderInfo
```
#### Constructors

| :white_large_square: | prototype | description
| --- | --- | --- |
| [[/images/method.jpg]] | ` ShaderInfo (VkShaderStageFlags _stageFlags, string _spirvPath, SpecializationInfo specializationInfo=null, string _entryPoint="main")` | __
#### Properties

| :white_large_square: | name | description |
| --- | --- | --- |
#### Methods

| :white_large_square: | prototype | description |
| --- | --- | --- |
| [[/images/method.jpg]] | `void Dispose()` | __ |
| [[/images/method.jpg]] | `VkPipelineShaderStageCreateInfo GetStageCreateInfo(Device dev)` | _Create the VkPipelineShaderStageCreateInfo structure. Note that the ShaderModule is created here and has to be destroy after the pipeline creation_ |
#### Events

| :white_large_square: | name | description |
| --- | --- | --- |
