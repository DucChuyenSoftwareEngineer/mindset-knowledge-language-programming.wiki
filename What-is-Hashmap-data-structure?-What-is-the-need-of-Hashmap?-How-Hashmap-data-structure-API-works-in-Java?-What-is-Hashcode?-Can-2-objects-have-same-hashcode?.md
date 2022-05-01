This is a famous interview question for beginners as well as for experienced, So Let's see what it is all about. Hashmap is a very popular data structure and was found useful for solving many problems due to O(1) time complexity for both get and put operations.

## 1, What is the need for Hashmap data structure? What problem does it solve?
When we have many objects and if we want to search for a particular object among them, 
How to search??

(Say we have 100 Student objects and we want to search Student having Roll No. 35, how to do that?)

We pick one object and see, this is the object we are looking for? No. 
Pick the next object and check again. Repeat the steps until we found the object.
Imagine the time it will take???

The time it will take to search for a particular object will be even high if the total objects are more.
This is where hashmap will come into the picture.

_Hashmap arranges the objects in such a way, that searching any object in hashmap will be done in almost O(1) complexity._


How arranging items in a particular way can make searching faster. Let's see with an example,

Ms. Khyati is working for XYZ Computers in Bangalore and for a work assignment, she has to relocate to Pune for 1 month.
Khyati noted down important house items to carry for 1 month and started packing as shown below,
She packed all items randomly in 2 boxes.
![whatIsHashmap](https://user-images.githubusercontent.com/59278166/166128881-9c9c5c13-63eb-4672-86a8-76f305a59ac3.png)

After reaching Pune, before unpacking any item, She got a call from the office to report as soon as possible. Khyati wants to apply hair oil before going to the office, but which box contains hair oil??

Now Khyati started searching for "hair oil" in Box 1 and she wasn't able to find it there.
She started searching in Box 2 and she found it there.

As there were only 2 boxes, she was able to find hair oil in 10 minutes, What if there were 50 boxes filled with house items. The time it will take for searching hair oil will be much more.

If Khyati had applied some smartness while packing items, then searching can be made faster.
If items are distributed across several boxes based on their type like,
Kitchen items in one box,  Liquid items in one box, Electronic items in one box.
Then the time it will take to search for any particular item will be very less.

Now, If she needs hair oil, She can directly look into the Liquid item box and discard looking into other boxes.

So, arranging data in a particular way can make searching very fast. Hashmap exactly does the same thing.

_Whenever any object is placed inside a hashmap, It doesn't put into it blindly, instead, it puts data in such a way that, searching for data can be done very easily._


