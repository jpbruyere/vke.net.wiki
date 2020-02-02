`Vulkan``Instance` disposable class 




**namespace**:  `vke`


#### Inheritance Hierarchy

- `Instance`
#### Syntax

```csharp
public class Instance
```
#### Constructors

| :white_large_square: | prototype | description
| --- | --- | --- |
| [[/images/method.jpg]] | ` Instance (params string[] extensions)` | _Create a new vulkan instance with enabled extensions given as argument._
#### Properties

| :white_large_square: | name | description |
| --- | --- | --- |
#### Methods

| :white_large_square: | prototype | description |
| --- | --- | --- |
| [[/images/method.jpg]] | `VkSurfaceKHR CreateSurface(IntPtr hWindow)` | _Create a new vulkan surface from native window pointer_ |
| [[/images/method.jpg]] | `void Dispose()` | __ |
| [[/images/method.jpg]] | `PhysicalDeviceCollection GetAvailablePhysicalDevice()` | __ |
| [[/images/method.jpg]] | `void GetDelegate< T >(string name, out T del)` | __ |
| [[/images/method.jpg]] | `string[] SupportedExtensions()` | __ |
| [[/images/method.jpg]] | `string[] SupportedExtensions(IntPtr layer)` | __ |
#### Events

| :white_large_square: | name | description |
| --- | --- | --- |
