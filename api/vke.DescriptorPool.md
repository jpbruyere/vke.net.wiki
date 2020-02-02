



**namespace**:  `vke`


#### Inheritance Hierarchy

- `DescriptorPool`
#### Syntax

```csharp
public class DescriptorPool : Activable
```
#### Constructors

| :white_large_square: | prototype | description
| --- | --- | --- |
| [[/images/method.jpg]] | ` DescriptorPool (Device device, uint maxSets=1)` | _Create a new managed descriptor pool that will be manualy activated after the pool sizes had been populated._
| [[/images/method.jpg]] | ` DescriptorPool (Device device, uint maxSets=1, params VkDescriptorPoolSize[] poolSizes)` | _Create and automatically activate a new Descriptor pool with the supplied pool sizes._
#### Properties

| :white_large_square: | name | description |
| --- | --- | --- |
| [[/images/property.jpg]] | `PoolSizes` | __ |
#### Methods

| :white_large_square: | prototype | description |
| --- | --- | --- |
| [[/images/method.jpg]] | `void Activate()` | _Activation of the object, the reference count is incremented and if Debug utils is enabled, name is set._ |
| [[/images/method.jpg]] | `DescriptorSet Allocate(params DescriptorSetLayout[] layouts)` | _Allocate a new `DescriptorSet` from this pool._ |
| [[/images/method.jpg]] | `void Allocate(DescriptorSet descriptorSet)` | __ |
| [[/images/method.jpg]] | `void FreeDescriptorSet(params DescriptorSet[] descriptorSets)` | __ |
| [[/images/method.jpg]] | `void Reset()` | __ |
| [[/images/method.jpg]] | `string ToString()` | __ |
#### Events

| :white_large_square: | name | description |
| --- | --- | --- |
