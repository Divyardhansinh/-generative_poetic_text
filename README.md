# Text Generation Model

A simple text generation system using TensorFlow. Trains a model and generates new text based on learned patterns.

---

## 📁 Final Folder Structure

Your project should look like this after setup and training:

```
your-project-folder/
├── main_train_model.py     # Script to train and save the model
├── main_generate.py        # Script to load model and generate text
├── textgenerator.keras     # Saved trained model (created after training)
└── myenv/                  # Python virtual environment (created manually)
```

> ✅ No `data/` or `model/` folder needed — the model is saved directly as `textgenerator.keras`.

---

## 🛠️ Setup Instructions

### 1. Create Virtual Environment

```bash
python -m venv myenv
```

### 2. Activate Environment

- **Windows:**
  ```cmd
  myenv\Scripts\activate
  ```

- **macOS / Linux:**
  ```bash
  source myenv/bin/activate
  ```

### 3. Install Dependencies

```bash
pip install tensorflow numpy
```

---

## 🚀 How to Use

### Step 1: Train the Model

Run the training script:

```bash
python main_train_model.py
```

This will:
- Train a neural network on built-in or custom text data.
- Save the trained model as `textgenerator.keras` in the root folder.

> ⏱️ Training may take a few minutes depending on your hardware.

### Step 2: Generate Text

Once training is complete, generate new text:

```bash
python main_generate.py
```

The script will load `textgenerator.keras` and output generated text to the console.

---

## 💡 Tips

- You can modify the training data inside `main_train_model.py` if you want to train on custom text.
- The model file `textgenerator.keras` is self-contained — you can move it with the scripts to any machine with TensorFlow installed.
- To retrain, simply delete `textgenerator.keras` and run `main_train_model.py` again.

---

## 🧩 Dependencies

- Python 3.8+
- TensorFlow (tested with 2.10+)
- NumPy

## 📄 License

For personal and educational use only. No warranty or liability implied.

---

> Created by Divyardhan — Happy generating! 🎯
