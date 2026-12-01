# Urban Styles – AI-Powered Customer Support Chatbot

An AI-powered customer support chatbot developed using Python, Natural Language Processing (NLP), Machine Learning, and Gradio to automate common customer enquiries for a simulated clothing retail business.

## Project Overview

Urban Styles is an academic project developed for **DSA 2020: Introduction to Artificial Intelligence**. The project demonstrates how artificial intelligence can be applied to automate routine customer-support interactions in the clothing and fashion retail sector.

The chatbot combines machine learning-based intent classification, a predefined response knowledge base, and a structured product catalogue to understand customer enquiries and provide relevant responses.

It supports product searches, price enquiries, size and colour verification, product selection, and selected follow-up questions through conversational context.

The application was developed in Google Colab using Python and deployed through an interactive Gradio interface.

> **Note:** Urban Styles is a simulated business created for academic demonstration. Its product catalogue, prices, stock quantities, business policies, and other business information are sample data and do not represent a verified operating retailer.

## Project Objectives

The project aimed to:

- Develop a labelled dataset of customer questions covering common clothing-retail enquiries.
- Apply NLP techniques to clean and prepare textual data.
- Train and compare machine learning algorithms for customer-intent classification.
- Integrate the selected model with a response knowledge base and product catalogue.
- Implement product-specific functions for retrieving prices and checking available sizes and colours.
- Develop a conversational interface that supports product selection and follow-up questions.
- Evaluate the chatbot and identify areas for improvement.

## Technologies Used

| Technology | Purpose |
|---|---|
| Python | Main programming language |
| Google Colab | Development environment |
| Pandas | Dataset loading, inspection and manipulation |
| NumPy | Numerical operations |
| NLTK | Text preprocessing, stop-word removal and lemmatization |
| Scikit-learn | TF-IDF feature extraction and machine learning |
| Joblib | Model and vectorizer serialization |
| Gradio | Interactive chatbot interface |

## Datasets

Three CSV datasets were developed to support the chatbot.

### 1. Customer Questions Dataset
`urban_styles_raw_questions.csv`

Contains **240 simulated customer questions** distributed across 12 customer-support intents.

The dataset includes:
- `question_id`
- `raw_question`
- `intent`

### 2. Response Knowledge Base
`urban_styles_response_knowledge_base.csv`

Contains 12 predefined responses corresponding to the chatbot's supported intents.

The dataset includes:
- `intent`
- `response`
- `details`

This separates standard business responses from the machine learning model, allowing response information to be updated without necessarily retraining the classifier.

### 3. Product Catalogue
`urban_styles_product_catalogue.csv`

Contains 12 sample clothing products, including T-shirts, tops, jeans, shirts, dresses, skirts, hoodies, jackets, and trousers.

The dataset includes:
- `product_id`
- `product_name`
- `target_customer`
- `category`
- `available_colours`
- `available_sizes`
- `price_ksh`
- `sample_stock_quantity`

All three datasets contain simulated information.

## Supported Customer Enquiries

The chatbot is designed to recognize 12 customer-support intents:

1. Greeting
2. Product availability
3. Product price
4. Size availability
5. Product categories
6. Payment methods
7. Delivery
8. Return policy
9. Discounts and offers
10. Store location
11. Opening hours
12. Goodbye and thanks

In addition to these general enquiries, the chatbot supports product-specific searches and selected conversational follow-ups.

## NLP and Machine Learning Approach

### Text Preprocessing

Customer questions undergo several preprocessing operations to standardize the text before classification:

1. Lowercasing.
2. Whitespace normalization.
3. Punctuation removal.
4. Tokenization.
5. Stop-word removal, while retaining negation words such as *no*, *nor*, and *not*.
6. WordNet lemmatization.

The processed questions are then transformed into numerical representations using **Term Frequency-Inverse Document Frequency (TF-IDF)**.

### Model Development

Three classification algorithms were compared using five-fold stratified cross-validation:

- Multinomial Naive Bayes
- Logistic Regression
- Linear Support Vector Classification (LinearSVC)

Logistic Regression was selected because it achieved the highest mean macro F1-score and tied for the highest mean accuracy.

The initial dataset was divided using an 80:20 stratified training and testing split.

Following examination of classification errors, ten additional product-availability examples were added to the training data to improve recognition of product-related enquiries.

### Model Evaluation

The improved Logistic Regression model achieved:

| Evaluation Metric | Result |
|---|---:|
| Test accuracy | 66.67% |
| Product-availability recall | 0.75 |

These results represent the performance observed during the project's experimental evaluation. The dataset was relatively small, and the test set was examined during iterative development. Therefore, the results should not be interpreted as a definitive measure of performance on unseen real-world customer enquiries.

## Key Features

### 1. Intent Classification
Uses a trained Logistic Regression model to identify the purpose of customer questions.

### 2. Product Search
Searches the product catalogue using product names, categories, and colours. It prioritizes exact product-name matches and combines category and colour conditions when both are specified.

### 3. Product Information Retrieval
Provides product names, target customers, prices, available colours, available sizes, and sample stock quantities.

### 4. Size Verification
Identifies requested sizes and checks whether they are listed for the selected product.

### 5. Colour Verification
Checks requested colours against the product catalogue and identifies the available alternatives when a requested colour is not listed.

### 6. Multiple Product Selection
When a search identifies multiple matching products, the chatbot presents the available options and allows the customer to select the intended product.

### 7. Conversational Context
Maintains limited conversation history to support follow-up questions about a previously discussed or selected product.

### 8. Confidence-Based Fallback
Uses a provisional confidence threshold to request clarification when the model's predicted intent is uncertain.

### 9. General Business Information
Responds to questions about payment methods, delivery, returns, discounts, store location, and opening hours using the predefined response knowledge base.

## Example Interaction

**Customer:** Do you have black jeans?

**Chatbot:** Identifies matching products, including Slim Fit Jeans and High-Waist Jeans, and asks the customer to select one.

**Customer:** I want the Slim Fit Jeans.

**Chatbot:** Provides the product information, including its price, available colours, sizes, and sample stock quantity.

**Customer:** What about size 32?

**Chatbot:** Yes, size 32 is listed for Slim Fit Jeans.

**Customer:** Do you have them in red?

**Chatbot:** Red is not listed for Slim Fit Jeans. The available colours are Dark Blue and Black.

This interaction demonstrates product matching, product selection, and contextual handling of size and colour follow-up questions.

## System Architecture

The chatbot integrates three main components:

1. **Machine Learning Classifier:** Predicts the intent behind a customer's question.
2. **Business Information Sources:** Uses the response knowledge base and product catalogue to retrieve relevant information.
3. **Conversational Processing Layer:** Connects the components, manages selected conversation history, and handles product-specific follow-up questions.

Gradio provides the user-facing interface through which customers interact with the chatbot.

## Running the Project

The project was developed in Google Colab.

To run it:

1. Clone or download this repository.
2. Open the project notebook in Google Colab.
3. Upload or make the three CSV datasets accessible to the notebook.
4. Run the notebook cells in their intended order, including the dependency installation and NLTK resource setup cells.
5. Launch the Gradio interface using the chatbot's launch function.

The application uses Gradio's sharing functionality to generate a temporary public link:

```python
chatbot.launch(share=True)
```

**Deployment note:** The public Gradio sharing link depends on the active development session and is not a permanent hosting solution. The notebook or application must be running for the temporary link to remain accessible.

## Limitations

Although the prototype demonstrates several practical chatbot capabilities, it has limitations:

- **Small training dataset:** The original dataset contains only 240 questions, limiting the variety of language patterns available for learning.
- **Simulated business information:** The system has not been validated using actual business records or customer-support conversations.
- **Classification performance:** The model achieved 66.67% test accuracy and still misclassifies some customer questions.
- **Limited product catalogue:** Product searches are restricted to the 12 products in the sample catalogue.
- **Limited conversational memory:** Context handling supports selected follow-up questions but does not provide comprehensive conversational understanding.
- **No live business integration:** The chatbot does not connect to actual inventory, payment, or order-management systems.
- **Language coverage:** Development focused primarily on English. Performance in Kiswahili and other local languages has not been established.
- **Temporary deployment:** The Gradio public sharing link depends on the active development session.

## Future Improvements

The intended improvements include:

1. **Expanding the Training Dataset:** Collect more diverse and realistic customer questions to improve intent classification and language understanding.
2. **Integrating Local Languages:** Extend support to Kiswahili and other relevant local languages, with appropriate translation and testing.
3. **Improving Conversational Intelligence:** Enhance conversation memory and context handling to support longer and more complex interactions.
4. **Integrating Real-Time Business Systems:** Connect the chatbot to live product databases to provide updated stock levels, prices, product availability, orders, and delivery information.

## Ethical Considerations

The project recognizes the importance of transparency, accuracy, privacy, and human oversight in AI-powered customer support.

All business and product information used in this prototype is simulated. The chatbot is intended to assist with routine enquiries rather than replace human customer-service representatives. For actual commercial deployment, business information would need verification, customer data would require appropriate security controls, and responses would need ongoing monitoring.

## Project Information

**Course:** DSA 2020 – Introduction to Artificial Intelligence  
**Project:** Project 1 – AI-Powered Customer Support Chatbot for Local Businesses  
**Business Sector:** Clothing and Fashion Retail  
**Simulated Business:** Urban Styles  
**Programming Language:** Python  
**Development Environment:** Google Colab  
**Interface Framework:** Gradio  

## Acknowledgements

This project was developed as part of the DSA 2020 Introduction to Artificial Intelligence coursework. It provided practical experience in dataset development, NLP preprocessing, machine learning model comparison, chatbot development, system integration, evaluation, and responsible AI practices.
