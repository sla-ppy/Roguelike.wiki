# Study:
https://www.youtube.com/watch?v=ffwB60oKr-w&list=PL8i3OhJb4FNV10aIZ8oF0AA46HgA2ed8g&index=2

## Docs:
https://cmake.org/cmake/help/v3.28/

## Compilation Options:

| Flag | Description |
| - | - |
| -Wall | Add warnings: Unused, uninitialized variables, implicit function declarations |
| -Wextra | Add warnings: Unused parameters, comparing signed/unsigned, missing field initializers |
| -pedantic | Enforce stric adherence to the C++ standard |
| -pedantic-errors | If warnings do not provide enough constraint |

## Usage:
### Compiling the project for the first time:
```
mkdir Debug
cd Debug
cmake -DCMAKE_BUILD_TYPE=Debug ..
make
```
### Compiling & running the project again:
```
make
./Roguelike
```
