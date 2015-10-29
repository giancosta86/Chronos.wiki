Entity queues are paramount in simulations, and Chronos supports them extensively.

Queues belong to the global scope, but in their own namespace, accessible via the queue manipulation instructions.

To create a queue, use one of the following global statements before any event or procedure:

  * **queue** queueName **fifo**; *//creates a FIFO queue*
  * **queue** queueName **lifo**; *//creates a LIFO queue*
  * **queue** queueName **sorted by** propertyName **asc**; *//sorted in ascending order. The default if the sort order is omitted*
  * **queue** queueName **sorted by** propertyName **desc**; *//sorted in descending order*

The last 2 statements both define a **sorted** queue - that is, a queue whose elements are sorted according to a given attribute (for example, the property *title* in a queue of *book* entities)


Given any type of queue, the related operations are fairly straightforward:

```
//The type of the queue (in this case, "fifo") does not alter the syntax of queue operations
queue myQueue fifo;

event start {
  create book;
  title(book) := "Chronos - Reference guide";

  create anotherBook;
  title(anotherBook) := "Chronos IDE - User guide";

  insert book into myQueue;
  insert anotherBook into myQueue;

  assert not isEmpty(myQueue);

  firstBookFound := get first from myQueue;
  println firstBookFound;

  secondBookFound := get first from myQueue;
  println secondBookFound;

  assert isEmpty(myQueue);

  insert book into myQueue;

  //Removes the entity from the book, whatever its position
  remove book from myQueue;

  if isEmpty(myQueue) {
    println "The queue is now empty!";
  }

  destroy book;
  destroy anotherBook;
}
```

There are 2 important aspects to take into account when dealing with sorted queues:

  * queues are *dynamically typed*: when you add an entity to a sorted queue, it is only required that such entity contains the *property* on which the queue is based - for example, if a queue is sorted by *title*, you could add both *book* and *film* objects, provided they both have a *title* property.

  * For performance reasons, items are sorted *when added to the queue*: consequently, you should *not* alter the property on which the queue is based, at least as long as the entity is in the queue - otherwise, the correct order cannot be ensured.