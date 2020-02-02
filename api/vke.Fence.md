Managed activable fence. 




**namespace**:  `vke`


#### Inheritance Hierarchy

- `Fence`
#### Syntax

```csharp
public class Fence : Activable
```
#### Constructors

| :white_large_square: | prototype | description
| --- | --- | --- |
| [[/images/method.jpg]] | ` Fence (Device dev, bool signaled=false, string name="fence")` | __
#### Properties

| :white_large_square: | name | description |
| --- | --- | --- |
#### Methods

| :white_large_square: | prototype | description |
| --- | --- | --- |
| [[/images/method.jpg]] | `void Activate()` | _Activation of the object, the reference count is incremented and if Debug utils is enabled, name is set._ |
| [[/images/method.jpg]] | `implicit operator VkFence(Fence f)` | __ |
| [[/images/method.jpg]] | `void Reset()` | _put this fence in the unsignaled state._ |
| [[/images/method.jpg]] | `string ToString()` | __ |
| [[/images/method.jpg]] | `void Wait(ulong timeOut=UInt64.MaxValue)` | _Wait this fence to become signaled._ |
#### Events

| :white_large_square: | name | description |
| --- | --- | --- |
