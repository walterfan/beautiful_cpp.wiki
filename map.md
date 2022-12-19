
# methods
* try_emplace

Inserts a new element into the container with key k and value constructed with args, if there is no element with the key in the container.

If a key equivalent to k already exists in the container, does nothing. Otherwise, behaves like [emplace]
(https://en.cppreference.com/w/cpp/container/map/emplace) except that the element is constructed as
value_type([std::piecewise_construct](http://en.cppreference.com/w/cpp/utility/piecewise_construct),
           [std::forward_as_tuple](http://en.cppreference.com/w/cpp/utility/tuple/forward_as_tuple)(k),
           [std::forward_as_tuple](http://en.cppreference.com/w/cpp/utility/tuple/forward_as_tuple)([std::forward](http://en.cppreference.com/w/cpp/utility/forward)<Args>(args)...))

```
template< class... Args >
pair<iterator, bool> try_emplace( const Key& k, Args&&... args)
```