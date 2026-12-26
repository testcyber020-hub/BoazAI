# 🎨 Text-to-Image Generator with Hugging Face Diffusers

**Generate AI images from text descriptions using Python, PyTorch, and the stabilityai/sdxl-turbo.**

This project demonstrates how to build a simple Text-to-Image generation pipeline using Hugging Face Diffusers and the pretrained `stabilityai/sdxl-turbo` model.

Users can describe an image using natural language, and the AI model transforms that description into a generated image.

---

## 🚀 Project Overview

Text-to-Image Generation is a Generative AI technology that converts written descriptions (prompts) into visual images.

For example, a user can enter:

> A futuristic African city with modern skyscrapers, beautiful green landscapes, advanced transportation systems, and a golden sunset.

The AI model processes the prompt and generates an image based on the description.

This project is designed as a practical introduction to Generative AI and diffusion-based image generation.

## ✨ Features

- **Text-to-Image Generation:** Generate images from natural language prompts.
- **Prompt Engineering:** Experiment with detailed descriptions to improve generated results.
- **GPU Acceleration:** Use Google Colab GPU resources for image generation.
- **Image Preview:** Display generated images directly in the notebook.
- **Image Download:** Save generated images to your local device.
- **Custom Prompts:** Generate different images by changing the text description.

## 🧠 AI Model

This project uses:

**stabilityai/sdxl-turbo**

Model: https://huggingface.co/stabilityai/sdxl-turbo

stabilityai/sdxl-turbo is a text-to-image generative model designed for fast image generation.

## 🛠️ Technologies Used

| Technology | Purpose |
|---|---|
| Python | Main programming language |
| PyTorch | Deep learning framework |
| Hugging Face Diffusers | Diffusion model pipeline |
| Hugging Face | Pretrained AI model |
| Google Colab | Cloud development environment |
| CUDA | GPU acceleration |

## 📋 Requirements

Before running this project, you need:

- A Google account.
- Internet connection.
- A Google Colab notebook.
- Access to a compatible GPU runtime.
- Basic knowledge of Python.

**Note:** GPU availability depends on your Google Colab account and current resource limits. Free accounts may experience GPU restrictions.

## ⚙️ Getting Started

### Step 1: Open the Google Colab Notebook

Open the project notebook in Google Colab.

Select:

`Runtime → Change runtime type → GPU`

Choose an available GPU and save your settings.

### Step 2: Install Dependencies

Run the following command in a notebook cell:

```python
!pip install -U diffusers transformers accelerate safetensors
```

### Step 3: Import Libraries

```python
import torch

from diffusers import DiffusionPipeline
```

### Step 4: Load the Pretrained Model

```python
model_id = "stabilityai/sdxl-turbo"

pipe = DiffusionPipeline.from_pretrained(
    model_id,
    torch_dtype=torch.float16
)

pipe.to("cuda")

print("Model loaded successfully!")
```

**Important:** Use a GPU that supports the selected precision. For example, NVIDIA T4 supports FP16. Other GPUs may support BF16. Adjust the precision according to your GPU.

### Step 5: Generate Your First Image

Create a text prompt describing the image you want.

```python
prompt = """
A beautiful futuristic African city,
modern skyscrapers, green landscapes,
advanced transportation systems,
cinematic lighting, highly detailed,
realistic photography.
"""

image = pipe(
    prompt=prompt,
    height=1024,
    width=1024,
    num_inference_steps=9,
    guidance_scale=0.0
).images[0]

display(image)
```

### Step 6: Save Your Generated Image

```python
image.save("generated_image.png")
```

To download the image from Google Colab:

```python
from google.colab import files

files.download("generated_image.png")
```

---

## ✍️ Understanding Prompt Engineering

The quality and clarity of a prompt can influence the generated image.

A good prompt can be structured using six important elements:

| Element | Description |
|---|---|
| Subject | The main person, object, or scene |
| Environment | Where the scene takes place |
| Appearance | Physical characteristics and details |
| Lighting | Lighting conditions and atmosphere |
| Composition | Camera angle and visual arrangement |
| Style | Realistic, cinematic, artistic, or photographic style |

### Example Prompt

```text
A young African engineer working in a
modern artificial intelligence laboratory.

Multiple digital screens display neural
networks, Transformer architectures,
Python code, and machine learning models.

Cinematic blue lighting, realistic details,
professional photography, wide composition.
```

---

## 🎯 Learning Objectives

By completing this project, you will learn:

1. What Text-to-Image Generation means.
2. How pretrained diffusion models work.
3. How to load models from Hugging Face.
4. How to use the Diffusers library.
5. How to execute AI models using PyTorch.
6. How to use GPU acceleration.
7. How to write effective prompts.
8. How to build practical Generative AI applications.

## 🔮 Future Improvements

This project can be extended into a complete AI Image Generation application with:

- Gradio web interface.
- Multiple image generation models.
- Image-to-Image generation.
- Image upscaling.
- Prompt enhancement.
- Image history and gallery.
- User accounts and credit management.

## ⚠️ Important Notes

- Image generation requires significant computational resources.
- Google Colab Free has usage limitations.
- Generation speed depends on the available GPU.
- Model usage is subject to the model's license.
- Check the model's license before commercial deployment or redistribution.

## 👨‍💻 Author

**AI Engineering | Generative AI | LLM Engineering**

This project is part of a practical learning journey focused on building real-world Artificial Intelligence applications using Python and open-source AI technologies.

## ⭐ Support

If you find this project useful for learning Generative AI, consider giving the repository a star on GitHub.

**Learn. Build. Experiment. Innovate.**

*Exploring the future of Generative AI, one project at a time.*
