# Android/AAudio

> **API reference:** [Android/AAudio on the docs site](https://jacket.matteopolak.com/api/Android/AAudio) has every declaration with its signature, examples and source link.

Bindings to AAudio, the Android NDK's native audio API.

Create a stream builder with `AAudio_createStreamBuilder`, configure it, open it with
`AAudioStreamBuilder_openStream`, then start the stream and move samples with `AAudioStream_write` or
`AAudioStream_read`.

## Import

```jai
#import "Android/AAudio";
```

## Types

| Name | Summary |
| --- | --- |
| `AAUDIO` | These result codes are returned from AAudio functions to indicate success or failure. |
| `AAUDIO_1` | The USAGE attribute expresses "why" you are playing a sound, what is this sound used for. |
| `AAUDIO_ALLOW_CAPTURE_BY` | Specifying if audio may or may not be captured by other apps or the system. |
| `AAUDIO_CALLBACK_RESULT` | Return one of these values from the data callback function. |
| `AAUDIO_CHANNEL` | Defines the audio channel mask. |
| `AAUDIO_CONTENT_TYPE` | The CONTENT_TYPE attribute describes "what" you are playing. |
| `AAUDIO_INPUT_PRESET` | Defines the audio source. |
| `AAUDIO_SESSION_ID` | These may be used with AAudioStreamBuilder_setSessionId(). |
| `AAUDIO_STREAM_STATE` | AAudio Stream states, for details, refer to <a href="/ndk/guides/audio/aaudio/aaudio#using-streams">Using an Audio Stream</a> |
| `AAudioStream_dataCallback` | Prototype for the data function that is passed to AAudioStreamBuilder_setDataCallback(). |
| `AAudioStream_errorCallback` | Prototype for the callback function that is passed to AAudioStreamBuilder_setErrorCallback(). |

## Constants

| Name | Summary |
| --- | --- |
| `AAUDIO_UNSPECIFIED` | This is used to represent a value that has not been specified. |

## Procedures

| Name | Summary |
| --- | --- |
| `AAudio_convertResultToText` | The text is the ASCII symbol corresponding to the returnCode, or an English message saying the returnCode is unrecognized. |
| `AAudio_convertStreamStateToText` | The text is the ASCII symbol corresponding to the stream state, or an English message saying the state is unrecognized. |
| `AAudio_createStreamBuilder` | Create a StreamBuilder that can be used to open a Stream. |
| `AAudioStream_close` | Delete the internal data structures associated with the stream created by AAudioStreamBuilder_openStream(). |
| `AAudioStream_getAllowedCapturePolicy` | Return the policy that determines whether the audio may or may not be captured by other apps or the system. |
| `AAudioStream_getBufferCapacityInFrames` | Query maximum buffer capacity in frames. |
| `AAudioStream_getBufferSizeInFrames` | Query the maximum number of frames that can be filled without blocking. |
| `AAudioStream_getChannelCount` | A stream has one or more channels of data. |
| `AAudioStream_getChannelMask` | Return the channel mask for the stream. |
| `AAudioStream_getContentType` | Return the content type for the stream. |
| `AAudioStream_getDeviceId` | Available since API level 26. |
| `AAudioStream_getDirection` | Available since API level 26. |
| `AAudioStream_getFormat` | Available since API level 26. |
| `AAudioStream_getFramesPerBurst` | Query the number of frames that the application should read or write at one time for optimal performance. |
| `AAudioStream_getFramesPerDataCallback` | Query the size of the buffer that will be passed to the dataProc callback in the numFrames parameter. |
| `AAudioStream_getFramesRead` | Passes back the number of frames that have been read since the stream was created. |
| `AAudioStream_getFramesWritten` | Passes back the number of frames that have been written since the stream was created. |
| `AAudioStream_getHardwareChannelCount` | There may be channel conversions in the Audio framework. |
| `AAudioStream_getHardwareFormat` | There may be data format conversions in the Audio framework. |
| `AAudioStream_getHardwareSampleRate` | There may be sample rate conversions in the Audio framework. |
| `AAudioStream_getInputPreset` | Return the input preset for the stream. |
| `AAudioStream_getPerformanceMode` | Get the performance mode used by the stream. |
| `AAudioStream_getSampleRate` | Available since API level 26. |
| `AAudioStream_getSamplesPerFrame` | Identical to AAudioStream_getChannelCount(). |
| `AAudioStream_getSessionId` | Passes back the session ID associated with this stream. |
| `AAudioStream_getSharingMode` | Provide actual sharing mode. |
| `AAudioStream_getSpatializationBehavior` | Return the spatialization behavior for the stream. |
| `AAudioStream_getState` | Query the current state of the client, eg. {@link #AAUDIO_STREAM_STATE_PAUSING} |
| `AAudioStream_getTimestamp` | Passes back the time at which a particular frame was presented. |
| `AAudioStream_getUsage` | Return the use case for the stream. |
| `AAudioStream_getXRunCount` | An XRun is an Underrun or an Overrun. |
| `AAudioStream_isContentSpatialized` | Return whether the content of the stream is spatialized. |
| `AAudioStream_isPrivacySensitive` | Return whether this input stream is marked as privacy sensitive or not. |
| `AAudioStream_read` | Read data from the stream. |
| `AAudioStream_release` | Free the audio resources associated with a stream created by AAudioStreamBuilder_openStream(). |
| `AAudioStream_requestFlush` | Asynchronous request for the stream to flush. |
| `AAudioStream_requestPause` | Asynchronous request for the stream to pause. |
| `AAudioStream_requestStart` | Asynchronously request to start playing the stream. |
| `AAudioStream_requestStop` | Asynchronous request for the stream to stop. |
| `AAudioStream_setBufferSizeInFrames` | This can be used to adjust the latency of the buffer by changing the threshold where blocking will occur. |
| `AAudioStream_waitForStateChange` | Wait until the current state no longer matches the input state. |
| `AAudioStream_write` | Write data to the stream. |
| `AAudioStreamBuilder_delete` | Delete the resources associated with the StreamBuilder. |
| `AAudioStreamBuilder_openStream` | Open a stream based on the options in the StreamBuilder. |
| `AAudioStreamBuilder_setAllowedCapturePolicy` | Specify whether this stream audio may or may not be captured by other apps or the system. |
| `AAudioStreamBuilder_setAttributionTag` | Declare the attribution tag of the context creating the stream. |
| `AAudioStreamBuilder_setBufferCapacityInFrames` | Set the requested buffer capacity in frames. |
| `AAudioStreamBuilder_setChannelCount` | Request a number of channels for the stream. |
| `AAudioStreamBuilder_setChannelMask` | Set audio channel mask for the stream. |
| `AAudioStreamBuilder_setContentType` | Set the type of audio data that the output stream will carry. |
| `AAudioStreamBuilder_setDataCallback` | Request that AAudio call this functions when the stream is running. |
| `AAudioStreamBuilder_setDeviceId` | Request an audio device identified by an ID. |
| `AAudioStreamBuilder_setDirection` | Request the direction for a stream. |
| `AAudioStreamBuilder_setErrorCallback` | Request that AAudio call this function if any error occurs or the stream is disconnected. |
| `AAudioStreamBuilder_setFormat` | Request a sample data format, for example {@link #AAUDIO_FORMAT_PCM_I16}. |
| `AAudioStreamBuilder_setFramesPerDataCallback` | Set the requested data callback buffer size in frames. |
| `AAudioStreamBuilder_setInputPreset` | Set the input (capture) preset for the stream. |
| `AAudioStreamBuilder_setIsContentSpatialized` | Specifies whether the audio data of this output stream has already been processed for spatialization. |
| `AAudioStreamBuilder_setPackageName` | Declare the name of the package creating the stream. |
| `AAudioStreamBuilder_setPerformanceMode` | Set the requested performance mode. |
| `AAudioStreamBuilder_setPrivacySensitive` | Indicates whether this input stream must be marked as privacy sensitive or not. |
| `AAudioStreamBuilder_setSampleRate` | Request a sample rate in Hertz. |
| `AAudioStreamBuilder_setSamplesPerFrame` | Identical to AAudioStreamBuilder_setChannelCount(). |
| `AAudioStreamBuilder_setSessionId` | Set the requested session ID. |
| `AAudioStreamBuilder_setSharingMode` | Request a mode for sharing the device. |
| `AAudioStreamBuilder_setSpatializationBehavior` | Sets the behavior affecting whether spatialization will be used. |
| `AAudioStreamBuilder_setUsage` | Set the intended use case for the output stream. |

The docs site also lists 24 declarations that have no description.

---

Generated from [`stdlib/Android/AAudio/module.jai`](https://github.com/matteopolak/jacket/blob/main/stdlib/Android/AAudio/module.jai) and its doc comments. Fix the source, not this page.
