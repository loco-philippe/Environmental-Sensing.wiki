# What is the ESValue Object ?

The ESValue is a class dedicated to structured data (such as dates, location or
measurable properties) and groups common properties and concepts  :

- each ESValue can have three levels of representation : textual, simplified and complete
- ESValue has common function (getters, setters, boundary, conversion, export)
- each ESValue can have additional function or attribute

<img src="https://loco-philippe.github.io/ES/ESValue_common.png" width="800">

ESValue is build around two attributes :

- 'name' which is a simple String
- 'value' which corresponds to a more or less complex object :

    - DatationValue : value is a TimeSlot Object which represent a set of time intervals
    - LocationValue : value is a Shapely Geometry which represent a set of polygons
    - PropertyValue : value is a simple dictionary which specifies all the characteristics of a property
    - NamedValue    : value can be any simple value
    - ExternValue   : value can be any object

<img src="https://loco-philippe.github.io/ES/ESValue_class.png" width="800">
