Welcome to the doc wiki!
 # 📌Standard build in object

## **Array constructor () **
-Array () can be called without _new_ . Both creates new Array.

## 🧑‍💻Example 
<img width="353" alt="{E624335F-B695-4D39-975D-76BC9724D4A4}" src="https://github.com/user-attachments/assets/cd6c2b77-e2d2-4336-b8b2-8a1353449d84" />

#### IF more than onw argument is passed to the constructor, a new Array with the selected element is passed 

## 🧑‍💻Example 
const fruits = new Array("Apple", "Banana");

console.log(fruits.length); // 2
console.log(fruits[0]); // "Apple"

# Static methods

  # # 📌 Array.form()
Create new shallow copy array instange from an iterable or array-like object.

_In computing a shallow copy is a copy of an object that shares the same references as the original object. Meaning that when you change the orginal or the copy the object may also change._

## 🧑‍💻Example

console.log(Array.from("foo"));
// Expected output: Array ["f", "o", "o"]

console.log(Array.from([1, 2, 3], (x) => x + x));
// Expected output: Array [2, 4, 6]

## Description
Array.form() create a Array from. Also has a optional parameters (mapFn), allowing to execute a function on each element of the array being created is similar to _map()_

Array.fom() never creates a spares array _(an array where most of the elements are zero or emply)_ 


 # 📌 Array.formAsync() 
static method creates new shallow-copied Array instance from an async iterable, iterable, or array-like object.

 # 📌 Array.isArray()
 ### 📖 Is a static method determine whether the passed value is an Array and return **true** if the value is Array; otherwitse, **false**.

## 🧑‍💻Example
_console.log(Array.isArray([1, 3, 5]));_
_// Expected output: true_

_console.log(Array.isArray("[]"));_
_// Expected output: false_

_console.log(Array.isArray(new Array(5)));_
_// Expected output: true_

_console.log(Array.isArray(new Int16Array([15, 33])));_
_// Expected output: false_


 # 📌 Array.of()
 ### 📖 Static method creates a new Array instance from a variable number of arguments, regardless of number of type of the arguments.

## 🧑‍💻Example

<img width="450" alt="{317AF834-3765-46F4-AECC-11AF34CDD94E}" src="https://github.com/user-attachments/assets/299c7340-91eb-4aa9-8e03-03ad4b34f8b7" />

# Instance methods

# 📌 Array.prototype.at()
### 📖 The at() method of Array instances takes an integer value and returns the item at that index, allowing for positive and negative integers. Negative integers count back from the last item in the array. 

## 🧑‍💻Example
<img width="423" alt="{23B60DB7-138F-4C3C-B2D4-97C7A8682720}" src="https://github.com/user-attachments/assets/9a4f8617-b3af-4e88-a43c-6cba3cd614d5" />


# #📌 Array.prototype.concat()

###📖 The concat() method adds two array together . The method does not change the existing array, and return a new array. 

## Exmaple
<img width="416" alt="{792679EF-75B7-4178-B12F-A5CCC36CEE25}" src="https://github.com/user-attachments/assets/6b63f14c-9297-440b-9360-b3fb2022c637" />

# #📌 Array.prototype.copyWithin()

###📖 copy parts of a array to another location in the same array and return this array without modifying its length.

## 🧑‍💻 Exeample

<img width="390" alt="{AAFB4CA9-A8F1-4F53-9581-411A7267D384}" src="https://github.com/user-attachments/assets/4025dc49-ba4b-412e-8153-5102c77c521e" />
