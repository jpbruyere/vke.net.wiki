



**namespace**:  `vke`


#### Inheritance Hierarchy

- `ExtensionMethods`
#### Syntax

```csharp
public class ExtensionMethods
```
#### Constructors

| :white_large_square: | prototype | description
| --- | --- | --- |
#### Properties

| :white_large_square: | name | description |
| --- | --- | --- |
#### Methods

| :white_large_square: | prototype | description |
| --- | --- | --- |
| [[/images/method.jpg]] | `bool AreEquals(this byte[] b, byte[] other)` | _Extensions method to check byte array equality._ |
| [[/images/method.jpg]] | `IntPtr Pin(this object obj)` | _Pin the specified object and return a pointer. MUST be Unpined as soon as possible._ |
| [[/images/method.jpg]] | `IntPtr Pin(this string obj)` | __ |
| [[/images/method.jpg]] | `IntPtr Pin(this object obj, PinnedObjects ctx)` | __ |
| [[/images/method.jpg]] | `IntPtr Pin(this string obj, PinnedObjects ctx)` | __ |
| [[/images/method.jpg]] | `IntPtr Pin< T >(this List< T > obj)` | __ |
| [[/images/method.jpg]] | `IntPtr Pin< T >(this T[] obj)` | __ |
| [[/images/method.jpg]] | `IntPtr Pin< T >(this List< T > obj, PinnedObjects ctx)` | __ |
| [[/images/method.jpg]] | `IntPtr Pin< T >(this T[] obj, PinnedObjects ctx)` | __ |
| [[/images/method.jpg]] | `void SetDebugMarkerName(this VkCommandBuffer obj, Device dev, string name)` | __ |
| [[/images/method.jpg]] | `void SetDebugMarkerName(this VkImageView obj, Device dev, string name)` | __ |
| [[/images/method.jpg]] | `void SetDebugMarkerName(this VkSampler obj, Device dev, string name)` | __ |
| [[/images/method.jpg]] | `void SetDebugMarkerName(this VkPipeline obj, Device dev, string name)` | __ |
| [[/images/method.jpg]] | `void SetDebugMarkerName(this VkDescriptorSet obj, Device dev, string name)` | __ |
| [[/images/method.jpg]] | `void SetDebugMarkerName(this VkSemaphore obj, Device dev, string name)` | __ |
| [[/images/method.jpg]] | `void SetDebugMarkerName(this VkFence obj, Device dev, string name)` | __ |
| [[/images/method.jpg]] | `void Unpin(this object obj)` | _Unpin the specified object and free the GCHandle associated._ |
#### Events

| :white_large_square: | name | description |
| --- | --- | --- |
