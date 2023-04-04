# B2SD
A blender 3 Stable Diffusion depot

## Install:
1. Opne window cmd and install rembg, the tool still run without it but you cannot use rembg feature

        Path\to\blender\3.4\python\bin\python.exe -m pip install rembg
3. Install pillow module good to have but the tool still run without it

        Path\to\blender\3.4\python\bin\python.exe -m pip install Pillow
4. Run blender and install addon from https://github.com/nguyenvuducthuy/thuy_b2sd/releases
5. Basic params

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
        sd_args : string
            some parameters from stable diffusion webui
            ex:
                Steps: 20, Sampler: DPM++ 2M Karras, CFG scale: 7, Seed: 88888, Size: 512x512, Model hash: 0b9c8fd3a8, Model: macaronMix_v10, Denoising strength: 0.75
6. Add blender collection into render_collection parameter in order to render control net image

![image](https://user-images.githubusercontent.com/11515922/227767676-0a02f8ae-5fe9-440b-b117-48c91d867cbb.png)

7. Make sure you have a render layer that has same name with control net model like in this image below

![image](https://user-images.githubusercontent.com/11515922/227767897-c5ca12b7-535f-4293-8bc1-5376a3e77cf7.png)

8. Add a segmentation tool, select a mesh and choose a name in ui list and hit segmenting button

![image](https://user-images.githubusercontent.com/11515922/229742206-f4587b19-a5ea-48a4-b929-47943be57fd9.png)

color will be drawn in vertex color so you need to set a material like this to render correct

![image](https://user-images.githubusercontent.com/11515922/229742853-05d054bc-ae37-4781-9174-45cc895a3311.png)



