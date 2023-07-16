# Method Calls (os_methods.h)

## RegisterOnGLFWErrorMethod(void*)
```C++
void RegisterOnGLFWErrorMethod(void* Method);
```
Registers a method callback that will be used if an GLFW error occurs.<br>
<br>
**Params**:
* [in] Method - The method pointer that you pass in to register the callback for GLFW errors.
The **callback signature** is:
```C++
callback_method(const char* ErrorName, const char* FunctionName, const char* ErrorDesc);
```
<br>

## RegisterOnProgramRunErrorMethod(void*)
```C++
void RegisterOnProgramRunErrorMethod(void* Method);
```
Registers a method callback that will be used if an Compute Program Runtime error occurs.<br>
<br>
**Params**:
* [in] Method - The method pointer that you pass in to register the callback for Compute Program Runtime errors.
The **callback signature** is:
```C++
callback_method(const char* ErrorDesc);
```
<br>

## RegisterOnShaderCompileErrorMethod(void*)
```C++
void RegisterOnShaderCompileErrorMethod(void* Method);
```
Registers a method callback that will be used if an Compute Program Compilation error occurs.<br>
<br>
**Params**:
* [in] Method - The method pointer that you pass in to register the callback for Compute Program Compilation errors.
The **callback signature** is:
```C++
callback_method(const char* ErrorDesc);
```
<br>

## GetCurrentTimestamp(void)
```C++
long long GetCurrentTimestamp(void);
```
Gets the currently passed tick count, or in simpler terms a timestamp value.<br>
<br><br>

## GetTimestampSeconds(long long)
```C++
long long GetTimestampSeconds(long long TimeStamp);
```
Gets the passed second count from a TimeStamp.<br>
<br>
**Params**:
* [in] TimeStamp - The input timestamp from which to calculate passed seconds.

**Returns**:
* Calculated seconds from given timestamp.
<br><br>

## GetTimestampMilliseconds(long long)
```C++
long long GetTimestampMilliseconds(long long TimeStamp);
```
Gets the passed milliseconds count from a TimeStamp.<br>
<br>
**Params**:
* [in] TimeStamp - The input timestamp from which to calculate passed milliseconds.

**Returns**:
* Calculated milliseconds from given timestamp.
<br><br>

## GetTimestampMicroseconds(long long)
```C++
long long GetTimestampMicroseconds(long long TimeStamp);
```
Gets the passed microseconds count from a TimeStamp.<br>
<br>
**Params**:
* [in] TimeStamp - The input timestamp from which to calculate passed microseconds.

**Returns**:
* Calculated microseconds from given timestamp.
<br><br>

## GetTimestampNanoseconds(long long)
```C++
long long GetTimestampNanoseconds(long long TimeStamp);
```
Gets the passed nanoseconds count from a TimeStamp.<br>
<br>
**Params**:
* [in] TimeStamp - The input timestamp from which to calculate passed nanoseconds.

**Returns**:
* Calculated nanoseconds from given timestamp.



<br><br><br>
# Method Calls (gpu_methods.h)
## Initialize(void)
```C++
void Initialize(void);
```
Initializes the Cocaine library, this method **MUST** be called **BEFORE** using any methods from the library.<br>
<br><br>

## RefreshGPUList(void)
```C++
void RefreshGPUList(void);
```
Refreshes the internal detected GPU list. Initialize() already does this once.<br>
**WARNING**: Make sure **ALL** GPU contexts are disposed before calling this, otherwise behavior undefined.<br>
<br><br>

## ReleaseResources(void)
```C++
void ReleaseResources(void);
```
Releases all resources used by the library. Note: This will also close all contexts as well.<br>
<br><br>

## CreateGPUContext(GPUDevice*)
```C++
void CreateGPUContext(GPUDevice* Device);
```
Creates an GPU context for the specified GPU device. **WARNING**: Must only be called from the **MAIN THREAD**.<br>
**NOTE**: It doesn't matter from which thread you called **Initialize()** from, this **STILL** requires you to call it from the applications main thread.<br>
This is a limitation I cannot remove because of GLFW.<br>
**GPUDevice** struct declaration can be found in the **gpu_methods.h** header file.<br>
<br>
**Params**:
* [in] Device - GPU device from which to create the GPU context.
<br><br>

## DisposeGPUContext(GPUDevice*)
```C++
void DisposeGPUContext(GPUDevice* Device);
```
Disposes an previously created GPU context. **WARNING**: Must only be called from the **MAIN THREAD**.<br>
**NOTE**: It doesn't matter from which thread you called **Initialize()** from, this **STILL** requires you to call it from the applications main thread.<br>
This is a limitation I cannot remove because of GLFW.<br>
**GPUDevice** struct declaration can be found in the **gpu_methods.h** header file.<br>
<br>
**Params**:
* [in] Device - GPU device whose context needs disposing.
<br><br>

## GetRawGPUDevices(GPUDevice**)
```C++
int GetRawGPUDevices(GPUDevice** Devices);
```
Gets the internal **RAW** pointer of the currently detected GPU devices.<br>
**WARNING**: This is only intended for reading, any modifications on your end are your own problems.<br>
**GPUDevice** struct declaration can be found in the **gpu_methods.h** header file.<br>
<br>
**Params**:
* [out] Devices- An NULL GPU device pointer of where to store detected GPU devices.

**Returns**:
* The detected GPU device count.

<br><br><br>
# Method Calls (api_methods.h)
## AllocateGPUBuffer(GPUBufferTypes, int, void*, long long);
```C++
GPUBuffer AllocateGPUBuffer(GPUBufferTypes BufferType, int BufferID, void* ByteBuffer, long long ByteCount);
```
Allocate a byte buffer on the GPU VRAM memory on the currently active GPU context on the calling thread.<br>
**WARNING**: Allocate **only** the amount of memory that your GPU device **has**. Allocating more that there is can result in undefined* behavior.<br>
<sub>*Trying this myself showed that it started consuming SHARED(RAM) memory as well. Don't know what will happen on other platforms.</sub><br><br>
**NOTE**: **GPUBufferTypes** enum and **GPUBuffer** struct declarations can be found in the **api_methods.h** header file.<br>
<br>
**Params**:
* [in] BufferType - An enum representing what you're planning to do with said buffer.
* [in] BufferID - An ID you pass to enumerate/represent your buffer later in the GLSL compute shader.
* [in] ByteBuffer - A byte buffer you can pass in that will be copied in to the GPU buffer along side it's creation.<br>
**NOTE**: You can pass NULL to skip the copying part an just create an zero/clear byte buffer. **ByteCount** has to be > 0.
* [in] ByteCount - The amount of bytes to copy to the GPU buffer from the **ByteBuffer** buffer.

**Returns**:
* The allocated GPU buffer struct, containing a pointer to the GPU buffer and the BufferID you passed in.
<br><br>

## DeallocateGPUBuffer(GPUBuffer* GPUBuffer);
```C++
void DeallocateGPUBuffer(GPUBuffer* GPUBuffer);
```
Deallocate a byte buffer on the GPU VRAM memory on the currently active GPU context on the calling thread.<br>
**NOTE**: **GPUBufferTypes** enum and **GPUBuffer** struct declarations can be found in the **api_methods.h** header file.<br>
<br>
**Params**:
* [in] GPUBuffer - The GPU buffer to deallocate.
<br><br>

## DeallocateGPUBuffer(GPUBuffer* GPUBuffer);
```C++
void DeallocateGPUBuffer(GPUBuffer* GPUBuffer);
```
Deallocate a byte buffer on the GPU VRAM memory on the currently active GPU context on the calling thread.<br>
**NOTE**: **GPUBuffer** struct declaration can be found in the **api_methods.h** header file.<br>
<br>
**Params**:
* [in] GPUBuffer - The GPU buffer to deallocate.
<br><br>

## ReadFromGPUBuffer(GPUBuffer*, void*, long long, long long);
```C++
void ReadFromGPUBuffer(GPUBuffer* GPUBuffer, void* Buffer, long long GPUBufferOffset, long long Count);
```
Read from the GPU buffer(VRAM) into a specified byte buffer(RAM) on the currently active GPU context on the calling thread.<br>
**NOTE**: **GPUBuffer** struct declaration can be found in the **api_methods.h** header file.<br>
<br>
**Params**:
* [in] GPUBuffer - An GPU buffer to read from.
* [in] Buffer - An byte buffer to read the data into.
* [in] GPUBufferOffset - The byte based offset to read from on the GPU buffer(VRAM).
* [in] Count - The amount of bytes to read from the GPU buffer(VRAM).

