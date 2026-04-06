This guide will show you basic objects of RHI and how to use them to draw something on screen. We start from basic example in computer graphics - Hello Triangle.

# Graphic Context
Context - is a super container for all internal objects: buffers, images, shaders and so on. It owns all of it and manage them, but gives you some API to interact with them. This entity is inspired by OpenGL context concept, but has some important features:
* no dependency to have a screen or bound to screen
* no default-framebuffer
* can select GPU to work on

Context connects to your GPU directly. If your PC has multiple GPU, then you should create one context for each GPU. And the context should select which GPU to draw into. It selects automaticly, but you can set some traits to guide the context to the right GPU.

```cpp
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

# Framebuffer
Framebuffer is a set of attached images (buffers) you can draw into. Like OpenGL does.
So, if you want to draw something, you should create framebuffer first.

```cpp
// creates empty framebuffer, with no attachments
RHI::IFramebuffer * framebuffer = ctx->CreateFramebuffer(); 
// SurfaceConfig is a description of OS window (HWND for windows, X11window for Linux)
RHI::SurfaceConfig surface{hwnd, GetModuleHandle(nullptr)}; // for windows
// create surface attachment (screen rendering) for the framebuffer
RHI::IAttachment * surfaceAttachment = ctx->CreateSurfacedAttachment(surface, RHI::RenderBuffering::Triple);
// attach surfaceAttachment to create framebuffer with index 0
framebuffer->AddAttachment(0, surfaceAttachment);
```

# Render Passes (Subpasses)
In this RHI RenderPass is a bit different thing, not like in vulkan. RenderPass is a one launch of shader with data on GPU for the current framebuffer. So you should think about it like: I have a framebuffer and I want to draw something with shader. So I make a render pass, it's attached to framebuffer. After that I set it up: configure shader, vertex data, uniforms, samplers, etc - all data your shader is use.
