# Plant Deficiency Detection App

A mobile-first application that lets users capture or upload a plant leaf image, detect nutrient deficiencies using a **DenseNet** deep learning model, and receive practical recommendations to improve plant health.

## Key Features
- Capture or select plant leaf images directly from the mobile interface.
- Upload images via `multipart/form-data` to a **FastAPI** backend service.
- Run inference using a **TensorFlow / Keras DenseNet** model.
- Identify nutrient deficiencies (such as Nitrogen or Iron) and return targeted care or fertilizer advice.

## Model Overview
- **Architecture:** DenseNet (Dense Convolutional Network)
- **Framework:** TensorFlow 2.x / Keras
- **Input:** Leaf images preprocessed to `224x224` RGB
- **Output:** Predicted deficiency class(es) with care guidance
- **Dataset:** Labeled leaf imagery with nutrient deficiency annotations

## Tech Stack
| Layer | Technology |
| :--- | :--- |
| **Frontend** | Mobile client (iOS / Swift camera workflow) |
| **Backend** | FastAPI (Python) |
| **ML / Deep Learning** | TensorFlow, Keras, DenseNet |
| **Testing & Deployment** | `ngrok` for local tunneling; deployable to Render, Railway, or cloud instances |
| **Payload Format** | `multipart/form-data` |

## Inference Workflow
1. **Image Ingestion:** Client sends an image to `POST /predict/`.
2. **Preprocessing:** Resize image to `224x224` and normalize pixel values.
3. **Inference:** Run the trained DenseNet model to predict deficiency class(es).
4. **Response:** Return structured JSON containing detected deficiencies and care recommendations.

### Example Response
```json
{
  "plant": "Tomato",
  "deficiencies": ["Nitrogen", "Iron"],
  "advice": "Apply a balanced NPK fertilizer with chelated iron weekly."
}
