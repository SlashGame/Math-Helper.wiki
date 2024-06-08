# Array Helper
Provides extension methods for arrays to perform operations such as foreach with index, shuffle, swap, min, and max.

---
## delegate
### DoSomethingAction\<T>
    public delegate void DoSomethingAction<T>(ref T item, params int[] index)
Represents a method that performs an action on an element within a collection,
providing both the element and its corresponding indices.

**Typeparam**
| Name | Description |
|--|--|
| T | The type of the elements in the collection. |

**Param**
| Name | Description |
|--|--|
| item | A reference to the element on which the action is performed. |
| index | The indices that represent the position of the element within the collection. For multi-dimensional arrays, all indices are provided as a params array. |

## Function 
### Foreach\<T>
    public static void Foreach<T>(this T[] array, DoSomethingAction<T> action)
    public static void Foreach<T>(this T[] array, DoSomethingAction<T> action, int min, int max)
    public static void Foreach<T>(this T[,] array, DoSomethingAction<T> action)
    public static void Foreach<T>(this T[,] array, DoSomethingAction<T> action, Vector2Int min, Vector2Int max)
    public static void Foreach<T>(this T[,] array, DoSomethingAction<T> action, int minx, int miny, int maxx, int maxy)
    public static void Foreach<T>(this T[,,] array, DoSomethingAction<T> action)
    public static void Foreach<T>(this T[,,] array, DoSomethingAction<T> action, Vector3Int min, Vector3Int max)
    public static void Foreach<T>(this T[,,] array, DoSomethingAction<T> action, int minx, int miny, int minz, int maxx, int maxy, int maxz)
Iterates through an array with index.

**Typeparam**
| Name | Description |
|--|--|
| T | The type of the elements in the array. |

**Param**
| Name | Description |
|--|--|
| array | The array to iterate through. |
| action | The action to perform on each element. |
| min | The starting index (include). |
| max | The ending index (excludes). |
| minx | The starting index for the first dimension (include). |
| miny | The starting index for the second dimension (include). |
| minz | The starting index for the third dimension (include). |
| maxx | The ending index for the first dimension (excludes). |
| maxy | The ending index for the second dimension (excludes). |
| maxz | The ending index for the third dimension (excludes). |

---
### Shuffle\<T>
    public static void Shuffle<T>(this T[] array)
    public static void Shuffle<T>(this T[,] array) 
    public static void Shuffle<T>(this T[,,] array)
Shuffles the elements of the array.

**Typeparam**
| Name | Description |
|--|--|
| T | The type of the elements in the array. |

**Param**
| Name | Description |
|--|--|
| array | The array to shuffle. |

---
### Swap\<T>
    public static void Swap<T>(this T[] array, int a, int b) 
    public static void Swap<T>(this T[,] array, Vector2Int a, Vector2Int b) 
    public static void Swap<T>(this T[,] array, int ax, int ay, int bx, int by) 
    public static void Swap<T>(this T[,,] array, Vector3Int a, Vector3Int b) 
    public static void Swap<T>(this T[,,] array, int ax, int ay, int az, int bx, int by, int bz)
Swaps two elements in the array.

**Typeparam**
| Name | Description |
|--|--|
| T | The type of the elements in the array. |

**Param**
| Name | Description |
|--|--|
| array | The array containing the elements to swap. |
| a | The index of the first element. |
| b | The index of the second element. |
| ax | The first dimension index of the first element. |
| ay | The second dimension index of the first element. |
| az | The third dimension index of the first element. |
| bx | The first dimension index of the second element. |
| by | The second dimension index of the second element. |
| bz | The third dimension index of the second element. |

---
### Min\<T>
    public static T Min<T>(this T[] array) where T : System.IComparable<T> 
    public static T Min<T>(this T[] array, int start, int end) where T : System.IComparable<T> 
    public static T Min<T>(this T[,] array) where T : System.IComparable<T> 
    public static T Min<T>(this T[,] array, Vector2Int start, Vector2Int end) where T : System.IComparable<T> 
    public static T Min<T>(this T[,] array, int startx, int starty, int endx, int endy) where T : System.IComparable<T> 
    public static T Min<T>(this T[,,] array) where T : System.IComparable<T> 
    public static T Min<T>(this T[,,] array, Vector3Int start, Vector3Int end) where T : System.IComparable<T> 
    public static T Min<T>(this T[,,] array, int startx, int starty, int startz, int endx, int endy, int endz) where T : System.IComparable<T> 
Finds the minimum element in an array.

**Typeparam**
| Name | Description |
|--|--|
| T | The type of the elements in the array. |

**Param**
| Name | Description |
|--|--|
| array | The array to search. |
| start | The starting index(include). |
| end | The ending index (excludes). |
| startx | The starting index for the first dimension (include). |
| starty | The starting index for the second dimension (include). |
| startz | The starting index for the third dimension (include). |
| endx | The ending index for the first dimension (excludes). |
| endy | The ending index for the second dimension (excludes). |
| endz | The ending index for the third dimension (excludes). |

**Return**

The minimum element in the array.

---
### Max\<T>
    public static T Max<T>(this T[] array) where T : System.IComparable<T> 
    public static T Max<T>(this T[] array, int start, int end) where T : System.IComparable<T> 
    public static T Max<T>(this T[,] array) where T : System.IComparable<T> 
    public static T Max<T>(this T[,] array, Vector2Int start, Vector2Int end) where T : System.IComparable<T> 
    public static T Max<T>(this T[,] array, int startx, int starty, int endx, int endy) where T : System.IComparable<T> 
    public static T Max<T>(this T[,,] array) where T : System.IComparable<T> 
    public static T Max<T>(this T[,,] array, Vector3Int start, Vector3Int end) where T : System.IComparable<T> 
    public static T Max<T>(this T[,,] array, int startx, int starty, int startz, int endx, int endy, int endz) where T : System.IComparable<T> 
Finds the maximum element in an array.

**Typeparam**
| Name | Description |
|--|--|
| T | The type of the elements in the array. |

**Param**
| Name | Description |
|--|--|
| array | The array to search. |
| start | The starting index(include). |
| end | The ending index (excludes). |
| startx | The starting index for the first dimension (include). |
| starty | The starting index for the second dimension (include). |
| startz | The starting index for the third dimension (include). |
| endx | The ending index for the first dimension (excludes). |
| endy | The ending index for the second dimension (excludes). |
| endz | The ending index for the third dimension (excludes). |

**Return**

The maximum element in the array.