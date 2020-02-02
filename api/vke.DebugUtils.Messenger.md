Dispoable vke class that encapsulate a VkDebugUtilsMessengerEXT object 




**namespace**:  `vke.DebugUtils`


#### Inheritance Hierarchy

- `Messenger`
#### Syntax

```csharp
public class Messenger
```
#### Constructors

| :white_large_square: | prototype | description
| --- | --- | --- |
| [[/images/method.jpg]] | ` Messenger (Instance instance, PFN_vkDebugUtilsMessengerCallbackEXT onMessageDelegate, VkDebugUtilsMessageTypeFlagsEXT typeMask=VkDebugUtilsMessageTypeFlagsEXT.ValidationEXT, VkDebugUtilsMessageSeverityFlagsEXT severityMask=VkDebugUtilsMessageSeverityFlagsEXT.ErrorEXT|VkDebugUtilsMessageSeverityFlagsEXT.WarningEXT)` | _Create a new debug utils messenger providing a PFN_vkDebugUtilsMessengerCallbackEXT delegate._
| [[/images/method.jpg]] | ` Messenger (Instance instance, VkDebugUtilsMessageTypeFlagsEXT typeMask=VkDebugUtilsMessageTypeFlagsEXT.ValidationEXT, VkDebugUtilsMessageSeverityFlagsEXT severityMask=VkDebugUtilsMessageSeverityFlagsEXT.ErrorEXT|VkDebugUtilsMessageSeverityFlagsEXT.WarningEXT)` | _Create a new debug utils messenger with default message callback outputing to Console._
#### Properties

| :white_large_square: | name | description |
| --- | --- | --- |
#### Methods

| :white_large_square: | prototype | description |
| --- | --- | --- |
| [[/images/method.jpg]] | `void Dispose()` | __ |
#### Events

| :white_large_square: | name | description |
| --- | --- | --- |
