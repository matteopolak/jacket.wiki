# Android

> **API reference:** [Android on the docs site](https://jacket.matteopolak.com/api/Android) has every declaration with its signature, examples and source link.

Bindings to the Android NDK: the native activity and its event loop, assets, input, native windows and
the system log, plus the media and camera APIs when `INCLUDE_MEDIA_BINDINGS` or `INCLUDE_CAMERA_BINDINGS`
is on.

## Import

```jai
#import "Android";
```

## Parameters

| Parameter | Default | Meaning |
| --- | --- | --- |
| `INCLUDE_MEDIA_BINDINGS` | `false` | Includes the bindings for the NDK's media APIs. |
| `INCLUDE_CAMERA_BINDINGS` | `false` | Includes the bindings for the NDK's camera API. |

## Types

| Name | Summary |
| --- | --- |
| `__android_aborter_function` | Prototype for the 'abort' function that is called when liblog will abort due to `__android_log_assert` failures. |
| `__android_log_message` | Logger data struct used for writing log messages to liblog via `__android_log_write_logger_data()` and sending log messages to user defined loggers specified in... |
| `__android_logger_function` | Prototype for the 'logger' function that is called for every log message. |
| `ACAMERA` | Possible data types of a metadata entry. |
| `acamera_metadata_enum_acamera_automotive_lens_facing` | `ACAMERA_AUTOMOTIVE_LENS_FACING` |
| `acamera_metadata_enum_acamera_automotive_location` | `ACAMERA_AUTOMOTIVE_LOCATION` |
| `acamera_metadata_enum_acamera_black_level_lock` | `ACAMERA_BLACK_LEVEL_LOCK` |
| `acamera_metadata_enum_acamera_color_correction_aberration_mode` | `ACAMERA_COLOR_CORRECTION_ABERRATION_MODE` |
| `acamera_metadata_enum_acamera_color_correction_mode` | `ACAMERA_COLOR_CORRECTION_MODE` |
| `acamera_metadata_enum_acamera_control_ae_antibanding_mode` | `ACAMERA_CONTROL_AE_ANTIBANDING_MODE` |
| `acamera_metadata_enum_acamera_control_ae_lock` | `ACAMERA_CONTROL_AE_LOCK` |
| `acamera_metadata_enum_acamera_control_ae_lock_available` | `ACAMERA_CONTROL_AE_LOCK_AVAILABLE` |
| `acamera_metadata_enum_acamera_control_ae_mode` | `ACAMERA_CONTROL_AE_MODE` |
| `acamera_metadata_enum_acamera_control_ae_precapture_trigger` | `ACAMERA_CONTROL_AE_PRECAPTURE_TRIGGER` |
| `acamera_metadata_enum_acamera_control_ae_state` | `ACAMERA_CONTROL_AE_STATE` |
| `acamera_metadata_enum_acamera_control_af_mode` | `ACAMERA_CONTROL_AF_MODE` |
| `acamera_metadata_enum_acamera_control_af_scene_change` | `ACAMERA_CONTROL_AF_SCENE_CHANGE` |
| `acamera_metadata_enum_acamera_control_af_state` | `ACAMERA_CONTROL_AF_STATE` |
| `acamera_metadata_enum_acamera_control_af_trigger` | `ACAMERA_CONTROL_AF_TRIGGER` |
| `acamera_metadata_enum_acamera_control_autoframing` | `ACAMERA_CONTROL_AUTOFRAMING` |
| `acamera_metadata_enum_acamera_control_autoframing_available` | `ACAMERA_CONTROL_AUTOFRAMING_AVAILABLE` |
| `acamera_metadata_enum_acamera_control_autoframing_state` | `ACAMERA_CONTROL_AUTOFRAMING_STATE` |
| `acamera_metadata_enum_acamera_control_awb_lock` | `ACAMERA_CONTROL_AWB_LOCK` |
| `acamera_metadata_enum_acamera_control_awb_lock_available` | `ACAMERA_CONTROL_AWB_LOCK_AVAILABLE` |
| `acamera_metadata_enum_acamera_control_awb_mode` | `ACAMERA_CONTROL_AWB_MODE` |
| `acamera_metadata_enum_acamera_control_awb_state` | `ACAMERA_CONTROL_AWB_STATE` |
| `acamera_metadata_enum_acamera_control_capture_intent` | `ACAMERA_CONTROL_CAPTURE_INTENT` |
| `acamera_metadata_enum_acamera_control_effect_mode` | `ACAMERA_CONTROL_EFFECT_MODE` |
| `acamera_metadata_enum_acamera_control_enable_zsl` | `ACAMERA_CONTROL_ENABLE_ZSL` |
| `acamera_metadata_enum_acamera_control_extended_scene_mode` | `ACAMERA_CONTROL_EXTENDED_SCENE_MODE` |
| `acamera_metadata_enum_acamera_control_low_light_boost_state` | `ACAMERA_CONTROL_LOW_LIGHT_BOOST_STATE` |
| `acamera_metadata_enum_acamera_control_mode` | `ACAMERA_CONTROL_MODE` |
| `acamera_metadata_enum_acamera_control_scene_mode` | `ACAMERA_CONTROL_SCENE_MODE` |
| `acamera_metadata_enum_acamera_control_settings_override` | `ACAMERA_CONTROL_SETTINGS_OVERRIDE` |
| `acamera_metadata_enum_acamera_control_video_stabilization_mode` | `ACAMERA_CONTROL_VIDEO_STABILIZATION_MODE` |
| `acamera_metadata_enum_acamera_depth_available_depth_stream_configurations` | `ACAMERA_DEPTH_AVAILABLE_DEPTH_STREAM_CONFIGURATIONS` |
| `acamera_metadata_enum_acamera_depth_available_depth_stream_configurations_maximum_resolution` | `ACAMERA_DEPTH_AVAILABLE_DEPTH_STREAM_CONFIGURATIONS_MAXIMUM_RESOLUTION` |
| `acamera_metadata_enum_acamera_depth_available_dynamic_depth_stream_configurations` | `ACAMERA_DEPTH_AVAILABLE_DYNAMIC_DEPTH_STREAM_CONFIGURATIONS` |
| `acamera_metadata_enum_acamera_depth_available_dynamic_depth_stream_configurations_maximum_resolution` | `ACAMERA_DEPTH_AVAILABLE_DYNAMIC_DEPTH_STREAM_CONFIGURATIONS_MAXIMUM_RESOLUTION` |
| `acamera_metadata_enum_acamera_depth_depth_is_exclusive` | `ACAMERA_DEPTH_DEPTH_IS_EXCLUSIVE` |
| `acamera_metadata_enum_acamera_distortion_correction_mode` | `ACAMERA_DISTORTION_CORRECTION_MODE` |
| `acamera_metadata_enum_acamera_edge_mode` | `ACAMERA_EDGE_MODE` |
| `acamera_metadata_enum_acamera_flash_info_available` | `ACAMERA_FLASH_INFO_AVAILABLE` |
| `acamera_metadata_enum_acamera_flash_mode` | `ACAMERA_FLASH_MODE` |
| `acamera_metadata_enum_acamera_flash_state` | `ACAMERA_FLASH_STATE` |
| `acamera_metadata_enum_acamera_heic_available_heic_stream_configurations` | `ACAMERA_HEIC_AVAILABLE_HEIC_STREAM_CONFIGURATIONS` |
| `acamera_metadata_enum_acamera_heic_available_heic_stream_configurations_maximum_resolution` | `ACAMERA_HEIC_AVAILABLE_HEIC_STREAM_CONFIGURATIONS_MAXIMUM_RESOLUTION` |
| `acamera_metadata_enum_acamera_hot_pixel_mode` | `ACAMERA_HOT_PIXEL_MODE` |
| `acamera_metadata_enum_acamera_info_supported_hardware_level` | `ACAMERA_INFO_SUPPORTED_HARDWARE_LEVEL` |
| `acamera_metadata_enum_acamera_jpegr_available_jpeg_r_stream_configurations` | `ACAMERA_JPEGR_AVAILABLE_JPEG_R_STREAM_CONFIGURATIONS` |
| `acamera_metadata_enum_acamera_jpegr_available_jpeg_r_stream_configurations_maximum_resolution` | `ACAMERA_JPEGR_AVAILABLE_JPEG_R_STREAM_CONFIGURATIONS_MAXIMUM_RESOLUTION` |
| `acamera_metadata_enum_acamera_lens_facing` | `ACAMERA_LENS_FACING` |
| `acamera_metadata_enum_acamera_lens_info_focus_distance_calibration` | `ACAMERA_LENS_INFO_FOCUS_DISTANCE_CALIBRATION` |
| `acamera_metadata_enum_acamera_lens_optical_stabilization_mode` | `ACAMERA_LENS_OPTICAL_STABILIZATION_MODE` |
| `acamera_metadata_enum_acamera_lens_pose_reference` | `ACAMERA_LENS_POSE_REFERENCE` |
| `acamera_metadata_enum_acamera_lens_state` | `ACAMERA_LENS_STATE` |
| `acamera_metadata_enum_acamera_logical_multi_camera_sensor_sync_type` | `ACAMERA_LOGICAL_MULTI_CAMERA_SENSOR_SYNC_TYPE` |
| `acamera_metadata_enum_acamera_noise_reduction_mode` | `ACAMERA_NOISE_REDUCTION_MODE` |
| `acamera_metadata_enum_acamera_request_available_capabilities` | `ACAMERA_REQUEST_AVAILABLE_CAPABILITIES` |
| `acamera_metadata_enum_acamera_request_available_color_space_profiles_map` | `ACAMERA_REQUEST_AVAILABLE_COLOR_SPACE_PROFILES_MAP` |
| `acamera_metadata_enum_acamera_request_available_dynamic_range_profiles_map` | `ACAMERA_REQUEST_AVAILABLE_DYNAMIC_RANGE_PROFILES_MAP` |
| `acamera_metadata_enum_acamera_scaler_available_recommended_stream_configurations` | `ACAMERA_SCALER_AVAILABLE_RECOMMENDED_STREAM_CONFIGURATIONS` |
| `acamera_metadata_enum_acamera_scaler_available_stream_configurations` | `ACAMERA_SCALER_AVAILABLE_STREAM_CONFIGURATIONS` |
| `acamera_metadata_enum_acamera_scaler_available_stream_configurations_maximum_resolution` | `ACAMERA_SCALER_AVAILABLE_STREAM_CONFIGURATIONS_MAXIMUM_RESOLUTION` |
| `acamera_metadata_enum_acamera_scaler_available_stream_use_cases` | `ACAMERA_SCALER_AVAILABLE_STREAM_USE_CASES` |
| `acamera_metadata_enum_acamera_scaler_cropping_type` | `ACAMERA_SCALER_CROPPING_TYPE` |
| `acamera_metadata_enum_acamera_scaler_multi_resolution_stream_supported` | `ACAMERA_SCALER_MULTI_RESOLUTION_STREAM_SUPPORTED` |
| `acamera_metadata_enum_acamera_scaler_physical_camera_multi_resolution_stream_configurations` | `ACAMERA_SCALER_PHYSICAL_CAMERA_MULTI_RESOLUTION_STREAM_CONFIGURATIONS` |
| `acamera_metadata_enum_acamera_scaler_rotate_and_crop` | `ACAMERA_SCALER_ROTATE_AND_CROP` |
| `acamera_metadata_enum_acamera_sensor_info_color_filter_arrangement` | `ACAMERA_SENSOR_INFO_COLOR_FILTER_ARRANGEMENT` |
| `acamera_metadata_enum_acamera_sensor_info_lens_shading_applied` | `ACAMERA_SENSOR_INFO_LENS_SHADING_APPLIED` |
| `acamera_metadata_enum_acamera_sensor_info_timestamp_source` | `ACAMERA_SENSOR_INFO_TIMESTAMP_SOURCE` |
| `acamera_metadata_enum_acamera_sensor_pixel_mode` | `ACAMERA_SENSOR_PIXEL_MODE` |
| `acamera_metadata_enum_acamera_sensor_raw_binning_factor_used` | `ACAMERA_SENSOR_RAW_BINNING_FACTOR_USED` |
| `acamera_metadata_enum_acamera_sensor_reference_illuminant1` | `ACAMERA_SENSOR_REFERENCE_ILLUMINANT1` |
| `acamera_metadata_enum_acamera_sensor_test_pattern_mode` | `ACAMERA_SENSOR_TEST_PATTERN_MODE` |
| `acamera_metadata_enum_acamera_shading_mode` | `ACAMERA_SHADING_MODE` |
| `acamera_metadata_enum_acamera_statistics_face_detect_mode` | `ACAMERA_STATISTICS_FACE_DETECT_MODE` |
| `acamera_metadata_enum_acamera_statistics_hot_pixel_map_mode` | `ACAMERA_STATISTICS_HOT_PIXEL_MAP_MODE` |
| `acamera_metadata_enum_acamera_statistics_lens_shading_map_mode` | `ACAMERA_STATISTICS_LENS_SHADING_MAP_MODE` |
| `acamera_metadata_enum_acamera_statistics_ois_data_mode` | `ACAMERA_STATISTICS_OIS_DATA_MODE` |
| `acamera_metadata_enum_acamera_statistics_scene_flicker` | `ACAMERA_STATISTICS_SCENE_FLICKER` |
| `acamera_metadata_enum_acamera_sync_frame_number` | `ACAMERA_SYNC_FRAME_NUMBER` |
| `acamera_metadata_enum_acamera_sync_max_latency` | `ACAMERA_SYNC_MAX_LATENCY` |
| `acamera_metadata_enum_acamera_tonemap_mode` | `ACAMERA_TONEMAP_MODE` |
| `acamera_metadata_enum_acamera_tonemap_preset_curve` | `ACAMERA_TONEMAP_PRESET_CURVE` |
| `acamera_metadata_enum_android_automotive_lens_facing_t` | `ACAMERA_AUTOMOTIVE_LENS_FACING` |
| `acamera_metadata_enum_android_automotive_location_t` | `ACAMERA_AUTOMOTIVE_LOCATION` |
| `acamera_metadata_enum_android_black_level_lock_t` | `ACAMERA_BLACK_LEVEL_LOCK` |
| `acamera_metadata_enum_android_color_correction_aberration_mode_t` | `ACAMERA_COLOR_CORRECTION_ABERRATION_MODE` |
| `acamera_metadata_enum_android_color_correction_mode_t` | `ACAMERA_COLOR_CORRECTION_MODE` |
| `acamera_metadata_enum_android_control_ae_antibanding_mode_t` | `ACAMERA_CONTROL_AE_ANTIBANDING_MODE` |
| `acamera_metadata_enum_android_control_ae_lock_available_t` | `ACAMERA_CONTROL_AE_LOCK_AVAILABLE` |
| `acamera_metadata_enum_android_control_ae_lock_t` | `ACAMERA_CONTROL_AE_LOCK` |
| `acamera_metadata_enum_android_control_ae_mode_t` | `ACAMERA_CONTROL_AE_MODE` |
| `acamera_metadata_enum_android_control_ae_precapture_trigger_t` | `ACAMERA_CONTROL_AE_PRECAPTURE_TRIGGER` |
| `acamera_metadata_enum_android_control_ae_state_t` | `ACAMERA_CONTROL_AE_STATE` |
| `acamera_metadata_enum_android_control_af_mode_t` | `ACAMERA_CONTROL_AF_MODE` |
| `acamera_metadata_enum_android_control_af_scene_change_t` | `ACAMERA_CONTROL_AF_SCENE_CHANGE` |
| `acamera_metadata_enum_android_control_af_state_t` | `ACAMERA_CONTROL_AF_STATE` |
| `acamera_metadata_enum_android_control_af_trigger_t` | `ACAMERA_CONTROL_AF_TRIGGER` |
| `acamera_metadata_enum_android_control_autoframing_available_t` | `ACAMERA_CONTROL_AUTOFRAMING_AVAILABLE` |
| `acamera_metadata_enum_android_control_autoframing_state_t` | `ACAMERA_CONTROL_AUTOFRAMING_STATE` |
| `acamera_metadata_enum_android_control_autoframing_t` | `ACAMERA_CONTROL_AUTOFRAMING` |
| `acamera_metadata_enum_android_control_awb_lock_available_t` | `ACAMERA_CONTROL_AWB_LOCK_AVAILABLE` |
| `acamera_metadata_enum_android_control_awb_lock_t` | `ACAMERA_CONTROL_AWB_LOCK` |
| `acamera_metadata_enum_android_control_awb_mode_t` | `ACAMERA_CONTROL_AWB_MODE` |
| `acamera_metadata_enum_android_control_awb_state_t` | `ACAMERA_CONTROL_AWB_STATE` |
| `acamera_metadata_enum_android_control_capture_intent_t` | `ACAMERA_CONTROL_CAPTURE_INTENT` |
| `acamera_metadata_enum_android_control_effect_mode_t` | `ACAMERA_CONTROL_EFFECT_MODE` |
| `acamera_metadata_enum_android_control_enable_zsl_t` | `ACAMERA_CONTROL_ENABLE_ZSL` |
| `acamera_metadata_enum_android_control_extended_scene_mode_t` | `ACAMERA_CONTROL_EXTENDED_SCENE_MODE` |
| `acamera_metadata_enum_android_control_low_light_boost_state_t` | `ACAMERA_CONTROL_LOW_LIGHT_BOOST_STATE` |
| `acamera_metadata_enum_android_control_mode_t` | `ACAMERA_CONTROL_MODE` |
| `acamera_metadata_enum_android_control_scene_mode_t` | `ACAMERA_CONTROL_SCENE_MODE` |
| `acamera_metadata_enum_android_control_settings_override_t` | `ACAMERA_CONTROL_SETTINGS_OVERRIDE` |
| `acamera_metadata_enum_android_control_video_stabilization_mode_t` | `ACAMERA_CONTROL_VIDEO_STABILIZATION_MODE` |
| `acamera_metadata_enum_android_depth_available_depth_stream_configurations_maximum_resolution_t` | `ACAMERA_DEPTH_AVAILABLE_DEPTH_STREAM_CONFIGURATIONS_MAXIMUM_RESOLUTION` |
| `acamera_metadata_enum_android_depth_available_depth_stream_configurations_t` | `ACAMERA_DEPTH_AVAILABLE_DEPTH_STREAM_CONFIGURATIONS` |
| `acamera_metadata_enum_android_depth_available_dynamic_depth_stream_configurations_maximum_resolution_t` | `ACAMERA_DEPTH_AVAILABLE_DYNAMIC_DEPTH_STREAM_CONFIGURATIONS_MAXIMUM_RESOLUTION` |
| `acamera_metadata_enum_android_depth_available_dynamic_depth_stream_configurations_t` | `ACAMERA_DEPTH_AVAILABLE_DYNAMIC_DEPTH_STREAM_CONFIGURATIONS` |
| `acamera_metadata_enum_android_depth_depth_is_exclusive_t` | `ACAMERA_DEPTH_DEPTH_IS_EXCLUSIVE` |
| `acamera_metadata_enum_android_distortion_correction_mode_t` | `ACAMERA_DISTORTION_CORRECTION_MODE` |
| `acamera_metadata_enum_android_edge_mode_t` | `ACAMERA_EDGE_MODE` |
| `acamera_metadata_enum_android_flash_info_available_t` | `ACAMERA_FLASH_INFO_AVAILABLE` |
| `acamera_metadata_enum_android_flash_mode_t` | `ACAMERA_FLASH_MODE` |
| `acamera_metadata_enum_android_flash_state_t` | `ACAMERA_FLASH_STATE` |
| `acamera_metadata_enum_android_heic_available_heic_stream_configurations_maximum_resolution_t` | `ACAMERA_HEIC_AVAILABLE_HEIC_STREAM_CONFIGURATIONS_MAXIMUM_RESOLUTION` |
| `acamera_metadata_enum_android_heic_available_heic_stream_configurations_t` | `ACAMERA_HEIC_AVAILABLE_HEIC_STREAM_CONFIGURATIONS` |
| `acamera_metadata_enum_android_hot_pixel_mode_t` | `ACAMERA_HOT_PIXEL_MODE` |
| `acamera_metadata_enum_android_info_supported_hardware_level_t` | `ACAMERA_INFO_SUPPORTED_HARDWARE_LEVEL` |
| `acamera_metadata_enum_android_jpegr_available_jpeg_r_stream_configurations_maximum_resolution_t` | `ACAMERA_JPEGR_AVAILABLE_JPEG_R_STREAM_CONFIGURATIONS_MAXIMUM_RESOLUTION` |
| `acamera_metadata_enum_android_jpegr_available_jpeg_r_stream_configurations_t` | `ACAMERA_JPEGR_AVAILABLE_JPEG_R_STREAM_CONFIGURATIONS` |
| `acamera_metadata_enum_android_lens_facing_t` | `ACAMERA_LENS_FACING` |
| `acamera_metadata_enum_android_lens_info_focus_distance_calibration_t` | `ACAMERA_LENS_INFO_FOCUS_DISTANCE_CALIBRATION` |
| `acamera_metadata_enum_android_lens_optical_stabilization_mode_t` | `ACAMERA_LENS_OPTICAL_STABILIZATION_MODE` |
| `acamera_metadata_enum_android_lens_pose_reference_t` | `ACAMERA_LENS_POSE_REFERENCE` |
| `acamera_metadata_enum_android_lens_state_t` | `ACAMERA_LENS_STATE` |
| `acamera_metadata_enum_android_logical_multi_camera_sensor_sync_type_t` | `ACAMERA_LOGICAL_MULTI_CAMERA_SENSOR_SYNC_TYPE` |
| `acamera_metadata_enum_android_noise_reduction_mode_t` | `ACAMERA_NOISE_REDUCTION_MODE` |
| `acamera_metadata_enum_android_request_available_capabilities_t` | `ACAMERA_REQUEST_AVAILABLE_CAPABILITIES` |
| `acamera_metadata_enum_android_request_available_color_space_profiles_map_t` | `ACAMERA_REQUEST_AVAILABLE_COLOR_SPACE_PROFILES_MAP` |
| `acamera_metadata_enum_android_request_available_dynamic_range_profiles_map_t` | `ACAMERA_REQUEST_AVAILABLE_DYNAMIC_RANGE_PROFILES_MAP` |
| `acamera_metadata_enum_android_scaler_available_recommended_stream_configurations_t` | `ACAMERA_SCALER_AVAILABLE_RECOMMENDED_STREAM_CONFIGURATIONS` |
| `acamera_metadata_enum_android_scaler_available_stream_configurations_maximum_resolution_t` | `ACAMERA_SCALER_AVAILABLE_STREAM_CONFIGURATIONS_MAXIMUM_RESOLUTION` |
| `acamera_metadata_enum_android_scaler_available_stream_configurations_t` | `ACAMERA_SCALER_AVAILABLE_STREAM_CONFIGURATIONS` |
| `acamera_metadata_enum_android_scaler_available_stream_use_cases_t` | `ACAMERA_SCALER_AVAILABLE_STREAM_USE_CASES` |
| `acamera_metadata_enum_android_scaler_cropping_type_t` | `ACAMERA_SCALER_CROPPING_TYPE` |
| `acamera_metadata_enum_android_scaler_multi_resolution_stream_supported_t` | `ACAMERA_SCALER_MULTI_RESOLUTION_STREAM_SUPPORTED` |
| `acamera_metadata_enum_android_scaler_physical_camera_multi_resolution_stream_configurations_t` | `ACAMERA_SCALER_PHYSICAL_CAMERA_MULTI_RESOLUTION_STREAM_CONFIGURATIONS` |
| `acamera_metadata_enum_android_scaler_rotate_and_crop_t` | `ACAMERA_SCALER_ROTATE_AND_CROP` |
| `acamera_metadata_enum_android_sensor_info_color_filter_arrangement_t` | `ACAMERA_SENSOR_INFO_COLOR_FILTER_ARRANGEMENT` |
| `acamera_metadata_enum_android_sensor_info_lens_shading_applied_t` | `ACAMERA_SENSOR_INFO_LENS_SHADING_APPLIED` |
| `acamera_metadata_enum_android_sensor_info_timestamp_source_t` | `ACAMERA_SENSOR_INFO_TIMESTAMP_SOURCE` |
| `acamera_metadata_enum_android_sensor_pixel_mode_t` | `ACAMERA_SENSOR_PIXEL_MODE` |
| `acamera_metadata_enum_android_sensor_raw_binning_factor_used_t` | `ACAMERA_SENSOR_RAW_BINNING_FACTOR_USED` |
| `acamera_metadata_enum_android_sensor_reference_illuminant1_t` | `ACAMERA_SENSOR_REFERENCE_ILLUMINANT1` |
| `acamera_metadata_enum_android_sensor_test_pattern_mode_t` | `ACAMERA_SENSOR_TEST_PATTERN_MODE` |
| `acamera_metadata_enum_android_shading_mode_t` | `ACAMERA_SHADING_MODE` |
| `acamera_metadata_enum_android_statistics_face_detect_mode_t` | `ACAMERA_STATISTICS_FACE_DETECT_MODE` |
| `acamera_metadata_enum_android_statistics_hot_pixel_map_mode_t` | `ACAMERA_STATISTICS_HOT_PIXEL_MAP_MODE` |
| `acamera_metadata_enum_android_statistics_lens_shading_map_mode_t` | `ACAMERA_STATISTICS_LENS_SHADING_MAP_MODE` |
| `acamera_metadata_enum_android_statistics_ois_data_mode_t` | `ACAMERA_STATISTICS_OIS_DATA_MODE` |
| `acamera_metadata_enum_android_statistics_scene_flicker_t` | `ACAMERA_STATISTICS_SCENE_FLICKER` |
| `acamera_metadata_enum_android_sync_frame_number_t` | `ACAMERA_SYNC_FRAME_NUMBER` |
| `acamera_metadata_enum_android_sync_max_latency_t` | `ACAMERA_SYNC_MAX_LATENCY` |
| `acamera_metadata_enum_android_tonemap_mode_t` | `ACAMERA_TONEMAP_MODE` |
| `acamera_metadata_enum_android_tonemap_preset_curve_t` | `ACAMERA_TONEMAP_PRESET_CURVE` |
| `acamera_metadata_section` | **Note:** The following enum values were incorrect and have been updated: enum old value updated value `ACAMERA_CONTROL_SETTINGS_OVERRIDE` `ACAMERA_CONTROL_START` + 49 `ACAMERA_CONTROL_START` + 52... |
| `acamera_metadata_section_start` | Hierarchy positions in enum space. |
| `acamera_metadata_section_start_t` | Hierarchy positions in enum space. |
| `acamera_metadata_section_t` | **Note:** The following enum values were incorrect and have been updated: enum old value updated value `ACAMERA_CONTROL_SETTINGS_OVERRIDE` `ACAMERA_CONTROL_START` + 49 `ACAMERA_CONTROL_START` + 52... |
| `acamera_metadata_tag` | Main enum for camera metadata tags. |
| `acamera_metadata_tag_t` | Main enum for camera metadata tags. |
| `ACameraCaptureFailure` | Struct to describe a capture failure |
| `ACameraCaptureSession_captureCallback_bufferLost` | The definition of camera buffer lost callback. |
| `ACameraCaptureSession_captureCallback_failed` | The definition of camera capture failure callback. |
| `ACameraCaptureSession_captureCallback_result` | The definition of camera capture progress/result callback. |
| `ACameraCaptureSession_captureCallback_sequenceAbort` | The definition of camera sequence aborted callback. |
| `ACameraCaptureSession_captureCallback_sequenceEnd` | The definition of camera sequence end callback. |
| `ACameraCaptureSession_captureCallback_start` | The definition of camera capture start callback. |
| `ACameraCaptureSession_captureCallback_startV2` | The definition of camera capture start callback. |
| `ACameraCaptureSession_captureCallbacks` | `ACaptureCaptureSession_captureCallbacks` structure used in `ACameraCaptureSession_capture` and... |
| `ACameraCaptureSession_captureCallbacksV2` | This has the same functionality as `ACameraCaptureSession_captureCallbacks`, with the exception that `captureCallback_startV2` callback is used... |
| `ACameraCaptureSession_logicalCamera_captureCallback_failed` | The definition of logical camera capture failure callback. |
| `ACameraCaptureSession_logicalCamera_captureCallback_result` | The definition of final capture result callback with logical multi-camera support. |
| `ACameraCaptureSession_logicalCamera_captureCallbacks` | This has the same functionality as `ACameraCaptureSession_captureCallbacks`, with the exception that an onLogicalCameraCaptureCompleted callback... |
| `ACameraCaptureSession_logicalCamera_captureCallbacksV2` | This has the same functionality as `ACameraCaptureSession_logicalCamera_captureCallbacks`, with the exception that an... |
| `ACameraCaptureSession_prepareCallback` | The definition of camera capture session onWindowPrepared callback. |
| `ACameraCaptureSession_stateCallback` | The definition of camera capture session state callback. |
| `ACameraCaptureSession_stateCallbacks` | Capture session state callbacks used in `ACameraDevice_createCaptureSession` and... |
| `ACameraDevice_ErrorStateCallback` | Camera device error state callbacks to be used in `ACameraDevice_StateCallbacks`. |
| `ACameraDevice_request_template` | Capture request pre-defined template types, used in `ACameraDevice_createCaptureRequest` and... |
| `ACameraDevice_StateCallback` | Camera device state callbacks to be used in `ACameraDevice_StateCallbacks`. |
| `ACameraDevice_StateCallbacks` | Applications' callbacks for camera device state changes, register with `ACameraManager_openCamera`. |
| `ACameraDevice_stateCallbacks` | For backward compatiblity. |
| `ACameraIdList` | Struct to hold list of camera device Ids. |
| `ACameraManager_AccessPrioritiesChangedCallback` | Definition of camera access permission change callback. |
| `ACameraManager_AvailabilityCallback` | Definition of camera availability callbacks. |
| `ACameraManager_AvailabilityCallbacks` | A listener for camera devices becoming available or unavailable to open. |
| `ACameraManager_AvailabilityListener` | A listener for camera devices becoming available or unavailable to open. |
| `ACameraManager_ExtendedAvailabilityCallbacks` | A listener for camera devices becoming available/unavailable to open or when the camera access permissions change. |
| `ACameraManager_ExtendedAvailabilityListener` | A listener for camera devices becoming available/unavailable to open or when the camera access permissions change. |
| `ACameraManager_PhysicalCameraAvailabilityCallback` | Definition of physical camera availability callbacks. |
| `ACameraMetadata_const_entry` | A single read-only camera metadata entry. |
| `ACameraMetadata_entry` | A single camera metadata entry. |
| `ACameraMetadata_rational` | Definition of rational data type in `ACameraMetadata`. |
| `AChoreographer_frameCallback` | Prototype of the function that is called when a new frame is being rendered. |
| `AChoreographer_frameCallback64` | Prototype of the function that is called when a new frame is being rendered. |
| `AChoreographer_refreshRateCallback` | Prototype of the function that is called when the display refresh rate changes. |
| `AChoreographer_vsyncCallback` | Prototype of the function that is called when a new frame is being rendered. |
| `AIMAGE_FORMATS` | `AImage` supported formats: `AImageReader` only guarantees the support for the formats listed here. |
| `AImageCropRect` | Data type describing an cropped rectangle returned by `AImage_getCropRect`. |
| `AImageReader_BufferRemovedCallback` | Signature of the callback which is called when `AImageReader` is about to remove a buffer. |
| `AImageReader_BufferRemovedListener` | A listener to the `AHardwareBuffer` removal event, use `AImageReader_setBufferRemovedListener` to register the... |
| `AImageReader_ImageCallback` | Signature of the callback which is called when a new image is available from `AImageReader`. |
| `ALogicalCameraCaptureFailure` | Struct to describe a logical camera capture failure |
| `AMEDIACODEC_BUFFER_FLAG` | Definitions of per-buffer flags for operation with NdkMediaCodec. |
| `AMediaCodecOnAsyncError` | Called when the MediaCodec encountered an error. |
| `AMediaCodecOnAsyncFormatChanged` | Called when the output format has changed. |
| `AMediaCodecOnAsyncInputAvailable` | Called when an input buffer becomes available. |
| `AMediaCodecOnAsyncOutputAvailable` | Called when an output buffer becomes available. |
| `AMediaCodecOnFrameRendered` | Called when an output frame has rendered on the output surface. |
| `AMediaDataSourceClose` | Called to close the data source, unblock reads, and release associated resources. |
| `AMediaDataSourceGetAvailableSize` | Called to get an estimate of the number of bytes that can be read from this data source starting at \|offset\| without blocking for I/O. |
| `AMediaDataSourceGetSize` | Called to get the size of the data source. |
| `AMediaDataSourceReadAt` | Called to request data from the given \|offset\|. |
| `AMediaDrmKeyRequestType` | Introduced in API 33. |
| `AMediaDrmKeyValue` | Data type containing {key, value} pair |
| `AMediaDrmKeyValuePair` | Data type containing {key, value} pair |
| `Android_App` | This is the interface for the standard glue code of a threaded application. |
| `ANDROID_BITMAP_FLAGS_ALPHA` | Bitmap alpha format |
| `ANDROID_BITMAP_RESULT` | AndroidBitmap functions result code. |
| `android_LogPriority` | Android log priority values, in increasing order of priority. |
| `Android_Poll_Source` | Data associated with an `ALooper` fd that will be returned as the "outData" when that source has data ready. |
| `AndroidBitmap_CompressWriteFunc` | User-defined function for writing the output of compression. |
| `AndroidBitmapCompressFormat` | Specifies the formats that can be compressed to with `AndroidBitmap_compress`. |
| `AndroidBitmapFormat` | Bitmap pixel format. |
| `AndroidBitmapInfo` | Bitmap info, see `AndroidBitmap_getInfo`. |
| `anon_enum_3` | Flag for an obb file, returned by `AObbInfo_getFlags`. |
| `AOBB_STATE` | The different states of a OBB storage passed to `AStorageManager_obbCallbackFunc`. |
| `AREPORTING_MODE` | Sensor Reporting Modes. |
| `ASENSOR_ADDITIONAL_INFO` | Sensor Additional Info Types. |
| `ASENSOR_DIRECT_CHANNEL_TYPE` | Sensor Direct Channel Type. |
| `ASENSOR_DIRECT_RATE` | Sensor Direct Report Rates. |
| `ASENSOR_STATUS` | Sensor accuracy measure. |
| `ASENSOR_TYPE` | Sensor types. |
| `ASensorEvent` | LINT.IfChange |
| `ASensorList` | `ASensorList` is an array of reference to `ASensor`. |
| `ASensorManager` | LINT.ThenChange(hardware/libhardware/include/hardware/sensors.h) |
| `ASensorRef` | `ASensorRef` is a type for constant pointers to `ASensor`. |
| `ASensorVector` | **Note:** changes to these structs have to be backward compatible |
| `AStorageManager_obbCallbackFunc` | Callback function for asynchronous calls made on OBB files. |
| `AVsyncId` | The identifier of a frame timeline. |
| `AWINDOW_FLAG` | Window flags, as per the Java API at android.view.WindowManager.LayoutParams. |
| `camera_status_t` | Camera status enum types. |
| `CAPTURE_FAILURE_REASON` | Enum for describing error reason in `ACameraCaptureFailure` |
| `ERROR` | Enum for `ACameraDevice_ErrorStateCallback` error code |
| `log_id` | Identifies a specific log buffer for `__android_log_buf_write` and `__android_log_buf_print`. |
| `log_id_t` | Identifies a specific log buffer for `__android_log_buf_write` and `__android_log_buf_print`. |
| `media_status_t` | Media error message types returned from NDK media functions. |
| `OutputFormat` | Defines the output format. |
| `PsshEntry` | mapping of crypto scheme uuid to the scheme specific data for that scheme |
| `PsshInfo` | list of crypto schemes and their data |

## Constants

| Name | Summary |
| --- | --- |
| `__ANDROID_API_FUTURE__` | Magic version number for an Android OS build which has not yet turned into an official release, for comparison against `__ANDROID_API__`. |
| `__ANDROID_API_G__` | Names the Gingerbread API level (9), for comparison against `__ANDROID_API__`. |
| `__ANDROID_API_I__` | Names the Ice-Cream Sandwich API level (14), for comparison against `__ANDROID_API__`. |
| `__ANDROID_API_J__` | Names the Jellybean API level (16), for comparison against `__ANDROID_API__`. |
| `__ANDROID_API_J_MR1__` | Names the Jellybean MR1 API level (17), for comparison against `__ANDROID_API__`. |
| `__ANDROID_API_J_MR2__` | Names the Jellybean MR2 API level (18), for comparison against `__ANDROID_API__`. |
| `__ANDROID_API_K__` | Names the KitKat API level (19), for comparison against `__ANDROID_API__`. |
| `__ANDROID_API_L__` | Names the Lollipop API level (21), for comparison against `__ANDROID_API__`. |
| `__ANDROID_API_L_MR1__` | Names the Lollipop MR1 API level (22), for comparison against `__ANDROID_API__`. |
| `__ANDROID_API_M__` | Names the Marshmallow API level (23), for comparison against `__ANDROID_API__`. |
| `__ANDROID_API_N__` | Names the Nougat API level (24), for comparison against `__ANDROID_API__`. |
| `__ANDROID_API_N_MR1__` | Names the Nougat MR1 API level (25), for comparison against `__ANDROID_API__`. |
| `__ANDROID_API_O__` | Names the Oreo API level (26), for comparison against `__ANDROID_API__`. |
| `__ANDROID_API_O_MR1__` | Names the Oreo MR1 API level (27), for comparison against `__ANDROID_API__`. |
| `__ANDROID_API_P__` | Names the Pie API level (28), for comparison against `__ANDROID_API__`. |
| `__ANDROID_API_Q__` | Names the Android 10 (aka "Q" or "Quince Tart") API level (29), for comparison against `__ANDROID_API__`. |
| `__ANDROID_API_R__` | Names the Android 11 (aka "R" or "Red Velvet Cake") API level (30), for comparison against `__ANDROID_API__`. |
| `__ANDROID_API_S__` | Names the Android 12 (aka "S" or "Snowcone") API level (31), for comparison against `__ANDROID_API__`. |
| `__ANDROID_API_T__` | Names the Android 13 (aka "T" or "Tiramisu") API level (33), for comparison against `__ANDROID_API__`. |
| `__ANDROID_API_U__` | Names the Android 14 (aka "U" or "UpsideDownCake") API level (34), for comparison against `__ANDROID_API__`. |
| `__ANDROID_API_V__` | Names the Android 15 (aka "V" or "VanillaIceCream") API level (35), for comparison against `__ANDROID_API__`. |
| `__ANDROID_NDK__` | Set to 1 if this is an NDK, unset otherwise. |
| `__NDK_BETA__` | Set to 0 if this is a release build, or 1 for beta 1, 2 for beta 2, and so on. |
| `__NDK_BUILD__` | Build number for this NDK. |
| `__NDK_CANARY__` | Set to 1 if this is a canary build, 0 if not. |
| `__NDK_MAJOR__` | Major version of this NDK. |
| `__NDK_MINOR__` | Minor version of this NDK. |
| `AMOTION_EVENT_ACTION_POINTER_INDEX_SHIFT` | Bit shift for the action bits holding the pointer index as defined by |
| `ANDROID_BITMAP_RESUT_SUCCESS` | Backward compatibility: this macro used to be misspelled. |
| `ASENSOR_DELAY_INVALID` | The smallest `s32`, -2147483648. |
| `ASENSOR_MAGNETIC_FIELD_EARTH_MAX` | Maximum magnetic field on Earth's surface in uT |
| `ASENSOR_MAGNETIC_FIELD_EARTH_MIN` | Minimum magnetic field on Earth's surface in uT |
| `ASENSOR_STANDARD_GRAVITY` | Earth's gravity in m/s^2 |
| `JNI_ABORT` | free buffer w/o copying back |
| `JNI_COMMIT` | copy content, do not free buffer |
| `JNI_EDETACHED` | thread detached from the VM |
| `JNI_EEXIST` | VM already created |
| `JNI_EINVAL` | Invalid argument |
| `JNI_ENOMEM` | Out of memory |
| `JNI_ERR` | generic error |
| `JNI_EVERSION` | JNI version error |
| `JNI_FALSE` | Manifest constants. |
| `JNI_OK` | no error |
| `PROPERTY_ALGORITHMS` | String property name: a comma-separated list of cipher and mac algorithms supported by CryptoSession. |
| `PROPERTY_DESCRIPTION` | String property name: describes the DRM engine plugin |
| `PROPERTY_DEVICE_UNIQUE_ID` | Byte array property name: the device unique identifier is established during device provisioning and provides a means of uniquely identifying each device. |
| `PROPERTY_VENDOR` | String property name: identifies the maker of the DRM engine plugin |
| `PROPERTY_VERSION` | String property name: identifies the version of the DRM engine plugin |

## Procedures

| Name | Summary |
| --- | --- |
| `__android_log_assert` | Writes an assertion failure to the log (as `ANDROID_LOG_FATAL`) and to stderr, before calling [abort(3)](http://man7.org/linux/man-pages/man3/abort.3.html). |
| `__android_log_buf_print` | Writes a formatted string to log buffer `id`, with priority `prio` and tag `tag`. |
| `__android_log_buf_write` | Writes the constant string `text` to the log buffer `id`, with priority `prio` and tag `tag`. |
| `__android_log_call_aborter` | Calls the stored aborter function. |
| `__android_log_default_aborter` | Sets `android_set_abort_message()` on device then `aborts()`. |
| `__android_log_get_minimum_priority` | Gets the minimum priority that will be logged for this process. |
| `__android_log_is_loggable` | Use the per-tag properties "log.tag.<tagname>" along with the minimum priority from `__android_log_set_minimum_priority` to determine if a log... |
| `__android_log_is_loggable_len` | Use the per-tag properties "log.tag.<tagname>" along with the minimum priority from `__android_log_set_minimum_priority` to determine if a log... |
| `__android_log_logd_logger` | Writes the log message to logd. |
| `__android_log_print` | Writes a formatted string to the log, with priority `prio` and tag `tag`. |
| `__android_log_set_aborter` | Sets a user defined aborter function that is called for `__android_log_assert` failures. |
| `__android_log_set_default_tag` | Sets the default tag if no tag is provided when writing a log message. |
| `__android_log_set_logger` | Sets a user defined logger function. |
| `__android_log_set_minimum_priority` | Sets the minimum priority that will be logged for this process. |
| `__android_log_stderr_logger` | Writes the log message to stderr. |
| `__android_log_write` | Writes the constant string `text` to the log, with priority `prio` and tag `tag`. |
| `__android_log_write_log_message` | Writes the log message specified by `log_message`. |
| `AAssetManager_fromJava` | Given a Dalvik AssetManager object, obtain the corresponding native `AAssetManager` object. |
| `ACameraCaptureSession_abortCaptures` | Discard all captures currently pending and in-progress as fast as possible. |
| `ACameraCaptureSession_capture` | Submit an array of requests to be captured in sequence as a burst in the minimum of time possible. |
| `ACameraCaptureSession_captureV2` | This has the same functionality as `ACameraCaptureSession_capture`, with added support for v2 of camera callbacks, where the onCaptureStarted callback... |
| `ACameraCaptureSession_close` | Close this capture session. |
| `ACameraCaptureSession_getDevice` | Get the `ACameraDevice` pointer associated with this capture session in the device argument if the method succeeds. |
| `ACameraCaptureSession_logicalCamera_capture` | This has the same functionality as `ACameraCaptureSession_capture`, with added support for logical multi-camera where the capture callbacks supports... |
| `ACameraCaptureSession_logicalCamera_captureV2` | This has the same functionality as `ACameraCaptureSession_logical_capture`, with added support for v2 of logical multi-camera callbacks where the onCaptureStarted callback adds frame number in its... |
| `ACameraCaptureSession_logicalCamera_setRepeatingRequest` | This has the same functionality as `ACameraCaptureSession_setRepeatingRequest`, with added support for logical multi-camera where the capture... |
| `ACameraCaptureSession_logicalCamera_setRepeatingRequestV2` | This has the same functionality as `ACameraCaptureSession_logical_setRepeatingRequest`, with added support for v2 of logical multi-camera callbacks where the onCaptureStarted callback adds frame... |
| `ACameraCaptureSession_prepareWindow` | Pre-allocate all buffers for an output window. |
| `ACameraCaptureSession_setRepeatingRequest` | Request endlessly repeating capture of a sequence of images by this capture session. |
| `ACameraCaptureSession_setRepeatingRequestV2` | This has the same functionality as `ACameraCaptureSession_logical_setRepeatingRequest`, with added support for v2 of logical multi-camera callbacks where the onCaptureStarted callback adds frame... |
| `ACameraCaptureSession_setWindowPreparedCallback` | Set the callback that is called when the output window for which the client has requested pre-allocation of buffers through the... |
| `ACameraCaptureSession_stopRepeating` | Cancel any ongoing repeating capture set by `ACameraCaptureSession_setRepeatingRequest`. |
| `ACameraCaptureSession_updateSharedOutput` | Update shared `ACaptureSessionOutput`. |
| `ACameraDevice_close` | Close the connection and free this `ACameraDevice` synchronously. |
| `ACameraDevice_createCaptureRequest` | Create a `ACaptureRequest` for capturing images, initialized with template for a target use case. |
| `ACameraDevice_createCaptureRequest_withPhysicalIds` | Create a logical multi-camera `ACaptureRequest` for capturing images, initialized with template for a target use case, with the ability to specify physical camera... |
| `ACameraDevice_createCaptureSession` | application, it will be set to be the smallest supported size less than 1080p, by the camera device. |
| `ACameraDevice_createCaptureSessionWithSessionParameters` | Create a new camera capture session similar to `ACameraDevice_createCaptureSession`. |
| `ACameraDevice_getId` | Return the camera id associated with this camera device. |
| `ACameraDevice_isSessionConfigurationSupported` | Check whether a particular `ACaptureSessionOutputContainer` is supported by the camera device. |
| `ACameraManager_create` | Create `ACameraManager` instance. |
| `ACameraManager_delete` | Delete the `ACameraManager` instance and free its resources. |
| `ACameraManager_deleteCameraIdList` | Delete a list of camera devices allocated via `ACameraManager_getCameraIdList`. |
| `ACameraManager_getCameraCharacteristics` | Query the capabilities of a camera device. |
| `ACameraManager_getCameraIdList` | Create a list of currently connected camera devices, including cameras that may be in use by other camera API clients. |
| `ACameraManager_openCamera` | Open a connection to a camera with the given ID. |
| `ACameraManager_registerAvailabilityCallback` | Register camera availability callbacks. |
| `ACameraManager_registerExtendedAvailabilityCallback` | Register camera extended availability callbacks. |
| `ACameraManager_unregisterAvailabilityCallback` | Unregister camera availability callbacks. |
| `ACameraManager_unregisterExtendedAvailabilityCallback` | Unregister camera extended availability callbacks. |
| `ACameraMetadata_copy` | Create a copy of input `ACameraMetadata`. |
| `ACameraMetadata_free` | Free a `ACameraMetadata` structure. |
| `ACameraMetadata_fromCameraMetadata` | Return a `ACameraMetadata` that references the same data as android.hardware.camera2.CameraMetadata from Java API. |
| `ACameraMetadata_getAllTags` | List all the entry tags in input `ACameraMetadata`. |
| `ACameraMetadata_getConstEntry` | Get a metadata entry from an input `ACameraMetadata`. |
| `ACameraMetadata_isLogicalMultiCamera` | Helper function to check if a camera is logical multi-camera. |
| `ACameraOutputTarget_create` | Create a `ACameraOutputTarget` object. |
| `ACameraOutputTarget_free` | Free a `ACameraOutputTarget` object. |
| `ACaptureRequest_addTarget` | Add an `ACameraOutputTarget` object to `ACaptureRequest`. |
| `ACaptureRequest_copy` | Create a copy of input `ACaptureRequest`. |
| `ACaptureRequest_free` | Free a `ACaptureRequest` structure. |
| `ACaptureRequest_getAllTags` | List all the entry tags in input `ACaptureRequest`. |
| `ACaptureRequest_getConstEntry` | Get a metadata entry from input `ACaptureRequest`. |
| `ACaptureRequest_getConstEntry_physicalCamera` | Get a metadata entry from input `ACaptureRequest` for a physical camera backing a logical multi-camera device. |
| `ACaptureRequest_getUserContext` | Get the user context pointer of the `ACaptureRequest` |
| `ACaptureRequest_removeTarget` | Remove an `ACameraOutputTarget` object from `ACaptureRequest`. |
| `ACaptureRequest_setEntry_double` | Set/change a camera capture control entry with double data type. |
| `ACaptureRequest_setEntry_float` | Set/change a camera capture control entry with float data type. |
| `ACaptureRequest_setEntry_i32` | Set/change a camera capture control entry with signed 32 bits data type. |
| `ACaptureRequest_setEntry_i64` | Set/change a camera capture control entry with signed 64 bits data type. |
| `ACaptureRequest_setEntry_physicalCamera_double` | Set/change a camera capture control entry with double data type for a physical camera of a logical multi-camera device. |
| `ACaptureRequest_setEntry_physicalCamera_float` | Set/change a camera capture control entry with float data type for a physical camera of a logical multi-camera device. |
| `ACaptureRequest_setEntry_physicalCamera_i32` | Set/change a camera capture control entry with signed 32 bits data type for a physical camera of a logical multi-camera device. |
| `ACaptureRequest_setEntry_physicalCamera_i64` | Set/change a camera capture control entry with signed 64 bits data type for a physical camera of a logical multi-camera device. |
| `ACaptureRequest_setEntry_physicalCamera_rational` | Set/change a camera capture control entry with rational data type for a physical camera of a logical multi-camera device. |
| `ACaptureRequest_setEntry_physicalCamera_u8` | Set/change a camera capture control entry with unsigned 8 bits data type for a physical camera backing a logical multi-camera device. |
| `ACaptureRequest_setEntry_rational` | Set/change a camera capture control entry with rational data type. |
| `ACaptureRequest_setEntry_u8` | Set/change a camera capture control entry with unsigned 8 bits data type. |
| `ACaptureRequest_setUserContext` | Associate an arbitrary user context pointer to the `ACaptureRequest` |
| `ACaptureSessionOutput_create` | Create a `ACaptureSessionOutput` object. |
| `ACaptureSessionOutput_free` | Free a `ACaptureSessionOutput` object. |
| `ACaptureSessionOutputContainer_add` | Add an `ACaptureSessionOutput` object to `ACaptureSessionOutputContainer`. |
| `ACaptureSessionOutputContainer_create` | Create a capture session output container. |
| `ACaptureSessionOutputContainer_free` | Free a capture session output container. |
| `ACaptureSessionOutputContainer_remove` | Remove an `ACaptureSessionOutput` object from `ACaptureSessionOutputContainer`. |
| `ACaptureSessionPhysicalOutput_create` | Create a `ACaptureSessionOutput` object used for streaming from a physical camera as part of a logical camera device. |
| `ACaptureSessionSharedOutput_add` | Add a native window to shared `ACaptureSessionOutput`. |
| `ACaptureSessionSharedOutput_create` | Create a shared `ACaptureSessionOutput` object. |
| `ACaptureSessionSharedOutput_remove` | Remove a native window from shared `ACaptureSessionOutput`. |
| `AChoreographer_getInstance` | Get the `AChoreographer` instance for the current thread. |
| `AChoreographer_postFrameCallback` | Post a callback to be run when the application should begin rendering the next frame. |
| `AChoreographer_postFrameCallback64` | Post a callback to be run when the application should begin rendering the next frame. |
| `AChoreographer_postFrameCallbackDelayed` | Post a callback to be run when the application should begin rendering the next frame following the specified delay. |
| `AChoreographer_postFrameCallbackDelayed64` | Post a callback to be run when the application should begin rendering the next frame following the specified delay. |
| `AChoreographer_postVsyncCallback` | Posts a callback to be run when the application should begin rendering the next frame. |
| `AChoreographer_registerRefreshRateCallback` | Registers a callback to be run when the display refresh rate changes. |
| `AChoreographer_unregisterRefreshRateCallback` | Unregisters a callback to be run when the display refresh rate changes, along with the data pointer previously provided when registering the callback. |
| `AChoreographerFrameCallbackData_getFrameTimelineDeadlineNanos` | Gets the time in nanoseconds at which the frame described at the given `index` needs to be ready by in order to be presented on time. |
| `AChoreographerFrameCallbackData_getFrameTimelineExpectedPresentationTimeNanos` | Gets the time in nanoseconds at which the frame described at the given `index` is expected to be presented. |
| `AChoreographerFrameCallbackData_getFrameTimelinesLength` | The number of possible frame timelines. |
| `AChoreographerFrameCallbackData_getFrameTimelineVsyncId` | Gets the token used by the platform to identify the frame timeline at the given `index`. q Available since API level 33. |
| `AChoreographerFrameCallbackData_getFrameTimeNanos` | The time in nanoseconds at which the frame started being rendered. |
| `AChoreographerFrameCallbackData_getPreferredFrameTimelineIndex` | Gets the index of the platform-preferred frame timeline. |
| `AHardwareBuffer_fromHardwareBuffer` | Return the `AHardwareBuffer` wrapped by a Java HardwareBuffer object. |
| `AHardwareBuffer_toHardwareBuffer` | Return a new Java HardwareBuffer object that wraps the passed native `AHardwareBuffer` object. |
| `AImage_delete` | Return the image back the the system and delete the `AImage` object from memory. |
| `AImage_deleteAsync` | Return the image back the the system and delete the `AImage` object from memory asynchronously. |
| `AImage_getCropRect` | Query the cropped rectangle of the input `AImage`. |
| `AImage_getDataSpace` | Query the dataspace of the input `AImage`. |
| `AImage_getFormat` | Query the format of the input `AImage`. |
| `AImage_getHardwareBuffer` | Get the hardware buffer handle of the input image intended for GPU and/or hardware access. |
| `AImage_getHeight` | Query the height of the input `AImage`. |
| `AImage_getNumberOfPlanes` | Query the number of planes of the input `AImage`. |
| `AImage_getPlaneData` | Get the data pointer of the input image for direct application access. |
| `AImage_getPlanePixelStride` | Query the pixel stride of the input `AImage`. |
| `AImage_getPlaneRowStride` | Query the row stride of the input `AImage`. |
| `AImage_getTimestamp` | Query the timestamp of the input `AImage`. |
| `AImage_getWidth` | Query the width of the input `AImage`. |
| `AImageReader_acquireLatestImage` | Acquire the latest `AImage` from the image reader's queue, dropping older images. |
| `AImageReader_acquireLatestImageAsync` | Acquire the latest `AImage` from the image reader's queue asynchronously, dropping older images. |
| `AImageReader_acquireNextImage` | Acquire the next `AImage` from the image reader's queue. |
| `AImageReader_acquireNextImageAsync` | Acquire the next `AImage` from the image reader's queue asynchronously. |
| `AImageReader_delete` | Delete an `AImageReader` and return all images generated by this reader to system. |
| `AImageReader_getFormat` | Query the format of the `AImage` generated by this reader. |
| `AImageReader_getHeight` | Query the default height of the `AImage` generated by this reader, in pixels. |
| `AImageReader_getMaxImages` | Query the maximum number of concurrently acquired `AImage`s of this reader. |
| `AImageReader_getWidth` | Query the default width of the `AImage` generated by this reader, in pixels. |
| `AImageReader_getWindow` | Get a `ANativeWindow` that can be used to produce `AImage` for this image reader. |
| `AImageReader_new` | Create a new reader for images of the desired size and format. |
| `AImageReader_newWithDataSpace` | `AImageReader` constructor similar to `AImageReader_newWithUsage` that takes two additional parameters to build the format of... |
| `AImageReader_newWithUsage` | `AImageReader` constructor similar to `AImageReader_new` that takes an additional parameter for the consumer usage. |
| `AImageReader_setBufferRemovedListener` | Set the onBufferRemoved listener of this image reader. |
| `AImageReader_setImageListener` | Set the onImageAvailable listener of this image reader. |
| `AMediaCodec_configure` | Configure the codec. |
| `AMediaCodec_createCodecByName` | Create codec by name. |
| `AMediaCodec_createDecoderByType` | Create codec by mime type. |
| `AMediaCodec_createEncoderByType` | Create encoder by name. |
| `AMediaCodec_createInputSurface` | Creates a Surface that can be used as the input to encoder, in place of input buffers |
| `AMediaCodec_createPersistentInputSurface` | Creates a persistent Surface that can be used as the input to encoder |
| `AMediaCodec_delete` | Delete the codec and free its resources. |
| `AMediaCodec_dequeueInputBuffer` | Get the index of the next available input buffer. |
| `AMediaCodec_dequeueOutputBuffer` | Get the index of the next available buffer of processed data. |
| `AMediaCodec_flush` | Flush the codec's input and output. |
| `AMediaCodec_getBufferFormat` | Get format of the buffer. |
| `AMediaCodec_getInputBuffer` | Get an input buffer. |
| `AMediaCodec_getInputFormat` | Call this after `AMediaCodec_configure` returns successfully to get the input format accepted by the codec. |
| `AMediaCodec_getName` | Get the component name. |
| `AMediaCodec_getOutputBuffer` | Get an output buffer. |
| `AMediaCodec_getOutputFormat` | Returns the format of the codec's output. |
| `AMediaCodec_queueInputBuffer` | Send the specified buffer to the codec for processing. |
| `AMediaCodec_queueSecureInputBuffer` | Send the specified buffer to the codec for processing. |
| `AMediaCodec_releaseCrypto` | Release the crypto if applicable. |
| `AMediaCodec_releaseName` | Free the memory pointed by name which is returned by `AMediaCodec_getName`. |
| `AMediaCodec_releaseOutputBuffer` | If you are done with a buffer, use this call to return the buffer to the codec. |
| `AMediaCodec_releaseOutputBufferAtTime` | If you are done with a buffer, use this call to update its surface timestamp and return it to the codec to render it on the output surface. |
| `AMediaCodec_setAsyncNotifyCallback` | Set an asynchronous callback for actionable `AMediaCodec` events. |
| `AMediaCodec_setInputSurface` | Set a persistent-surface that can be used as the input to encoder, in place of input buffers |
| `AMediaCodec_setOnFrameRenderedCallback` | Registers a callback to be invoked when an output frame is rendered on the output surface. |
| `AMediaCodec_setOutputSurface` | Dynamically sets the output surface of a codec. |
| `AMediaCodec_setParameters` | Signal additional parameters to the codec instance. |
| `AMediaCodec_signalEndOfInputStream` | Signals end-of-stream on input. |
| `AMediaCodec_start` | Start the codec. |
| `AMediaCodec_stop` | Stop the codec. |
| `AMediaCodecActionCode_isRecoverable` | Returns true if the codec cannot proceed further, but can be recovered by stopping, configuring, and starting again. |
| `AMediaCodecActionCode_isTransient` | Returns true if the codec error is a transient issue, perhaps due to resource constraints, and that the method (or encoding/decoding) may be retried at a later time. |
| `AMediaCodecCryptoInfo_delete` | Delete an `AMediaCodecCryptoInfo` created previously with `AMediaCodecCryptoInfo_new`, or obtained from... |
| `AMediaCodecCryptoInfo_getClearBytes` | The number of leading unencrypted bytes in each subsample. |
| `AMediaCodecCryptoInfo_getEncryptedBytes` | The number of trailing encrypted bytes in each subsample. |
| `AMediaCodecCryptoInfo_getIV` | A 16-byte initialization vector. |
| `AMediaCodecCryptoInfo_getKey` | A 16-byte opaque key. |
| `AMediaCodecCryptoInfo_getMode` | The type of encryption that has been applied, one of `AMEDIACODECRYPTOINFO_MODE_CLEAR` or `AMEDIACODECRYPTOINFO_MODE_AES_CTR`. |
| `AMediaCodecCryptoInfo_getNumSubSamples` | The number of subsamples that make up the buffer's contents. |
| `AMediaCodecCryptoInfo_new` | Create an `AMediaCodecCryptoInfo` from scratch. |
| `AMediaCodecCryptoInfo_setPattern` | Set the crypto pattern on an AMediaCryptoInfo object. |
| `AMediaCrypto_delete` | Available since API level 21. |
| `AMediaCrypto_isCryptoSchemeSupported` | Available since API level 21. |
| `AMediaCrypto_new` | Available since API level 21. |
| `AMediaCrypto_requiresSecureDecoderComponent` | Available since API level 21. |
| `AMediaDataSource_close` | Close the data source, unblock reads, and release associated resources. |
| `AMediaDataSource_delete` | Delete a previously created media data source. |
| `AMediaDataSource_new` | Create new media data source. |
| `AMediaDataSource_newUri` | Create new media data source. |
| `AMediaDataSource_setClose` | Set a custom callback to receive signal from the NDK media framework when the data source is closed. |
| `AMediaDataSource_setGetAvailableSize` | Set a custom callback for supplying the estimated number of bytes that can be read from this data source starting at an offset without blocking for I/O. |
| `AMediaDataSource_setGetSize` | Set a custom callback for supplying the size of the data source to the NDK media framework. |
| `AMediaDataSource_setReadAt` | Set a custom callback for supplying random access media data to the NDK media framework. |
| `AMediaDataSource_setUserdata` | Set an user provided opaque handle. |
| `AMediaDrm_closeSession` | Close a session on the MediaDrm object that was previously opened with `AMediaDrm_openSession`. |
| `AMediaDrm_createByUUID` | Create a MediaDrm instance from a UUID. uuid identifies the universal unique ID of the crypto scheme. uuid must be 16 bytes. |
| `AMediaDrm_decrypt` | Decrypt the data referenced by input of length dataSize using algorithm specified by cipherAlgorithm, and write the decrypted result into output. |
| `AMediaDrm_encrypt` | Encrypt the data referenced by input of length dataSize using algorithm specified by cipherAlgorithm, and write the encrypted result into output. |
| `AMediaDrm_getKeyRequest` | A key request/response exchange occurs between the app and a license server to obtain or release keys used to decrypt encrypted content. |
| `AMediaDrm_getKeyRequestWithDefaultUrlAndType` | A key request/response exchange occurs between the app and a license server to obtain or release keys used to decrypt encrypted content. |
| `AMediaDrm_getPropertyByteArray` | Read a DRM engine plugin byte array property value, given the property name string. |
| `AMediaDrm_getPropertyString` | Read a DRM engine plugin String property value, given the property name string. |
| `AMediaDrm_getProvisionRequest` | A provision request/response exchange occurs between the app and a provisioning server to retrieve a device certificate. |
| `AMediaDrm_getSecureStops` | A means of enforcing limits on the number of concurrent streams per subscriber across devices is provided via SecureStop. |
| `AMediaDrm_isCryptoSchemeSupported` | Query if the given scheme identified by its UUID is supported on this device, and whether the drm plugin is able to handle the media container format specified by mimeType. |
| `AMediaDrm_openSession` | Open a new session with the MediaDrm object. |
| `AMediaDrm_provideKeyResponse` | A key response is received from the license server by the app, then it is provided to the DRM engine plugin using provideKeyResponse. |
| `AMediaDrm_provideProvisionResponse` | After a provision response is received by the app, it is provided to the DRM engine plugin using this method. |
| `AMediaDrm_queryKeyStatus` | Request an informative description of the key status for the session. |
| `AMediaDrm_release` | Release a MediaDrm object. |
| `AMediaDrm_releaseSecureStops` | Process the SecureStop server response message ssRelease. |
| `AMediaDrm_removeKeys` | Remove the current keys from a session. |
| `AMediaDrm_restoreKeys` | Restore persisted offline keys into a new session. keySetId identifies the keys to load, obtained from a prior call to `AMediaDrm_provideKeyResponse`. |
| `AMediaDrm_setOnEventListener` | Register a callback to be invoked when an event occurs. |
| `AMediaDrm_setOnExpirationUpdateListener` | Register a callback to be invoked when an expiration update event occurs. |
| `AMediaDrm_setOnKeysChangeListener` | Register a callback to be invoked when a key status change event occurs. |
| `AMediaDrm_setPropertyByteArray` | Set a DRM engine plugin byte array property value. |
| `AMediaDrm_setPropertyString` | Set a DRM engine plugin String property value. |
| `AMediaDrm_sign` | Generate a signature using the specified macAlgorithm over the message data referenced by message of size messageSize and store the signature in the buffer referenced signature of max size... |
| `AMediaDrm_verify` | Perform a signature verification using the specified macAlgorithm over the message data referenced by the message parameter of size messageSize. |
| `AMediaExtractor_advance` | Advance to the next sample. |
| `AMediaExtractor_delete` | Delete a previously created media extractor. |
| `AMediaExtractor_getCachedDuration` | Returns the duration of cached media samples downloaded from a network data source (`AMediaExtractor_setDataSource` with a "http(s)" URI) in microseconds. |
| `AMediaExtractor_getFileFormat` | Returns the format of the extractor. |
| `AMediaExtractor_getPsshInfo` | Get the PSSH info if present. |
| `AMediaExtractor_getSampleCryptoInfo` | Available since API level 21. |
| `AMediaExtractor_getSampleFlags` | Read the current sample's flags. |
| `AMediaExtractor_getSampleFormat` | Read the current sample's metadata format into `fmt`. |
| `AMediaExtractor_getSampleSize` | Returns the size of the current sample in bytes, or -1 when no samples are available (end of stream). |
| `AMediaExtractor_getSampleTime` | Returns the current sample's presentation time in microseconds. or -1 if no more samples are available. |
| `AMediaExtractor_getSampleTrackIndex` | Returns the track index the current sample originates from (or -1 if no more samples are available) |
| `AMediaExtractor_getTrackCount` | Return the number of tracks in the previously specified media file |
| `AMediaExtractor_getTrackFormat` | Return the format of the specified track. |
| `AMediaExtractor_new` | Create new media extractor. |
| `AMediaExtractor_readSampleData` | Read the current sample. |
| `AMediaExtractor_seekTo` | Available since API level 21. |
| `AMediaExtractor_selectTrack` | Select the specified track. |
| `AMediaExtractor_setDataSource` | Set the URI from which the extractor will read. |
| `AMediaExtractor_setDataSourceCustom` | Set the custom data source implementation from which the extractor will read. |
| `AMediaExtractor_setDataSourceFd` | Set the file descriptor from which the extractor will read. |
| `AMediaExtractor_unselectTrack` | Unselect the specified track. |
| `AMediaFormat_clear` | Remove all key/value pairs from the given `AMediaFormat`. |
| `AMediaFormat_copy` | Copy one `AMediaFormat` to another. |
| `AMediaFormat_delete` | Available since API level 21. |
| `AMediaFormat_getBuffer` | The returned data is owned by the format and remains valid as long as the named entry is part of the format. |
| `AMediaFormat_getDouble` | Available since API level 28. |
| `AMediaFormat_getFloat` | Available since API level 21. |
| `AMediaFormat_getInt32` | Available since API level 21. |
| `AMediaFormat_getInt64` | Available since API level 21. |
| `AMediaFormat_getRect` | Available since API level 28. |
| `AMediaFormat_getSize` | Available since API level 21. |
| `AMediaFormat_getString` | The returned string is owned by the format, and remains valid until the next call to getString, or until the format is deleted. |
| `AMediaFormat_new` | Available since API level 21. |
| `AMediaFormat_setBuffer` | The provided data is copied into the format. |
| `AMediaFormat_setDouble` | Available since API level 28. |
| `AMediaFormat_setFloat` | Available since API level 21. |
| `AMediaFormat_setInt32` | Available since API level 21. |
| `AMediaFormat_setInt64` | Available since API level 21. |
| `AMediaFormat_setRect` | Available since API level 28. |
| `AMediaFormat_setSize` | Available since API level 28. |
| `AMediaFormat_setString` | The provided string is copied into the format. |
| `AMediaFormat_toString` | Human readable representation of the format. |
| `AMediaMuxer_addTrack` | Adds a track with the specified format. |
| `AMediaMuxer_append` | Creates a new media muxer for appending data to an existing MPEG4 file. |
| `AMediaMuxer_delete` | Delete a previously created media muxer. |
| `AMediaMuxer_getTrackCount` | Returns the number of tracks added in the file passed to `AMediaMuxer_new` or the number of existing tracks in the file passed to... |
| `AMediaMuxer_getTrackFormat` | Returns `AMediaFormat` of the added track with index idx in the file passed to `AMediaMuxer_new` or the... |
| `AMediaMuxer_new` | Create new media muxer. |
| `AMediaMuxer_setLocation` | Set and store the geodata (latitude and longitude) in the output file. |
| `AMediaMuxer_setOrientationHint` | Sets the orientation hint for output video playback. |
| `AMediaMuxer_start` | Start the muxer. |
| `AMediaMuxer_stop` | Stops the muxer. |
| `AMediaMuxer_writeSampleData` | Writes an encoded sample into the muxer. |
| `ANativeWindow_fromSurface` | Return the `ANativeWindow` associated with a Java Surface object, for interacting with it through native code. |
| `ANativeWindow_toSurface` | Return a Java Surface object derived from the `ANativeWindow`, for interacting with it through Java code. |
| `android_main` | This is the function that application code must implement, representing the main entry to the app. |
| `AndroidBitmap_compress` | Compress `pixels` as described by `info`. |
| `AndroidBitmap_getDataSpace` | Given a java bitmap object, return its `ADataSpace`. |
| `AndroidBitmap_getHardwareBuffer` | Retrieve the native object associated with a HARDWARE Bitmap. |
| `AndroidBitmap_getInfo` | Given a java bitmap object, fill out the `AndroidBitmapInfo` struct for it. |
| `AndroidBitmap_lockPixels` | Given a java bitmap object, attempt to lock the pixel address. |
| `AndroidBitmap_unlockPixels` | Call this to balance a successful call to `AndroidBitmap_lockPixels`. |
| `AObbInfo_delete` | Destroy the `AObbInfo` object. |
| `AObbInfo_getFlags` | Get the flags of an OBB file. |
| `AObbInfo_getPackageName` | Get the package name for the OBB. |
| `AObbInfo_getVersion` | Get the version of an OBB file. |
| `AObbScanner_getObbInfo` | Scan an OBB and get information about it. |
| `app_dummy` | No-op function that used to be used to prevent the linker from stripping app glue code. |
| `ASensor_getFifoMaxEventCount` | Returns the maximum size of batches for this sensor. |
| `ASensor_getFifoReservedEventCount` | Returns the hardware batch fifo size reserved to this sensor. |
| `ASensor_getHandle` | Returns the sensor's handle. |
| `ASensor_getHighestDirectReportRateLevel` | Get the highest direct rate level that a sensor supports. |
| `ASensor_getMinDelay` | Returns the minimum delay allowed between events in microseconds. |
| `ASensor_getName` | Returns this sensor's name (non localized) |
| `ASensor_getReportingMode` | Returns the reporting mode for this sensor. |
| `ASensor_getResolution` | Returns this sensors's resolution |
| `ASensor_getStringType` | Returns this sensor's string type. |
| `ASensor_getType` | Return this sensor's type |
| `ASensor_getVendor` | Returns this sensor's vendor's name (non localized) |
| `ASensor_isDirectChannelTypeSupported` | Test if sensor supports a certain type of direct channel. |
| `ASensor_isWakeUpSensor` | Returns true if this is a wake up sensor, false otherwise. |
| `ASensorEventQueue_disableSensor` | Disable the selected sensor. |
| `ASensorEventQueue_enableSensor` | Enable the selected sensor at default sampling rate. |
| `ASensorEventQueue_getEvents` | Retrieve pending events in sensor event queue |
| `ASensorEventQueue_hasEvents` | Determine if a sensor event queue has pending event to be processed. |
| `ASensorEventQueue_registerSensor` | Enable the selected sensor with sampling and report parameters |
| `ASensorEventQueue_requestAdditionalInfoEvents` | Request that `ASENSOR_TYPE_ADDITIONAL_INFO` events to be delivered on the given `ASensorEventQueue`. |
| `ASensorEventQueue_setEventRate` | Sets the delivery rate of events in microseconds for the given sensor. |
| `ASensorManager_configureDirectReport` | Configure direct report on channel |
| `ASensorManager_createEventQueue` | Creates a new sensor event queue and associate it with a looper. |
| `ASensorManager_createHardwareBufferDirectChannel` | Create direct channel based on `AHardwareBuffer` |
| `ASensorManager_createSharedMemoryDirectChannel` | Create direct channel based on shared memory |
| `ASensorManager_destroyDirectChannel` | Destroy a direct channel |
| `ASensorManager_destroyEventQueue` | Destroys the event queue and free all resources associated to it. |
| `ASensorManager_getDefaultSensor` | Returns the default sensor for the given type, or NULL if no sensor of that type exists. |
| `ASensorManager_getDefaultSensorEx` | Returns the default sensor with the given type and wakeUp properties or NULL if no sensor of this type and wakeUp properties exists. |
| `ASensorManager_getDynamicSensorList` | Returns the list of available dynamic sensors. |
| `ASensorManager_getInstance` | Get a reference to the sensor manager. |
| `ASensorManager_getInstanceForPackage` | Get a reference to the sensor manager. |
| `ASensorManager_getSensorList` | Returns the list of available sensors. |
| `AStorageManager_delete` | Release `AStorageManager` instance. |
| `AStorageManager_getMountedObbPath` | Get the mounted path for an OBB. |
| `AStorageManager_isObbMounted` | Check whether an OBB is mounted. |
| `AStorageManager_mountObb` | Attempts to mount an OBB file. |
| `AStorageManager_new` | Obtains a new instance of `AStorageManager`. |
| `AStorageManager_unmountObb` | Attempts to unmount an OBB file. |
| `ASurfaceTexture_acquireANativeWindow` | Returns a reference to an `ANativeWindow` (i.e. the Producer) for this SurfaceTexture. |
| `ASurfaceTexture_attachToGLContext` | Attach the SurfaceTexture to the OpenGL ES context that is current on the calling thread. |
| `ASurfaceTexture_detachFromGLContext` | Detach the SurfaceTexture from the OpenGL ES context that owns the OpenGL ES texture object. |
| `ASurfaceTexture_fromSurfaceTexture` | Get a reference to the native `ASurfaceTexture` from the corresponding java object. |
| `ASurfaceTexture_getTimestamp` | Retrieve the timestamp associated with the texture image set by the most recent call to updateTexImage. |
| `ASurfaceTexture_getTransformMatrix` | Retrieve the 4x4 texture coordinate transform matrix associated with the texture image set by the most recent call to updateTexImage. |
| `ASurfaceTexture_release` | Release the reference to the native `ASurfaceTexture` acquired with `ASurfaceTexture_fromSurfaceTexture`. |
| `ASurfaceTexture_updateTexImage` | Update the texture image to the most recent frame from the image stream. |
| `ATrace_beginAsyncSection` | Writes a trace message to indicate that a given section of code has begun. |
| `ATrace_beginSection` | Writes a tracing message to indicate that the given section of code has begun. |
| `ATrace_endAsyncSection` | Writes a trace message to indicate that the current method has ended. |
| `ATrace_endSection` | Writes a tracing message to indicate that a given section of code has ended. |
| `ATrace_isEnabled` | Returns true if tracing is enabled. |
| `ATrace_setCounter` | Writes trace message to indicate the value of a given counter. |

The docs site also lists 339 declarations that have no description.

---

Generated from [`stdlib/Android/module.jai`](https://github.com/matteopolak/jacket/blob/main/stdlib/Android/module.jai) and its doc comments.
