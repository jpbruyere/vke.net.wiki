



**namespace**:  `vke`


#### Inheritance Hierarchy

- `PipelineLayout`
#### Syntax

```csharp
public class PipelineLayout : Activable
```
#### Constructors

| :white_large_square: | prototype | description
| --- | --- | --- |
| [[/images/method.jpg]] | ` PipelineLayout (Device device)` | __
| [[/images/method.jpg]] | ` PipelineLayout (Device device, VkPushConstantRange pushConstantRange, params DescriptorSetLayout[] descriptorSetLayouts)` | __
| [[/images/method.jpg]] | ` PipelineLayout (Device device, VkPushConstantRange[] pushConstantRanges, params DescriptorSetLayout[] descriptorSetLayouts)` | __
| [[/images/method.jpg]] | ` PipelineLayout (Device device, params DescriptorSetLayout[] descriptorSetLayouts)` | __
#### Properties

| :white_large_square: | name | description |
| --- | --- | --- |
#### Methods

| :white_large_square: | prototype | description |
| --- | --- | --- |
| [[/images/method.jpg]] | `void Activate()` | _Activation of the object, the reference count is incremented and if Debug utils is enabled, name is set._ |
| [[/images/method.jpg]] | `void AddPushConstants(params VkPushConstantRange[] pushConstantRanges)` | __ |
| [[/images/method.jpg]] | `string ToString()` | __ |
#### Events

| :white_large_square: | name | description |
| --- | --- | --- |
