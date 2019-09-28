**PyGLM** brings a couple of types with it.

These types represent either **vectors**, **matrices** or **quaternions**.

1. A **vector** usually is an array of **1 to 4 numbers** that serve as **positions** or **directions** in a 1 to 4 dimensional coordinate system (respectively).
They support a lot of operations necessary in **linear algebra**.  
Vector types are expressed as **glm.vecN** (*N* being the length).  
For example a **2D** vector would be expressed as `glm.vec2`.

2. A **matrix** is a **2 dimensional array** of numbers ranging from **2x2** (4 numbers) to **4x4** (16 numbers).  
They aid in a lot of complex vector manipulations.  
Matrix types are expressed as **glm.matNxM** (_N_ being the columns and _M_ being the rows).  
So a **4x4** matrix would be `glm.mat4x4`, or `glm.mat4` for short (because _N_ and _M_ are equal).

3. A **quaternion** is an **array of 4 numbers** that can be used for complex vector manipulations.  
Quaternions are simply expressed as **glm.quat**.

All of these types use **32-bit floating point numbers** to store their values.  
PyGLM does however provide **other data types**.  
For **vectors**, **matrices** and **quaternions**:
* **double** - 64-bit floating point number (prefix: `d` or `f64`)
* **float** - 32-bit floating point number (prefix: `f` or `f32`)
* **int** - 32-bit signed integer (prefix: `i` or `i32`)
* **uint** - 32-bit unsigned integer (prefix: `u` or `u32`)  

And additionally for **vectors**:
* **int64** - 64-bit signed integer (prefix: `i64`)
* **int16** - 16-bit signed integer (prefix: `i16`)
* **int8** - 8-bit signed integer (prefix: `i8`)
* **uint64** - 64-bit unsigned integer (prefix: `u64`)
* **uint16** - 16-bit unsigned integer (prefix: `u16`)
* **uint8** - 8-bit unsigned integer (prefix: `u8`)
* **bool** - boolean values (prefix: `b`)

If for example you want to use a **2D int64** vector, the type you want to use would be `glm.i64vec2`.