# About

Json is a major part of large data storage in osl. It allows for much more complex data structures over basic variables

OSL has array documentation here: [Array Documentation](https://github.com/Mistium/Origin-OS/wiki/OSL-%E2%80%90-Arrays)

## Defining Json objects and arrays

object = {"key":"data","key2":"data2"}
array = ["data","data2","data3"]

---

You can store arrays in arrays 😱

array = [["data","data2"],"data3","data4"]

Official JSON docs: [Json Documentation](https://www.json.org/json-en.html)

## Setting json array items
array.[itemid] = "data"

## Setting json keys
object.key("key") = "data"
object."key" = "data"

## Examples

array = ["data",["data2","data3"]]

temp = array.[2]
temp.[2] = "data4"
array.[2] = temp

array is now equal to ["data",["data2","data4"]]