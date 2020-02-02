`Activable` holding the pipeline cache handle. Activation is triggered by usage, so disposing pipelines that use this cache is enough to have the cache disposed correctly. 


Restore and Saving of the cache may be controled through the two static members:
* SaveOnDispose
* LoadOnActivation



**namespace**:  `vke`


#### Inheritance Hierarchy

- `PipelineCache`
#### Syntax

```csharp
public class PipelineCache : Activable
```
#### Constructors

| :white_large_square: | prototype | description
| --- | --- | --- |
| [[/images/method.jpg]] | ` PipelineCache (Device dev, string cacheFile="pipelines.bin", string name="pipeline cache")` | __
#### Properties

| :white_large_square: | name | description |
| --- | --- | --- |
#### Methods

| :white_large_square: | prototype | description |
| --- | --- | --- |
| [[/images/method.jpg]] | `void Activate()` | _Activation of the object, the reference count is incremented and if Debug utils is enabled, name is set._ |
| [[/images/method.jpg]] | `void Delete()` | __ |
| [[/images/method.jpg]] | `void Save()` | __ |
#### Events

| :white_large_square: | name | description |
| --- | --- | --- |
