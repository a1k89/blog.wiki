### Prepare
* ios applications (swift) with `realm`
* Django with postgres on back-end side
* We want to provide full offline work (now it's work by default) and synchronize offline data via all account devices

### Problems
* Which algorithm?
* How to resolve: 
  * We have 2 devices for current user
  * Device A work offline
  * Device B work offline
  * Both devices got online and start synchronization

### Thinking about
* We must to split our work:
    * Realm-part (swift)
    * Back-end part (python/django)

### Thinking about mobile part
## Plan A:
