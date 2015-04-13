# PyDucker Parameter Annotation
_Note this is only required if you want to type check your program._

PyDucker relies on user-entered typing on parameters for functions and classes to enable type checking. 

They follow the following standard:
`@varName:varType` for the function `def function(varName):`


This will work for any types. _There are a few special rules though._

The special rules are for multiple variables of the same name or lists, tuples and dictionaries. 

* For variables of the same type it is done as `@varNameOne,varNameTwo,...,varNameN:varType`
* Lists of homogeneous types: `@listName:[*]listType[*]` where there should be at least one * at the beginning or end. 
* Lists of non-homogeneous types: `@listName:*`
* Dictionaries: `@dictName:[**]keyType:valueType[**]`
* Tupes: `@varName:[^]tupleType[^]`