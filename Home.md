Welcome to the Official Deforum Stable Diffusion wiki!

**NEED TECHNICAL HELP?** Please hop straight to the [FAQ](https://github.com/deforum-art/deforum-for-automatic1111-webui/wiki#faq-and-troubleshooting) section. 

The following sections are available: 

* [Animation Settings](https://github.com/deforum-art/deforum-for-automatic1111-webui/wiki/Animation-Settings)
* [Animation Video Gallery](https://github.com/deforum-art/deforum-for-automatic1111-webui/wiki/Animation-Video-Examples-Gallery)
* [Image and Video Inits](https://github.com/deforum-art/deforum-for-automatic1111-webui/wiki/Image-and-Video-Init(iation))
* [MATHs in Deforum](https://github.com/deforum-art/deforum-for-automatic1111-webui/wiki/Maths-in-Deforum)
* [Parseq](https://github.com/deforum-art/deforum-for-automatic1111-webui/wiki/Parseq)
* [Prompts and Prompt weighting ](https://github.com/deforum-art/deforum-for-automatic1111-webui/wiki/Prompts-and-prompt-weighting)
* [Deforum Notebook](https://github.com/deforum-art/deforum-for-automatic1111-webui/wiki/Deforum-v0.7-Notebook)
* [Music syncing ](https://github.com/deforum-art/deforum-for-automatic1111-webui/wiki/Animation-Music-Syncing)
* [Upscaling and Frame Interpolation](https://github.com/deforum-art/deforum-for-automatic1111-webui/wiki/Upscaling-and-Frame-Interpolation)

# FAQ and Troubleshooting 
### **Q**: 3D animation mode is not working. Only 2D works

**A**: If you got the `AttributeError: 'NoneType' object has no attribute 'get'`, it means that one of the 3D model files is either missing, or downloaded only partially. The fix is to manually download the models again, and putting both of them in the `/models/Deforum` folder. <br>
Download **AdaBins_nyu.pt** from [here](https://drive.google.com/drive/folders/1nYyaQXOBjNdUJDsmJpcRpu6oE55aQoLA) <br>
Download **dpt_large-midas-2f21e586.pt** from [here](https://github.com/intel-isl/DPT/releases/download/1_0/dpt_large-midas-2f21e586.pt)

### **Q**: Preview window is stuck/ not being updated during animation generation

**A**: This is a known issue with no known fix as of January 19th 2023. Please wait for a fix. Issue can be tracked [here](https://github.com/deforum-art/deforum-for-automatic1111-webui/issues/227).

### **Q**: I'm getting a `JSONDecodeError: Expecting ',' delimiter` error
**A**: You have a missing comma (,) after one of your prompts. Make sure all of the prompts EXCEPT for the last one have a trailing comma after them.<br> Should look like this: <br>
`{"0": "Cool prompt at frame 0","60": "Cool prompt at frame 60","80": "Cool prompt at frame 80","100": "Cool prompt at frame 100"}` <br>
and NOT like this (note the missing comma after the second prompt):<br>
`{"0": "Cool prompt at frame 0","60": "Cool prompt at frame 60" "80": "Cool prompt at frame 80","100": "Cool prompt at frame 100"}` <br>

### **Q**: My output imgs look completely different to each other, like it's doing pure txt2img and not img2img
**A**: Go to your webui settings --> look for this setting, and make sure it's *not* checked: <br>
![image](https://user-images.githubusercontent.com/121192995/215546396-e713a80c-b8cf-4e5b-b0e0-eeb02a5e2143.png)

### **Q**: Where is the "Hires. fix"? Is there one? Did you remove it? Why?
**A**: There was a button that at most, fixed the very first frame of the animation. The way highres fix works is not really suitable for keeping coherency in animation, sadly. Keep an eye for upscales integration in the future though, and you can always batch-upscale after your deforum run in webui's 'extra' --> 'batch' tab. 

### **Q**: Deforum crashes with KeyError after I press 'Generate'. It seems it is related to the keyframes you added recently.
```
  File "/home/kabachuha/kml/kek/stable-diffusion-webui/extensions/deforum/scripts/deforum_helpers/animation_key_frames.py", line 9, in __init__
    self.angle_series = get_inbetweens(parse_key_frames(anim_args.angle), anim_args.max_frames)
  File "/home/kabachuha/kml/kek/stable-diffusion-webui/extensions/deforum/scripts/deforum_helpers/animation_key_frames.py", line 79, in get_inbetweens
    key_frame_series[0] = key_frame_series[key_frame_series.first_valid_index()]
  File "/home/kabachuha/.local/lib/python3.8/site-packages/pandas/core/series.py", line 982, in __getitem__
    return self._get_value(key)
  File "/home/kabachuha/.local/lib/python3.8/site-packages/pandas/core/series.py", line 1092, in _get_value
    loc = self.index.get_loc(label)
  File "/home/kabachuha/.local/lib/python3.8/site-packages/pandas/core/indexes/range.py", line 396, in get_loc
    raise KeyError(key)
KeyError: None
```
**A**: Go to webui's core folder and remove ui-config.json. This action will clear the cache and it often solves this issue (especially if no one else seems to have it, as each other's cache forms in a different way).

_2nd February2023_<br/>
**This wiki is a work in progress, please bare with us while it's being updated :)**