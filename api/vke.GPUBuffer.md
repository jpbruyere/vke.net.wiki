`Device` local `Buffer` for an array of elements of type T. 




**namespace**:  `vke`


#### Inheritance Hierarchy

- `GPUBuffer`
#### Syntax

```csharp
public class GPUBuffer : Buffer
```
#### Constructors

| :white_large_square: | prototype | description
| --- | --- | --- |
| [[/images/method.jpg]] | ` GPUBuffer (Device device, VkBufferUsageFlags usage, UInt64 size)` | __
| [[/images/method.jpg]] | ` GPUBuffer (Device device, VkBufferUsageFlags usage, int elementCount)` | _Create an empty new device local buffer with the size needed to store the specified item count of type T._
| [[/images/method.jpg]] | ` GPUBuffer (Queue staggingQ, CommandPool staggingCmdPool, VkBufferUsageFlags usage, T[] elements)` | _Create and polulate by copy a new device local buffer._
#### Properties

| :white_large_square: | name | description |
| --- | --- | --- |
| [[/images/property.jpg]] | `ElementCount` | _return the current element count of this buffer._ |
#### Methods

| :white_large_square: | prototype | description |
| --- | --- | --- |
#### Events

| :white_large_square: | name | description |
| --- | --- | --- |
