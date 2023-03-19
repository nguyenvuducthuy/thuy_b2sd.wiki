# B2SD
A blender 3 Stable Diffusion depot

## Install:
1. Opne window cmd and install rembg by run this cmd:

        Path\to\blender\3.4\python\bin\python.exe -m pip install rempbg
2. Install pillow module
        Path\to\blender\3.4\python\bin\python.exe -m pip install Pillow
2. Run blender install addon from https://github.com/nguyenvuducthuy/thuy_b2sd
4. Basic params

        isRenAnim : bool
            set it true when you want to render seq
        sd_isImg2img : bool
            set it true when you want to use img2img
        sd_base_image : str
            a base image for imag2img cmd
        sd_prompt : str
            sd prompt
        sd_negative_prompt : str
            sd negative prompt
        sd_seed : int
            sd seed
        sd_root_out_path : str
            output folder
        sd_isrembg : bool
            remove bg in sd output img

![image](https://user-images.githubusercontent.com/11515922/226156032-aa4d3d11-2f38-4f93-8036-a146059630c8.png)
