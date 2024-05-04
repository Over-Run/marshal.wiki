# Defining a library

Use an interface or an abstract class to define functions.

## C Definition

```c
#include <stdio.h>
void helloWorld() { printf("Hello world!"); }
```

Compile and link it as a dynamic library.

## Java Definition

```java
interface MyLib {
  MyLib INSTANCE = Downcall.load(MethodHandles.lookup(), "example.dll");
  void helloWorld();
}
```

To detect multi-platform, see <https://github.com/Over-Run/platform>.

# C Structures

See javadoc of `StructAllocator` for more information.

```java
interface Point {
  StructAllocator<Point> OF = new StructAllocator(
    MethodHandles.lookup(),
    LayoutBuilder.struct().cInt("x").cInt("y").build()
  );

  int x();
  int y();
}
```