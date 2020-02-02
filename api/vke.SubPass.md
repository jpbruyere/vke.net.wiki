



**namespace**:  `vke`


#### Inheritance Hierarchy

- `SubPass`
#### Syntax

```csharp
public class SubPass
```
#### Constructors

| :white_large_square: | prototype | description
| --- | --- | --- |
| [[/images/method.jpg]] | ` SubPass ()` | __
| [[/images/method.jpg]] | ` SubPass (params VkImageLayout[] layouts)` | __
#### Properties

| :white_large_square: | name | description |
| --- | --- | --- |
| [[/images/property.jpg]] | `DepthReference` | __ |
| [[/images/property.jpg]] | `Index` | __ |
| [[/images/property.jpg]] | `SubpassDescription` | _after having fetched the vkSubpassDescription structure, the lists of attachment are pinned, so it is mandatory to call the UnpinLists methods after._ |
#### Methods

| :white_large_square: | prototype | description |
| --- | --- | --- |
| [[/images/method.jpg]] | `void AddColorReference(uint attachment, VkImageLayout layout=VkImageLayout.DepthStencilAttachmentOptimal)` | __ |
| [[/images/method.jpg]] | `void AddColorReference(params VkAttachmentReference[] refs)` | __ |
| [[/images/method.jpg]] | `void AddInputReference(params VkAttachmentReference[] refs)` | __ |
| [[/images/method.jpg]] | `void AddPreservedReference(params uint[] refs)` | __ |
| [[/images/method.jpg]] | `void AddResolveReference(params VkAttachmentReference[] refs)` | __ |
| [[/images/method.jpg]] | `void AddResolveReference(uint attachment, VkImageLayout layout=VkImageLayout.ColorAttachmentOptimal)` | __ |
| [[/images/method.jpg]] | `implicit operator uint(SubPass sp)` | __ |
| [[/images/method.jpg]] | `void SetDepthReference(uint attachment, VkImageLayout layout=VkImageLayout.DepthStencilAttachmentOptimal)` | __ |
| [[/images/method.jpg]] | `void UnpinLists()` | __ |
#### Events

| :white_large_square: | name | description |
| --- | --- | --- |
