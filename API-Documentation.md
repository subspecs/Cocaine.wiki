# Method Calls (os_methods.h)

## RegisterOnGLFWErrorMethod(void* Method)
```C++
void RegisterOnGLFWErrorMethod(void* Method);
```
Registers a method callback that will be used if an GLFW error occurs.<br>
**Params**:
* [in] Method - The method pointer that you pass in to register the callback for GLFW errors.
The **callback signature** is:
```C++
callback_method(const char* ErrorName, const char* FunctionName, const char* ErrorDesc);
```
<br>

## RegisterOnProgramRunErrorMethod(void* Method)
```C++
void RegisterOnProgramRunErrorMethod(void* Method);
```
Registers a method callback that will be used if an Compute Program Runtime error occurs.<br>
**Params**:
* [in] Method - The method pointer that you pass in to register the callback for Compute Program Runtime errors.
The **callback signature** is:
```C++
callback_method(const char* ErrorDesc);
```
<br>

## RegisterOnShaderCompileErrorMethod(void* Method)
```C++
void RegisterOnShaderCompileErrorMethod(void* Method);
```
Registers a method callback that will be used if an Compute Program Compilation error occurs.<br>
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

## GetTimestampSeconds(long long TimeStamp)
```C++
long long GetTimestampSeconds(void);
```
Gets the passed second count from a TimeStamp.<br>
**Params**:
* [in] TimeStamp - The input timestamp from which to calculate passed seconds.

**Returns**:
* Calculated seconds from given timestamp.
<br><br>

## GetTimestampMilliseconds(long long TimeStamp)
```C++
long long GetTimestampMilliseconds(void);
```
Gets the passed milliseconds count from a TimeStamp.<br>
**Params**:
* [in] TimeStamp - The input timestamp from which to calculate passed milliseconds.

**Returns**:
* Calculated milliseconds from given timestamp.
<br><br>

## GetTimestampMicroseconds(long long TimeStamp)
```C++
long long GetTimestampMicroseconds(void);
```
Gets the passed microseconds count from a TimeStamp.<br>
**Params**:
* [in] TimeStamp - The input timestamp from which to calculate passed microseconds.

**Returns**:
* Calculated microseconds from given timestamp.
<br><br>

## GetTimestampNanoseconds(long long TimeStamp)
```C++
long long GetTimestampNanoseconds(void);
```
Gets the passed nanoseconds count from a TimeStamp.<br>
**Params**:
* [in] TimeStamp - The input timestamp from which to calculate passed nanoseconds.

**Returns**:
* Calculated nanoseconds from given timestamp.



<br><br><br>
# Method Calls (gpu_methods.h)





