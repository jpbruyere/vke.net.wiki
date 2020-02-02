Managed activable for one Frame buffer 




**namespace**:  `vke`


#### Inheritance Hierarchy

- `FrameBuffer`
#### Syntax

```csharp
public class FrameBuffer : Activable
```
#### Constructors

| :white_large_square: | prototype | description
| --- | --- | --- |
| [[/images/method.jpg]] | ` FrameBuffer (RenderPass _renderPass, uint _width, uint _height, uint _layers=1)` | __
| [[/images/method.jpg]] | ` FrameBuffer (RenderPass _renderPass, uint _width, uint _height, params Image[] views)` | _Create and Activate a new frabuffer for the supplied `RenderPass`._
#### Properties

| :white_large_square: | name | description |
| --- | --- | --- |
#### Methods

| :white_large_square: | prototype | description |
| --- | --- | --- |
| [[/images/method.jpg]] | `void Activate()` | _Activation of the object, the reference count is incremented and if Debug utils is enabled, name is set._ |
| [[/images/method.jpg]] | `string ToString()` | __ |
#### Events

| :white_large_square: | name | description |
| --- | --- | --- |
