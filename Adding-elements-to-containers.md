All containers in the library are in principle immutable. Adding elements to a container always means creating a new container. The primary way of adding elements to a container is by using the **conj** function.

```c++
auto v  = imu::vector(1, 2, 3);
auto v2 = imu::conj(v, 4);

std::cout << v2 << std::endl;
```

This prints:

    [1 2 3 4]

Note that the location where an element gets added (unlike the standard library functions, push_back and push_front) depends on the container in question.

```c++
std::cout << imu::conj(imu::list(2, 3, 4), 1) << std::endl;
```

Here the output is:

    (1 2 3 4)

