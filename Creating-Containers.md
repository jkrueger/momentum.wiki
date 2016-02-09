All containers get created via one of the constructor function provided by the library. The function carry over from Clojure and generally carry the name of the data structure they create.

```c++
auto lst = imu::list(1, 2, 3);
auto v   = imu::vector(1, 2 3);
```

Each data structure supports creation through a list of values, as well as C++ initializer lists.

```c++
auto v = imu::vector({1, 2, 3});
```

Lists can also be created from other Momentum data structures or STL containers.

```c++
auto lst = imu::list(std::vector({1, 2, 3}));
```

Note that Momentum by default does not enforce a single type on the values of a container.

```c++
auto lst = imu::list(1, 1.0f, std::string("abc"));
```

This is a legal way of creating a list. When adding elements to a list later, values can be of any type as well. In case you want to enforce a type to avoid the performance hit of doing type erasure, a templated version of the constructor functions is provided as well.

```c++
auto lst = imu::list<int>(1, 2, 3);
```

Note that here all values must be implicitly convertible to int, for this piece of code to compile. When adding elements to the list later, the same restriction applies.