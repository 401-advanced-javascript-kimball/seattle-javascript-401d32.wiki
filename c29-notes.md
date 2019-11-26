# Building Complex React Apps

## Plan how your app is composed

- What is the purpose of my component?
  - Display Data?
  - Collect form data?
  - Fetching from an API

- Think of your app as a deck of cards.

# Hash-Maps

(Vinecio - Front Row 11/21 1PM)

In an interview, ask if you are to build it yourself or use the built-in implementation.

- C# .net - Dictionary Class
- JS - ??? - Implemented internally for object properties and key, value pairs.

Objects are hashmaps in JS:

`object['key'] = value;`

## References

- https://en.wikipedia.org/wiki/Hash_table
- Book: Cormen Algorithms - https://www.amazon.com/Introduction-Algorithms-3rd-MIT-Press/dp/0262033844

## Collisions

- Linear Probing - Use the next bucket
- Random Probing - 
- Separate Chaining - Attach a linked list to the bucket

## Load Factor

LF = Used Buckets / Total Buckets

Java default load factor is .75

Two factors to consider in O()

- Size of the input
- Size of the storage

In an interview use hash maps to...

- Count values
- Find Duplicates
- Keep track
- Lookup

# Analysis of Algorithm Efficency

Determine time 3 different ways

- Time in milliseconds
- Count the number of times each operation is executed
- Count the number of time the **Basic Operation** is executed

## Basic Operation

- The operation contributing the most to the total running time.

## Order of Growth

- For smaller *n* exponential growth algorithms may be of more value

## Worst Case, Best Case, and Average Case

- Worst
- Best
- Average
- Amortized

## Algebraic Series

