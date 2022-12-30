### Animation modes
![AnimationModes](https://user-images.githubusercontent.com/121192995/210114427-dd773009-1fa1-4056-903f-4c1adafd35cc.png)

* **2D:** <br/>This mode will attempt to string the images produced in a sequence of coherent outputs. The number of output images to be created is defined by ```max_frames```.<br/> The motion operators that control 2D mode are as follows: ```border, angle, zoom, translation_x, translation_y, noise_schedule, contrast_schedule, color_coherence, diffusion_cadence, save_depth_maps```.<br />
 Other animation parameters have no effect during 2D mode. ```resume_from_timestring``` is available during 2D mode (more details below).
* **3D:** <br/> This mode will attempt to string the images produced in a sequence of coherent outputs. The number of output images to be created is defined by ```max_frames```. The motion operators that control 3D mode are as follows: ```border, translation_x, translation_y, rotation_3d_x, rotation_3d_y, rotation_3d_z, noise_schedule, contrast_schedule, color_coherence, diffusion_cadence, 3D depth warping, midas_weight, fov, padding_mode, sampling_mode, save_depth_map```.<br /> Other animation parameters have no effect during 3D mode. ```resume_from_timestring``` is available during 2D mode (more details below).
* **Video Input:** <br/> When selected, will ignore all motion parameters and attempt to reference a video loaded into the runtime, specified by the video_init_path. Video Input mode will ignore the “none mode” prompts and refer to the prompts that are scheduled with a frame number before them. “Max_frames” is ignored during video_input mode, and instead, follows the number of frames pulled from the video’s length. The notebook will populate images from the video into the selected drive as a string of references to be impacted. The number of frames to be pulled from the video is based on “extract_nth_frame”. Default of 1 will extract every single frame of the video. A value of 2 will skip every other frame. Values of 3 and higher will effectively skip between those frames yielding a shorter batch of images. Currently, video_input mode will ignore all other coherence parameters, and only affect each frame uniquely. Resume_from_timestring is NOT available with Video_Input mode.
* **Interpolation:** <br/> When selected, will ignore all other motion and coherence parameters, and attempt to blend output frames between animation prompts listed with a schedule frame number before them. If ```interpolate_key_frame``` mode is checked, the number of output frames will follow your prompt schedule. If unselected, the interpolation mode will follow an even schedule of frames as specified by ```interpolate_x_frames```, regardless of prompt numbering. A default value of 4 will yield four frames of interpolation between prompts.

### Animation Parameters
![6](https://user-images.githubusercontent.com/121192995/210114883-2ab27494-3bfd-4678-83fa-7b3cfb8e32f1.png)
* animation_mode
* max_frames
* border


