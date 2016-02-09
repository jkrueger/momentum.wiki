Accessing elements in containers happens in one of three ways. 

# Iterative

Each container models a sequence or can be contained to one. A sequence is characterized by supporting two operations. **first** and **rest**, which return the first element in a sequence and a new sequence sans the first element respectively.

```c++
auto v = imu::vector(1, 2, 3);
auto s = imu::seq(v);

std::cout << first<int>(s) << std::endl;
std::cout << rest(s) << std::endl;
```

    1
    (2, 3)

# Random Access

Containers support access via index through the **nth** function. Note that this has linear access time on any container except vectors.

```c++
auto v = vector(1, 2, 3);
std::cout << nth<int>(v, 1) << std::endl;
```

    2

# Lookup

By using the **get** function elements can be looked up in containers by key. Note again that this type of access is linear in time, for any container type except maps and sets.

```c++
auto v = imu::vector(std::make_tuple(1, 0), 
                     std::make_tuple(3, 1), 
                     std::make_tuple(5, 2));
std::cout << imu::get<int>(v, 3) << std::endl;
```

    1

Additionally a default value can be supplied when looking up keys, which gets returned, if the key lookup fails.
