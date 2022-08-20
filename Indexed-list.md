# What is the Ilist Object ?

The Ilist Object (Indexed List) is a combination of a list of values (indexed values) 
and a list of properties (index) that describe it.

For example, csv file, log, measurement are indexed lists.

*Note : indexed values and index values can be every kind of object (not only textual or numerical)*.

<img src="
![image](https://loco-philippe.github.io/ES/ilist_ilist.png" width="500">

In the example below, the set of data is scores of students and the properties are the name,
 the age and the subject.

<img src="https://loco-philippe.github.io/ES/ilist_example.png" width="500">

The Ilist Object has many properties and can be converted into a matrix (e.g. Xarray
object to perform statistical processing) or into several formats (e.g. json, csv, bytes).

```python
In [21]: example = Ilist.Iedic({'score'   : [10, 12, 15]}, 
    ...:                       {'name'    : ['paul', 'lea', 'lea'],
    ...:                        'age'     : [16, 15, 15],
    ...:                        'subject' : ['math', 'math', 'english']})

In [22]: example.to_xarray(fillvalue=math.nan)
Out[22]: 
<xarray.DataArray 'Ilist' (name: 2, subject: 2)>
array([[15., 12.],
       [nan, 10.]])
Coordinates:
  * name     (name) <U4 'lea' 'paul'
    age      (name) int32 15 16
  * subject  (subject) <U7 'english' 'math'

In [23]: example.json()
Out[23]: 
{'order': ['name', 'age', 'subject'],
 'name': ['paul', 'lea'],
 'age': [16, 15],
 'subject': ['math', 'english'],
 'score': [10, 12, 15],
 'index': [[0, 1, 1], [0, 1, 1], [0, 0, 1]]}
```

The Ilist data model includes two levels :
    
- external level (user data)
- internal level (key data)

<img src="https://loco-philippe.github.io/ES/ilist_data_structure.png" width="500">

- the user data (extval, extidx) can be everything,
- the internal data (ival, iidx) are integers, which makes the processing to be performed
 much simpler
- the index user data (extidx) are dynamic to reduce the size of data.

---
# Index properties

## Index categories

Indexes can be characterized according to the link between external values and internal keys :
    
- complete index : one internal key for one external values
- unique index : one internal key for all external values 
- mixte index : index not complete and not unique

<img src="https://loco-philippe.github.io/ES/ilist_index_category.png" width="600">

## Index relationships

An index can also be characterized based on relationships with another index

There are 4 relationships categories :

- coupled : an index is coupled to another if there is a 1-to-1 correspondence between values
- derived : an index is derived from another if there is a 1-to-n correspondence between values
- crossed : two indexes are crossed if there is a correspondence between all values
- linked  : if two indexes are not coupled, derived or crossed

<img src="https://loco-philippe.github.io/ES/ilist_link_category.png" width="800">

If one index is complete, all the indexes are derived from it.<br>
If one index is unique, it is derived from all indexes.<br>
If A is derived from B and B is derived from C, A is derived from C.<br> 
If A is coupled from B, all the relationships with other indexes are identical.    

The indicated ratio is defined to measure the 'proximity' between to indexes. The value is 
between 0% (the indexes are dependant - coupled or derived) and 100% (the indexes are independant : 
crossed or linked).

## Global properties

**Index definition**

- An index is derived if it’s derived from at least one other index
- An index is coupled if it’s coupled from at least one other index
- An Index is primary if it’s not coupled, not derived and not unique

**IndexSet definition**

- Dimension : number of primary indexes
- Full : An indexSet is full if all the primary indexes are crossed with each 
other primary index
- Complete : An indexSet is complete if all the non coupled indexes are crossed 
with each other non coupled index

**Properties**

- A derived or coupled index is derived or coupled from a single primary index
- The number of values of a full indexset is the product of the primary indexes lenght
- A full indexSet is complete
- A full IndexSet can be transformed in a Matrix with the dimension of the indexset
- A complete Indexset can be expressed in a flat list of values (without detailed indexes)

##Canonical format

These properties allow to build a canonical format :
    
<img src="https://loco-philippe.github.io/ES/ilist_canonical.png" width="600">
   
In the example below, 3 columns are linked (Full name, Course, Examen),
3 columns are derived (First name, Last name, Group), 1 column is coupled (Surname),
1 column is unique (Year).

<img src="https://loco-philippe.github.io/ES/ilist_index.png" width="800">

## Functions

The index properties can be used to modify an indexset in particular to transform an 
Ilist object into a matrix of chosen dimension    

<img src="https://loco-philippe.github.io/ES/ilist_functions.png" width="700">

If an index is not primary, index values can be calculated from primary indexes.
This property is very usefull if new values have to be added to the Ilist, for example,
if we decide to have all the combinations of primary indexes.

In the example below (only Anne White), the 'full' method generates missing data for all 
combinations of primary indexes fullname, course and examen.

<img src="https://loco-philippe.github.io/ES/ilist_full.png" width="800">

## Matrix generation process

The process to transform an Ilist in a matrix is as follow :

<img src="https://loco-philippe.github.io/ES/ilist_process.png" width="800">

When the Ilist is full, it can then be transformed into a matrix with one dimension
 for each primary index. If the dimension required is lower than Ilist dimension, 
 the function to_xarray merge the indexes with the lowest coupling rate. 

In the example below (dimmax = 2), a new index 'course-full name' is created.
So 'course' and 'full name' become derived from the new index and the dimension 
now becomes 2 :

```python
In [42]: il.to_xarray(fillvalue=math.nan)
Out[42]: 
<xarray.DataArray 'Ilist' (full name: 4, course: 3, examen: 3)>
array([[[nan, 10., 12.],
        [11., 13., 15.],
        [nan, nan, nan]],

       [[ 2.,  4., nan],
        [nan, nan, nan],
        [nan, 18., 17.]],

       [[ 6., nan, nan],
        [nan, nan, nan],
        [nan, nan, 18.]],

       [[nan,  8., nan],
        [15., nan, nan],
        [nan, nan, nan]]])
Coordinates:
    first name  (full name) <U8 'Anne' 'Camille' 'Philippe' 'Philippe'
    last name   (full name) <U5 'White' 'Red' 'Black' 'White'
  * full name   (full name) <U14 'Anne White' 'Camille Red' ... 'Philippe White'
    surname     (full name) <U10 'skyler' 'saul' 'gus' 'heisenberg'
    group       (full name) <U3 'gr1' 'gr3' 'gr3' 'gr2'
  * course      (course) <U8 'english' 'math' 'software'
  * examen      (examen) <U2 't1' 't2' 't3'

In [43]: il.to_xarray(dimmax=2, fillvalue=math.nan)
Out[43]: 
<xarray.DataArray 'Ilist' (examen: 3, ["course", "full name"]: 8)>
array([[11., 15., nan, nan,  2.,  6., nan, nan],
       [13., nan, 10.,  8.,  4., nan, 18., nan],
       [15., nan, 12., nan, nan, nan, 17., 18.]])
Coordinates:
    first name               (["course", "full name"]) <U8 'Anne' ... 'Philippe'
    last name                (["course", "full name"]) <U5 'White' ... 'Black'
    full name                (["course", "full name"]) <U14 'Anne White' ... ...
    surname                  (["course", "full name"]) <U10 'skyler' ... 'gus'
    group                    (["course", "full name"]) <U3 'gr1' 'gr2' ... 'gr3'
    course                   (["course", "full name"]) <U8 'math' ... 'software'
  * examen                   (examen) <U2 't1' 't2' 't3'
  * ["course", "full name"]  (["course", "full name"]) <U6 '(0, 0)' ... '(2, 3)'
```
---
# Aggregation process

One of the properties of Ilist object is to be able to index any type of objects and 
in particular Ilist objects. This indexing can be recursive, which makes it possible 
to preserve the integrity of the data.

A 'merge' method transform the Ilist object thus aggregated 
into a flat Ilist object.

<img src="https://loco-philippe.github.io/ES/ilist_aggregation.png" width="800">

In the example below, an Ilist object is build for each person.
These Ilist objects are then assembled into a summary object which can be 
disassembled by the function 'merge'.

<img src="https://loco-philippe.github.io/ES/ilist_merge.png" width="800">

---
# data representation

## format

Several formats are available to share or store Ilist :
    
<img src="https://loco-philippe.github.io/ES/ilist_format.png" width="600">
    
    
## Ilist size

A list of values (e.g. ['Paul', 'John', 'Marie', 'John']) is represented in an indexed list by :
    
- a list of different values (e.g. ['Paul', 'John', 'Marie'])
- a list of index (e.g. [0, 1, 2, 1])

This representation is similar to Pandas categorical's type.

In term of data volume, there is no duplication (gain) but the index list is added (loss). 
The graph below shows the size difference between simple list and indexed list.

<img src="https://loco-philippe.github.io/ES/ilist_size2.png" width="800">

--- 
