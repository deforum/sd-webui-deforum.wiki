### Animation modes:
**- 2D:** <br/>This mode will attempt to string the images produced in a sequence of coherent outputs. The number of output images to be created is defined by “max_frames”.<br/> The motion operators that control 2D mode are as follows: ```Border, angle, zoom, translation_x, translation_y, noise_schedule, contrast_schedule, color_coherence, diffusion_cadence, save_depth_maps```.<br />
Other animation parameters have no effect during 2D mode. ```resume_from_timestring``` is available during 2D mode (more details below).
<br/>
**- 3D:** <br/> This mode will attempt to string the images produced in a sequence of coherent outputs. The number of output images to be created is defined by “max_frames”. The motion operators that control 3D mode are as follows: ```Border, translation_x, translation_y, rotation_3d_x, rotation_3d_y, rotation_3d_z, noise_schedule, contrast_schedule, color_coherence, diffusion_cadence, 3D depth warping, midas_weight, fov, padding_mode, sampling_mode, save_depth_map```.<br /> Other animation parameters have no effect during 3D mode. ```resume_from_timestring``` is available during 2D mode (more details below).

