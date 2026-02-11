FROM continuumio/miniconda3

# Set working directory
WORKDIR /image-retrieval

# Install system dependencies
RUN apt-get update && apt-get install -y \
    libglib2.0-0 \
    libgl1-mesa-glx \
    wget \
    git

# Remove Anaconda ToS package to avoid conflicts
RUN conda remove -y --force conda-anaconda-tos || true

# Core packages
RUN conda install -y python=3.10 numpy scipy matplotlib-base pandas jupyterlab

# OpenCV
RUN conda install -y opencv

# PyTorch (needs pytorch channel too)
RUN conda install -y pytorch torchvision torchaudio cpuonly -c pytorch -c conda-forge

# Faiss + Streamlit
RUN conda install -y -c conda-forge streamlit
RUN conda install -y -c conda-forge faiss-cpu

# Expose ports
EXPOSE 9999 8501

# Default command to launch JupyterLab
CMD ["jupyter", "lab", "--ip=0.0.0.0", "--port=9999", "--no-browser", "--allow-root"]