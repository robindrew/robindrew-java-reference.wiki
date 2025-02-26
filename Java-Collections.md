There are three major [Collection](https://docs.oracle.com/en/java/javase/21/docs/api/java.base/java/util/Collection.html) types in Java:
* [List](#list)
* [Set](#set)
* [Map](#map)

# List
A [List](https://docs.oracle.com/en/java/javase/21/docs/api/java.base/java/util/List.html) is essentially an object representation of a primitive array. There are various implementations, but they are generally a lot more useful than using primitive arrays directly. The most obvious feature is that most list implementations can grow (or shrink) in size, but this is just the begininning.

### ArrayList
The [ArrayList](https://docs.oracle.com/en/java/javase/21/docs/api/java.base/java/util/ArrayList.html) implementation is by far the most commonly used and is backed by an array. As elements are added, a new larger array is allocated as necessary and the contents copied.
* **`Efficient`**: Calling `add()` or `remove()` from the **end** of the list. Calling `get()` and `set()` by <b>index</b>.
* **`Inefficient`**: Adding to or removing from arbitrary positions in the list, particularly near the head are expensive operations. Ideally always add and remove from the end of the list.

```java
List<String> list = new ArrayList<>();
list.add("first");
list.add("second");
list.add("third");

// Calls to get() and set() by index is very fast regardless of list size - O(1)
String third = list.get(2);
list.set(0, "Zero");

// Calls to add() and remove() from the end of the list is very fast - O(1)
list.add("fourth");
list.remove(list.size()-1);

// Calls to add() and remove() from the beginning of the list is very slow - O(N)
list.add(0, "Number");
list.remove(0);
```

### LinkedList
The [LinkedList](https://docs.oracle.com/en/java/javase/21/docs/api/java.base/java/util/LinkedList.html) implementation is backed by a linked list of objects.
* **`Efficient`**: Calling `add()` or `remove()` from the **beginning** or **end** of the list. Also adding or removing during iteration.
* **`Inefficient`**: Index based operations like `get()` and `set()` are generally expensive operations.

# Set
A [Set](https://docs.oracle.com/en/java/javase/21/docs/api/java.base/java/util/Set.html) is a collection of _unique_ objects of the same type. Attempts to add a duplicate element will fail (without an error).

### HashSet
The [HashSet](https://docs.oracle.com/en/java/javase/21/docs/api/java.base/java/util/HashSet.html) implementation is backed by a [HashMap](https://docs.oracle.com/en/java/javase/21/docs/api/java.base/java/util/HashMap.html) internally. It important to note that elements are not ordered in any way.

### LinkedHashSet
The [LinkedHashSet](https://docs.oracle.com/en/java/javase/21/docs/api/java.base/java/util/LinkedHashSet.html) implementation is backed by a [LinkedHashMap](https://docs.oracle.com/en/java/javase/21/docs/api/java.base/java/util/LinkedHashMap.html) internally. It important to note that elements are not ordered in any way.




# Map
