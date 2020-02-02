Vke class that encapsulate a physical device. 




**namespace**:  `vke`


#### Inheritance Hierarchy

- `PhysicalDevice`
#### Syntax

```csharp
public class PhysicalDevice
```
#### Constructors

| :white_large_square: | prototype | description
| --- | --- | --- |
#### Properties

| :white_large_square: | name | description |
| --- | --- | --- |
| [[/images/property.jpg]] | `Features` | __ |
| [[/images/property.jpg]] | `HasSwapChainSupport` | __ |
| [[/images/property.jpg]] | `memoryProperties` | __ |
| [[/images/property.jpg]] | `Properties` | __ |
| [[/images/property.jpg]] | `QueueFamilies` | __ |
#### Methods

| :white_large_square: | prototype | description |
| --- | --- | --- |
| [[/images/method.jpg]] | `bool GetDeviceExtensionSupported(string extName)` | __ |
| [[/images/method.jpg]] | `VkFormatProperties GetFormatProperties(VkFormat format)` | __ |
| [[/images/method.jpg]] | `bool GetPresentIsSupported(uint qFamilyIndex, VkSurfaceKHR surf)` | __ |
| [[/images/method.jpg]] | `VkSurfaceCapabilitiesKHR GetSurfaceCapabilities(VkSurfaceKHR surf)` | __ |
| [[/images/method.jpg]] | `VkSurfaceFormatKHR[] GetSurfaceFormats(VkSurfaceKHR surf)` | __ |
| [[/images/method.jpg]] | `VkPresentModeKHR[] GetSurfacePresentModes(VkSurfaceKHR surf)` | __ |
| [[/images/method.jpg]] | `string[] SupportedExtensions(IntPtr layer)` | __ |
#### Events

| :white_large_square: | name | description |
| --- | --- | --- |
