# Linux

> **API reference:** [Linux on the docs site](https://jacket.matteopolak.com/api/Linux) has every declaration with its signature, examples and source link.

Linux-only types and constants that the shared `POSIX` module lacks: the `input_event` and `EV_`, `KEY_` and
`BTN_` declarations of `linux/input.h`, the io_uring records such as `io_uring_sqe` and the calls that set one up,
the typed `epoll_ctl` and `inotify_init`.

## Import

```jai
#import "Linux";
```

## Types

| Name | Summary |
| --- | --- |
| `Epoll_Ctl` | The operation of `epoll_ctl`; POSIX declares the same values as `EPOLL_CTL_` constants. |
| `ff_condition_effect` | struct ff_condition_effect - defines a spring or friction force-feedback effect |
| `ff_constant_effect` | struct ff_constant_effect - defines parameters of a constant force-feedback effect |
| `ff_effect` | struct ff_effect - defines force feedback effect |
| `ff_envelope` | struct ff_envelope - generic force-feedback effect envelope |
| `ff_periodic_effect` | struct ff_periodic_effect - defines parameters of a periodic force-feedback effect |
| `ff_ramp_effect` | struct ff_ramp_effect - defines parameters of a ramp force-feedback effect |
| `ff_replay` | struct ff_replay - defines scheduling of the force-feedback effect |
| `ff_rumble_effect` | struct ff_rumble_effect - defines parameters of a periodic force-feedback effect |
| `ff_trigger` | struct ff_trigger - defines what triggers the force-feedback effect |
| `input_absinfo` | struct input_absinfo - used by EVIOCGABS/EVIOCSABS ioctls |
| `input_event` | The event structure itself Note that __USE_TIME_BITS64 is defined by libc based on application's request to use 64 bit time_t. |
| `input_id` | IOCTLs (0x00 - 0x7f) |
| `input_keymap_entry` | struct input_keymap_entry - used by EVIOCGKEYCODE/EVIOCSKEYCODE ioctls |
| `io_sqring_offsets` | Filled with the offset for mmap(2) |
| `io_uring_buf_reg` | argument for IORING_(UN)REGISTER_PBUF_RING |
| `io_uring_cqe` | IO completion data structure (Completion Queue Entry) |
| `io_uring_file_index_range` | Argument for IORING_REGISTER_FILE_ALLOC_RANGE The range is specified as [off, off + len) |
| `io_uring_files_update` | deprecated, see struct io_uring_rsrc_update |
| `io_uring_params` | Passed in for io_uring_setup(2). |
| `io_uring_sqe` | IO submission data structure (Submission Queue Entry) |
| `io_uring_sync_cancel_reg` | Argument for IORING_REGISTER_SYNC_CANCEL |
| `IO_WQ` | io-wq worker categories |
| `IORING` | io_uring_register(2) opcodes and arguments |
| `IORING_MSG` | IORING_OP_MSG_RING command types, stored in sqe->addr |
| `IORING_RESTRICTION` | io_uring_restriction->opcode values |

## Constants

| Name | Summary |
| --- | --- |
| `ABS_MT_BLOB_ID` | Group a set of packets as a blob |
| `ABS_MT_DISTANCE` | Contact hover distance |
| `ABS_MT_ORIENTATION` | Ellipse orientation |
| `ABS_MT_POSITION_X` | Center X touch position |
| `ABS_MT_POSITION_Y` | Center Y touch position |
| `ABS_MT_PRESSURE` | Pressure on contact area |
| `ABS_MT_SLOT` | MT slot being modified |
| `ABS_MT_TOOL_TYPE` | Type of touching device |
| `ABS_MT_TOOL_X` | Center X tool position |
| `ABS_MT_TOOL_Y` | Center Y tool position |
| `ABS_MT_TOUCH_MAJOR` | Major axis of touching ellipse |
| `ABS_MT_TOUCH_MINOR` | Minor axis (omit if circular) |
| `ABS_MT_TRACKING_ID` | Unique ID of initiated contact |
| `ABS_MT_WIDTH_MAJOR` | Major axis of approaching ellipse |
| `ABS_MT_WIDTH_MINOR` | Minor axis (omit if circular) |
| `ABS_RESERVED` | 0x2e is reserved and should not be used in input drivers. |
| `ABS_X` | Absolute axes |
| `BTN_MISC` | Code 255 is reserved for special needs of AT keyboard driver |
| `BTN_TOOL_QUADTAP` | Four fingers on trackpad |
| `BTN_TOOL_QUINTTAP` | Five fingers on trackpad |
| `EV_SYN` | Event types |
| `EV_VERSION` | Protocol version. |
| `EVIOCGEFFECTS` | Report number of effects playable at the same time |
| `EVIOCGID` | get device ID |
| `EVIOCGKEYCODE` | get keycode |
| `EVIOCGMASK` | Get event-masks |
| `EVIOCGRAB` | Grab/Release device |
| `EVIOCGREP` | get repeat settings |
| `EVIOCGVERSION` | get driver version |
| `EVIOCREVOKE` | Revoke device access |
| `EVIOCRMFF` | Erase a force effect |
| `EVIOCSCLOCKID` | Set clockid to be used for timestamps |
| `EVIOCSFF` | send a force effect to a force feedback device |
| `EVIOCSKEYCODE` | set keycode |
| `EVIOCSMASK` | Set event-masks |
| `EVIOCSREP` | set repeat settings |
| `FF_EFFECT_MIN` | Force feedback effect types |
| `FF_GAIN` | Set ff device properties |
| `FF_MAX_EFFECTS` | ff->playback(effect_id = FF_GAIN) is the first effect_id to cause a collision with another ff method, in this case ff->set_gain(). |
| `FF_RUMBLE` | Force feedback effect types |
| `FF_SQUARE` | Force feedback periodic effect types |
| `FF_STATUS_STOPPED` | Values describing the status of a force-feedback effect |
| `FF_WAVEFORM_MIN` | Force feedback periodic effect types |
| `ID_BUS` | IDs. |
| `INPUT_PROP_ACCELEROMETER` | has accelerometer |
| `INPUT_PROP_BUTTONPAD` | has button(s) under pad |
| `INPUT_PROP_DIRECT` | direct input devices |
| `INPUT_PROP_POINTER` | needs a pointer |
| `INPUT_PROP_POINTING_STICK` | is a pointing stick |
| `INPUT_PROP_SEMI_MT` | touch rectangle only |
| `INPUT_PROP_TOPBUTTONPAD` | softbuttons at top of pad |
| `IORING_ACCEPT_MULTISHOT` | accept flags stored in sqe->ioprio |
| `IORING_ASYNC_CANCEL_ALL` | ASYNC_CANCEL flags. |
| `IORING_CQ_EVENTFD_DISABLED` | disable eventfd notifications |
| `IORING_CQE_F_BUFFER` | cqe->flags |
| `IORING_ENTER_GETEVENTS` | io_uring_enter(2) flags |
| `IORING_FEAT_SINGLE_MMAP` | io_uring_params->features flags |
| `IORING_FILE_INDEX_ALLOC` | If sqe->file_index is set to this for opcodes that instantiate a new direct descriptor (like openat/openat2/accept), then io_uring will allocate an available direct descriptor instead of having the... |
| `IORING_FSYNC_DATASYNC` | sqe->fsync_flags |
| `IORING_MSG_RING_CQE_SKIP` | IORING_OP_MSG_RING flags (sqe->msg_ring_flags) |
| `IORING_NOTIF_USAGE_ZC_COPIED` | cqe.res for IORING_CQE_F_NOTIF if IORING_SEND_ZC_REPORT_USAGE was requested |
| `IORING_OFF_SQ_RING` | Magic offsets for the application to mmap the data it needs |
| `IORING_POLL_ADD_MULTI` | POLL_ADD flags. |
| `IORING_RECVSEND_POLL_FIRST` | send/sendmsg and recv/recvmsg flags (sqe->ioprio) |
| `IORING_REGISTER_FILES_SKIP` | Skip updating fd indexes set to this value in the fd table |
| `IORING_RSRC_REGISTER_SPARSE` | Register a fully sparse file space, rather than pass in an array of all -1 file descriptors. |
| `IORING_SETUP_ATTACH_WQ` | attach to existing wq |
| `IORING_SETUP_CLAMP` | clamp SQ/CQ ring sizes |
| `IORING_SETUP_COOP_TASKRUN` | Cooperative task running. |
| `IORING_SETUP_CQE32` | CQEs are 32 byte |
| `IORING_SETUP_CQSIZE` | app defines CQ size |
| `IORING_SETUP_DEFER_TASKRUN` | Defer running task work to get events. |
| `IORING_SETUP_IOPOLL` | io_context is polled |
| `IORING_SETUP_R_DISABLED` | start with ring disabled |
| `IORING_SETUP_SINGLE_ISSUER` | Only one task is allowed to submit requests |
| `IORING_SETUP_SQ_AFF` | sq_thread_cpu is valid |
| `IORING_SETUP_SQE128` | SQEs are 128 byte |
| `IORING_SETUP_SQPOLL` | SQ poll thread |
| `IORING_SETUP_SUBMIT_ALL` | continue submit on error |
| `IORING_SETUP_TASKRUN_FLAG` | If COOP_TASKRUN is set, get notified if task work is available for running and a kernel transition would be needed to run it. |
| `IORING_SQ_CQ_OVERFLOW` | CQ ring is overflown |
| `IORING_SQ_NEED_WAKEUP` | needs io_uring_enter wakeup |
| `IORING_SQ_TASKRUN` | task should enter the kernel |
| `IORING_TIMEOUT_ABS` | sqe->timeout_flags |
| `IORING_URING_CMD_FIXED` | sqe->uring_cmd_flags IORING_URING_CMD_FIXED use registered buffer; pass this flag along with setting sqe->buf_index. |
| `IOSQE_ASYNC` | always go async |
| `IOSQE_BUFFER_SELECT` | select buffer from sqe->buf_group |
| `IOSQE_CQE_SKIP_SUCCESS` | don't post CQE if request succeeded |
| `IOSQE_FIXED_FILE` | sqe->flags |
| `IOSQE_IO_DRAIN` | issue after inflight IO |
| `IOSQE_IO_HARDLINK` | like LINK, but stronger |
| `IOSQE_IO_LINK` | links next sqe |
| `KEY_10CHANNELSDOWN` | 10 channels down (10-) |
| `KEY_10CHANNELSUP` | 10 channels up (10+) |
| `KEY_ADDRESSBOOK` | AL Contacts/Address Book |
| `KEY_ALL_APPLICATIONS` | AC Desktop Show All Applications |
| `KEY_ALS_TOGGLE` | Ambient light sensor |
| `KEY_APPSELECT` | AL Select Task/Application |
| `KEY_ASPECT_RATIO` | HUTRR37: Aspect |
| `KEY_ASSISTANT` | AL Context-aware desktop assistant |
| `KEY_ATTENDANT_TOGGLE` | Attendant call on or off |
| `KEY_AUDIO` | AL Audio Browser |
| `KEY_AUDIO_DESC` | Toggle Audio Description: refers to an audio service that helps blind and visually impaired consumers understand the action in a program. |
| `KEY_AUTOPILOT_ENGAGE_TOGGLE` | Toggle Autopilot engagement |
| `KEY_BACK` | AC Back |
| `KEY_BOOKMARKS` | AC Bookmarks |
| `KEY_BRIGHTNESS_AUTO` | Set Auto Brightness: manual brightness control is off, rely on ambient |
| `KEY_BRIGHTNESS_CYCLE` | brightness up, after max is min |
| `KEY_BRIGHTNESS_MAX` | Set Brightness to Maximum |
| `KEY_BRIGHTNESS_MIN` | Set Brightness to Minimum |
| `KEY_BRIGHTNESS_TOGGLE` | Turn display (LCD) on and off |
| `KEY_BRIGHTNESS_ZERO` | Set Auto Brightness: manual brightness control is off, rely on ambient |
| `KEY_BUTTONCONFIG` | AL Button Configuration |
| `KEY_CALC` | AL Calculator |
| `KEY_CANCEL` | AC Cancel |
| `KEY_CD` | Media Select CD |
| `KEY_CHANNELDOWN` | Channel Decrement |
| `KEY_CHANNELUP` | Channel Increment |
| `KEY_CLOSE` | AC Close |
| `KEY_COFFEE` | AL Terminal Lock/Screensaver |
| `KEY_CONFIG` | AL Consumer Control Configuration |
| `KEY_CONTEXT_MENU` | GenDesc - system context menu |
| `KEY_CONTROLPANEL` | AL Control Panel |
| `KEY_COPY` | AC Copy |
| `KEY_CUT` | AC Cut |
| `KEY_DASHBOARD` | AC Desktop Show All Applications |
| `KEY_DATA` | Control a data application associated with the currently viewed channel, e.g. teletext or data broadcast application (MHEG, MHP, HbbTV, etc.) |
| `KEY_DATABASE` | AL Database App |
| `KEY_DICTATE` | Start or Stop Voice Dictation Session (HUTRR99) |
| `KEY_DIRECTION` | Display orientation for e.g. tablets |
| `KEY_DISPLAY_OFF` | display device to off state |
| `KEY_DISPLAYTOGGLE` | Turn display (LCD) on and off |
| `KEY_DVD` | Media Select DVD |
| `KEY_EDITOR` | AL Text Editor |
| `KEY_EMOJI_PICKER` | Show/hide emoji picker (HUTRR101) |
| `KEY_EXIT` | AC Exit |
| `KEY_FILE` | AL Local Machine Browser |
| `KEY_FINANCE` | AL Checkbook/Finance |
| `KEY_FIND` | AC Search |
| `KEY_FORWARD` | AC Forward |
| `KEY_FORWARDMAIL` | AC Forward Msg |
| `KEY_FRAMEBACK` | Consumer - transport controls |
| `KEY_FULL_SCREEN` | AC View Toggle |
| `KEY_GAMES` | Media Select Games |
| `KEY_GRAPHICSEDITOR` | AL Graphics Editor |
| `KEY_HANGUP_PHONE` | Decline incoming call |
| `KEY_HELP` | AL Integrated Help Center |
| `KEY_HOMEPAGE` | AC Home |
| `KEY_IMAGES` | AL Image Browser |
| `KEY_INFO` | AL OEM Features/Tips/Tutorial |
| `KEY_JOURNAL` | AL Log/Journal/Timecard |
| `KEY_KBD_LAYOUT_NEXT` | AC Next Keyboard Layout Select |
| `KEY_KBD_LCD_MENU1` | Some keyboards have a buildin LCD panel where the contents are controlled by the host. |
| `KEY_LAST` | Recall Last |
| `KEY_LIGHTS_TOGGLE` | Reading light on or off |
| `KEY_LINK_PHONE` | AL Phone Syncing |
| `KEY_LOGOFF` | AL Logoff |
| `KEY_MACRO1` | Some keyboards have keys which do not have a defined meaning, these keys are intended to be programmed / bound to macros by the user. |
| `KEY_MACRO_RECORD_START` | Some keyboards with the macro-keys described above have some extra keys for controlling the host-side software responsible for the macro handling: -A macro recording start/stop key. |
| `KEY_MARK_WAYPOINT` | Shortcut Keys |
| `KEY_MEDIA_REPEAT` | Consumer - transport control |
| `KEY_MEDIA_TOP_MENU` | Show Top Menu of the Media (e.g. DVD) |
| `KEY_MEMO` | Media Select Messages |
| `KEY_MENU` | Menu (show menu) |
| `KEY_MESSENGER` | AL Instant Messaging |
| `KEY_MICMUTE` | Mute / unmute the microphone |
| `KEY_MIN_INTERESTING` | We avoid low common keys in module aliases so they don't get huge. |
| `KEY_NEW` | AC New |
| `KEY_NEWS` | AL Newsreader |
| `KEY_NEXT_ELEMENT` | Move the focus to the next or previous user controllable element within a UI container |
| `KEY_NOTIFICATION_CENTER` | Show/hide the notification center |
| `KEY_NUMERIC_0` | used by phones, remote controls, |
| `KEY_NUMERIC_1` | and other keypads |
| `KEY_NUMERIC_A` | Phone key A - HUT Telephony 0xb9 |
| `KEY_OPEN` | AC Open |
| `KEY_PASTE` | AC Paste |
| `KEY_PC` | Media Select Computer |
| `KEY_PHONE` | Media Select Telephone |
| `KEY_PICKUP_PHONE` | Answer incoming call |
| `KEY_POWER` | SC System Power Down |
| `KEY_PRESENTATION` | AL Presentation App |
| `KEY_PRINT` | AC Print |
| `KEY_PRIVACY_SCREEN_TOGGLE` | Electronic privacy screen control |
| `KEY_PROGRAM` | Media Select Program Guide |
| `KEY_PROPS` | AC Properties |
| `KEY_PVR` | Media Select Home |
| `KEY_REDO` | AC Redo/Repeat |
| `KEY_REFRESH` | AC Refresh |
| `KEY_REFRESH_RATE_TOGGLE` | Display refresh rate toggle |
| `KEY_REPLY` | AC Reply |
| `KEY_RESERVED` | Keys and buttons |
| `KEY_RFKILL` | Key that controls all radios |
| `KEY_RIGHT_UP` | Diagonal movement keys |
| `KEY_ROOT_MENU` | Show Device's Root Menu |
| `KEY_ROTATE_DISPLAY` | Display orientation for e.g. tablets |
| `KEY_ROTATE_LOCK_TOGGLE` | Display rotation lock |
| `KEY_SAT` | Media Select Satellite |
| `KEY_SAVE` | AC Save |
| `KEY_SCALE` | AL Compiz Scale (Expose) |
| `KEY_SCREEN` | HUTRR37: Aspect |
| `KEY_SCREENLOCK` | AL Terminal Lock/Screensaver |
| `KEY_SCREENSAVER` | AL Screen Saver |
| `KEY_SELECTIVE_SCREENSHOT` | Select an area of screen to be copied |
| `KEY_SEND` | AC Send |
| `KEY_SLEEP` | SC System Sleep |
| `KEY_SPELLCHECK` | AL Spell Check |
| `KEY_SPREADSHEET` | AL Spreadsheet |
| `KEY_STOP` | AC Stop |
| `KEY_SWITCHVIDEOMODE` | Cycle between available video outputs (Monitor/LCD/TV-out/etc) |
| `KEY_TAPE` | Media Select Tape |
| `KEY_TASKMANAGER` | AL Task/Project Manager |
| `KEY_TOUCHPAD_TOGGLE` | Request switch touchpad on or off |
| `KEY_TUNER` | Media Select Tuner |
| `KEY_TV` | Media Select TV |
| `KEY_TV2` | Media Select Cable |
| `KEY_UNDO` | AC Undo |
| `KEY_VCR` | Media Select VCR |
| `KEY_VCR2` | VCR Plus |
| `KEY_VIDEO` | AL Movie Browser |
| `KEY_VIDEO_NEXT` | drive next video source |
| `KEY_VIDEO_PREV` | drive previous video source |
| `KEY_VIDEOPHONE` | Media Select Video Phone |
| `KEY_VOD` | Video on Demand |
| `KEY_VOICECOMMAND` | Listening Voice Command |
| `KEY_VOICEMAIL` | AL Voicemail |
| `KEY_WAKEUP` | System Wake Up |
| `KEY_WIMAX` | Wireless WAN (LTE, UMTS, GSM, etc.) |
| `KEY_WORDPROCESSOR` | AL Word Processor |
| `KEY_WPS_BUTTON` | WiFi Protected Setup key |
| `KEY_WWAN` | Wireless WAN (LTE, UMTS, GSM, etc.) |
| `KEY_WWW` | AL Internet Browser |
| `KEY_ZOOM` | AC View Toggle |
| `KEY_ZOOMIN` | AC Zoom In |
| `KEY_ZOOMOUT` | AC Zoom Out |
| `KEY_ZOOMRESET` | AC Zoom |
| `LED_NUML` | LEDs |
| `MSC_SERIAL` | Misc events |
| `MT_TOOL_FINGER` | MT_TOOL types |
| `REL_RESERVED` | 0x0a is reserved and should not be used in input drivers. |
| `REL_X` | Relative axes |
| `REP_DELAY` | Autorepeat values |
| `SND_CLICK` | Sounds |
| `SPLICE_F_FD_IN_FIXED` | the last bit of __u32 |
| `SW_CAMERA_LENS_COVER` | set = lens covered |
| `SW_DOCK` | set = plugged into dock |
| `SW_FRONT_PROXIMITY` | set = front proximity sensor active |
| `SW_HEADPHONE_INSERT` | set = inserted |
| `SW_JACK_PHYSICAL_INSERT` | set = mechanical switch set |
| `SW_KEYPAD_SLIDE` | set = keypad slide out |
| `SW_LID` | set = lid shut |
| `SW_LINEIN_INSERT` | set = inserted |
| `SW_LINEOUT_INSERT` | set = inserted |
| `SW_MACHINE_COVER` | set = cover closed |
| `SW_MICROPHONE_INSERT` | set = inserted |
| `SW_MUTE_DEVICE` | set = device disabled |
| `SW_PEN_INSERTED` | set = pen inserted |
| `SW_RADIO` | deprecated |
| `SW_RFKILL_ALL` | rfkill master switch, type "any" set = radio enabled |
| `SW_ROTATE_LOCK` | set = rotate locked/disabled |
| `SW_TABLET_MODE` | set = tablet mode |
| `SW_VIDEOOUT_INSERT` | set = inserted |
| `SYN_REPORT` | Synchronization events. |

## Procedures

| Name | Summary |
| --- | --- |
| `epoll_ctl` | Adds, changes or removes `fd` in the epoll set `epfd`; returns 0, or -1 with `errno` set. |
| `inotify_init` | Creates an inotify instance with `flags` (`IN_NONBLOCK`, `IN_CLOEXEC`); returns its descriptor, or -1 with `errno` set. |
| `io_uring_enter` | Submits `to_submit` entries and waits for `min_complete` completions; returns what the kernel does, or -1 with `errno` set. |
| `io_uring_register` | Registers the resources `opcode` names (`IORING_REGISTER_*`) with the ring; returns what the kernel does, or -1 with `errno` set. |
| `io_uring_setup` | Creates an io_uring of `entries` submission entries and fills in `p`; returns its descriptor, or -1 with `errno` set. |

The docs site also lists 693 declarations that have no description.

---

Generated from [`stdlib/Linux/module.jai`](https://github.com/matteopolak/jacket/blob/main/stdlib/Linux/module.jai) and its doc comments. Fix the source, not this page.
