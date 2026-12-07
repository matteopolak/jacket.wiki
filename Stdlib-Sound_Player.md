# Sound_Player

> **API reference:** [Sound_Player on the docs site](https://jacket.matteopolak.com/api/Sound_Player) has every declaration with its signature, examples and source link.

Plays sounds: it mixes streams of WAV (PCM or ADPCM) and Ogg Vorbis audio and sends the result
to the system's audio output.

Load a sound with `load_audio_file` or `load_audio_data`, start the player with `sound_player_init`,
then make a stream with `make_stream`, set it up and `start_playing` it. Streams with a position
are panned and softened by distance from the listener (`update_listener`). Call `update` once per
frame; `sound_player_shutdown` ends it all.

```jai,no_run,skip_on(wasm)
#import "Sound_Player";

sound := load_audio_file("jump.wav");
assert(sound.loaded);
assert(sound_player_init(.{}));

stream := make_stream(*sound, .GENERAL_SFX);
start_playing(stream);

while true {
    update();
    // ... run a frame ...
}
```

## Import

```jai
#import "Sound_Player";
```

## Parameters

| Parameter | Default | Meaning |
| --- | --- | --- |
| `MAX_SOUND_CATEGORIES` | `64` | How many categories streams can be sorted into. |
| `VERBOSE` | `false` | Logs when the audio output cannot be opened or started. |

## Types

| Name | Summary |
| --- | --- |
| `Adpcm_Decoder` | A cached decoder for IMA ADPCM data. |
| `Audio_Channel` | Output speakers, in the order of the mixer's output frame. |
| `Audio_Dest_Sample` | One frame of audio being mixed for the output: a sample for each channel. |
| `Audio_Source_Sample` | One frame of audio read from a source: a sample for each channel. |
| `Buffer_Bounds` | A span of frames of a sound that can be read from `memory`. |
| `Cached_Decoder` | Decodes a compressed sound page by page. |
| `Cached_Decoder_Page` | A run of decoded frames. |
| `Cached_Ogg_Decoder` | A cached decoder for Ogg Vorbis or Opus data. |
| `Decoder_Type` | How a cached sound is compressed: `OGG` or `ADPCM`. |
| `DSBUFFERCAPS` | DSBCAPS, filled in by IDirectSoundBuffer8.GetCaps. |
| `DSBUFFERDESC` | DSBUFFERDESC: 40 bytes on 64-bit targets. |
| `DSSPEAKER` | Speaker configurations reported by IDirectSound8.GetSpeakerConfig. |
| `Fill_Region_Result` | The writable parts of the output queue. |
| `IDirectSound8` | A DirectSound 8 device. |
| `IDirectSoundBuffer8` | A DirectSound 8 buffer. |
| `IDirectSoundBuffer8Vtable` | The methods of an `IDirectSoundBuffer8`. |
| `Scale_Mapping` | Gain of each output channel for one input channel: the target, the value reached so far while ramping, and the per-sample step. |
| `Sound_Category` | Groups of streams that share a mix level. |
| `Sound_Data` | A loaded sound: raw 16-bit samples, or compressed data that is decoded while it plays. |
| `Sound_Player_Config` | The settings of the sound player. |
| `Sound_Stream` | A sound being played. |
| `Source_Direction` | Where one channel of a sound sits relative to the listener. |
| `Vbap_Arc` | A speaker pair that a sound can be panned between, with the inverse of the matrix of their directions. |
| `WAVEFORMATEXTENSIBLE` | WAVEFORMATEX followed by the extension of mmreg.h: 40 bytes. |

## Constants

| Name | Summary |
| --- | --- |
| `accumulator_element_size` | The size in bytes of one frame of `mix_sum_buffer`. |
| `ADPCM_BLOCKS_PER_PAGE` | How many ADPCM blocks one decoded page covers. |
| `CACHED_OGG_DECODE_NUM_THREADS` | How many worker threads decode Ogg pages. |
| `CACHED_OGG_DECODE_THREADED` | Whether Ogg pages are decoded on a worker thread. |
| `DELTA_RATE_MAX` | The most a stream's current rate moves toward its desired rate for each mixed frame. |
| `DELTA_RATE_MIN` | The most a stream's current rate falls toward its desired rate for each mixed frame. |
| `DSBCAPS_CTRLVOLUME` | The buffer's volume can be changed. |
| `DSBCAPS_GETCURRENTPOSITION2` | The play cursor position is accurate. |
| `DSBCAPS_GLOBALFOCUS` | The buffer keeps playing when the window is not in focus. |
| `DSBCAPS_PRIMARYBUFFER` | DSBUFFERDESC.dwFlags |
| `DSBPLAY_LOOPING` | IDirectSoundBuffer8.Play flags |
| `KSAUDIO_SPEAKER_5POINT1_SURROUND` | 5.1 with side speakers: front left, right and center, low frequency, side left and right. |
| `KSAUDIO_SPEAKER_7POINT1_SURROUND` | 7.1 with side speakers: 5.1 with back speakers, plus side left and right. |
| `KSAUDIO_SPEAKER_STEREO` | Stereo: front left and front right. |
| `MAX_CHANNELS_PER_SOUND` | The most channels one sound can have. |
| `NUM_SOURCE_DIRECTIONS` | The number of `Source_Direction` values. |
| `OUTPUT_CHANNELS_MAX` | The most channels the output can have: `OUTPUT_CHANNEL_CAP`. |
| `OUTPUT_SAMPLING_RATE` | The output's sampling rate on macOS and Windows, in frames per second. |
| `PRIMARY_BUFFER_SIZE_IN_BYTES` | A primary buffer is sized by the driver. |
| `SECONDS_TO_FETCH_ADPCM` | How many seconds ahead of the playing position ADPCM audio is decoded. |
| `SECONDS_TO_FETCH_OGG` | How many seconds ahead of the playing position Ogg audio is decoded. |
| `SOUND_INNER_RADIUS_DEFAULT` | The default `inner_radius` of a stream. |
| `SOUND_OUTER_RADIUS_DEFAULT` | The default `outer_radius` of a stream. |
| `VERY_CLOSE` | The distance within which a source counts as very close to the listener when panning. |
| `WAVE_FORMAT_EXTENSIBLE` | `WAVEFORMATEX.wFormatTag` for a format described by a WAVEFORMATEXTENSIBLE. |

## Procedures

| Name | Summary |
| --- | --- |
| `accum_scale_target_all_source_mono` | Adds gains for a mono source heard from `plane_dir` to every output channel of `target`. |
| `accum_scale_target_all_source_n` | Adds gains for input channel `n` of a multichannel stream to every output channel, turning the direction by that channel's source direction. |
| `accumulate_buffer_f` | Mixes frames of one decoded page into `accumulator`, advancing the cursor by the stream's rate each frame. |
| `accumulate_stream` | Mixes `num_samples` frames of `stream` into the start of `accumulator`, advancing its play cursor. |
| `add` | Returns the channel-wise sum of `v0` and `v1` over the first `nchannels` channels; the rest are 0. |
| `add_decode_queue_item` | Queues `page` for the worker. |
| `add_vbap_gain_for_direction` | Adds gains for `plane_dir` to the two speakers of the output arc that fits it best (vector base amplitude panning), scaled to unit power then by `gain_scale`. |
| `advance_history_cursor` | Moves the output history to its next interval, clearing it. |
| `async_audio_update` | The body of the audio thread. |
| `backend_init` | Opens the output device and returns what it settled on. |
| `clear_scale_accumulation` | Sets the target gain of input channel `index` to zero for every output channel. |
| `count_retired_decoders` | Returns how many decoders have been retired from streams but not yet freed. |
| `create_adpcm_decoder` | Creates a decoder that expands `data`'s IMA ADPCM blocks into 16-bit PCM pages, or returns null. |
| `create_ogg_decoder` | Creates a decoder for the Ogg Vorbis sound `data`, with pages of `_page_size_in_samples` frames, or returns null. |
| `deinit` | Frees the decoder, its pages and its codec state. |
| `fill_sample_buffer` | Mixes the next stretch of every stream into the output buffer. |
| `find` | The playing stream with this `entity_id` and `manager_id`, or null. |
| `find_page_by_base_address` | Returns the page whose first frame is `start_address`, or null when the decoder has none. |
| `free_unmarked_pages` | Frees every page that is not marked and has no decode work pending, waiting for work in progress on it. |
| `get_audio_sampling_rate` | The sampling rate of the output in hertz, or 0 before `sound_player_init`. |
| `get_base_address` | Returns the first frame of the page that holds `play_cursor`, a frame index of at least 0. |
| `get_buffer_bounds` | Finds the decoded samples that hold frame `index` of `data` for `stream`. |
| `get_bytes_between` | Returns how many bytes lie from `rear` forward to `front` in a ring buffer of `buffer_len` bytes. |
| `get_devices` | The audio outputs the system offers. |
| `get_magic4` | Reads four bytes of `data` from `base` as a little-endian 32-bit number, as used for file tags. |
| `get_next_completed_decode_queue_item` | Returns the oldest decoded page that has not been collected, or null. |
| `init_KSDATAFORMAT_SUBTYPE_PCM` | Sets `dest` to KSDATAFORMAT_SUBTYPE_PCM, {00000001-0000-0010-8000-00AA00389B71}. |
| `init_sound_player_decode_queue` | Starts the decode worker. |
| `init_wave_format` | Fills `format` for 16-bit PCM at the output rate with `nchannels` channels as an extensible format. |
| `load_audio_data` | Reads a sound from memory. |
| `load_audio_file` | Reads a sound file. |
| `make_page_adpcm` | Allocates an empty page for the decoder: a buffer for one page of 16-bit interleaved samples. |
| `make_page_ogg` | Allocates an empty page for the decoder: a buffer for one page of 16-bit interleaved samples. |
| `make_stream` | Makes a stream to play `data`. |
| `mark_relevant_pages` | Marks the pages covering frames `start` up to `end` to keep, creating and decoding the missing ones. |
| `maybe_wrap_play_cursor` | Moves a repeating stream's play cursor back into its loop once it has passed the loop's end. |
| `post_entity_update` | The second half of `update`: ends streams that were not kept alive, and refreshes the pitch and panning of the rest. |
| `pre_entity_update` | The first half of `update`: marks streams that have reached their end. |
| `process_one_page` | Decodes `page` with its owner's `recompute_page` and makes it available to `get_next_completed_decode_queue_item`. |
| `samples_to_bytes` | Returns the bytes taken by `num_samples` frames of `stream`'s 16-bit interleaved audio. |
| `set_master_volume` | Sets the volume of everything the player plays, as a factor of the original: 1 is unchanged, 0 is silent. |
| `set_repeating` | Makes a stream loop, or stops it from looping. |
| `skip_this_output_channel` | Returns whether `stream` keeps `index` silent: footsteps do not play from the rear speakers. |
| `sound_player_init` | Opens the audio output and starts mixing. |
| `sound_player_shutdown` | Stops every stream, closes the output and frees what the player holds. |
| `source_dir_to_target_dir` | Returns the output speaker that plays a source direction. |
| `start_playing` | Gives `stream` to the player, which plays it from the start and frees it once it ends. |
| `start_vorbis_file` | Opens the decoder's Vorbis stream if it is not open. |
| `stop_all_sounds_abruptly` | Stops every stream that has this `manager_id`, with no fade. |
| `stop_stream_abruptly` | Stops every stream whose `entity_id` is `id`, with no fade. |
| `unmark_all_pages` | Clears the keep mark on every page of the decoder, before `mark_relevant_pages` marks the ones still needed. |
| `update` | Advances the player by one frame. |
| `update_desired_rate` | Works out how fast a stream plays from its sound's sampling rate, the output rate and `rate_scale`. |
| `update_from_async_thread` | Fills the output with the audio thread's mixing step, or with the main thread's when `update_from_a_thread` is off. |
| `update_listener` | Tells the player where the listener is, so sounds with a position can be panned and softened by distance. |
| `update_panning` | Recomputes `stream`'s loudness and per-channel gains for the listener's current position. |
| `update_panning_helper` | Adds the target gains of `stream`, scaled by `gain_scale`, choosing how it is panned. |
| `update_panning_helper_for_locked_output` | Adds gains that do not depend on the listener: each input channel goes to the speaker its source direction names. |

---

Generated from [`stdlib/Sound_Player/module.jai`](https://github.com/matteopolak/jacket/blob/main/stdlib/Sound_Player/module.jai) and its doc comments. Fix the source, not this page.
