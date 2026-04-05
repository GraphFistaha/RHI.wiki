#Graphic Context
Context - is a super container for all graphic objects: buffers, images, shaders and so on. It owns all of it and manage them, but gives you some API to interact with them.
Context connects to your GPU directly. If your PC has multiple GPU, then you should create one context for each GPU. And the context should select which GPU to draw into. It selects automaticly, but you can set some traits to guide the context to the right GPU.

```
  RHI::GpuTraits gpuTraits{}; // fill it to select right GPU in context
  gpuTraits.require_presentation = true; // if you want to present something on screen. If you need only offscreen rendering - set it to false.
  std::unique_ptr<RHI::IContext> ctx = RHI::CreateContext(gpuTraits, ConsoleLog); // main function to create context
```

