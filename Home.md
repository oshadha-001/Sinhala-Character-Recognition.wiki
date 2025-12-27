# 👋 Welcome to the Sinhala-Character-Recognition wiki!

This wiki documents the design, development, and usage of the **Sinhala Character Recognition (OCR)** project — a Machine Learning system that recognizes handwritten **Sinhala letters** using a **K-Nearest Neighbors (KNN)** classifier.

Here you’ll find information about the project architecture, dataset creation, training process, and how to extend or contribute to the system.

---

## 📌 Quick Links

- 🔍 [About the Project](#-about-the-project)
- 🧠 [How the Model Works](#-how-the-model-works)
- 📂 [Project Structure](#-project-structure)
- 🏁 [Getting Started](#-getting-started)
- ✍️ [Creating the Dataset](#️-creating-the-dataset)
- 🎓 [Training the Model](#-training-the-model)
- 🖥️ [Using the GUI](#️-using-the-gui)
- 🚀 [Future Improvements](#-future-improvements)
- 🤝 [Contributing](#-contributing)

---

## 🔍 About the Project

The goal of this project is to build a **simple and accurate OCR system** to recognize Sinhala characters from images.  
It is designed to be:

✔ Beginner-friendly  
✔ Easy to modify and extend  
✔ Useful for education & research  
✔ Built entirely in **Python**

---

## 🧠 How the Model Works

The system:

1. Converts handwritten Sinhala character images into numerical features  
2. Trains a **K-Nearest Neighbors (KNN)** classifier  
3. Saves the trained model  
4. Uses the model to recognize unseen Sinhala characters  

---

## 📂 Project Structure

```
Sinhala-Character-Recognition/
│
├── Data set creation.py      # Build dataset
├── Traning KNN.py            # Train KNN model
├── GUI.py                    # Test and visualize predictions
├── data.npy                  # Feature data
├── target.npy                # Labels
├── sinhala-character-knn.sav # Saved model
└── README.md
```

---

## 🏁 Getting Started

Clone the repository:

```bash
git clone https://github.com/oshadha-001/Sinhala-Character-Recognition.git
```

Install dependencies:

```bash
pip install numpy opencv-python scikit-learn
```

---

## ✍️ Creating the Dataset

Run:

```bash
python "Data set creation.py"
```

This script collects & stores:

- Character image data → `data.npy`
- Corresponding labels → `target.npy`

---

## 🎓 Training the Model

Train the KNN classifier:

```bash
python "Traning KNN.py"
```

This will generate:

```
sinhala-character-knn.sav
```

---

## 🖥️ Using the GUI

Test predictions using:

```bash
python GUI.py
```

Draw or upload a Sinhala character — the model will predict the output.

---

## 🚀 Future Improvements

🔹 CNN-based deep learning model  
🔹 Improved dataset  
🔹 Noise-robust preprocessing  
🔹 Web / Mobile deployment  

---

## 🤝 Contributing

Contributions are welcome!  
Please open an issue or submit a pull request.

---

## 👤 Maintained by

**Oshada Thinura**  
🔗 GitHub: https://github.com/oshadha-001
🌐 LinkedIn: https://www.linkedin.com/in/oshadha-thinura-4428aa266

---

⭐ If you find this useful — consider starring the repo!
