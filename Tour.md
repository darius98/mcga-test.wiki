Welcome to the C++ Runtime Testing library tour! Here, you can find out how and why you should use this library.

# Tests & expectations
The core of the library stands in the "test" and "expect" macros. Here is the most basic example of a test suite
you can write using this library:
```cpp
#include <runtime_testing>

using namespace runtime_testing;


int main() {
    initializeTestingDriver();

    test("This is a passing test!", [&]() {
        expect(1 + 2 == 3);
    });

    test("This is a failing test!", [&]() {
        expect(3 * 3 == 6);
    });

    return finalizeTesting();
}
```

There is a lot to see here. First of all, you can see there is a bit of boiler-plate: the first and last lines of
code in the `main` function