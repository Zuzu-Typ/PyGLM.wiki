# [2.5.2](https://github.com/Zuzu-Typ/PyGLM/releases/tag/2.5.2)
+ Fixed tuple type checking ([#153](https://github.com/Zuzu-Typ/PyGLM/issues/153))
+ Added official support for Python 3.10

# [2.5.1](https://github.com/Zuzu-Typ/PyGLM/releases/tag/2.5.1)
+ Fixed mvec instantiation ([#152](https://github.com/Zuzu-Typ/PyGLM/issues/152))

# [2.5.0](https://github.com/Zuzu-Typ/PyGLM/releases/tag/2.5.0)
+ Enhancements related to [#139](https://github.com/Zuzu-Typ/PyGLM/issues/139)
  + `rotate`, `translate` and `scale` no longer require an input matrix
  + Added support for matrix initialization from quaternions (`mat3`, `mat4`)
  + Added support for iterable arguments for `min` and `max`
  + Added support for homogenous multiplication ([#140](https://github.com/Zuzu-Typ/PyGLM/issues/140))
+ Improved performance comparison ([#144](https://github.com/Zuzu-Typ/PyGLM/issues/144))
+ Allowing for C contiguity in matrix initialization from buffers ([#138](https://github.com/Zuzu-Typ/PyGLM/issues/138))
+ Fixed a bug where NxM buffers would be interpreted as MxN matrices
+ Fixed a few other bugs ([2dd31f3](https://github.com/Zuzu-Typ/PyGLM/commit/2dd31f3b39d3478e2e91c96cae164e423b32a095))


# [2.4.0](https://github.com/Zuzu-Typ/PyGLM/releases/tag/2.4.0)
* Added bitwise operators to int vec types ([#135](https://github.com/Zuzu-Typ/PyGLM/issues/135))
  + Added invert operator
  + Added bitwise-and operator
  + Added bitwise-or operator
  + Added bitwise-xor operator
  + Added lshift operator
  + Added rshift operator
* Improved array sorting algorithm

# [2.3.1](https://github.com/Zuzu-Typ/PyGLM/releases/tag/2.3.1)
+ Fixed CodeQL alerts
+ Fixed Python 3.10 incompatibility 

# [2.3.0](https://github.com/Zuzu-Typ/PyGLM/releases/tag/2.3.0rev1)
+ Added `to_bytes()` and `from_bytes()` methods to all types (#130)
+ Added `reinterpret_cast()` method to arrays

# [2.2.1](https://github.com/Zuzu-Typ/PyGLM/releases/tag/2.2.1-rev1)
+ Fixed a bug in `pickMatrix()`, where the `center` argument was validated instead of the `delta` argument ([#127](https://github.com/Zuzu-Typ/PyGLM/pull/127))  
(Fix authored by [@benraziel](https://github.com/benraziel) )

# [2.2.0](https://github.com/Zuzu-Typ/PyGLM/releases/tag/2.2.0)
+ Added `split_components()` and `reduce()` methods to the array type ([#123](https://github.com/Zuzu-Typ/PyGLM/issues/123))

# [2.1.1](https://github.com/Zuzu-Typ/PyGLM/releases/tag/2.1.1)
+ Fixed compilation on clang ([#124](https://github.com/Zuzu-Typ/PyGLM/pull/124))
+ Silenced a compiler warning ([#124](https://github.com/Zuzu-Typ/PyGLM/pull/124))

Changes authored by [@obiwac](https://github.com/obiwac) 

# [2.1.0](https://github.com/Zuzu-Typ/PyGLM/releases/tag/2.1.0)
+ Improved array_getbuffer compatibility with different flags.
+ Fixed array initialization from non fortran-contiguous matrix buffers.
+ Added option for custom diagonal matrix elements ([#120](https://github.com/Zuzu-Typ/PyGLM/issues/120))

# [2.0.1](https://github.com/Zuzu-Typ/PyGLM/releases/tag/2.0.1)
+ Removed checks for strides in mat_getbuffer and checks for non-fortran-contiguity in the remaining getbuffer methods. ([#61](https://github.com/Zuzu-Typ/PyGLM/issues/61))
# [2.0.0](https://github.com/Zuzu-Typ/PyGLM/releases/tag/2.0.0)
(See changes below)

# [2.0.0rc2](https://github.com/Zuzu-Typ/PyGLM/releases/tag/2.0.0rc2)
* Fixed buffer type-checking.

# [2.0.0rc1](https://github.com/Zuzu-Typ/PyGLM/releases/tag/2.0.0rc1)
* Improved names and map

  + Improved name getter routine for repr() functions
  + Added `ctype` keyword argument to map() function

* Added rotate_vector extension ( [#114](https://github.com/Zuzu-Typ/PyGLM/issues/114) )

  + Added `rotateX`, `rotateY`, `rotateZ` and `orientation` function.
  + Extended `rotate` and `slerp` functions.

* Small fixes

# [2.0.0b1](https://github.com/Zuzu-Typ/PyGLM/releases/tag/2.0.0b1)
+ Added missing boolean operators for bvecs ( [#111](https://github.com/Zuzu-Typ/PyGLM/issues/111) )
+ Added missing vector_relational documentation

# [2.0.0a3](https://github.com/Zuzu-Typ/PyGLM/releases/tag/2.0.0a3)
+ Added many features to arrays
+ Fixed the way matrices are printed
+ Fixed the buffer protocol for matrices and arrays
+ Improved documentation
+ And much more

# [2.0.0a2](https://github.com/Zuzu-Typ/PyGLM/releases/tag/2.0.0a2)
+ Updated documentation ([#26](https://github.com/Zuzu-Typ/PyGLM/issues/26))
+ Fixed mvec functions ([#96](https://github.com/Zuzu-Typ/PyGLM/issues/96))
+ Added `setSeed()` function ([#97](https://github.com/Zuzu-Typ/PyGLM/issues/97))
+ Added support for GLM_GTX_matrix_transform_2d extension ([#98](https://github.com/Zuzu-Typ/PyGLM/issues/98))
+ Added support for numeric datatypes to arrays
+ Updated PyGLM vs NumPy comparison
+ Using pytest to test now

# [2.0.0a1](https://github.com/Zuzu-Typ/PyGLM/releases/tag/2.0.0a1)
Added support for pickling ([#91](https://github.com/Zuzu-Typ/PyGLM/issues/91))

# [1.99.3](https://github.com/Zuzu-Typ/PyGLM/releases/tag/1.99.3)
Added support for setattr scalars ([#89](https://github.com/Zuzu-Typ/PyGLM/pull/89))

# [1.99.2](https://github.com/Zuzu-Typ/PyGLM/releases/tag/1.99.2)
+ Added `hash()` function support
+ Added `@` (matmul) operator
+ Fixed number checker
+ Updated Traivs-CI script

And a few minor changes

# [1.99.1](https://github.com/Zuzu-Typ/PyGLM/releases/tag/1.99.1)
Fixed missing number object conversion functionality that allows PyGLM to use non-standard number types, such as numpy.float32 (#84).

# [1.99.0](https://github.com/Zuzu-Typ/PyGLM/releases/tag/1.99.0)
PyGLM is now (fully) compatible with lists / tuples or buffer protocol types, such as NumPy's arrays.
Performance is slightly touched due to these measures - sometimes in a good and sometimes in a bad way.
* Added array type
Specifically setting the locale to english now ( #73 )
Fixed quaternion order (#77)
Should fix #75
+ Updated docs + fixes
+ Fixed type checker issue with quats interpreted as vecs
+ Added quat conversion constructor
+ Added and improved wiki and README
Update .travis.yml (#81)

# [1.2.0](https://github.com/Zuzu-Typ/PyGLM/releases/tag/1.2.0)
* Updated type checker format types
* Updated README
* Added norm, fixed div/0
+ Added the norm extension ( #63 )
+ Fixed #65 for types
~ Moved silence to warnings.h
~ Fixed a few minor issues
* Added decompose extension
#68 is done
* Fixed clamp, min and max for int types
Fixed #66
Temporary workaround / fix for g-truc/glm#1009
* Improved setattr for vec types
Should fix #67
* Updated tests
Should fix #70
(thanks to @aforren1)

# [1.1.8](https://github.com/Zuzu-Typ/PyGLM/releases/tag/1.1.8)
This should / might / could automatically upload the releases to the PyPI
* Organized File Structure (and fixes)
Moved PyGLM's code to it's own files.
Also fixed #60
And fixed #61
* [for gcc] Added newlines (+ a few fixes)
* [for gcc] Added include for forward_declatations
* Using ifndef guards (gcc is broken)
* fix (gcc is still broken)

# [1.1.7](https://github.com/Zuzu-Typ/PyGLM/releases/tag/1.1.7-rev3) 
* Update PyGLM.cpp
* Added to_list and to_tuple functionality
Every type can now be converted to a list / tuple using their to_list and to_tuple functions
* Fixed dquat to_list and to_tuple
Also added tests
Build wheel Win, Linux, and Mac using Travic CI (#59)

# [1.1.6](https://github.com/Zuzu-Typ/PyGLM/releases/tag/1.1.6)
Typo fixes for item assignment in vec4 and mvec4. (#55)
z was used for the 3rd index in both cases, rather than w.

# [1.1.5](https://github.com/Zuzu-Typ/PyGLM/releases/tag/1.1.5)
Fixed typecodes for vector buffer protocol
Improved buffer protocol tests
Update to GLM v0.9.9.7
- removed GLM_LICENSE from MANIFEST.in

# [1.1.4](https://github.com/Zuzu-Typ/PyGLM/releases/tag/1.1.4)
* Updated licenses
+ Added the license information as 'license' in PyGLM
+ Switched to the unmodified MIT license in COPYING
- Removed GLM_LICENSE
* Updated tests
added check for version and license
* Added support for polar_coordinates
* Switched from RML to SlashBack

# [1.1.3](https://github.com/Zuzu-Typ/PyGLM/releases/tag/1.1.3)
Fixed invalid license title

# [1.1.2](https://github.com/Zuzu-Typ/PyGLM/releases/tag/1.1.2)
Fixed vec3 constructor (#44)
Fixed #43

# [1.1.1](https://github.com/Zuzu-Typ/PyGLM/releases/tag/1.1.1)
Update .travis.yml
Update PyGLM_test.py
Fixed Vec type checking
Should fix #43

# [1.1.0](https://github.com/Zuzu-Typ/PyGLM/releases/tag/1.1.0)
+ Added support for __copy__ and __deepcopy__ from the copy module.

# [1.0.1](https://github.com/Zuzu-Typ/PyGLM/releases/tag/1.0.1)
Updated README

# [1.0.0](https://github.com/Zuzu-Typ/PyGLM/releases/tag/1.0.0)
Fixed and silenced a few warnings
Fixed a few Warnings
Entered "Stable" status
Updated README
Quickfix

# [0.7.2b1](https://github.com/Zuzu-Typ/PyGLM/releases/tag/0.7.2b1)
Fixed big performance loss due to GetBuffer checking

# [0.7.1b1](https://github.com/Zuzu-Typ/PyGLM/releases/tag/0.7.1b1)
+ Added support for all stable extensions
+ Using glm as gtc and detail namespaces now.
Waiting for fix of several glm issues
* Better tests and some fixes
The test suite now tests every one of PyGLM's functions.
A bunch of errors were fixed along the way.
Updated README
Should fix #35
+ Added support for PyObject_GetBuffer in the unpack functions
+ Added different print-strings for repr
+ Types display correctly now
+ Now using pythonic "." namespace separators instead of "::"

# [0.6.1b1](https://github.com/Zuzu-Typ/PyGLM/releases/tag/0.6.1b1)
Fixed the macro generator function for (mat4x4, vec3).
Fixed #17

# [0.6.0b1](https://github.com/Zuzu-Typ/PyGLM/releases/tag/0.6.0b1)
+ Added travis file
+ Update PyGLM_test.py
Now forcing type initialization to avoid types not being uninitialized by accident.
+ Added support for double, int64, int32, int16, int8, uint64, uint32, uint16, uint8 and bool datatypes.
(in the process, all functions were rewritten, so some might not work correctly)
+ Added glm.silence() function
+ Updated README
+ Changed frexp behaviour
+ Fixes #27
Plus a few other changes.

# [0.5.3b1](https://github.com/Zuzu-Typ/PyGLM/releases/tag/0.5.3b1)
fix building with clang (#30)
fixes #29
fixed frexp and ldexp
Should resolve #31
Also updated to latest glm version

# [0.5.2b1](https://github.com/Zuzu-Typ/PyGLM/releases/tag/0.5.2b1)
+ func_packing
+ func_integer
Added support for minimal version
Updated to glm 0.9.9.5
+ Added frexp, ldexp
+ removed glm/gtx

# [0.5.1b1](https://github.com/Zuzu-Typ/PyGLM/releases/tag/0.5.1b1)
+ added identity
+ added make_mat* functions
+ added quatLookAt* functions
+ setup.py now checks compatibility
+ updated a few docs and licenses

# [0.5.0b1](https://github.com/Zuzu-Typ/PyGLM/releases/tag/0.5.0b1)
PyGLM was completely rewritten in C++ to provide actual bindings for glm's types and functions.
Therefore support for Python 2, 3.3 and 3.4 had to be dropped, because glm requires C++11 or higher.

# [0.4.8b1](https://github.com/Zuzu-Typ/PyGLM/releases/tag/0.4.8b1)
Fixed #23

# [0.4.7b1](https://github.com/Zuzu-Typ/PyGLM/releases/tag/0.4.7b1)
Fixed #22

# [0.4.6b1](https://github.com/Zuzu-Typ/PyGLM/releases/tag/0.4.6b1)
Fixed #20

# [0.4.5b1](https://github.com/Zuzu-Typ/PyGLM/releases/tag/0.4.5b1)
Fixed wrong not equal comparison behavior
Changed MIT license to zlib/libpng

# [0.4.4b1](https://github.com/Zuzu-Typ/PyGLM/releases/tag/0.4.4b1)
+ Added the Happy Bunny License for GLM_LICENSE and COPYING
+ Added additional Info in the value_ptr() description
+ Fixed fma() description
+ Fixed conjugate()
+ Fixed tquat.\_\_mul\_\_(<numeric>)
+ Fixed tquat missing CHECKTYPES flag
+ Fixed sizeof() missing for tquat
+ Fixed divmod memory leaks (from #6 )
+ Fixed tvec4(tvec4) initialization
+ Fixed grad4

# [0.4.3b1](https://github.com/Zuzu-Typ/PyGLM/releases/tag/0.4.3b1)
+ Fixed 3D-simplex noise
+ Fixed angleAxis (METH_O -> METH_VARARGS)
+ Corrected glm.fma() description
+ (other minor fixes)

# [0.4.2b1](https://github.com/Zuzu-Typ/PyGLM/releases/tag/0.4.2b1)
+ Fixed translate() function ( #17 )
Fixes and improvements

# [0.4.1b1](https://github.com/Zuzu-Typ/PyGLM/releases/tag/0.4.1b1)
fix error message in scale()/scale_slow() (#15)
+ Fixed #16
+ Fixed most of #6
+ Removed old unpacking behaviour

# [0.4b1](https://github.com/Zuzu-Typ/PyGLM/releases/tag/0.4b1)
+ INCREF and DECREF col_type and row_type of tmatn
+ Fixed tmat2x2's \_\_repr\_\_ and \_\_str\_\_ functions.
+ Changed *.\_\_str\_\_() output
+ Replaced temporary pointers with temporary objects
+ Improved unary functions
+ Fixed a few memory leaks from #6
+ Fixed a typo
+ Changed development status to BETA
- Uncommented a lot of now unused internal functions.

# [0.3.4a1](https://github.com/Zuzu-Typ/PyGLM/releases/tag/0.3.4a1)
+ Self-advertisement
+ Added sizeof to gtc namespace
+ Switched tmatn's str and repr functions.
+ Fixed a typo

# [0.3.3a1](https://github.com/Zuzu-Typ/PyGLM/releases/tag/0.3.3a1)
+ Added glm.sizeof(x)
+ Fixed wrong row_types
+ Removed unnecessary calls in internal pack_* functions (subissue of #6 )
+ Fixed tmatn's __iadd__ and __isub__ functions for Python 2
+ Created a new README syntax "readmelang" (.rml), which can be converted to RestructuredText and Markdown
+ Updated README

# [0.3.2a1](https://github.com/Zuzu-Typ/PyGLM/releases/tag/0.3.2a1)
Py_BuildValue incr ref count for 'O' specifier, we need to decrease it after use
add Py_TPFLAGS_CHECKTYPES to each PyTypeObject, it's required for python 2.7 else binary ops with different type raise a TypeError
+ Now using NotImplemented instead of calling the right-side function
+ Checking for Int type
+ Setup files

# [0.3.1a1](https://github.com/Zuzu-Typ/PyGLM/releases/tag/0.3.1a1)
Get an attribute name is different with python2, this fix a segfault when attempting to get/set an attribute like a = vec2(); a.x with python 2.7
+ Fixed #7 .
+ Fixed tmatn.\_\_imul\_\_ and tmatn.\_\_i[true]div\_\_ crashing with tvecn as argument.
+ Fixed a couple of memory leaks from #6 .

# [0.3.0a1](https://github.com/Zuzu-Typ/PyGLM/releases/tag/0.3.0a1)
PyGLM has been completely rewritten in C.

# [0.2.1a1](https://github.com/Zuzu-Typ/PyGLM/releases/tag/0.2.1a1)
Fixed a bunch of errors (thanks to pyLint)
Went back to numpy instead of trying to improve performance using cython.
+ epsilon, functions, noise, reciprocal, type_ptr (should allow for #1 to be solved)
- type_float, type_int (maybe re-add them later)
whoopsie.. I accidentally trashed matrix __getitem__() functionality

# [0.2.0a1](https://github.com/Zuzu-Typ/PyGLM/releases/tag/0.2.0a1)
Some small performance enhancements for quaternion.
+ fixed matrix rotation
+ updated README

# [0.1.2a1](https://github.com/Zuzu-Typ/PyGLM/releases/tag/0.1.2a1)
Now all of glm's detail is using numpy
Fixed some python 2/3 compatibility issues
+ one very small quaternion performance enhancement

# [0.1.0a1](https://github.com/Zuzu-Typ/PyGLM/releases/tag/0.1.0a1)
First pure Python version.
Very limited featureset.