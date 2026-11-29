# Automated Poster Generation and Customization

A Streamlit app that generates poster backgrounds with Stable Diffusion XL and lets users add logos, images and text before downloading the poster.

![Python](https://img.shields.io/badge/Python-3776AB?style=flat-square&logo=python&logoColor=white)
![Streamlit](https://img.shields.io/badge/Streamlit-FF4B4B?style=flat-square&logo=streamlit&logoColor=white)
![Hugging Face](https://img.shields.io/badge/Hugging%20Face-Inference%20API-FFD21E?style=flat-square&logo=huggingface&logoColor=black)
![Stable Diffusion XL](https://img.shields.io/badge/Stable%20Diffusion-XL-6E40C9?style=flat-square)
![Pillow](https://img.shields.io/badge/Pillow-image%20editing-blue?style=flat-square)

## Overview

Designing a poster usually starts with finding a suitable background. This app pairs a genre and subgenre (for example Event > Concert or Health > Vaccination Campaign) with a curated text prompt, sends it to `stabilityai/stable-diffusion-xl-base-1.0` through the Hugging Face Inference API, and then provides an editor in the sidebar to compose the final poster.

## Features

- Three genres (Event, Educational, Health) with 11 subgenres, each mapped to a prompt written for text-free backgrounds
- Random seeds and a negative prompt to discourage generated text
- Regenerate a background with additional user feedback appended to the prompt
- Upload a logo and up to 10 images, with width and X/Y position sliders
- Add up to 10 text blocks with position, size, colour and font controls
- Download the finished poster as PNG
- `Backgroung Generation/` holds earlier prototypes, including prompt rewriting with a T5 paraphraser and with OpenAI, and a local `diffusers` test

## Tech stack

Python · Streamlit · Hugging Face Inference API (Stable Diffusion XL) · Pillow · Requests

## Getting started

```bash
git clone https://github.com/abdullahkhan-data/Automated-Poster-Generation-and-Customization.git
cd "Automated-Poster-Generation-and-Customization/Deployed Code/Code"
pip install streamlit requests pillow
```

Set your API keys as environment variables (see `.env.example`); keys are never stored in the code:

```bash
export HF_API_TOKEN=your-hugging-face-token        # PowerShell: $env:HF_API_TOKEN="..."
export OPENAI_API_KEY=your-openai-api-key          # only needed for the prototype in Backgroung Generation/app.py
```

Then run:

```bash
streamlit run Code.py
```

Text rendering uses system TrueType fonts (`arial.ttf`, `times.ttf`, `cour.ttf`, `impact.ttf`), so these need to be available on the machine.

## Project structure

```
├── Deployed Code/
│   ├── Code/
│   │   ├── Code.py            # Streamlit app (generation + poster editor)
│   │   └── requirements.txt
│   ├── Code.py                # variant with a Streamlit bootstrap call
│   └── saved_image.jpg        # example generated background
└── Backgroung Generation/     # prototypes and experiments
    ├── app.py, app2.py
    └── prac.py, prac2.py
```

---

Built by [Abdullah Khan](https://abdullahkhan-data.github.io) · [LinkedIn](https://www.linkedin.com/in/ak901d)
