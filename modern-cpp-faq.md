# Memory
## Why do we need enable_shared_from_this
if you expose a this pointer, that is dangerous, but if you want to expose the shared_ptr<T>, the class's member function cannot know the shared_ptr that wrap itself. And you must not return `shared_ptr<T>(this)`, because it will cause double deletion.


# Libaries
## Go through map

```
//c++98
for (it = symbolTable.begin(); it != symbolTable.end(); it++)
{
    std::cout << it->first  << ':' << it->second  << std::endl;
}
//c++11
for (auto const& x : symbolTable)
{
    std::cout << x.first   << ':' << x.second << std::endl;
}
//c++17
for (auto const& [key, val] : one_map)
{
    std::cout << key   << ':'   << val << std::endl;
}
```

## what's the usage of std::visit?
* https://en.cppreference.com/w/cpp/utility/variant/visit
* stackflow

```
#include <variant>
#include <iostream>

struct A {
    std::string name = "spencer";
};

struct B {
    std::string type = "person";
};

struct C {
    double age = 5;
};


template<typename...Func>
struct overload : Func... {
    using Func::operator()...;
};

template<typename...Func> overload(Func...) -> overload<Func...>;


int main()
{
    overload ovld {
        [](A a) { std::cout << a.name << std::endl; },
        [](B b) { std::cout << b.type << std::endl; },
        [](C c) { std::cout << c.age << std::endl; }
    };

    std::variant<A, B, C> something{B{}};

    std::visit(ovld, something);
}
```
