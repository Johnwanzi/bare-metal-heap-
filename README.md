# System Heap Memory Manager

A lightweight C language heap memory management system designed for **bare-metal embedded systems**, providing efficient memory allocation and deallocation functionality.

**Note: This solution is specifically designed for bare-metal systems and is not suitable for operating system environments.**

## Features

- **Bare-Metal Design**: Specifically designed for bare-metal embedded systems without operating system dependencies
- **Lightweight Design**: Clean code with minimal memory overhead, suitable for resource-constrained embedded systems
- **Memory Alignment**: Supports 4-byte alignment to ensure efficient memory access
- **Memory Statistics**: Provides memory usage statistics functionality
- **Debug Support**: Integrated debug logging and assertion functionality
- **Memory Merging**: Automatically merges adjacent free memory blocks to reduce fragmentation

## File Structure

```
heap/
├── sys_heap.h    # Header file containing API declarations and configuration definitions
├── sys_heap.c    # Implementation file containing all memory management functionality
└── README.md     # Project documentation
```

## API Interface

### Initialization Function

```c
void rt_system_heap_init(void *begin_addr, void *end_addr);
```

Initialize the heap memory manager.
- `begin_addr`: Starting address of heap memory
- `end_addr`: Ending address of heap memory

### Memory Allocation Functions

```c
void *rt_malloc(size_t size);
```

Allocate a memory block of specified size.
- `size`: Requested memory size in bytes
- Returns: Memory pointer on success, NULL on failure

```c
void *rt_calloc(size_t count, size_t size);
```

Allocate and zero-initialize memory block.
- `count`: Number of objects
- `size`: Size of each object
- Returns: Memory pointer on success, NULL on failure

```c
void *rt_realloc(void *rmem, size_t newsize);
```

Reallocate memory block size.
- `rmem`: Original memory pointer
- `newsize`: New memory size
- Returns: New memory pointer on success, NULL on failure

### Memory Deallocation Function

```c
void rt_free(void *rmem);
```

Free allocated memory block.
- `rmem`: Memory pointer to be freed

### Memory Statistics Function

```c
void rt_memory_info(uint32_t *total, uint32_t *used, uint32_t *max_used);
```

Get memory usage statistics.
- `total`: Total memory size (output parameter)
- `used`: Currently used memory size (output parameter)
- `max_used`: Historical maximum used memory size (output parameter)

## Usage Example

```c
#include "sys_heap.h"

int main() {
    // Define heap memory region
    uint8_t heap_memory[1024];
    
    // Initialize heap memory manager
    rt_system_heap_init(heap_memory, heap_memory + 1024);
    
    // Allocate memory
    void *ptr1 = rt_malloc(100);
    void *ptr2 = rt_calloc(10, sizeof(int));
    
    // Reallocate memory
    ptr1 = rt_realloc(ptr1, 200);
    
    // Get memory statistics
    uint32_t total, used, max_used;
    rt_memory_info(&total, &used, &max_used);
    
    // Free memory
    rt_free(ptr1);
    rt_free(ptr2);
    
    return 0;
}
```

## Configuration Options

The following options can be configured in `sys_heap.h`:

- `RT_ALIGN_SIZE`: Memory alignment size (default 4 bytes)
- `RT_MEM_STATS`: Enable memory statistics functionality
- `RT_MEM_DEBUG`: Enable memory debug functionality (commented out)

## Memory Management Algorithm

This system uses a linked-list memory management algorithm:

1. **Memory Block Structure**: Each memory block contains header information (magic number, usage flag, forward/backward pointers)
2. **Free Block Merging**: Automatically merges adjacent free blocks when freeing memory
3. **Best Fit**: Finds the most suitable memory block during allocation to reduce fragmentation
4. **Memory Splitting**: Automatically splits remaining portions when allocated memory blocks are too large

## Important Notes

1. **Bare-Metal Only**: This heap manager is designed exclusively for bare-metal embedded systems and should not be used in operating system environments
2. **Memory Alignment**: All allocated memory is aligned to 4 bytes
3. **Minimum Block Size**: Minimum allocatable block size is 12 bytes
4. **Magic Number Verification**: Uses magic number (0x1ea0) to verify memory block integrity
5. **Boundary Checking**: Includes memory boundary checks to prevent out-of-bounds access

## Dependencies

- C Standard Library: `stdint.h`, `stddef.h`, `string.h`
- Nordic SDK: `nrf_assert.h`, `nrf_log.h` (for debugging and logging)

## License

This project uses an open source license. Please see the LICENSE file in the project root directory for specific license information.

## Contributing

Issues and Pull Requests are welcome to improve this project.

## Version History

- v1.0.0: Initial version with basic heap memory management functionality 