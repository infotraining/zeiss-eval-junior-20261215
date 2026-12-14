# Task 2: Smart Pointers (`std::unique_ptr` and `std::weak_ptr`)

## Files

- Edit `task_02.hpp` and `task_02.cpp`. Places marked `TODO` in `task_02.cpp` must be implemented.
- `task_02_test.cpp` contains the tests. Do not modify it.
- You may change the declarations in `task_02.hpp` (member types and signatures), as long as the names of the public methods described below remain unchanged.

## Build and Run

From the repository root:

```bash
mkdir build && cd build
cmake .. -DBUILD_SOLUTIONS=OFF
cmake --build .
ctest --output-on-failure
```

Test suite: `SmartPointersTest` (tests `PacketBufferTransferOwnership`, `WeakPtrBreaksCycle`, `ObserverPattern`).

## Objective

1. **`PacketBuffer`**
   - The constructor takes `size` and creates a buffer of `size` bytes, all set to zero. The buffer's memory must be managed automatically; the code must not use manual `new` / `delete`.
   - `size_t size() const` returns the number of bytes in the buffer.
   - `uint8_t* release_buffer()` transfers ownership of the memory to the caller and returns a pointer to it. After the call, `size()` returns `0`. The `PacketBuffer` must not free memory it has transferred.

2. **Circular reference between `NodeA` and `NodeB`**
   - `NodeA` refers to `NodeB` through `next`, and `NodeB` refers back to `NodeA` through `prev`.
   - The two objects must not keep each other alive. Destroying a `NodeA` must free it even while a `NodeB` still refers to it.
   - `bool NodeB::has_valid_prev() const` returns `true` while the `NodeA` object it refers to still exists, and `false` after it has been destroyed. The method must not access a destroyed object.

3. **Observer pattern**
   - `TemperatureSensor` (a `Subject`) notifies every attached observer when `set_temperature()` is called.
   - The public interface stays with raw `Observer*` pointers (`attach` and `detach` signatures do not change).
   - The `Subject` must never call an observer that has already been destroyed. Use smart pointers to make the lifetime handling safe.

## Implementation Requirements

- Use `std::unique_ptr<T[]>` for array management
- Use `std::weak_ptr` to break circular references
- Properly handle resource ownership transfer with `std::move`
- Check pointer validity using `.expired()` and `.lock()` methods
- Use `std::shared_ptr` and `std::weak_ptr` for shared ownership of observers and resolve lifetime issues for observer objects

## Evaluation Criteria (0-3 points)

- **0 points:** Memory leaks or compilation errors
- **1 point:** Correct use of `unique_ptr<T[]>`, but no solution for the `weak_ptr` cycle
- **2 points:** Both parts correct, but missing size zeroing after `release_buffer()`
- **3 points:** Complete, safe implementation using `std::move` and `.expired()` / `.lock()`
