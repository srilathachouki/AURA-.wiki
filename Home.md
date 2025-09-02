Welcome to the AURA- wiki!

Of course. Here is a comprehensive and professional Wiki page for your AURA AI application, suitable for a GitHub repository or project documentation.

## 🔮 AURA AI Wiki
AURA AI is an intelligent, voice-enabled chatbot built with Python and Streamlit. It leverages a dual-logic system, using a local intent classifier for fast, common queries and falling back to the powerful Google Gemini API for complex, generative responses.

Live Demo
[> Access the live application here <](https://srilathachouki.streamlit.app/) 

## ✨ Key Features
Dual-Logic AI: Uses a custom-trained scikit-learn model to instantly recognize simple intents (like greetings) and the Google Gemini API for advanced conversational abilities.

Voice-Enabled Interaction: Full support for both Speech-to-Text (voice input) and Text-to-Speech (voice output) for a hands-free experience.

Interactive UI: A beautiful, modern front-end built with Streamlit, featuring a "glassmorphism" theme, real-time chat updates, and loading spinners.

Dynamic & Engaging: Includes a fun Lottie animation in the sidebar for a more engaging user experience.

Cloud-Native: Designed and optimized for deployment on cloud platforms like Streamlit Community Cloud.

## 🏗️ Architecture
AURA AI processes user input through a streamlined, conditional workflow. When a prompt is received (either via text or voice), it's first evaluated by the local intent model. If the model recognizes the intent with high confidence (e.g., a simple "hello"), it provides a predefined response instantly. If the intent is not recognized, the prompt is securely passed to the Google Gemini API for a detailed, generative response.

## 🛠️ Technology Stack
Frontend: [Streamlit](https://streamlit.io/)

Backend & Core Logic: Python 3.11+

Generative AI: Google Gemini API (google-generativeai)

Local Intent Classification: Scikit-learn (TfidfVectorizer, LogisticRegression)

Speech-to-Text: SpeechRecognition

Text-to-Speech: gTTS (Google Text-to-Speech)

Configuration: python-dotenv

Deployment: Streamlit Community Cloud