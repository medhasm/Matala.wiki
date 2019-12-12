* initFromFile(String file): Init a new collection of functions from a file.

  ### IOException if the file does not exists of unreadable (wrong format).
* saveToFile(String file):  write a new collection of functions to a file.
   ### IOException if the file is not writable.
* drawFunctions : Draws all the functions in the collection in a GUI window using the
  given parameters for the GUI windo and the range & resolution.
### the given parameters is:
1. width - the width of the window - in pixels
2. height - the height of the window - in pixels
3. rx - the range of the horizontal axis
4. ry - the range of the vertical axis
5. resolution - the number of samples with in rx: the X_step = rx/resulution

* drawFunctions(String json_file): Draws all the functions in the collection in a GUI window using the given JSON file.
* size - returns the number of elements in this list.
* isEmpty - returns true if this list contains no elements.
* contains -returns true if this list contains the specified element.
* iterator - returns an iterator over the elements in this list in proper sequence.
* toArray - returns an array containing all of the elements in this list in proper sequence.
* toArray(T[] a) - returns an array containing all of the elements in this list in proper sequence.
* add - Appends the specified element to the end of this list.
* remove - removes the first occurrence of the specified element from this list, if it is present.
* containsAll - returns true if this collection contains all of the elements in the specified collection.
* addAll - appends all of the elements in the specified collection to the end of the list.
* removeAll - removes from the list all of its elements that are contained in the given collection.
* retainAll - retains only the elements in the list that are contained in the given collection.
* clear - Removes all elemets from the list.

