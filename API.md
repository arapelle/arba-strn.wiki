## Includes
* `<strn/string64.hpp>`
    * class `strn::string64`.
    * string literal `_s64`.
    * class `std::hash<strn::string64>`.
* `<strn/string32.hpp>`
    * class `strn::string32`.
    * string literal `_s32`.
    * class `std::hash<strn::string32>`.
* `<strn/c_str_traits.hpp>`
    * C-string traits.
* `<strn/hash.hpp>`
    * string literal `_hash`. (ex: `case "val"_hash:`)

## Construct a string64

* Default constructor
```c++
strn::string64 str64;
```
* Constructor with a C-string
```c++
strn::string64 str64("12345678");
```
* Constructor with a C++ string
```c++
std::string str("test");
strn::string64 str64(str);
```
* Constructor with a C++ string view
```c++
std::string str("test");
std::string_view strv(str);
strn::string64 str64(strv);
```
* Construct from a C-string
```c++
auto str64 = "value"_s64;
```

## Member functions of string64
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
constexpr bool             operator==(const string64& rhs) const;
constexpr bool             operator!=(const string64& rhs) const;
constexpr bool             operator< (const string64& rhs) const;
```
## Static functions of string64
```c++
constexpr static std::size_t max_length();
```
