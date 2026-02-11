# AI-Powered Image Retrieval With Vector Databases

This project implements a **Content-Based Image Retrieval (CBIR)** system using deep learning and vector similarity search.  
Users can upload an image and retrieve visually similar images from a pre-indexed dataset.

**Tech Stack:** PyTorch · ResNet50 · FAISS · Streamlit · Vector Similarity Search

---

## Features

- Upload any image and find visually similar images
- Pre-trained ResNet model fine-tuned for image similarity
- Fast vector search using FAISS
- Interactive web interface built with Streamlit
- Efficient feature extraction and indexing pipeline
- Customizable search results

---

## Project Structure

```
AI-Powered-Image-Retrieval-With-Vector-Databases/
├── webapp/
│   ├── src/                # Model architecture
│   ├── utils/              # Utility modules
│   ├── precompute.sh       # Feature extraction script
│   ├── app.py              # Streamlit application
│   └── web-app.png         # App demo image
├── .gitignore
├── README.md
└── requirements.txt
```
## System Architecture

Upload Image → Feature Extraction (ResNet50) → FAISS Index → Top-K Similar Images

---

## Dataset & Artifacts

For portfolio purposes, large files are not stored in this repository.

The following are excluded:
- Caltech101 dataset
- FAISS index files
- Precomputed feature files
- Trained model weights (.pth)

### To reproduce results:

1. Download the Caltech101 dataset.
2. Place it inside the expected directory.
3. Run:

```bash
sh webapp/precompute.sh
```

---

## Clone Repository

```bash
git clone https://github.com/ShanikaKadidalSundresh/AI-Powered-Image-Retrieval-With-Vector-Databases.git
cd AI-Powered-Image-Retrieval-With-Vector-Databases
```

---

## Installation

### Create Virtual Environment (Recommended)

```bash
python -m venv venv
source venv/bin/activate        # Mac/Linux
venv\Scripts\activate           # Windows
```

### Install Dependencies

```bash
pip install -r requirements.txt
```

---

## How It Works

1. A pre-trained ResNet50 model is used as a feature extractor to generate high-dimensional image embeddings.
2. The embeddings are indexed using FAISS for efficient nearest-neighbor search.
3. When a user uploads an image:
   - Its features are extracted
   - FAISS performs nearest neighbor search
   - Similar images are retrieved and displayed with similarity scores

---

## Usage

### Step 1: (Optional) Add Custom Model Weights

If using custom-trained weights, create:

```
webapp/weights/
```

and place your model file:

```
webapp/weights/model.pth
```

Otherwise, the application can be configured to use pretrained ResNet weights.

---

### Step 2: Precompute Image Features

```bash
sh webapp/precompute.sh
```

This will:
- Extract image embeddings
- Build the FAISS index
- Save the generated index and feature files locally

---

### Step 3: Launch the Web Application

```bash
streamlit run webapp/app.py
```

This will:
- Start a local web server
- Open the app in your default browser

---

## Application Workflow

1. Upload an image  
2. Click **Search**  
3. View top-k similar images  
4. See similarity scores for each result  

---

## Sidebar Customization Options

- **Number of Results (1–10)** – Adjust how many similar images to display  
- **Show All Categories** – View all available image categories  
- **Custom FAISS Path** – Modify index path if needed  
- **Device Selection** – Run on CPU or GPU  

The uploaded image appears in the sidebar, and retrieved images with similarity scores are displayed in the main panel.

---

## Technologies Used

- Python  
- PyTorch  
- ResNet (Transfer Learning)  
- FAISS (Facebook AI Similarity Search)  
- Streamlit  
- NumPy  
- PIL  

---

## Future Improvements

- Support for larger datasets  
- GPU acceleration optimization  
- Docker containerization  
- REST API integration  
- Deployment to cloud (AWS / GCP / Azure)  

---

## Demo

![Web App Demo](image-retrieval/webapp/web-app.png)

The system provides:
- Real-time image upload  
- Vector-based similarity search  
- Top-k nearest neighbor retrieval  
- Category and similarity score display  

---
