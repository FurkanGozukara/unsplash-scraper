<!-- SECOURSES:START -->
<div align="center">

# Unsplash Image Downloader: Bulk Search and Save Photos With Node.js

**A command line tool and small REST API that searches Unsplash and downloads the photos in bulk, with filters for size, orientation, order and number of images.**

<a href="https://www.patreon.com/c/SECourses"><img src="https://img.shields.io/badge/Patreon-Get%20the%20files-F96854?style=for-the-badge&amp;logo=patreon&amp;logoColor=white" alt="SECourses on Patreon"></a>
<a href="https://furkangozukara.com/"><img src="https://img.shields.io/badge/Guide-furkangozukara.com-0EA5E9?style=for-the-badge&amp;logo=readthedocs&amp;logoColor=white" alt="Guide on furkangozukara.com"></a>
<a href="https://www.youtube.com/@SECourses"><img src="https://img.shields.io/badge/YouTube-SECourses-C50C0C?style=for-the-badge&amp;logo=youtube&amp;logoColor=white" alt="SECourses video tutorial on YouTube"></a>
<a href="https://discord.com/servers/software-engineering-courses-secourses-772774097734074388"><img src="https://img.shields.io/badge/Discord-Community-5865F2?style=for-the-badge&amp;logo=discord&amp;logoColor=white" alt="SECourses Discord community"></a>

</div>

> [!IMPORTANT]
> **SECourses keeps this copy for its Patreon members.** Our own 1-click installers, apps and updates are on Patreon: **[SECourses on Patreon](https://www.patreon.com/c/SECourses)**
>
> Questions? Ask me through [the About page of furkangozukara.com](https://furkangozukara.com/about/).
>
> Original project: [0xgani/unsplash-scraper](https://github.com/0xgani/unsplash-scraper)

This Node.js program searches Unsplash for one or more words and saves the pictures in a `downloads` folder. You can answer its questions in the terminal, or set the answers in `cli.config.json` and list the search words in `search.txt`. It also has a local REST API that returns search results as JSON.

The tool was written by a community developer. SECourses keeps this copy for its Patreon members and updated the search filter and the setup notes in 2023.

If you collect photos for AI training, the next step is cleaning and cropping them. The [Ultimate Image Processing App](https://www.patreon.com/posts/120352012) does that in batches, and SECourses also has ready [class image datasets](https://www.patreon.com/posts/87700469) of real photos.

## 📖 Guides on furkangozukara.com

- [Captioning, Dataset and Image Processing Tools](https://furkangozukara.com/topics/dataset-tools/): Prepare training data and process images: JoyCaption and Qwen VL captioners, caption editor, batch cropping and resizing, similarity sorting, duplicate finder and class image datasets.
- [Image Captioning for LoRA Training: Qwen3-VL vs JoyCaption](https://furkangozukara.com/guides/image-captioning-for-lora-training/): When a trigger word beat captions in our trainings, a CPU-tested free batch captioner, Qwen3-VL vs JoyCaption captions side by side, and Ideogram 4 JSON.
- [LoRA and Fine-Tuning Training: Kohya, Musubi Tuner, OneTrainer, AI Toolkit](https://furkangozukara.com/topics/lora-training/): Train your own LoRAs and full checkpoints (FLUX, Qwen Image, Wan, SDXL, SD 1.5): 1-click trainer installers, the best configs, full tutorials and our training research.

## 🧩 Related SECourses apps and posts

- **[Ultimate Image Processing App: 1-Click Batch Cropping, SAM 3.1 Masking](https://www.patreon.com/posts/120352012)**: Ultimate Image Processing Premium turns raw photo folders into training-ready datasets with nine tools, from SAM 3.1 cropping to duplicate removal. ([guide](https://furkangozukara.com/apps/ultimate-image-processing-app-1-click-batch-cropping-sam-3-1-masking/))
- **[Stable Diffusion Regularization Images: 4K Man & Woman Class Dataset](https://www.patreon.com/posts/87700469)**: Stable Diffusion regularization images: 5200 hand-checked real man and 5200 woman photos, cropped and sorted by face quality for SDXL and SD training. ([guide](https://furkangozukara.com/apps/stable-diffusion-regularization-images-4k-man-woman-class-dataset/))
- **[Man Class Images Dataset: 2700 Real 4K Photos + Auto Cropping Script](https://www.patreon.com/posts/84053021)**: 2700 real 4K man class images for DreamBooth, LoRA or fine-tuning regularization, with an auto cropping script that crops the person to set aspect ratios. ([guide](https://furkangozukara.com/apps/man-class-images-dataset-2700-real-4k-photos-auto-cropping-script/))
- **[Ultimate Image Captioner Pro: Qwen3 VL & JoyCaption JSON Captioning](https://www.patreon.com/posts/162527725)**: Ultimate Image Captioner Pro writes JSON and text captions with Qwen3 VL 8B Instruct and Joy Caption models for Ideogram 4 JSON prompting and training. ([guide](https://furkangozukara.com/apps/ultimate-image-captioner-pro-qwen3-vl-joycaption-json-captioning/))

## ❓ Questions and answers

**How do I download many Unsplash images at once?**

Install Node.js 18, run `npm install`, `npm run build` and `npm run start`, then type a search word and the number of images.

**Can it search for several words in one run?**

Yes. Write one search word per line in `search.txt`.

**Does it skip duplicate photos?**

Yes. The downloader leaves out images that it has already found in the same job.

## 🔗 SECourses links

[Patreon](https://www.patreon.com/c/SECourses) · [furkangozukara.com](https://furkangozukara.com/) · [YouTube](https://www.youtube.com/@SECourses) · [Discord](https://discord.com/servers/software-engineering-courses-secourses-772774097734074388) · [Stable Diffusion and generative AI hub](https://github.com/FurkanGozukara/Stable-Diffusion) · [About Dr. Furkan Gözükara](https://furkangozukara.com/about/)

---

<!-- SECOURSES:END -->

# Unsplash website scraper

**Requirements** 

```
nodejs v18
```

[download link](https://nodejs.org/download/release/v18.17.0/node-v18.17.0-x64.msi)

**Setup**

Install required packages

```bash
npm install
```

Convert typescipt into javascript

```bash
npm run build
```

Run the app

```bash
npm run start
```

## CLI App

After chosing the settings you want, images will be downloaded inside `./downloads` folder

**cli.config.json**

`downloadAllImages`: `boolean`

`size`: `"Small"`, `"Medium"`, `"Original"`

`hide_plus`: `boolean`, hide watermark

`order_by`: `"editorial"`, `"latest"`, `"relevant"`

`orientation`: `"landscape"`, `"portrait"`, `"all"`

`concurrent`: `number`, number of concurrent operations at once

`max_images`: `number`

You can leave some fields `null` so you can chose them from the cli

**search.txt**

Use it if you want to search for more than one thing

```
car
cat
dog
```

## REST API

```
GET http://localhost:3000/?query=&p=&limit=&hide_plus=
```

`query`: The search query

`p`: page number

`limit`: results per page

**Example**

```
GET http://localhost:3000/?query=car&p=3&limit=2
```

Response:

```json
{
  "total": 10103,
  "total_pages": 5052,
  "results": [
    {
      "description": "Black sports car front",
      "urls": {
        "full": "https://images.unsplash.com/photo-1494976388531-d1058494cdd8?crop=entropy&cs=srgb&fm=jpg&ixid=M3wxMjA3fDB8MXxzZWFyY2h8NXx8Y2FyfGVufDB8fHx8MTY4NzExMjc2OXww&ixlib=rb-4.0.3&q=85",
        "raw": "https://images.unsplash.com/photo-1494976388531-d1058494cdd8?ixid=M3wxMjA3fDB8MXxzZWFyY2h8NXx8Y2FyfGVufDB8fHx8MTY4NzExMjc2OXww&ixlib=rb-4.0.3",
        "regular": "https://images.unsplash.com/photo-1494976388531-d1058494cdd8?crop=entropy&cs=tinysrgb&fit=max&fm=jpg&ixid=M3wxMjA3fDB8MXxzZWFyY2h8NXx8Y2FyfGVufDB8fHx8MTY4NzExMjc2OXww&ixlib=rb-4.0.3&q=80&w=1080",
        "small": "https://images.unsplash.com/photo-1494976388531-d1058494cdd8?crop=entropy&cs=tinysrgb&fit=max&fm=jpg&ixid=M3wxMjA3fDB8MXxzZWFyY2h8NXx8Y2FyfGVufDB8fHx8MTY4NzExMjc2OXww&ixlib=rb-4.0.3&q=80&w=400",
        "small_s3": "https://s3.us-west-2.amazonaws.com/images.unsplash.com/small/photo-1494976388531-d1058494cdd8",
        "thumb": "https://images.unsplash.com/photo-1494976388531-d1058494cdd8?crop=entropy&cs=tinysrgb&fit=max&fm=jpg&ixid=M3wxMjA3fDB8MXxzZWFyY2h8NXx8Y2FyfGVufDB8fHx8MTY4NzExMjc2OXww&ixlib=rb-4.0.3&q=80&w=200"
      }
    },
    {
      "description": "Audi A5",
      "urls": {
        "full": "https://images.unsplash.com/photo-1542282088-fe8426682b8f?crop=entropy&cs=srgb&fm=jpg&ixid=M3wxMjA3fDB8MXxzZWFyY2h8Nnx8Y2FyfGVufDB8fHx8MTY4NzExMjc2OXww&ixlib=rb-4.0.3&q=85",
        "raw": "https://images.unsplash.com/photo-1542282088-fe8426682b8f?ixid=M3wxMjA3fDB8MXxzZWFyY2h8Nnx8Y2FyfGVufDB8fHx8MTY4NzExMjc2OXww&ixlib=rb-4.0.3",
        "regular": "https://images.unsplash.com/photo-1542282088-fe8426682b8f?crop=entropy&cs=tinysrgb&fit=max&fm=jpg&ixid=M3wxMjA3fDB8MXxzZWFyY2h8Nnx8Y2FyfGVufDB8fHx8MTY4NzExMjc2OXww&ixlib=rb-4.0.3&q=80&w=1080",
        "small": "https://images.unsplash.com/photo-1542282088-fe8426682b8f?crop=entropy&cs=tinysrgb&fit=max&fm=jpg&ixid=M3wxMjA3fDB8MXxzZWFyY2h8Nnx8Y2FyfGVufDB8fHx8MTY4NzExMjc2OXww&ixlib=rb-4.0.3&q=80&w=400",
        "small_s3": "https://s3.us-west-2.amazonaws.com/images.unsplash.com/small/photo-1542282088-fe8426682b8f",
        "thumb": "https://images.unsplash.com/photo-1542282088-fe8426682b8f?crop=entropy&cs=tinysrgb&fit=max&fm=jpg&ixid=M3wxMjA3fDB8MXxzZWFyY2h8Nnx8Y2FyfGVufDB8fHx8MTY4NzExMjc2OXww&ixlib=rb-4.0.3&q=80&w=200"
      }
    }
  ]
}
```

> Some fields may be `null`, this depends on unsplash api

`total`: total results

`total_pages`: total pages per x limit

`hide_plus`: it can be any truthy value, you can set it as "hide_plus=true". It hides the images that have unsplash watermark

`order_by`: `"editorial"`, `"latest"`

`orientation`: `"landscape"`, `"portrait"`
