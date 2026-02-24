# 🐾 Animal Identification Using Footprints

## 📌 Project Overview
This project identifies animals based on their footprint images using Convolutional Neural Networks (CNN) with Transfer Learning.  
A pre-trained model (Inception V3 / MobileNet) is retrained on a custom dataset of animal footprints.

---

## 🧠 Technologies Used
- Python  
- NumPy  
- TensorFlow 1.14.0  
- Flask  
- Gunicorn  

---

## 📂 Dataset Structure
Dataset should be organized like this:

dataset/
│
├── tiger/
│   ├── img1.jpg
│   ├── img2.jpg
│
├── elephant/
│   ├── img1.jpg
│
├── dog/
│   ├── img1.jpg

Each folder name will be treated as a class label.

---

## ⚙️ Installation

Clone the repository:

git clone https://github.com/your-username/projectanimalfoot.git

Install dependencies:

pip install -r requirements.txt

---

## 🚀 Training the Model

Run the following command:

python retrain.py --output_graph=retrained_graph.pb --output_labels=retrained_labels.txt --architecture=MobileNet_1.0_224 --image_dir=dataset

After training:
- retrained_graph.pb → Trained model
- retrained_labels.txt → Class labels

---

## 🔍 Predict Animal from Image

Run:

python label_image.py --image test.jpg

The model will return the predicted animal label.

---

## 📊 Model Details
- Training Steps: 6000  
- Learning Rate: 0.01  
- Validation Split: 10%  
- Testing Split: 10%  

---

## 👨‍💻 Author
Kalemula Naveen Kumar
