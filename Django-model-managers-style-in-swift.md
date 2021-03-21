#### Prepare
* I like Django and Django Managers
* I have a `ios` project (swift)
* I want to have managers for my realm models

#### Solution
1. For example, we have a `Task` model:
```swift

enum TaskStatus: String, CaseIterable {
    case close = "close"
    case open = "open"
}

class Task: Object {
    @objc dynamic var _id: ObjectId = ObjectId.generate()
    @objc dynamic var _partition: String = ""
    @objc dynamic var name: String = ""
    @objc dynamic var owner: String?
    @objc dynamic var status: String = ""
    override static func primaryKey() -> String? {
        return "_id"
    }
    
    var statusEnum: TaskStatus {
        get {
            return TaskStatus(rawValue: status) ?? .open
        }
        set {
            status = newValue.rawValue
        }
    }
    
    convenience init(partition: String, name: String) {
        self.init()
        self._partition = partition
        self.name = name
    }
}

```