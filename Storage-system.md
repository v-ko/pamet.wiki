# Version control system
Pamet has a version control system (part of the Fusion submodule). It's used to track file changes for the purpuses of communicating them efficiently and managing state, e.g. undo/redo, auto-merging collaborative edits, synchronization between several devices (or users).

 Since the idea is very much centered around owning your data - file-system storage is a first-class citizen. The VCS is mainly present for tracking the changes and communicating them as stated above. To optimize this for the data most used by the app - we treat some files as collections of objects (canvases and md files) and others as blobs (basically everything else). For blobs that are tracked - we save only the content hash to the repo, and track its changes. And for app collections - we commit all content.

**It differs from git in that commits have random ids and content hashes depend only on the repo snapshot**. So changes to the previous nodes in the branch will not cause a hash change in the commit. But also hashes cannot be used as ids or for integrity checking of the chain-of-changes. This is the case because we want to be able to compact (squash) parts of branches without the need to rebase. Commits are made for every user action, and if we don't squash them this will quickly cause overhead on repo-load and device sync.
*There should be a reference to the auto-merge mechanism for real-time collaboration here*, so that the requirements for the VCS become clear, but for now you can look at the notes below.

## HashTree
The hash tree optimizes the content-hash compute time for the repo/store.

There was a question whether to add the folders as objects, so that we further normalize the tree, but that's too much complexity for little practical gain. Max 1-5k pages/collections per project for user is reasonable. 20k worst case. And for a string concat+ hash operation on commit time - that's not a deal breaker.

# Storage pattern for non-repo stores - config, router, etc.
Part of the app state (view model in MVVM) is derived from place other than the FDS (domain store/repo wrapper). E.g. some settings are stored in local storage for web. Or have some storage access class that can have arbitrary adapters (the user config can have a desktop-rest adapter or local-storage-api adapter). To avoid complex synchronization logic with the view model - we acess get/set methods for those instances in the facade/core of the app. So then in these facade methods - we do both the get/set update and then the view-model update. This way view-code (user actions) cannot touch the config or router or misc settings class, without going through the facade. And we dont need to worry about special mechanisms to update the view model. If those stores receive remote changes - e.g. the user changes the config file on disc, and the adapter picks that up - then the config class has a callback that should be connected to a service action to update the view-model.

## Storage persistence with async adapters
Most persistence APIs (REST, indexeddb, etc) have async operations. And for the sake of keeping the actions composable and synchronous (which avoids a lot of complexity with loading indication and failure handling), we want to have synchronous data stores wherever possible (for coupled view-state updates). That adds some memory overhead to keeping the data available, and adds the need for implementing a locking mechanism, or synchronization strategy.
Cases:
- The app instance owns the store and no other client can touch it - simply queue the save operation upon changes made to the cache and possibly ensure they block app close in order to finish.
- There's multiple tabs (app instances) but a single service worker - locking is possible on the service worker level for write ops, and changes have to be communicated.
- *unfinished*

# Change tracking in the PSM
The VCS adapter should accept signals from the configured pool of devices uf its webrtc,but

the domain store adapter can push deltas from local sources - like the fs detected ones, since they are considered user-level.

But the integration of the changes is handled by the PSM. Adapters are considered slaves, so the polling logic should be on the PSM side, so that it can coordinate the domain store adapter state (and not push changes back which were received by the domain store, because of FS deteced file changes).

# Storage format migrations

Pamet has evolved through multiple storage format versions. The migration system handles upgrading from legacy formats to the current version.

**Migration documentation**:
- [V2 to V3 Migration](migrations/v2-to-v3) - Legacy Misli (.misl) to JSON format
- [V3 to V4 Migration](migrations/v3-to-v4) - JSON to paginated format with proper IDs
- [V4 to V5 Migration](migrations/v4-to-v5) - Type unification, color roles, arrow restructuring

See the [Migration Manager implementation](https://github.com/v-ko/pamet/blob/desktop-integration/pamet/server/pamet/storage/migrations/manager.py) for details on the migration orchestration.


# Notes from the implementation work-log (TODO: rewrite/structure)
- Use cases relevant to the problem
  - Offline work and device sync
  - Inter-tab sync, desktop server sync
  - Sharing
  - Real-time collab
  - Undo/redo - not really, will be handled on the change-set level
  - Backups - not really, could use commits, but should be handled in a separate on-device (non-synced) service
  - Full change history retention - not really, should be on-device, non-synced. Again - possibly a separate service or part of the backup
  - Media sync
    * The fetch source can be swapped by intercepting the requests in a service worker. So the browser cache will be used naturally, while the source of the media can be swapped.


* Constraints/requirements
  - Possibly without accurate time sync for every node
  - Able to tollerate long offline periods and multiple changes (offline work)
  - Multi device multi-user state syncing with automatic conflict resolution. Data loss on conflict is acceptable and resolved on a node seniority principle
  * Worst case scenario merkle-tree hashing tests (200 changed hashes for 750char content leafs + 15000 unchanged content leafs to be recalculated into node-hashes) on "low-end mobile hardware" (chrome dev-tools throttling) take ~160ms. Therefore commit creation cannot be in the main-thread, but can be done on every commit

- Architecture overview:
  - User and service actions will produce changes to the state on each node.
    * Changes objects hold the delta between the old and new state of a leaf in the state tree. The granularity of the data held is on the level of element/page first-level properties (content/metadata/...)
  - Changes can be several per action and at the end of a top-level action (TLA) are aggregated into change-sets and a commit is produced for each of them by the indexdb repo adapter (the only local one).
    * Commit creation for the change-set is done asynchronously, since - 1. The crypto JS API is async, and 2. It's heavy computationally. So there's a copy of the state in a worker (possibly within the indexdb repo adapter) and it's there that change-sets are converted into commits with snapshot hashes.
    * The repo adapter receives the change sets via a broadcast cannel. So all local tabs, iframes, etc., write to the same queue.
      * Unpleasant details:
        * Client side services that operate with the state need to be shared across local instances - either initiated in a shared worker, or by some locking mechanism to ensure they don't do duplicate changes
        * Race conditions on the local broadcast channel are unlikely, but need to be covered by some local clock priority (at least we can count on the instances on one host to have the same clock) or locking mechanism (I prefer the latter)
    - Commits are added to the branch (and the branch head is "moved" to the last)
  - So the commits for one host are added to the same branch. But when different devices are linked (or some type of sharing is configured) - there's a branch for each node. Inter-node sync is done via the y-js WebRTC adapter.
  - Whenever a commit is added to a branch for a remote node - the local repo adopts it.
    * Each node has a seniority index (its place in the branch table/list).
    * If there's changes from several nodes (including the local frontend) in the same sync window - the commits are merged by seniority. All nodes (that made changes) beside the most senior, adopt the commits from the latter and reduce their changes to have no conflicts. In the next sync window - the former senior node does not have changes, so there's a new senior node, and the process repeats. Since the former senior node has no conflicts - on the next iteration it adopts the junior nodes commits.
      * I.e. when there's a new commit on just one branch for a sync window - the local node adopts it regardless of seniority. If there's commits on more than one branch - the most senior node waits for others to sync to it and then merges their (at this point non-conflicting) changes.
      * Regarding the "sync window" - all VCS updates (commit additions - remote and local) are pushed to a queue to be processed in the same worker (local/indexdb repo service) by a merge-handler function. So a sync-window is the span between two runs of the merge-handler.
    * When merging a commit from a more senior node - it's changes are checked for conflicts with all local commits (that come after). Since the granularity of changes in the change-sets is 1st level key-value pairs - if the same key is altered in the senior and local changes - the local changes get reduced to omit the conflicting keys. In the process a diff is produced that syncs the local state to the latest (that's a result of the merge). That effectively happens by reverting the local commits (the ones in the sync window) and applying the remote + the reduced local ones.
  - Commit squashing - after all nodes adopt a commit - the commit history behind it can be squashed into it. I.e. this commit can hold the entire state. This is benefitial, since on app init the state is restored from these commits. There could be a snapshot caching mechanism, but lets not get ahead of ourselves.
  - Node dropout: since there's a max commit buffer (memory constraint) and we assume active nodes will sync often enough - if a node (regardless of seniority) has not synced for a while - it can be "dropped out". Not necessarily deauthorized but we treat it as a junior and resync it with the latest state before restoring it's normal status. There may be an explicit approval by the user for this.

Schematics:

![Storage schematic 1](images/storage-schematic-1.png)
![Storage schematic 2](images/storage-schematic-2.png)

As described in [Issue #21](https://github.com/v-ko/pamet/issues/21).
A lot of the implementation is done with [PR #28](https://github.com/v-ko/pamet/pull/28), resolving [Issue #22](https://github.com/v-ko/pamet/issues/22)
