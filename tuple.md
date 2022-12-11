
# Example
* std::tie: Creates a tuple of lvalue references to its arguments or instances of [std::ignore](https://en.cppreference.com/w/cpp/utility/tuple/ignore).

```
 uint32_t id = 0x1234;
 std::map<uint32_t, std::string> userMap;
 auto idNameIter = userMap.find(id);
 if (idNameIter == userMap.end()) {
        std::tie(idNameIter, std::ignore) = userMap.insert({id, {}});
 }
``` 