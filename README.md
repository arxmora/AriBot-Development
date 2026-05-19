# Case Study: Fine-Tuning OpenAI GPT for a AriBot (a personal AI clone)

## 📌 Project Overview
This project focuses on the development and implementation of a custom dataset to fine-tune an OpenAI large language model (LLM). The goal was to train a chatbot that accurately mimics me by utilizing only the data that I provided. 

*Note: The final trained model is hosted securely on my private OpenAI developer dashboard, and it is no longer runnable due to quotas being exceeded.*

## 🛠️ Tech Stack & Tools
* **Base Model:** OpenAI GPT-3.5-Turbo-0125
* **Data Format:** JSONL (JSON Lines)
* **Tools:** OpenAI Fine-Tuning API & Developer Dashboard

## 📊 Data Engineering & Curation
To effectively train the model , I developed a structured dataset consisting of prompt-response pairs that I felt reflected my style of communication most.
* **Data Sources:** Chat-logs from Instagram and Messages (Apple).
* **Data Privacy:** Before uploading the training file, I modified the dataset to ensure all Personally Identifiable Information (PII) was erased entirely.

* ## 🧪 Iterative Model Experiments

To understand how dataset size affects the AI's behavior, I ran 8 different fine-tuning trials using a custom dataset built from my data sources, formatting the data cleanly using Python and ChatGPT.

| Run # | Dataset Size | Data Source Used | Key Observation |
| :--- | :--- | :--- | :--- |
| **Runs 1 - 3** | ~20 Lines of Data | Instagram Messages | The AI used some of my go-to words, but gave boring answers due to the file being pretty short. |
| **Runs 4 - 6** | ~35 Lines of Data | Mixed Chat Logs | At times, the AI sounded like me. However, at times, it started to glitch out and spew random symbols and characters. |
| **Runs 7 - 8** | ~50 Lines of Data | Fully Curated Dataset | **Current Best Model.** The best dataset. It accurately mimics my tone based on the final text file. |

## 💡 Key Challenges & Insights
* **Overfitting vs. Underfitting:** During early testing, I analyzed how the data I utilized impacted the model's behavior, ensuring it didn't just memorize exact phrases but actually learned how to communicate the way I did.
* **Handling Hallucinations:** I observed how the model handled unusual prompts and adjusted system prompts to ensure it remained accurate.

## 🧠 Core Competencies Demonstrated
* **Data Formatting:** Learned how fine-tune messy data and utilize Python to format it into the exact file structure required by OpenAI.
* **Data Privacy:** Manually checked the messages to make sure no private personal information was uploaded.
