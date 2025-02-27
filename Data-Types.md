In Java, data types can be divided in to three categories:

* Primitives
* Arrays
* Objects

## Primitives
There are eight primitive data types in Java.

| Primitive | Size | Description |
| ------- | ------- | ------- |
| byte    | 1 byte  | A whole number in the range -128 to 127 |
| short   | 2 bytes | A whole number in the range -32,768 to 32,767 |
| int     | 4 bytes | A whole number in the range -2,147,483,648 to 2,147,483,647 |
| long    | 8 bytes | A whole number in the range -9,223,372,036,854,775,808 to 9,223,372,036,854,775,807 |
| boolean | 1 byte  | A boolean representing `true` or `false` |
| char    | 2 bytes | A character |
| float   | 4 bytes | A single-precision (IEEE 754) floating point number |
| double  | 8 bytes | A double-precision (IEEE 754) floating point number |

## Arrays
An array is a special type of object. It is a container for fixed number of elements of a specific type.
* An array can be of any **primitive** type or **Object** type
* The type of the array elements cannot be changed
* The length of an array cannot be changed
* The length of an array is a positive integer (in theory up to 2.1 billion, in practice limited to available JVM memory)
* An array can have up to 255 dimensions (although more than a single dimension is uncommon!)

### Common Operations
_Note that for streams, only int, long and double primitives are supported_

| Description | Code |
| -------- | ------- |
| Computes a hashcode for an array | `int Arrays.hashCode(*array)` |
| Computes equality of two arrays | `boolean Arrays.equals(*array1, *array2)` |
| Returns a string representation of an array | `String Arrays.toString(*array)` |
| Compares two arrays  | `int Arrays.compare(*array1, *array2)` |
| Sort an array | `void Arrays.parallelSort(*array)` |
| Returns a stream over an Object array | `<E> Stream<E> Arrays.stream(E[] array)` |
| Returns a stream over an int array | `IntStream Arrays.stream(int[] array)` |
| Returns a stream over an long array | `LongStream Arrays.stream(long[] array)` |
| Returns a stream over an double array | `DoubleStream Arrays.stream(double[] array)` |

\*array = any type of array, primitive or Object.

## Objects
An object is a data structure with a fixed set of fields. The object definition can be found in its [Class](https://docs.oracle.com/en/java/javase/21/docs/api/java.base/java/lang/Class.html). There are three types of Object:

| Type | Description |
| -------- | ------- |
| [Object](https://docs.oracle.com/en/java/javase/23/docs//api/java.base/java/lang/Object.html) | General purpose super type of all Objects |
| [Enum](https://docs.oracle.com/en/java/javase/23/docs//api/java.base/java/lang/Enum.html) | Special subtype of object to represent immutable enumerations |
| [Record](https://docs.oracle.com/en/java/javase/23/docs//api/java.base/java/lang/Record.html) | Special subtype of object to represent immutable records |

## Object Size Calculation
How can you calculate the size of a Java object?

### Primitives
Any Java book will include the relative sizes of each of the basic types in one of its early chapters.

```java
/** The number of bytes used to represent a byte. */
SIZE_OF_BYTE = 1;
/** The number of bytes used to represent a short. */
SIZE_OF_SHORT = 2;
/** The number of bytes used to represent an integer. */
SIZE_OF_INT = 4;
/** The number of bytes used to represent a long. */
SIZE_OF_LONG = 8;

/** The number of bytes used to represent a boolean. */
SIZE_OF_BOOLEAN = 1;
/** The number of bytes used to represent a char. */
SIZE_OF_CHAR = 2;
/** The number of bytes used to represent a float. */
SIZE_OF_FLOAT = 4;
/** The number of bytes used to represent a double. */
SIZE_OF_DOUBLE = 8;
```

### Objects
Knowing the size of primitives is essential to understanding the size of any instance of an object. There are also two other key sizes associated with objects, the base size of any object (including arrays), and the size of a null pointer (field or object array element):

```java
/** The number of bytes used to represent a pointer field (unassigned/null). */
SIZE_OF_NULL_POINTER = 4;
/** The number of bytes used to represent an object (with no fields). */
SIZE_OF_OBJECT_INSTANCE = 8;
```

### Rules
Object Rules:

* The base size of any object is 8 bytes.
* The total size of any object is always a multiple of 8 bytes (rounded up).

Field Rules:

* Each primitive field occupies the size of the primitive value it contains (1, 2, 4 or 8 bytes).
* Each object field occupies 4 bytes (if the field value is not null, it should be calculated as a separate object).

Array Rules:

* A primitive array occupies the base of 8 bytes, + 4 bytes for the length of the array, + the length multiplied by the size of the primitive.
* An object array occupies the base of 8 bytes, + 4 bytes for the length of the array, + the length multiplied by 4 bytes (the size of the null pointer).

### Compressed Pointers
It is helpful to note that from 32-bit to 64-bit, object references (for fields and arrays) double from 4 to 8 bytes, and the base object size doubles from 8 to 16 bytes. What is interesting however is how 64-bit compressed pointers reduce object references back to 4 bytes. They also reduce the base object size from 16 to 12 bytes. Overall compressed pointers provide a very significant reduction in memory usage compared to full 64-bit pointers.

### Basic Types
<table class="table">
<tr><th>Object</th><th>32-bit</th><th>64-bit**</th><th>64-bit</th></tr>
<tr><td>Object Field</td><td>4 bytes</td><td>4 bytes</td><td>8 bytes</td></tr>
<tr><td>Object Array Element</td><td>4 bytes</td><td>4 bytes</td><td>8 bytes</td></tr>
<tr><td>Object</td><td>8 bytes</td><td>16 bytes</td><td>16 bytes</td></tr>
<tr><td>Boolean</td><td>16 bytes</td><td>16 bytes</td><td>24 bytes</td></tr>
<tr><td>Byte</td><td>16 bytes</td><td>16 bytes</td><td>24 bytes</td></tr>
<tr><td>Short</td><td>16 bytes</td><td>16 bytes</td><td>24 bytes</td></tr>
<tr><td>Integer</td><td>16 bytes</td><td>16 bytes</td><td>24 bytes</td></tr>
<tr><td>Long</td><td>16 bytes</td><td>24 bytes</td><td>24 bytes</td></tr>
<tr><td>Float</td><td>16 bytes</td><td>16 bytes</td><td>24 bytes</td></tr>
<tr><td>Double</td><td>16 bytes</td><td>24 bytes</td><td>24 bytes</td></tr>
<tr><td>Currency</td><td colspan='3'>16 bytes</tr>
<tr><td>Date</td><td colspan='3'>&gt; 24 bytes</tr>
<tr><td>BigInteger</td><td colspan='3'>&gt; 56 bytes</tr>
<tr><td>BigDecimal</td><td colspan='3'>&gt; 144 bytes</tr>
<tr><td>Thread</td><td colspan='3'>&gt; 176 bytes</tr>
<tr><td>GregorianCalendar</td><td colspan='3'>&gt; 460 bytes</tr>
</table>

### Collections
<table class="table">
<tr><th>Object</th><th>32-bit</th><th>64-bit**</th><th>64-bit</th></tr>
<tr><td>ArrayList</td><td>40(+4) bytes</td><td>40(+4) bytes</td><td>64 (+8) bytes</td></tr>
<tr><td>LinkedList</td><td>48 (+24) bytes</td><td>48 (+24) bytes</td><td>80(+40) bytes</td></tr>
<tr><td>HashMap</td><td colspan='3'>120 (+32) bytes</td></tr>
<tr><td>HashSet</td><td colspan='3'>136 (+30) bytes</td></tr>
<tr><td>LinkedHashMap</td><td colspan='3'>160 (+32) bytes</td></tr>
<tr><td>LinkedHashSet</td><td colspan='3'>176 (+30) bytes</td></tr>
<tr><td>TreeMap</td><td colspan='3'>40 (+32) bytes</td></tr>
<tr><td>TreeSet</td><td colspan='3'>64 (+32) bytes</td></tr>
<tr><td>ConcurrentHashMap</td><td colspan='3'>1272 (+33) bytes</td></tr>
<tr><td>ConcurrentSkipListMap</td><td colspan='3'>104 (+36) bytes</td></tr>
<tr><td>CopyOnWriteArrayList</td><td colspan='3'>72 (+4) bytes</td></tr>
<tr><td>CopyOnWriteArraySet</td><td colspan='3'>88 (+4) bytes</td></tr>
<tr><td>ArrayBlockingQueue</td><td colspan='3'>144 (+4) bytes</td></tr>
<tr><td>LinkedBlockingQueue</td><td colspan='3'>200 (+216) bytes</td></tr>
</table>
