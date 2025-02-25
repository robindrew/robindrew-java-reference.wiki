There are three major collection types in Java:
* List
* Set
* Map

# List
A list is essentially an object representation of a primitive array. There are various implementations, but they are generally a lot more useful than using primitive arrays directly. The most obvious feature is that most list implementations can grow (or shrink) in size, but this is just the begininning.

### ArrayList
The ArrayList implementation is by far the most commonly used and is backed by an array. As elements are added, a new array is allocated and the contents copied.
* **Efficient**: add() or remove() from the **end** of the list. Calling get() and set() by index.
* <code style="text-color:blue">**Inefficient**</code>: Adding to or removing from arbitrary positions in the list, particularly near the head are expensive operations. Ideally always add and remove from the end of the list.

### LinkedList
The LinkedList implementation is backed by a linked list of objects. It is notable that it is efficient to add or remove elements from the beginning or end, or during iteration unlike the ArrayList.
* Warning: Index based operations like get(int index) and set(int index) are generally expensive operations.

# Set

# Map
