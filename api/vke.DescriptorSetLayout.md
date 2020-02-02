Descriptor set layout, automatically activated when used in pipeline creation, so don't allocate descriptor sets using this layout unless it has been activated. 




**namespace**:  `vke`


#### Inheritance Hierarchy

- `DescriptorSetLayout`
#### Syntax

```csharp
public class DescriptorSetLayout : Activable
```
#### Constructors

| :white_large_square: | prototype | description
| --- | --- | --- |
| [[/images/method.jpg]] | ` DescriptorSetLayout (Device device, VkDescriptorSetLayoutCreateFlags flags)` | __
| [[/images/method.jpg]] | ` DescriptorSetLayout (Device device, params VkDescriptorSetLayoutBinding[] bindings)` | __
| [[/images/method.jpg]] | ` DescriptorSetLayout (Device device, VkDescriptorSetLayoutCreateFlags flags, params VkDescriptorSetLayoutBinding[] bindings)` | __
#### Properties

| :white_large_square: | name | description |
| --- | --- | --- |
| [[/images/property.jpg]] | `Bindings` | __ |
| [[/images/property.jpg]] | `Flags` | __ |
#### Methods

| :white_large_square: | prototype | description |
| --- | --- | --- |
| [[/images/method.jpg]] | `void Activate()` | _Activation of the object, the reference count is incremented and if Debug utils is enabled, name is set._ |
| [[/images/method.jpg]] | `string ToString()` | __ |
#### Events

| :white_large_square: | name | description |
| --- | --- | --- |
