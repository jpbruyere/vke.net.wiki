Host visible mappable buffer to handle array of blittable type T 


Mappable `Buffer` with HostVisble and HostCoherent memory flags


**namespace**:  `vke`


#### Inheritance Hierarchy

- `HostBuffer`
#### Syntax

```csharp
public class HostBuffer : Buffer
```
#### Constructors

| :white_large_square: | prototype | description
| --- | --- | --- |
| [[/images/method.jpg]] | ` HostBuffer (Device device, VkBufferUsageFlags usage, uint arrayElementCount, bool keepMapped=false, bool coherentMem=true)` | _Create an empty mappable vulkan buffer for elements of type T whith specified size._
| [[/images/method.jpg]] | ` HostBuffer (Device device, VkBufferUsageFlags usage, IList< T > data, bool keepMapped=false, bool coherentMem=true)` | _Create and populate a mappable vulkan buffer._
| [[/images/method.jpg]] | ` HostBuffer (Device device, VkBufferUsageFlags usage, T[] data, bool keepMapped=false, bool coherentMem=true)` | _Create and populate a mappable vulkan buffer._
#### Properties

| :white_large_square: | name | description |
| --- | --- | --- |
#### Methods

| :white_large_square: | prototype | description |
| --- | --- | --- |
| [[/images/method.jpg]] | `void Flush(uint startIndex, uint endIndex)` | _Flush memory, note that coherent memory desn't need it._ |
| [[/images/method.jpg]] | ` HostBuffer?(Device device, VkBufferUsageFlags usage, UInt64 size, bool keepMapped=false, bool coherentMem=true)` | _Create an empty mappable vulkan buffer whith specified size in byte._ |
| [[/images/method.jpg]] | ` HostBuffer?(Device device, VkBufferUsageFlags usage, object data, bool keepMapped=false, bool coherentMem=true)` | _Create a mappable vulkan buffer whith the supplied object._ |
| [[/images/method.jpg]] | ` HostBuffer?(Device device, VkBufferUsageFlags usage, UInt64 size, IntPtr data, bool keepMapped=false, bool coherentMem=true)` | _Create a mappable vulkan buffer of specified size whith a data pointer._ |
| [[/images/method.jpg]] | `void Update(T[] data)` | _Update content of the buffer with array of given length with no offset._ |
| [[/images/method.jpg]] | `void Update(uint index, T data)` | _Update a single T element in the buffer at specified index._ |
#### Events

| :white_large_square: | name | description |
| --- | --- | --- |
