# Portrait Replacer
Black Desert Portrait Replacement Tool

![스크린샷 2025-02-27 183722](https://github.com/user-attachments/assets/51b4e5bb-0182-447a-89cd-0f5065e3c39f)

<p align="center">
<em>Customize your character selection screen in style!</em>
</p>

## Usage
Download the latest version of `PortraitReplacer.zip` from the [Releases](https://github.com/Hammuu1112/portrait_replacer/releases/latest). After downloading, extract the files and run `PortraitReplacer.exe`.

### 1. Select Options and Start
On the first screen, you can choose language and the BDO portrait folder.

![first_page_en](https://github.com/user-attachments/assets/a8af6f2f-5bae-4d8e-ae17-7c102c036579)

Upon first launch, the language of your PC and the default BDO portrait folder will be automatically selected, but if the folder is empty, you will need to select it manually.

Once all options are selected, click the `Start` button at the bottom right.

> The default BDO portrait folder is `Documents\Black Desert\FaceTexture`.

<br/>

### 2. Synchronize Portrait Order (Optional)
Once the loading is complete, you can long-press a portrait and drag it to match the in-game portrait order.

![gif20](https://github.com/user-attachments/assets/4e57757c-bd0f-4238-9278-1337e0f16d80)

<br/>

### 3. Select the Image to Replace
Click on each portrait to choose the image to replace it with, or use the `Fill with one` button in the left menu to change all portraits at once.

![open_menu_en](https://github.com/user-attachments/assets/e9927284-3265-4cb9-babd-33ff1594f722)

<br/>

### 4. Save
Click the `Save` button at the bottom left to save the changes.

> Portrait Replacer does not have a built-in backup feature for existing portraits, so it’s recommended to back up the `FaceTexture` folder before starting.

<br/>

## Features

### Support for Various Image Formats
Portrait Replacer supports a variety of image formats, including common ones like JPG, PNG, WebP, GIF, BMP, and even animated images.
- Portraits are automatically converted to BMP format when saved.
- Images with animations only use the first frame to generate the portrait.
- Supported image formats:
    - JPG / JPEG
    - PNG / Animated APNG
    - GIF / Animated GIF
    - BMP
    - TIFF
    - TGA
    - PVR
    - ICO
    - WebP / Animated WebP
    - PSD
    - EXR
    - PNM (PBM, PGM, PPM)

<br/>

### Automatic Image Size Adjustment
**Portrait Replacer** automatically adjusts the size of the image according to its aspect ratio.
- As long as the aspect ratio is correct, there’s no need to worry about the image size. However, if the aspect ratio of the image differs from the BDO portrait ratio, the image may become distorted.

![스크린샷 2025-02-27 190407](https://github.com/user-attachments/assets/2ea1dfd1-8d99-43c4-b97a-591713293bfd)

- If the image size does not match the BDO portrait size, **Bicubic** interpolation is used to automatically adjust the size. This method is slower but maintains high-quality results.
> The default Black Desert portrait size is 624px in width and 804px in height.

<br/>

### Fill with a Single Image
This feature allows you to fill the entire workspace with a single image by dividing it into multiple parts.

![스크린샷 2025-02-27 183722](https://github.com/user-attachments/assets/ada44114-0a9d-497a-9147-a09d4e00c7e6)
- The image is divided into **horizontal cells × vertical maximum cells** and automatically fills all the cells.
- Before dividing the image, its size is automatically adjusted to fit the workspace size. (If the size already matches, no adjustment is made)
- Workspace size:
    - **Width =** Horizontal cells × portrait width
    - **Height =** Vertical maximum cells × portrait height
> It’s recommended to synchronize the workspace with the in-game portrait order before using this feature.

<br/>

### Change Portrait Order in Workspace
You can change the order of portraits in the workspace to match the in-game portrait order for easier editing.
- Long-press a portrait in the workspace and drag it to change the order.
- If the drag response is slow, you can optimize the drag speed by adjusting the `Drag start delay` option in the `Configuration` menu.

<br/>

### Support for Multiple Accounts
If you use multiple accounts, portraits for each account will be stored in the BDO portrait folder. **Portrait Replacer** provides an option to hide portraits in the workspace.
- Use the `Hide` button at the top of each portrait to hide portraits that are not needed for the current task.
- Hidden portraits can be checked in the `Hidden Portraits` menu.

<br/>

### Reset Portraits in Workspace
Remove the currently loaded images and reload the portraits from the portrait folder.
- Click the `Reset` button on each portrait to reset that specific portrait.
- Use the `Reset all portraits` button in the left menu to reset all portraits in the workspace.

<br/>

### Multiple Language Support
**Portrait Replacer** supports multiple language options. The translations were created using machine translation.

If you notice any incorrect or awkward translations, please contact us via the [**Karanda** Discord channel](https://discord.gg/8ZRAMGdcYG).

<br/>
