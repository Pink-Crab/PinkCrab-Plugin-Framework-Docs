---
description: >-
  The PinkCrab Collection with a selection of utility traits that can be used to
  create custom collections.
---

## Collection Class Documentation
*Pages*
* [Collection](index.md)
* [Typed Collections](Typed_Collections.md)
* [Traits](Traits.md)
    * [Sequence](Trait_sequence.md)
    * [Indexed](Trait_indexed.md)
    * [Is_Iterable](Trait_is_iterable.md)
    * [Is_JsonSerializable](Trait_jsonserializable.md)
    * [Has_Array_Access](Trait_has_arrayaccess.md)

***

# Traits

### Sequence 

> PinkCrab\Collection\Traits\Sequence

This provides additional methods, for working with your collection as a sequence of values. 

* [reverse\(\)](Trait_sequence.md#sequencereverse)
* [reversed\(\)](Trait_sequence.md#sequencereversed)
* [rotate\(\)](Trait_sequence.md#sequencerotate)
* [first\(\)](Trait_sequence.md#sequencefirst)
* [last\(\)](Trait_sequence.md#sequencelast)
* [sum\(\)](Trait_sequence.md#sequencesum)

### Indexed

> PinkCrab\Collection\Traits\Indexed

This provides additional methods for using the collection as a key =&gt; value data store. Still uses an array under the hood, so only alphanumerical values can be used as keys.

* [has\(\)](Trait_indexed.md#indexedhas)
* [get\(\)](Trait_indexed.md#indexedget)
* [set\(\)](Trait_indexed.md#indexedset)
* [find\(\)](Trait_indexed.md#indexedfind)
* [remove\(\)](Trait_indexed.md#indexedremove)

### Has_ArrayAccess

> PinkCrab\Collection\Traits\Has_ArrayAccess

Combined with the ArrayAccess interface, this will give full array access to the collection.

* [offsetSet\(\)](Trait_has_arrayaccess.md#offsetset-offset-value-)
* [offsetExists\(\)](Trait_has_arrayaccess.md#offsetexists-offset-)
* [offsetUnset\(\)](Trait_has_arrayaccess.md#offsetunset-offset-)
* [offsetGet\(\)](Trait_has_arrayaccess.md#offsetget-offset-)

### Is_Iterable

> PinkCrab\Collection\Traits\Is_Iterable

Combined with the Iterable interface, this allow while and foreach loops to be proformed on the collection.

* [rewind\(\)](Trait_is_iterable.md#rewind)
* [current\(\)](Trait_is_iterable.md#current)
* [key\(\)](Trait_is_iterable.md#key)
* [next\(\)](Trait_is_iterable.md#next)
* [valid\(\)](Trait_is_iterable.md#valid)

