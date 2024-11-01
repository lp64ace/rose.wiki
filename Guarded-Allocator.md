## Guarded Allocator

Rose uses guardedallocator in order allocate and de-allocate memory instead of the standard malloc/calloc/free functions in order to have better detection for memory leaks and out of bounds memory access. There are two main allocators within this module, the lockfree and the guarded. Both support memory leak detection but guarded allows for more information regarding the matter and also provides out of bound check support. By default guardedalloc is used for all tests and lockfree is used for release configuration.

### Extra features

The guardedalloc implementation allows for naming the memory blocks on creation and also alter them later on. These features cost us on runtime speed and space complexity, therefore these features are to be disabled during Release configurations.

### Example

```cpp
// The only header that we need to use is the MEM_guardedalloc.h defined in `intern/guardedalloc`
#include "MEM_guardedalloc.h"

int main(void) {
	/**
	 * We allocate memory the same way we allocate memory with malloc,
	 * but we also specificy the name of the memory block that we are to allocate.
	 */
	float *ptr[3] = MEM_mallocN(sizeof(float[3]), "Vector3");
	/** Memory deallocation is exactly the same as `free`. */
	MEM_freeN(ptr);
	return 0;
}
```

### How-To

Switching between the different allocator is as simple as calling a function, but you are not allowed to switch whilst memory blocks are allocated.
```cpp
// Enables the guarded allocator.
void MEM_use_guarded_allocator(void);

// Enables the lockfree allocator.
void MEM_use_lockfree_allocator(void);
```

For memory leak to work you have to initialize the feature whilst no memory blocks are allocated.
```cpp
void MEM_init_memleak_detection(void)
```

### C++

In order to allocate `class`-es or `struct`-s with guardedalloc you can use the handy define `MEM_CXX_CLASS_ALLOC_FUNCS` inside the class or struct and specifying the name that all objects allocated should be assigned to on allocation.

```cpp
class SomeClass {
	...
	MEM_CXX_CLASS_ALLOC_FUNCS("SomeClass");
};
```

This will override the new and delete methods for that class, but you can also use the provided new and delete methods even when you do not specify `MEM_CXX_CLASS_ALLOC_FUNCS`.

```cpp
class SomeClass {
	SomeClas(<type> arg1, <type> arg2)
	...
};

int main(void) {
	SomeClass *myvar = MEM_new<SomeClass>("myvar", arg1, arg2);
	...
	MEM_delete(SomeClass);
	return 0;
}
```