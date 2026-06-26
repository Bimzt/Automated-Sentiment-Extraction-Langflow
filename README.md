# Laptop Review Sentiment Analysis with Langflow
## Project Overview & Impact

In today's highly competitive e-commerce and consumer electronics market, understanding customer feedback is crucial for brand success. This project leverages **Langflow** and Large Language Models (LLMs) to perform automated sentiment analysis on online laptop reviews. 

### **The Impact**
By systematically processing and analyzing customer reviews, this project provides actionable insights that can have a profound impact on multiple business areas:
- **Product Development & Improvement:** Identifies recurring issues (e.g., battery life, overheating) allowing manufacturers to improve future hardware iterations.
- **Customer Experience Enhancement:** Helps customer service teams proactively address negative sentiment and improve user satisfaction.
- **Market Intelligence:** Provides a pulse on consumer sentiment compared to competitors, empowering marketing teams to highlight well-received features (like performance or display quality).
- **Automated Scalability:** Replaces manual review reading with an automated, AI-driven pipeline that can process thousands of reviews in seconds, saving significant time and resources.

## Repository Structure

This directory contains the following files essential for the project:

- **`laptop_online_review.csv`**  
  The core dataset containing real-world online laptop reviews. It includes columns such as `Product_name`, `Review`, and user `Rating`. This data serves as the input for our sentiment analysis pipeline.

- **`Sentiment Analysis - Bima Setia Sugiharto.json`**  
  The finalized and fully functional Langflow export file. This contains the complete visual node-based pipeline, including file loaders, prompt templates, and the LLM integration used to classify the sentiment of the reviews.

- **`Sentiment Analysis (STARTER).json`**  
  A starter template of the Langflow pipeline. Useful for learning purposes, demonstrating the foundation before the final LLM components and prompt engineering were fully integrated.

- **`Capstone Project - Data.mov`**  
  A video presentation and demonstration of the project, showcasing how the Langflow pipeline processes the data and outputs the sentiment results.

## How to Run the Project

To run or modify this sentiment analysis pipeline locally, you will need to use the Langflow application.

1. **Download and Open Langflow**:
   - Download the Langflow desktop application from the official website or use the provided app.
   - Install and launch the Langflow application.
2. **Review Project Structure via Video**:
   - Watch the `Capstone Project - Data.mov` video included in the folder to see a visual explanation of the project structure and how the files and nodes are organized.
3. **Import the Flow**:
   - In the Langflow dashboard, click on the **"Import"** button.
   - Upload the `Sentiment Analysis - Bima Setia Sugiharto.json` file.
4. **Configure the Data Source**:
   - Locate the File loader node in the imported flow.
   - Upload or ensure it points to the local path of the `laptop_online_review.csv` file.
5. **Run the Analysis**:
   - Provide your LLM API keys (e.g., OpenAI API Key) in the respective LLM node if required.
   - Click the play/run button in Langflow to process the reviews and see the generated sentiment analysis.

## Technologies Used

- **Langflow:** For building the visual AI pipeline.
- **Large Language Models (LLMs):** For interpreting natural language and determining sentiment (Positive, Negative, Neutral).
- **Data Processing:** For structuring and reading the CSV input dataset.