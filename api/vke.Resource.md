Abstract base class for Images and Buffers resources. 




**namespace**:  `vke`


#### Inheritance Hierarchy

- `Resource`
  - [`Buffer`](vke.Buffer)
  - [`Image`](vke.Image)
#### Syntax

```csharp
public class Resource : Activable
```
#### Constructors

| :white_large_square: | prototype | description
| --- | --- | --- |
#### Properties

| :white_large_square: | name | description |
| --- | --- | --- |
| [[/images/property.jpg]] | `IsLinar` | _Boolean indicating if used memory for the resource is linear._ |
#### Methods

| :white_large_square: | prototype | description |
| --- | --- | --- |
| [[/images/method.jpg]] | `void Flush()` | __ |
| [[/images/method.jpg]] | `void Map(ulong offset=0)` | __ |
| [[/images/method.jpg]] | `void Unmap()` | __ |
| [[/images/method.jpg]] | `void Update(object data, ulong size, ulong offset=0)` | __ |
#### Events

| :white_large_square: | name | description |
| --- | --- | --- |
