 ## Include
* `<strn/string32.hpp>`
    * class `strn::string32`.
    * string literal `_s32`.
    * class `std::hash<strn::string32>`.

## Construct a string32

* Default constructor
```c++
strn::string32 str32;
```
* Constructor with a C-string
```c++
strn::string32 str32("1234");
```
* Constructor with a C++ string
```c++
std::string str("test");
strn::string32 str32(str);
```
* Constructor with a C++ string view
```c++
std::string str("test");
std::string_view strv(str);
strn::string32 str32(strv);
```
* Construct from a C-string
```c++
auto str32 = "value"_s32;
```

## Member functions of string32
```c++
constexpr const uint&      integer() const;
constexpr std::size_t      hash() const;
          std::string_view to_string_view() const;
          std::string      to_string() const;
          bool             empty() const;
          bool             not_empty() const;
          std::size_t      length() const;
          const_iterator   begin() const;
          iterator         begin();
          const_iterator   end() const;
          iterator         end();
          const_iterator   cbegin() const;
          const_iterator   cend() const;
          bool             is_printable() const;
          const char&      operator[](std::size_t index) const;
          char&            operator[](std::size_t index);
constexpr bool             operator==(const string32& rhs) const;
constexpr bool             operator!=(const string32& rhs) const;
constexpr bool             operator< (const string32& rhs) const;
```
## Static functions of string32
```c++
constexpr static std::size_t max_length();
```
