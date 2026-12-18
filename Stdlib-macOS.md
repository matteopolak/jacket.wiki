# macOS

> **API reference:** [macOS on the docs site](https://jacket.matteopolak.com/api/macOS) has every declaration with its signature, examples and source link.

Bindings to CoreFoundation and the CoreServices file-system events API on macOS.

## Import

```jai
#import "macOS";
```

## Types

| Name | Summary |
| --- | --- |
| `anon_enum_60` | `FSEventStreamCreateFlags` |
| `anon_enum_61` | `FSEventStreamEventFlags` |
| `ConstFSEventStreamRef` | ConstFSEventStreamRef |
| `FSEventStreamCallback` | FSEventStreamCallback |
| `FSEventStreamContext` | FSEventStreamContext |
| `FSEventStreamCreateFlags` | FSEventStreamCreateFlags |
| `FSEventStreamEventFlags` | FSEventStreamEventFlags |
| `FSEventStreamEventId` | FSEventStreamEventId |
| `FSEventStreamRef` | FSEventStreamRef |

## Constants

| Name | Summary |
| --- | --- |
| `__kCFStringInlineBufferLength` | The next two functions allow fast access to the contents of a string, assuming you are doing sequential or localized accesses. |
| `CGFLOAT_MAX` | The largest finite `float64`, about 1.7976931348623157e308. |
| `CGFLOAT_MIN` | The smallest positive normal `float64`, about 2.2250738585072014e-308. |
| `CGVECTOR_DEFINED` | Vectors. |
| `kCFCoreFoundationVersionNumber10_1_2` | Note the next three do not follow the usual numbering policy from the base release |
| `kCFStringEncodingInvalidId` | Platform-independent built-in encodings; always available on all platforms. |
| `kFSEventStreamCreateDeviceState` | Return fsevents archive info for device only applicable to `FSEventStreamCreateRelativeToDevice` |
| `kFSEventStreamCreateFlagFileEvents` | Request file-level notifications. |
| `kFSEventStreamCreateFlagFullHistory` | When requesting historical events it is possible that some events may get skipped due to the way they are stored. |
| `kFSEventStreamCreateFlagIgnoreSelf` | Don't send events that were triggered by the current process. |
| `kFSEventStreamCreateFlagMarkSelf` | Tag events that were triggered by the current process with the "OwnEvent" flag. |
| `kFSEventStreamCreateFlagNoDefer` | Affects the meaning of the latency parameter. |
| `kFSEventStreamCreateFlagNone` | The default. |
| `kFSEventStreamCreateFlagUseCFTypes` | The framework will invoke your callback function with CF types rather than raw C types (i.e., a `CFArrayRef` of CFStringRefs, rather than a raw C array of raw C string... |
| `kFSEventStreamCreateFlagUseExtendedData` | Requires kFSEventStreamCreateFlagUseCFTypes and instructs the framework to invoke your callback function with CF types but, instead of passing it a `CFArrayRef` of... |
| `kFSEventStreamCreateFlagWatchRoot` | Request notifications of changes along the path to the path(s) you're watching. |
| `kFSEventStreamCreateWithDocID` | Requires kFSEventStreamCreateFlagUseCFTypes, kFSEventStreamCreateFlagUseExtendedData and instructs the framework to invoke your callback function with CF types but, instead of passing it a... |
| `kFSEventStreamEventFlagEventIdsWrapped` | If kFSEventStreamEventFlagEventIdsWrapped is set, it means the 64-bit event ID counter wrapped around. |
| `kFSEventStreamEventFlagHistoryDone` | Denotes a sentinel event sent to mark the end of the "historical" events sent as a result of specifying a sinceWhen value in the `FSEventStreamCreate`...() call that... |
| `kFSEventStreamEventFlagItemChangeOwner` | A file system object at the specific path supplied in this event had its ownership changed. |
| `kFSEventStreamEventFlagItemCloned` | The file system object at the specific path supplied in this event is a clone or was cloned. |
| `kFSEventStreamEventFlagItemCreated` | A file system object was created at the specific path supplied in this event. |
| `kFSEventStreamEventFlagItemFinderInfoMod` | A file system object at the specific path supplied in this event had its FinderInfo data modified. |
| `kFSEventStreamEventFlagItemInodeMetaMod` | A file system object at the specific path supplied in this event had its metadata modified. |
| `kFSEventStreamEventFlagItemIsDir` | The file system object at the specific path supplied in this event is a directory. |
| `kFSEventStreamEventFlagItemIsFile` | The file system object at the specific path supplied in this event is a regular file. |
| `kFSEventStreamEventFlagItemIsHardlink` | Indicates the object at the specified path supplied in this event is a hard link. |
| `kFSEventStreamEventFlagItemIsLastHardlink` | Indicates the object at the specific path supplied in this event was the last hard link. |
| `kFSEventStreamEventFlagItemIsSymlink` | The file system object at the specific path supplied in this event is a symbolic link. |
| `kFSEventStreamEventFlagItemModified` | A file system object at the specific path supplied in this event had its data modified. |
| `kFSEventStreamEventFlagItemRemoved` | A file system object was removed at the specific path supplied in this event. |
| `kFSEventStreamEventFlagItemRenamed` | A file system object was renamed at the specific path supplied in this event. |
| `kFSEventStreamEventFlagItemXattrMod` | A file system object at the specific path supplied in this event had its extended attributes modified. |
| `kFSEventStreamEventFlagMount` | Denotes a special event sent when a volume is mounted underneath one of the paths being monitored. |
| `kFSEventStreamEventFlagMustScanSubDirs` | Your application must rescan not just the directory given in the event, but all its children, recursively. |
| `kFSEventStreamEventFlagNone` | There was some change in the directory at the specific path supplied in this event. |
| `kFSEventStreamEventFlagOwnEvent` | Indicates the event was triggered by the current process. |
| `kFSEventStreamEventFlagRootChanged` | Denotes a special event sent when there is a change to one of the directories along the path to one of the directories you asked to watch. |
| `kFSEventStreamEventFlagUnmount` | Denotes a special event sent when a volume is unmounted underneath one of the paths being monitored. |
| `kFSEventStreamEventFlagUserDropped` | The kFSEventStreamEventFlagUserDropped or kFSEventStreamEventFlagKernelDropped flags may be set in addition to the kFSEventStreamEventFlagMustScanSubDirs flag to indicate that a problem occurred in... |

## Procedures

| Name | Summary |
| --- | --- |
| `cfstring_from_string` | Makes a CFString holding the UTF-8 text of `text`. |
| `FSEventsCopyUUIDForDevice` | `FSEventsCopyUUIDForDevice()` |
| `FSEventsGetCurrentEventId` | `FSEventsGetCurrentEventId()` |
| `FSEventsGetLastEventIdForDeviceBeforeTime` | `FSEventsGetLastEventIdForDeviceBeforeTime()` |
| `FSEventsPurgeEventsForDeviceUpToEventId` | `FSEventsPurgeEventsForDeviceUpToEventId()` |
| `FSEventStreamCopyDescription` | `FSEventStreamCopyDescription()` |
| `FSEventStreamCopyPathsBeingWatched` | `FSEventStreamCopyPathsBeingWatched()` |
| `FSEventStreamCreate` | Create |
| `FSEventStreamCreateRelativeToDevice` | `FSEventStreamCreateRelativeToDevice()` |
| `FSEventStreamFlushAsync` | `FSEventStreamFlushAsync()` |
| `FSEventStreamFlushSync` | `FSEventStreamFlushSync()` |
| `FSEventStreamGetDeviceBeingWatched` | `FSEventStreamGetDeviceBeingWatched()` |
| `FSEventStreamGetLatestEventId` | Accessors |
| `FSEventStreamInvalidate` | `FSEventStreamInvalidate()` |
| `FSEventStreamRelease` | `FSEventStreamRelease()` |
| `FSEventStreamRetain` | Retain, Release |
| `FSEventStreamScheduleWithRunLoop` | ScheduleWithRunLoop, UnscheduleFromRunLoop, Invalidate |
| `FSEventStreamSetDispatchQueue` | `FSEventStreamSetDispatchQueue()` |
| `FSEventStreamSetExclusionPaths` | `FSEventStreamSetExclusionPaths()` |
| `FSEventStreamShow` | Debugging |
| `FSEventStreamStart` | Start, Flush, Stop |
| `FSEventStreamStop` | `FSEventStreamStop()` |
| `FSEventStreamUnscheduleFromRunLoop` | `FSEventStreamUnscheduleFromRunLoop()` |

The docs site also lists 1866 declarations that have no description.

---

Generated from [`stdlib/macOS/module.jai`](https://github.com/matteopolak/jacket/blob/main/stdlib/macOS/module.jai) and its doc comments.
