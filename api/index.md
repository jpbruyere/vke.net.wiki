## `vke` namespace

| class | description |
| --- | --- |
| [`Fence`](vke.Fence) | _Managed activable fence._ |
| [`DescriptorSetWrites`](vke.DescriptorSetWrites) | _Descriptor set writes is defined once, then update affect descriptors to write array_ |
| [`PipelineCache`](vke.PipelineCache) | _`Activable` holding the pipeline cache handle. Activation is triggered by usage, so disposing pipelines that use this cache is enough to have the cache disposed correctly._ |
| [`VkWindow`](vke.VkWindow) | _Base class to build vulkan application. Provide default swapchain with its command pool and buffers per image and the main present queue_ |
| [`Resource`](vke.Resource) | _Abstract base class for Images and Buffers resources._ |
| [`Device`](vke.Device) | _Logical device encapsulating vulkan logical device handle. Implements only IDisposable an do not derive from `Activable`, so it may be activated only once and no reference counting on it is handled, and no reactivation is posible after being disposed._ |
| [`ComputePipeline`](vke.ComputePipeline) | __ |
| [`Buffer`](vke.Buffer) | _Base class for managed vulkan buffer objects_ |
| [`TimestampQueryPool`](vke.TimestampQueryPool) | __ |
| [`CommandPool`](vke.CommandPool) | _Command pools are opaque objects that command buffer memory is allocated from, and which allow the implementation to amortize the cost of resource creation across multiple command buffers._ |
| [`PhysicalDevice`](vke.PhysicalDevice) | _Vke class that encapsulate a physical device._ |
| [`StbImage`](vke.StbImage) | __ |
| [`PresentQueue`](vke.PresentQueue) | __ |
| [`FrameBuffers`](vke.FrameBuffers) | __ |
| [`GraphicPipelineConfig`](vke.GraphicPipelineConfig) | _Graphic pipeline config is a helper class used to construct configurations to create pipelines. This class has some facilities for chaining multiple pipelines creations that have small differencies in their configurations._ |
| [`GPUBuffer`](vke.GPUBuffer) | _`Device` local `Buffer` for an array of elements of type T._ |
| [`DescriptorSetWrites2`](vke.DescriptorSetWrites2) | _Descriptor set writes include descriptor in write addition with IDisposable model_ |
| [`MarshaledObject`](vke.MarshaledObject) | __ |
| [`Activable`](vke.Activable) | _Base class for most of the vulkan device's objects following the IDispose pattern. Each time an activable is used, it's reference count is incremented, and each time it is disposed, the count is decremented. When the count reach zero, the handle is destroyed and the finalizizer is unregistered. Once disposed, the objecte may still be reactivated._ |
| [`FrameBuffer`](vke.FrameBuffer) | _Managed activable for one Frame buffer_ |
| [`DescriptorPool`](vke.DescriptorPool) | __ |
| [`DescriptorSetLayout`](vke.DescriptorSetLayout) | _Descriptor set layout, automatically activated when used in pipeline creation, so don't allocate descriptor sets using this layout unless it has been activated._ |
| [`PinnedObjects`](vke.PinnedObjects) | _Keep pinned object gc handles and free them on dispose._ |
| [`DebugReport`](vke.DebugReport) | __ |
| [`Fences`](vke.Fences) | __ |
| [`ShaderInfo`](vke.ShaderInfo) | _This class is a helper class for VkPipelineShaderStageCreateInfo creation._ |
| [`DebugDrawPipeline`](vke.DebugDrawPipeline) | __ |
| [`HostBuffer`](vke.HostBuffer) | _Host visible mappable buffer to handle array of blittable type T_ |
| [`Pipeline`](vke.Pipeline) | __ |
| [`SwapChain`](vke.SwapChain) | __ |
| [`PipelineStatisticsQueryPool`](vke.PipelineStatisticsQueryPool) | __ |
| [`Queue`](vke.Queue) | __ |
| [`RenderPass`](vke.RenderPass) | __ |
| [`Model`](vke.Model) | _`Model` base class, does not implement `Vulkan` objects (vbo, ibo, descSets,...)_ |
| [`Image`](vke.Image) | _Combined Image/Descriptor class. Optional Sampler and View are disposed with the vkImage. If multiple view/sampler have to be created for the same vkImage, you may call the constructor accepting a vkImage as parameter to import an existing one. vkImage handle of such imported image will not be disposed with the sampler and the view._ |
| [`ObjMesh`](vke.ObjMesh) | __ |
| [`ExtensionMethods`](vke.ExtensionMethods) | __ |
| [`SpecializationConstant`](vke.SpecializationConstant) | _Hold shader specialization constant value and type_ |
| [`SpecializationInfo`](vke.SpecializationInfo) | _Specialization constant infos, MUST be disposed after pipeline creation_ |
| [`PipelineLayout`](vke.PipelineLayout) | __ |
| [`QueryPool`](vke.QueryPool) | __ |
| [`PhysicalDeviceCollection`](vke.PhysicalDeviceCollection) | _Collection of physical devices returned by the vulkan instance._ |
| [`GraphicPipeline`](vke.GraphicPipeline) | __ |
| [`Camera`](vke.Camera) | __ |
| [`SubPass`](vke.SubPass) | __ |
| [`Instance`](vke.Instance) | _`Vulkan``Instance` disposable class_ |
| [`CommandBuffer`](vke.CommandBuffer) | _Command buffers are objects used to record commands which can be subsequently submitted to a device queue for execution. There are two levels of command buffers_ |
| [`DescriptorSet`](vke.DescriptorSet) | __ |
## `KTX` namespace

| class | description |
| --- | --- |
| [`KTX`](KTX.KTX) | __ |
| [`KtxException`](KTX.KtxException) | __ |
| [`GLHelper`](KTX.GLHelper) | __ |
## `vke.DebugUtils` namespace

| class | description |
| --- | --- |
| [`Messenger`](vke.DebugUtils.Messenger) | _Dispoable vke class that encapsulate a VkDebugUtilsMessengerEXT object_ |
## `vke.ObjMesh` namespace

| class | description |
| --- | --- |
| [`OBJMeshLoader`](vke.ObjMesh.OBJMeshLoader) | __ |
## `Vulkan` namespace

| class | description |
| --- | --- |
| [`Utils`](Vulkan.Utils) | __ |
| [`AttachmentAttribute`](Vulkan.AttachmentAttribute) | __ |
| [`VertexAttributeAttribute`](Vulkan.VertexAttributeAttribute) | __ |
| [`FixedUtf8String`](Vulkan.FixedUtf8String) | __ |
## `vke.Instance` namespace

| class | description |
| --- | --- |
| [`Strings`](vke.Instance.Strings) | __ |
## `vke.Model` namespace

| class | description |
| --- | --- |
| [`Scene`](vke.Model.Scene) | __ |
| [`Node`](vke.Model.Node) | __ |
| [`Mesh`](vke.Model.Mesh) | __ |
| [`InstancedCmd`](vke.Model.InstancedCmd) | __ |
| [`Primitive`](vke.Model.Primitive) | __ |
