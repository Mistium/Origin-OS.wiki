Part of the Series on [[Origin-Scripting-Language|OSL]]

# About

Json is a major part of large data storage in osl. It allows for much more complex data structures over basic variables

OSL has array documentation here: [Array Documentation](https://github.com/Mistium/Origin-OS/wiki/OSL-%E2%80%90-Arrays)

## Defining Json objects and arrays
Do not use spaces outside of quotation marks, it can mess up the parsing
```js
object = {"key":"data","key2":"data2"}
array = ["data","data2","data3"]
// this is good json

object = {"key":"data", "key2":"data2"}
array = ["data", "data2", "data3"]
// this json could break your program
```
---

You can store arrays in arrays 😱

array = [["data","data2"],"data3","data4"]

Official JSON docs: [Json Documentation](https://www.json.org/json-en.html)

## Setting json array items
```js
array[index] = "data"
```

## Setting json keys
```js
// main recommended methods
object.key = "data"
object["key"] = "data"
// [] may be slower

// other methods
object."key" = "data"
object.["key"] = "data"
object.key("key") = "data"
object.item("key") = "data"
```
## Examples
```js
array = ["data",["data2","data3"]]

temp = array[2]
temp[2] = "data4"
array[2] = temp
```
If you run the above code, array is now equal to ["data",["data2","data4"]]

# ARRAY INDEXES START AT 1!!
```js
// newest syntax
item_of_array = array[index]

// legacy supported syntax
item_of_array = array.[index]

// oldest syntax
item_of_array = array.item(index)
```
## Getting from an object
```js
// suggested:
key_of_object = object["key"]

// fastest
key of object = object.key

// legacy
key_of_object = object."key"
key_of_object = object.key("key")

```

## Finding index in array
```js
// you can find an index of an item in an array in 2 ways

log array.index(value)

log array."value"

// both do the same thing 
// only the first one allows you to use a variable in the input, the second is static
```