# Portrait Replacer
BDO Portrait Replacement Tool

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

### Automatic Image Resizing
**Portrait Replacer** automatically resizes images to match the BDO portrait aspect ratio.

- You can set the width in the `Image Width` field under the `Configuration` menu.
- The default value for `Image Width` is **624px**.
- Changing the width setting will only apply to **newly loaded images**. Already loaded images will not reflect the changes, so it's recommended to reload them after resetting the settings.
- The image height is calculated as `804 ÷ 624 × width (px)`.
- If the aspect ratio of the original image differs from the BDO portrait ratio, the image may appear distorted.
![스크린샷 2025-02-27 190407](https://github.com/user-attachments/assets/2ea1dfd1-8d99-43c4-b97a-591713293bfd)
- The resizing process uses the **Bicubic** interpolation method. **Bicubic** interpolation maintains image quality as much as possible, but the process may be slower compared to other methods.

> The default size for BDO portraits is **624px width and 804px height**.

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

![gif20](https://github.com/user-attachments/assets/1be18d09-d829-41d3-947d-0bd31c184faa)

- If the drag response is slow, you can optimize the drag speed by adjusting the `Drag start delay` option in the `Configuration` menu.

<br/>

### Support for Multiple Accounts
If you use multiple accounts, portraits for each account will be stored in the BDO portrait folder. **Portrait Replacer** provides an option to hide portraits in the workspace.
- Use the `Hide` button at the top of each portrait to hide portraits that are not needed for the current task.

![hide](https://github.com/user-attachments/assets/875d9c3a-20dd-4982-b421-7f54ad3a0c08)

- Hidden portraits can be checked in the `Hidden Portraits` menu.

![hidden_en](https://github.com/user-attachments/assets/976d0c6b-3470-4976-acb7-56db898a20bd)

<br/>

### Reset Portraits in Workspace
Remove the currently loaded images and reload the portraits from the portrait folder.
- Click the `Reset` button on each portrait to reset that specific portrait.

![reset](https://github.com/user-attachments/assets/93d169dc-bb10-4543-9f00-ffaa8cc09afc)

- Use the `Reset all portraits` button in the left menu to reset all portraits in the workspace.

![reset_all_en](https://github.com/user-attachments/assets/eabf5233-60e5-4388-8ede-f4b16679b141)

<br/>

### Multiple Language Support
**Portrait Replacer** supports multiple language options. The translations were created using machine translation.

If you notice any incorrect or awkward translations, please contact us via the [**Karanda** Discord channel](https://discord.gg/8ZRAMGdcYG).

<br/>
