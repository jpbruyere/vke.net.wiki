Descriptor set writes is defined once, then update affect descriptors to write array 




**namespace**:  `vke`


#### Inheritance Hierarchy

- `DescriptorSetWrites`
#### Syntax

```csharp
public class DescriptorSetWrites
```
#### Constructors

| :white_large_square: | prototype | description
| --- | --- | --- |
| [[/images/method.jpg]] | ` DescriptorSetWrites ()` | __
| [[/images/method.jpg]] | ` DescriptorSetWrites (VkDescriptorSetLayoutBinding binding)` | __
| [[/images/method.jpg]] | ` DescriptorSetWrites (DescriptorSet destSet, VkDescriptorSetLayoutBinding binding)` | __
| [[/images/method.jpg]] | ` DescriptorSetWrites (params VkDescriptorSetLayoutBinding[] bindings)` | __
| [[/images/method.jpg]] | ` DescriptorSetWrites (DescriptorSet destSet, params VkDescriptorSetLayoutBinding[] bindings)` | __
| [[/images/method.jpg]] | ` DescriptorSetWrites (DescriptorSet destSet, DescriptorSetLayout layout)` | _Configure the Write to update the full layout at once_
| [[/images/method.jpg]] | ` DescriptorSetWrites (DescriptorSetLayout layout)` | _Configure the Write to update the full layout at once_
#### Properties

| :white_large_square: | name | description |
| --- | --- | --- |
#### Methods

| :white_large_square: | prototype | description |
| --- | --- | --- |
| [[/images/method.jpg]] | `void AddWriteInfo(DescriptorSet destSet, params VkDescriptorSetLayoutBinding[] bindings)` | _Adds write info with a destination descriptor set, it could be overriden by calling Write with another descriptorSet in parametters_ |
| [[/images/method.jpg]] | `void AddWriteInfo(DescriptorSet destSet, VkDescriptorSetLayoutBinding binding)` | _Adds write info with a destination descriptor set, it could be overriden by calling Write with another descriptorSet in parametters_ |
| [[/images/method.jpg]] | `void AddWriteInfo(VkDescriptorSetLayoutBinding[] bindings)` | _Adds write info without specifying a destination descriptor set, this imply that on calling Write, you MUST provide a desDescriptor!_ |
| [[/images/method.jpg]] | `void AddWriteInfo(VkDescriptorSetLayoutBinding binding)` | _Adds write info without specifying a destination descriptor set, this imply that on calling Write, you MUST provide a desDescriptor!_ |
| [[/images/method.jpg]] | `void Push(CommandBuffer cmd, PipelineLayout plLayout, params object[] descriptors)` | _execute the descriptors writes targeting descriptorSets setted on AddWriteInfo call_ |
| [[/images/method.jpg]] | `void Write(Device dev, DescriptorSet set, params object[] descriptors)` | _execute the descriptors writes providing a target descriptorSet_ |
| [[/images/method.jpg]] | `void Write(Device dev, params object[] descriptors)` | _execute the descriptors writes targeting descriptorSets setted on AddWriteInfo call_ |
#### Events

| :white_large_square: | name | description |
| --- | --- | --- |
