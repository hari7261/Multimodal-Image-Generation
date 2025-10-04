---
title: AI PowerPoint Generator
emoji: �
colorFrom: blue
colorTo: purple
sdk: gradio
sdk_version: 4.0.0
app_file: app.py
pinned: false
---

# � AI PowerPoint Generator

Create complete professional presentations automatically with AI-generated content and images!

## ✨ Features

- **AI-Powered Content Generation**: Automatically creates slide titles, bullet points, and content structure
- **AI Image Generation**: Generates relevant, professional images for each slide using Stable Diffusion XL
- **Multiple Presentation Styles**: Choose from Professional, Creative, Educational, Business, or Technical styles
- **Customizable**: Select 3-15 slides based on your needs
- **Professional Layouts**: Clean, modern slide designs with proper formatting
- **Download Ready**: Get a fully formatted .pptx file ready to use or customize

## 🚀 How to Use

1. **Enter Topic**: Describe what your presentation should be about
2. **Configure Settings**:
   - Choose number of slides (3-15)
   - Select presentation style
   - Toggle AI-generated images on/off
3. **Generate**: Click "Generate Presentation" and wait
4. **Download**: Get your PowerPoint file and start presenting!

## 📊 Example Topics

- Artificial Intelligence in Healthcare
- Climate Change Solutions
- Digital Marketing Strategy 2024
- Machine Learning Fundamentals
- Project Management Best Practices
- Cybersecurity Trends
- Renewable Energy Technologies

## ⏱️ Generation Time

- **Without Images**: ~10-20 seconds
- **With Images**: ~30-60 seconds (varies with number of slides)

## 🛠️ Technology Stack

- **Content Generation**: Mistral AI (Mixtral-8x7B)
- **Image Generation**: Stable Diffusion XL
- **Presentation Creation**: python-pptx
- **UI Framework**: Gradio
- **APIs**: Hugging Face Inference API

## 📝 Setup Instructions

After creating this Space, you need to add your Hugging Face token:

1. Go to your Space settings
2. Click on "Settings" → "Repository secrets"
3. Add a new secret:
   - **Name**: `HF_TOKEN`
   - **Value**: Your Hugging Face token (get it from https://huggingface.co/settings/tokens)
4. Save and restart the Space

## 💡 Tips for Best Results

- **Be Specific**: More detailed topics generate better content
- **Optimal Slides**: 5-10 slides work best for most topics
- **Image Quality**: Enable images for more engaging presentations
- **Style Match**: Choose a style that fits your audience

## 🎨 What Gets Generated

Each presentation includes:
- **Title Slide**: With topic and creation date
- **Content Slides**: With titles, bullet points, and optional images
- **Professional Formatting**: Colors, fonts, and layouts
- **Smart Layout**: Two-column design when images are included

## 🔧 Customization

After downloading, you can:
- Edit text in PowerPoint
- Replace or adjust images
- Change colors and themes
- Add your own branding
- Rearrange slides

Enjoy creating AI-powered presentations! 🚀
