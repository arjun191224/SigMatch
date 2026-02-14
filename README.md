# ✍️ SigMatch - Handwriting & Signature Forgery Detection

A **FastAPI + React** application to verify **signature & handwriting authenticity** using a **Siamese Neural Network** built in **PyTorch**.

---

## 🚀 Features

✔ Upload **Reference** and **Test** images  
✔ Select **task**: _signature_ or _handwriting_  
✔ Uses a **Siamese Network** for similarity comparison  
✔ Returns a **distance score** + **label** (Genuine / Forged)  
✔ Fully deployable (e.g., Render.com)  
✔ Interactive API docs via **Swagger UI** (`/docs`)  

---

## 📂 Project Structure

SigMatch/
│── data/
│ ├── train/ # training dataset
│ └── test/ # testing dataset
│── models/
│ ├── siamese.pth # signature model
│ └── siamese_handwriting.pth # handwriting model
│── app.py # FastAPI application entrypoint
│── model.py # Siamese network architecture
│── preprocess.py # image preprocessing utilities
│── verify.py # verification helper functions
│── train.py # model training script
│── requirements.txt # Python dependencies
│── frontend/ # React frontend
│── .gitignore
│── LICENSE
└── README.md


---

## 📦 Installation (Local)

### Clone and setup
```bash
git clone https://github.com/<your-username>/SigMatch.git
cd SigMatch
Python backend
Create and activate virtual env:

python3 -m venv venv
source venv/bin/activate      # macOS/Linux
venv\Scripts\activate         # Windows
Install dependencies:

pip install -r requirements.txt
Run the FastAPI backend locally:

uvicorn app:app --reload
Open in browser:

Swagger UI: http://127.0.0.1:8000/docs

Healthcheck: http://127.0.0.1:8000/

🧠 Usage
API Endpoints
POST /verify/signature – Verify signature authenticity

POST /verify/handwriting – Verify handwriting authenticity

API documentation is interactive and accessible via /docs.

🛠 Tech Stack
✅ FastAPI — Python backend

✅ React — Frontend UI

✅ PyTorch — Siamese Network

✅ Swagger UI — Interactive API docs

🧪 Example
Example API usage (cURL):

curl -X POST "http://localhost:8000/verify/signature" \
  -F "reference=@refsig.png" \
  -F "test=@querysig.png"
Response:

{
  "distance": 0.1923,
  "label": "Genuine"
}

[Full MIT text here...]
🙌 Acknowledgements
This project uses concepts from Siamese Neural Networks for verification tasks. Siamese models are widely used for similarity and forged vs genuine binary classification tasks in computer vision. 

📝 Notes
Include trained models in models/ or update model loading logic if you host them separately.

Make sure your dataset and preprocessing logic align with training/testing expectations.


If you also want a **LICENSE file** with full MIT text auto-generated, let me know!
::contentReference[oaicite:1]{index=1}
