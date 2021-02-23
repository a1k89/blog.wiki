### Introduction
Imagine, you have a `table view cell` in swift with `Realm` database and you want to `reorder` cell with minimum database updates

### Problems
* How to calculate new position of cell?
* How to call some method to save position without `update` other cells?

### Short
* Each item have `position` property (Float)
* We started move
* When we finished calculate `avarege` between `top` and `bottom` cell `position`
* Update `position` property only 1 `item`

Mark: 
* We must handler `top` and `bottom` situations (when we not have any cell on top or bottom)

### Job
In this article I use to `swift + realm` as example. Yo may to use scheme in another languages.