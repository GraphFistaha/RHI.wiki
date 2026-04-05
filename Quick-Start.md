#Graphic Context
Context - is a super container for all graphic objects: buffers, images, shaders and so on. It owns all of it and manage them, but gives you some API to interact with them.
Context connects to your GPU directly. If your PC has multiple GPU, then you should create one context for each GPU. And the context should select which GPU to draw into. It selects automaticly, but you can set some traits to guide the context to the right GPU.

```
// fill it to select right GPU in context
RHI::GpuTraits gpuTraits{};
// if you want to present something on screen. If you need only offscreen rendering - set it to false.
gpuTraits.require_presentation = true;
// main function to create context.
// First argument is a GpuTraits you fill above
// Second argument is a pointer on function for logging. The signature is void(RHI::LogMessageStatus, const std::string &);
std::unique_ptr<RHI::IContext> ctx = RHI::CreateContext(gpuTraits, nullptr); 
```

If there is some mistake and context couldn'e be created, the result of `RHI::CreateContext` will be nullptr

Sometimes you have to know what is going on under the hood of RHI: what objects it creates and how use them. So you can pass LoggingFunction to context. In this function you can define how to process (print in console, in file or something) RHI messages. `RHI::LogMessageStatus` is a status of message which can be DEBUG, INFO, WARNING, ERROR. You can catch all of these message and decide what to do in every case.

After you've created a context, there is three ways what to do next.
* To draw something
* To upload/download something to GPU (transfer something)
* To compute something on GPU (not implemented yet)