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
* How to sync media? (photo/audio/video/files)? iCloud?

### Thinking about
* We must to split our work:
    * Realm-part (swift)
    * Back-end part (python/django)
* Server: is our **single place of truth**

### Thinking about mobile part
#### Plan A:
1. Add to all models field `is_synced (bool)`. 
2. On create: `is_synced=false`
3. When we change model set `is_synced=false`
4. Run service and collect all no-synced models and send it to server
5. Get response from server and update our models. Set `is_synced=true`.
6. We must to update all models or create new (if not exist in our database)
7. We must provide full background async task
8. For full control **send to server model-by-model**. Send one - update. Send the next one - update

#### Plan B:
1. We create separate model `SyncModel`
2. We write a `service` which observe all models
3. When something happen (update/create) we write on `SyncModel`: `modelType + identifier`
4. Create some trigger(?) to run synchronization our `SyncModel`
5. For full control: **send to server model-by-model**
6. Run service on every application start

#### Plan C (Plan B mixin):
1. Create `SyncService`
2. Register models to observe in `SyncService`
3. When something change in model (create/update) we send our model to server `immediately`
4. If error or something else mark our model in `SyncModel` (from `Plan B`) and synchronize `SyncModel` in the future
