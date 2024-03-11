* * * * * * * * StringBuffer * * * * * * * * 

>String Buffer is a class modification used in Java to add more functionality to the strings by giving characteristics like mutability. 

 StringBuffer has four defined constructors are as follows:

 StringBuffer(): This creates an empty string buffer with no characteristics with 16 characters’ capacity.
 StringBuffer(CharSequence chars): It creates a StringBuffer containing the same characters as the specified CharSequence.
 StringBuffer(int size): This constructs a StringBuffer with no characters with a specified initial capacity.
 StringBuffer(String str): It creates a StringBuffer object with an initially specified string.

 Methods of StringBuffer

Length () and capacity(): The current length of a StringBuffer can be found with the help of length() method while to find the total capacity, we use capacity() method.

append(): The append() method is used to concatenate the string with other or similar data types. We can append strings, numbers, and objects to a string using this method.

Insert (): This method is used to insert one string into another string.

charAt(): This method is used to find the value of a single character in a StringBuffer.


* * * * * * * *  StringBuilder * * * * * * * * 

> StringBuilder in Java is a sequence of mutable characters. 

> StringBuilder provides an alternate class to make strings that can be modified as we know that strings are immutable.

> It is very similar to StringBuffer, but where these two differ is in the synchronization. 

> StringBuilder is not synchronized, which in turn means it is not thread-safe.

 StringBuilder also has four defined constructors as follows:

StringBuilder(): It creates an empty StringBuilder with a room for 16 characters.

StringBuilder(int size): It makes an empty string with a specified size.

StringBuilder(CharSequence seq): It creates a StringBuilder containing the same characters as the specified CharSequence.

StringBuilder(String str): Creates a String Builder object with an initially specified string str.

methods we can use on StringBuilders:

append(): This method is used when you want to append something to the string whether it is a string or a number or an object.

Replace (): If you’re going to replace a string of characters from another set of characters, you can use the replace() method.

Substring (): If you’re going to get a portion of a string you can obtain it by using the substring() method.

* * * * When to use StringBuffer and StringBuilder * * * *

> StringBuffer is a thread-safe implementation and therefore slower than the StringBuilder.

  > In single-threaded programs, we can take of the StringBuilder. Yet, the performance gain of StringBuilder over StringBuffer may be too small to 
    justify 

  >replacing it everywhere. It’s always a good idea to profile the application and understand its runtime performance characteristics before doing any 
  kind of work to replace one implementation with another.

  > StringBuffer is thread-safe, meaning it's designed to be used in multi-threaded environments where multiple threads might be accessing or modifying 
   it  concurrently.

  > Because of its thread safety, StringBuffer operations tend to be slower compared to StringBuilder.

  > It's synchronized, which means its methods are inherently thread-safe, but this synchronization overhead can lead to performance penalties.

  > Generally, you should use StringBuffer when you need to ensure thread safety or when you're working in a multi-threaded environment.

  > StringBuilder is not thread-safe, making it faster than StringBuffer.

  > It's more efficient in single-threaded scenarios because it doesn't have the synchronization overhead of StringBuffer.

  > StringBuilder is generally preferred in situations where you're working in a single-threaded environment or where you're sure that concurrent access 
   won't be an issue.

