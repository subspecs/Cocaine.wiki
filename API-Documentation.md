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
# Declerations (gpu_methods.h)
## struct GPUDevice
```C++
typedef struct GPUDevice { void* GPUContext; void* GPUMonitor; char* DisplayName; char*MonitorName; int GPUDeviceLimits[3]; } GPUDevice;
```
<br><br>
**Fields**:
* GPUContext - An pointer to the created GPU context if any.
* GPUMonitor - An pointer to the monitor of the created GPU context if any.
* DisplayName - A human readable display name of the GPU device.
* GPUDeviceLimits - GPU device processing limitations.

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

## BindGPUContextOnThread(GPUDevice*)
```C++
void BindGPUContextOnThread(GPUDevice* Device);
```
Binds the GPU context on the current calling thread.<br>
**GPUDevice** struct declaration can be found in the **gpu_methods.h** header file.<br>
<br>
**Params**:
* [in] Device - GPU device which to bind on the thread.
<br><br>

## UnbindGPUContextOnThread(void)
```C++
void UnbindGPUContextOnThread(void);
```
Unbinds the GPU context on the current calling thread.<br>
<br><br>

## CreateGPUContext(GPUDevice*)
```C++
bool CreateGPUContext(GPUDevice* Device);
```
Creates an GPU context for the specified GPU device. **WARNING**: Must only be called from the **MAIN THREAD**.<br>
**NOTE**: It doesn't matter from which thread you called **Initialize()** from, this **STILL** requires you to call it from the applications main thread.<br>
This is a limitation I cannot remove because of GLFW.<br>
**GPUDevice** struct declaration can be found in the **gpu_methods.h** header file.<br>
<br>
**Params**:
* [in] Device - GPU device from which to create the GPU context.

**Returns**:
* A 1(true) if it was successful or a 0(false) if it wasn't.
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
# Declerations (api_methods.h)
## struct GPUBuffer 
```C++
typedef struct GPUBuffer { unsigned int Buffer; int BufferID; } GPUBuffer;
```
<br><br>
**Fields**:
* Buffer - An pointer/ID to the created GPU buffer.
* BufferID - The buffer ID used when the buffer was created.
<br><br>

## enum GPUBufferTypes 
```C++
typedef enum GPUBufferTypes { NoReadWrite, Read, FastRead, ReadWrite } GPUBufferTypes;
```
<br><br>
**Values**:
* NoReadWrite - Bufer is intended to be neither read nor written to outside of the shader program.
* Read - Buffer is read-only and when read reads directly from GPU memory.
* FastRead - Buffer is read-only and the buffers contents are stored within a copy buffer in RAM, making reading fast but consumes 'ByteCount' bytes of extra RAM to create.
* ReadWrite - Buffer is in read-write mode, you can read-write at leisure, but note it will read-write to GPU memory directly so it might be slower.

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
<br><br>

## WriteToGPUBuffer(GPUBuffer*, void*, long long, long long);
```C++
void WriteToGPUBuffer(GPUBuffer* GPUBuffer, void* Buffer, long long GPUBufferOffset, long long Count);
```
Write to the GPU buffer(VRAM) from a specified byte buffer(RAM) on the currently active GPU context on the calling thread.<br>
**NOTE**: **GPUBuffer** struct declaration can be found in the **api_methods.h** header file.<br>
<br>
**Params**:
* [in] GPUBuffer - An GPU buffer to write to.
* [in] Buffer - An byte buffer to read the data from.
* [in] GPUBufferOffset - The byte based offset to write to on the GPU buffer(VRAM).
* [in] Count - The amount of bytes to write to the GPU buffer(VRAM).
<br><br>

## CompileProgram(const char* const*, unsigned int*);
```C++
bool CompileProgram(const char* const* ShaderCode, unsigned int* OutProgram);
```
Compile a string/char based GLSL compute shader program on the currently active GPU context on the calling thread.<br>
**NOTE**: Use **RegisterOnShaderCompileErrorMethod** method for error checking. For how to actually use buffers previously allocated check the [example](https://github.com/subspecs/Cocaine/blob/master/examples/basicexample.c) use.<br><br>
**WARNING**: This method might fail on some GPU's, this is because:<br>
a) The GPU is so bad/old/random af that it doesn't support compiling. (Check your error callbacks for a specific error message.)<br>
b) For some retarded af reason some GPU's (Intel for instance) have slightly different GLSL shader syntax. Follow the shader error callbacks to see what it complains about and fix it.<br><br>

**WE DO NOT PROVIDE GLSL SHADER COURSES SINCE WE DIDN'T DESIGN NOR MADE IT, LOOK FOR OTHER SOURCES ON THAT.**<br>
**ANY ISSUES WE SEE RELATING TO GLSL SHADERS WE WILL AUTOMATICALLY CLOSE AND IGNORE.**<br>
**YOU HAVE BEEN WARNED!**<br>
<br>
**Params**:
* [in] ShaderCode - Compute Shader program text to pass in.
* [out] OutProgram - A pointer where to store our compiled compute shader program.

**Returns**:
* A 1(true) if compilation was successful or a 0(false) if it wasn't. Again, use **RegisterOnShaderCompileErrorMethod** method for error checking.
<br><br>

## LoadComputeProgram(unsigned char*, int, GLuint*);
```C++
bool LoadComputeProgram(unsigned char* Buffer, int Count, unsigned int* Program);
```
Loads a pre-compiled program binary from memory. Only works if called on a thread that has an active GPU context!<br>
<br>
**Params**:
* [in] Buffer - A memory buffer where the binary program is stored.
* [in] Count - Byte count of the binary program.
* [out] Program - A pointer where we should store our loaded program.

**Returns**:
* A 1(true) if successful or a 0(false) if it wasn't.
<br><br>

## SaveComputeProgram(unsigned int, unsigned char*);
```C++
int SaveComputeProgram(unsigned int Program, unsigned char* Buffer);
```
Saves a compiled program binary to memory. Only works if called on a thread that has an active GPU context!<br>
<br>
**Params**:
* [in] Program - An program object where the program is stored.
* [out] Buffer - A memory buffer of where to store our program.

**Returns**:
* The byte count written to **Buffer**.
<br><br>

## SetActiveGPUContext(GPUDevice*);
```C++
void SetActiveGPUContext(GPUDevice* Device);
```
Sets the currently active GPU context on the calling thread.<br>
<br>
**Params**:
* [in] Device - An GPU device which to make active on the current thread.
<br><br>

## RunComputeProgram(unsigned int, int*, long long, bool);
```C++
bool RunComputeProgram(unsigned int Program, int* GPUDeviceLimits, long long ProcessCount, bool PreciseCycleCount);
```
Runs a specific Compute Shader Program on the currently active GPU context on the calling thread.<br>
<br>
**Params**:
* [in] Program - An program object where the program is stored.
* [in] GPUDeviceLimits - GPU device limits which you get from your GPUDevice object. These are used to optimize program execution on the GPU.
* [in] ProcessCount - How many times to run specified program. Think of it as 'for' cycle iterations.
* [in] PreciseCycleCount - Because of complicated math, sometimes the **ProcessCount** can be exceeded in favor of speed. From my testing, this doesn't affect program inputs/outputs or stability at all. But just in-case, I added an bool(1(true) or 0(false)) so you can specify this.

**Returns**:
* A 1(true) if the program run was successful or a 0(false) if it wasn't.
