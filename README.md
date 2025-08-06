# Small Wave HTTP Server

> Note: As of August 7, 2025, this code is not compatible with Wave version 0.1.4-pre-beta. Wave is still under development, and this example was created to showcase potential improvements.

This code includes the following elements to demonstrate the full potential of Wave:

1. **Direct system call invocation**: Implements Linux x86-64 system calls (`socket`, `bind`, `listen`, `accept`, `read`, `write`, `close`) directly using inline assembly. This forms the foundation of Wave’s standard library.

2. **Pointers and memory manipulation**: Constructs the `sockaddr_in` structure directly in memory using pure Wave code—without relying on the C standard library—and passes it to the `bind` system call. This demonstrates Wave’s precise memory control capabilities.

3. **Layered abstraction**: Builds meaningful networking functions (`net_*`) on top of low-level `syscall_*` functions, then uses them in higher-level HTTP handling functions (`http_*`) to progressively hide complexity. This is the core principle of building large-scale software.

4. **Advanced control flow and data processing**: Combines `while` loops, `if/else` branching, and string manipulation to implement the complete process of receiving a client request, parsing it, and generating a dynamic response.

5. **Method chaining**: Utilizes Wave’s elegant method chaining syntax to improve readability in string processing.