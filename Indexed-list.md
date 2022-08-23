*This presentation is also available as [slides](https://github.com/loco-philippe/Environmental-Sensing/blob/main/documentation/Ilist_principles.pdf)*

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

The Ilist Object deal with the structure of data and not their values. 

Many properties are linked to this structure. They allow for example to transform this data into indexed matrices of different dimensions (e.g. Xarray
object to perform statistical processing) or to store them in formats without data duplication (e.g. json, bytes).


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

**Ilist definition**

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

When the Ilist is full, it can then be transformed into a matrix with one dimension for each primary index.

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
