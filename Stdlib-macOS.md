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
| `anon_enum_152` | Indicates the type of a certificate item attribute. |
| `anon_enum_153` | Flags to indicate key usages in the KeyUsage extension of a certificate |
| `anon_enum_154` | Predefined constants which allow you to specify how revocation checking will be performed for a trust evaluation. |
| `anon_enum_216` | Specifies the trust result type. |
| `anon_enum_217` | Options for customizing trust evaluation. |
| `anon_enum_218` | Pasteboard Manager error codes |
| `anon_enum_219` | `PasteboardSyncFlags` |
| `anon_enum_220` | `PasteboardFlavorFlags` |
| `anon_enum_221` | `PasteboardStandardLocation` |
| `anon_enum_60` | `FSEventStreamCreateFlags` |
| `anon_enum_61` | `FSEventStreamEventFlags` |
| `ConstFSEventStreamRef` | ConstFSEventStreamRef |
| `FSEventStreamCallback` | FSEventStreamCallback |
| `FSEventStreamContext` | FSEventStreamContext |
| `FSEventStreamCreateFlags` | FSEventStreamCreateFlags |
| `FSEventStreamEventFlags` | FSEventStreamEventFlags |
| `FSEventStreamEventId` | FSEventStreamEventId |
| `FSEventStreamRef` | FSEventStreamRef |
| `PasteboardFlavorFlags` | PasteboardFlavorFlags |
| `PasteboardPromiseKeeperProcPtr` | PasteboardPromiseKeeperProcPtr |
| `PasteboardRef` | Pasteboard Manager |
| `PasteboardStandardLocation` | PasteboardStandardLocation |
| `PasteboardSyncFlags` | PasteboardSyncFlags |
| `SecKeyUsage` | Flags to indicate key usages in the KeyUsage extension of a certificate |
| `SecTrustCallback` | Delivers the result from an asynchronous trust evaluation. |
| `SecTrustOptionFlags` | Options for customizing trust evaluation. |
| `SecTrustRef` | CFType used for performing X.509 certificate trust evaluations. |
| `SecTrustResultType` | Specifies the trust result type. |
| `SecTrustUserSetting` | Specifies a user-specified trust setting value. |
| `SecTrustWithErrorCallback` | Delivers the result from an asynchronous trust evaluation. |

## Constants

| Name | Summary |
| --- | --- |
| `__kCFStringInlineBufferLength` | The next two functions allow fast access to the contents of a string, assuming you are doing sequential or localized accesses. |
| `badPasteboardFlavorErr` | item flavor does not exist |
| `badPasteboardIndexErr` | item index does not exist |
| `badPasteboardItemErr` | item reference does not exist |
| `badPasteboardSyncErr` | pasteboard has been modified and must be synchronized |
| `BER_TAG_PKIX_UNIVERSAL_STRING` | 28 - are reserved for future versions of the recommendation |
| `BER_TAG_PKIX_UTF8_STRING` | 12 to 15 are reserved for future versions of the recommendation |
| `CGFLOAT_MAX` | The largest finite `float64`, about 1.7976931348623157e308. |
| `CGFLOAT_MIN` | The smallest positive normal `float64`, about 2.2250738585072014e-308. |
| `CGVECTOR_DEFINED` | Vectors. |
| `CSSM_APPLE_ACL_TAG_PARTITION_ID` | CSSM ACL tags used to store partition/integrity data in ACLs |
| `CSSM_APPLE_CRL_END_OF_TIME` | When a CRL with no NextUpdate field is encountered, we use this time as the NextUpdate attribute when storing in a DB. |
| `CSSM_APPLE_TP_CRL_OPTS_VERSION` | Options for X509TP's `CSSM_TP_CertGroupVerify` for policy `CSSMOID_APPLE_TP_REVOCATION_CRL`. |
| `CSSM_APPLE_TP_SMIME_OPTS_VERSION` | Options for X509TP's `CSSM_TP_CertGroupVerify` for policy `CSSMOID_APPLE_TP_SMIME`. |
| `CSSM_APPLE_TP_SSL_CLIENT` | Values for CSSM_APPLE_TP_SSL_OPTIONS.flags. |
| `CSSM_APPLE_TP_SSL_OPTS_VERSION` | Options for X509TP's `CSSM_TP_CertGroupVerify` for policy `CSSMOID_APPLE_TP_SSL`. |
| `CSSM_EVIDENCE_FORM_APPLE_CUSTOM` | Apple-specific `CSSM_EVIDENCE_FORM` values |
| `CSSM_TP_APPLE_EVIDENCE_VERSION` | CSSM_TP_VERIFY_CONTEXT_RESULT.Evidence[0], basically defines which version/flavor of remaining evidence is. |
| `duplicatePasteboardFlavorErr` | item flavor already exists |
| `errSecErrnoBase` | The MacOS `OSStatus` space has an embedding for UNIX errno values, similar to the way we embed `CSSM_RETURN` values in... |
| `kCFCoreFoundationVersionNumber10_1_2` | Note the next three do not follow the usual numbering policy from the base release |
| `kCFStringEncodingInvalidId` | Platform-independent built-in encodings; always available on all platforms. |
| `kCGL0Bit` |  |
| `kCGLARGB12121212Bit` | 48 argb bit/pixel, A=47:36, R=35:24, G=23:12, B=11:0 |
| `kCGLARGB1555Bit` | 16 argb bit/pixel, A=15, R=14:10, G=9:5, B=4:0 |
| `kCGLARGB16161616Bit` | Obsolete |
| `kCGLARGB2101010Bit` | 32 argb bit/pixel, A=31:30 R=29:20, G=19:10, B=9:0 |
| `kCGLARGB4444Bit` | 16 argb bit/pixel, A=15:12, R=11:8, G=7:4, B=3:0 |
| `kCGLARGB8888Bit` | 32 argb bit/pixel, A=31:24, R=23:16, G=15:8, B=7:0 |
| `kCGLMonoscopicBit` |  |
| `kCGLRGB101010_A8Bit` | 8-32 argb bit/pixel, A=7:0 R=29:20, G=19:10, B=9:0 |
| `kCGLRGB101010Bit` | 32 rgb bit/pixel, R=29:20, G=19:10, B=9:0 |
| `kCGLRGB121212Bit` | 48 rgb bit/pixel, R=35:24, G=23:12, B=11:0 |
| `kCGLRGB161616Bit` | 64 rgb bit/pixel, R=63:48, G=47:32, B=31:16 |
| `kCGLRGB444A8Bit` | 8-16 argb bit/pixel, A=7:0, R=11:8, G=7:4, B=3:0 |
| `kCGLRGB444Bit` |  |
| `kCGLRGB555A8Bit` | 8-16 argb bit/pixel, A=7:0, R=14:10, G=9:5, B=4:0 |
| `kCGLRGB555Bit` | 16 rgb bit/pixel, R=14:10, G=9:5, B=4:0 |
| `kCGLRGB565A8Bit` | 8-16 argb bit/pixel, A=7:0, R=15:11, G=10:5, B=4:0 |
| `kCGLRGB565Bit` | 16 rgb bit/pixel, R=15:11, G=10:5, B=4:0 |
| `kCGLRGB888A8Bit` | 8-32 argb bit/pixel, A=7:0, R=23:16, G=15:8, B=7:0 |
| `kCGLRGB888Bit` | 32 rgb bit/pixel, R=23:16, G=15:8, B=7:0 |
| `kCGLRGBA16161616Bit` | 64 argb bit/pixel, R=63:48, G=47:32, B=31:16, A=15:0 |
| `kCGLRGBAFloat128Bit` | 128 argb bit/pixel, ieee float |
| `kCGLRGBAFloat256Bit` | 256 argb bit/pixel, ieee double |
| `kCGLRGBAFloat64Bit` | 64 argb bit/pixel, half float |
| `kCGLRGBFloat128Bit` | 128 rgb bit/pixel, ieee float |
| `kCGLRGBFloat256Bit` | 256 rgb bit/pixel, ieee double |
| `kCGLRGBFloat64Bit` | 64 rgb bit/pixel, half float |
| `kCGLSupersampleBit` |  |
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
| `kKeychainSuffix` | Default filesystem names and locations for SecurityServer features (included here for lack of a better place) |
| `kPasteboardClientIsOwner` | Indicates that the global pasteboard resource was most recently cleared by the this application. |
| `kPasteboardFlavorNoFlags` | No additional information exists for this flavor. |
| `kPasteboardFlavorNotSaved` | Set by the sender if the flavor data should not be saved by the receiver. |
| `kPasteboardFlavorPromised` | The data for this flavor has not yet been added to the pasteboard by the sender. |
| `kPasteboardFlavorRequestOnly` | Like kPasteboardFlavorSenderOnly, when the sender adds this flag, the presence of this flavor will not be made known when `PasteboardCopyItemFlavors` is called... |
| `kPasteboardFlavorSenderOnly` | Only the process which has added this flavor can see it. |
| `kPasteboardFlavorSenderTranslated` | The data for this flavor was translated in some manner by the sender before adding it to the pasteboard. |
| `kPasteboardFlavorSystemTranslated` | The data for this flavor is provided by the Translation Manager as a convenience to receivers. |
| `kPasteboardModified` | Indicates that the global pasteboard resource has been modified since the last time it was accessed via the local pasteboard reference. |
| `kPasteboardStandardLocationTrash` | The paste or drop location was in the trash. |
| `kPasteboardStandardLocationUnknown` | The receiver did not specify a paste location. |
| `noPasteboardPromiseKeeperErr` | a promise is being added without a promise keeper |
| `notPasteboardOwnerErr` | client did not clear the pasteboard |
| `SEC_ASN1_BMP_STRING` | not used 0x1d |
| `SEC_ASN1_CHOICE` | pick one from a template |
| `SEC_ASN1_DYNAMIC` | subtemplate is found by calling a function at runtime |
| `SEC_ASN1_GROUP` | with SET or SEQUENCE means SET OF or SEQUENCE OF |
| `SEC_ASN1_INNER` | with ANY means capture the contents only (not the id, len, or eoc); only for decoding |
| `SEC_ASN1_METHOD_MASK` | Modifiers to type tags. |
| `SEC_ASN1_OPTIONAL` | Our additions, used for templates. |
| `SEC_ASN1_REAL` | External type and instance-of type 0x08 |
| `SEC_ASN1_SAVE` | stash away the encoded bytes first; only for decoding |
| `SEC_ASN1_SEQUENCE` | not used 0x0f |
| `SEC_ASN1_SEQUENCE_OF` | Shorthand/Aliases |
| `SEC_ASN1_SIGNED_INT` | Indicate that a type `SEC_ASN1_INTEGER` is actually signed. |
| `SEC_ASN1_SKIP` | skip a field; only for decoding |
| `SEC_ASN1_SKIP_REST` | skip all following fields; only for decoding |
| `SEC_ASN1_TAG_MASK` | BER/DER values for ASN.1 identifier octets. |
| `SEC_ASN1_TAGNUM_MASK` | BER/DER universal type tag numbers. |
| `SEC_OS_IPHONE` | block above did not fire; set flags to current platform |

## Procedures

| Name | Summary |
| --- | --- |
| `cfstring_from_string` | Makes a CFString holding the UTF-8 text of `text`. |
| `CGLSetCurrentContext` |  |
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
| `PasteboardClear` | `PasteboardClear()` |
| `PasteboardCopyItemFlavorData` | `PasteboardCopyItemFlavorData()` |
| `PasteboardCopyItemFlavors` | `PasteboardCopyItemFlavors()` |
| `PasteboardCopyName` | `PasteboardCopyName()` |
| `PasteboardCopyPasteLocation` | `PasteboardCopyPasteLocation()` |
| `PasteboardCreate` | `PasteboardCreate()` |
| `PasteboardGetItemCount` | `PasteboardGetItemCount()` |
| `PasteboardGetItemFlavorFlags` | `PasteboardGetItemFlavorFlags()` |
| `PasteboardGetItemIdentifier` | `PasteboardGetItemIdentifier()` |
| `PasteboardGetTypeID` | `PasteboardGetTypeID()` |
| `PasteboardPutItemFlavor` | `PasteboardPutItemFlavor()` |
| `PasteboardResolvePromises` | `PasteboardResolvePromises()` |
| `PasteboardSetPasteLocation` | `PasteboardSetPasteLocation()` |
| `PasteboardSetPromiseKeeper` | `PasteboardSetPromiseKeeper()` |
| `PasteboardSynchronize` | `PasteboardSynchronize()` |
| `SecCertificateAddToKeychain` | Adds a certificate to the specified keychain. |
| `SecCertificateCopyCommonName` | Retrieves the common name of the subject of a given certificate. |
| `SecCertificateCopyData` | Return the DER representation of an X.509 certificate. |
| `SecCertificateCopyEmailAddresses` | Returns an array of zero or more email addresses for the subject of a given certificate. |
| `SecCertificateCopyKey` | Retrieves the public key for a given certificate. |
| `SecCertificateCopyLongDescription` | Return the long description of a certificate |
| `SecCertificateCopyNormalizedIssuerContent` | Return the certificate's normalized issuer |
| `SecCertificateCopyNormalizedIssuerSequence` | Return the certificate's normalized issuer |
| `SecCertificateCopyNormalizedSubjectContent` | Return the certificate's normalized subject |
| `SecCertificateCopyNormalizedSubjectSequence` | Return the certificate's normalized subject |
| `SecCertificateCopyNotValidAfterDate` | Obtain the expiration date of the given certificate. |
| `SecCertificateCopyNotValidBeforeDate` | Obtain the starting date of the given certificate. |
| `SecCertificateCopyPreference` | Returns the preferred certificate for the specified name and key usage. |
| `SecCertificateCopyPreferred` | Returns the preferred certificate for the specified name and key usage. |
| `SecCertificateCopyPublicKey` | Retrieves the public key for a given certificate. |
| `SecCertificateCopySerialNumber` | Return the certificate's serial number. |
| `SecCertificateCopySerialNumberData` | Return the certificate's serial number. |
| `SecCertificateCopyShortDescription` | Return the short description of a certificate |
| `SecCertificateCopySubjectSummary` | Return a simple string which hopefully represents a human understandable summary. |
| `SecCertificateCopyValues` | Creates a dictionary that represents a certificate's contents. |
| `SecCertificateCreateFromData` | Creates a certificate based on the input data, type, and encoding. |
| `SecCertificateCreateWithData` | Create a certificate given it's DER representation as a CFData. |
| `SecCertificateGetAlgorithmID` | Retrieves the algorithm identifier for a given certificate. |
| `SecCertificateGetCLHandle` | Retrieves the certificate library handle for a given certificate. |
| `SecCertificateGetData` | Retrieves the data for a given certificate. |
| `SecCertificateGetIssuer` | Retrieves the issuer name for a given certificate. |
| `SecCertificateGetSubject` | Retrieves the subject name for a given certificate. |
| `SecCertificateGetType` | Retrieves the type for a given certificate. |
| `SecCertificateGetTypeID` | Returns the type identifier of SecCertificate instances. |
| `SecCertificateSetPreference` | Sets the preferred certificate for a specified name, key usage, and date. |
| `SecCertificateSetPreferred` | Sets the preferred certificate for a specified name and optional key usage. |
| `SecPolicyCopyProperties` | Returns a dictionary of this policy's properties. |
| `SecPolicyCreateBasicX509` | Returns a policy object for the default X.509 policy. |
| `SecPolicyCreateRevocation` | Returns a policy object for checking revocation of certificates. |
| `SecPolicyCreateSSL` | Returns a policy object for evaluating SSL certificate chains. |
| `SecPolicyCreateWithOID` | Returns a policy object based on an object identifier for the policy type. |
| `SecPolicyCreateWithProperties` | Returns a policy object based on an object identifier for the policy type. |
| `SecPolicyGetOID` | Returns a policy's object identifier. |
| `SecPolicyGetTPHandle` | Returns the CSSM trust policy handle for the given policy. |
| `SecPolicyGetTypeID` | Returns the type identifier of SecPolicy instances. |
| `SecPolicyGetValue` | Returns a policy's value. |
| `SecPolicySetProperties` | Sets a policy's properties. |
| `SecPolicySetValue` | Sets a policy's value. |
| `SecTrustCopyAnchorCertificates` | Returns an array of default anchor (root) certificates used by the system. |
| `SecTrustCopyCertificateChain` | Returns the certificate trust chain |
| `SecTrustCopyCustomAnchorCertificates` | Returns an array of custom anchor certificates used by a given trust, as set by a prior call to `SecTrustSetAnchorCertificates`, or NULL if no custom... |
| `SecTrustCopyExceptions` | Returns an opaque cookie which will allow future evaluations of the current certificate to succeed. |
| `SecTrustCopyKey` | Return the public key for a leaf certificate after it has been evaluated. |
| `SecTrustCopyPolicies` | Returns an array of policies used for this evaluation. |
| `SecTrustCopyProperties` | Return a property array for this trust evaluation. |
| `SecTrustCopyPublicKey` | Return the public key for a leaf certificate after it has been evaluated. |
| `SecTrustCopyResult` | Returns a dictionary containing information about the evaluated certificate chain for use by clients. |
| `SecTrustCreateWithCertificates` | Creates a trust object based on the given certificates and policies. |
| `SecTrustEvaluate` | Evaluates a trust reference synchronously. |
| `SecTrustEvaluateAsync` | Evaluates a trust reference asynchronously. |
| `SecTrustEvaluateAsyncWithError` | Evaluates a trust reference asynchronously. |
| `SecTrustEvaluateWithError` | Evaluates a trust reference synchronously. |
| `SecTrustGetCertificateAtIndex` | Returns a certificate from the trust chain. |
| `SecTrustGetCertificateCount` | Returns the number of certificates in an evaluated certificate chain. |
| `SecTrustGetCssmResult` | Gets the CSSM trust result. |
| `SecTrustGetCssmResultCode` | Gets the result code from the most recent call to `SecTrustEvaluate` for the specified trust. |
| `SecTrustGetNetworkFetchAllowed` | Returns whether a trust evaluation is permitted to fetch missing intermediate certificates from the network. |
| `SecTrustGetResult` | Returns detailed information on the outcome of an evaluation. |
| `SecTrustGetTPHandle` | Gets the CSSM trust handle |
| `SecTrustGetTrustResult` | Returns a result code. |
| `SecTrustGetTypeID` | Returns the type identifier of SecTrust instances. |
| `SecTrustGetVerifyTime` | Returns the verify time. |
| `SecTrustSetAnchorCertificates` | Sets the anchor certificates for a given trust. |
| `SecTrustSetAnchorCertificatesOnly` | Reenables trusting anchor certificates in addition to those passed in via the `SecTrustSetAnchorCertificates` API. |
| `SecTrustSetExceptions` | Set a trust cookie to be used for evaluating this certificate chain. |
| `SecTrustSetKeychains` | Sets the keychains for a given trust object. |
| `SecTrustSetNetworkFetchAllowed` | Specifies whether a trust evaluation is permitted to fetch missing intermediate certificates from the network. |
| `SecTrustSetOCSPResponse` | Attach OCSPResponse data to a trust object. |
| `SecTrustSetOptions` | Sets optional flags for customizing a trust evaluation. |
| `SecTrustSetParameters` | Sets the action and action data for a trust object. |
| `SecTrustSetPolicies` | Set the policies for which trust should be verified. |
| `SecTrustSetSignedCertificateTimestamps` | Attach SignedCertificateTimestamp data to a trust object. |
| `SecTrustSetVerifyDate` | Set the date for which the trust should be verified. |

The docs site also lists 5080 declarations that have no description.

---

Generated from [`stdlib/macOS/module.jai`](https://github.com/matteopolak/jacket/blob/main/stdlib/macOS/module.jai) and its doc comments.
