# Anu_miniproject_part1
1. FAQ Knowledge Base
A faqs list containing dictionaries represents the knowledge base. Each dictionary entry includes:

id: A unique identifier for the FAQ.
category: The topic grouping for the FAQ.
question: The actual question.
answer: The official answer to the question.
keywords: A list of related terms to facilitate searching.
2. Search Functions
Three distinct search functions have been implemented to query the knowledge base:

get_faq_by_id(faqs, faq_id)
This function retrieves a specific FAQ entry using its unique id. It returns the matching FAQ dictionary or None if no FAQ with the given id is found.

get_faqs_by_category(faqs, category)
This function filters the FAQs by a specified category. It performs a case-insensitive match on the category name and returns a list of all FAQ entries belonging to that category.

search_by_keyword(faqs, query)
This is the primary search function that allows users to find relevant FAQs based on a search query. It works by:

Tokenizing the query into individual words.
Performing a case-insensitive match of these query words against the question, category, and keywords fields of each FAQ.
Scoring each FAQ based on the number of keyword hits (how many query words match its fields).
Returning a list of matching FAQs, ordered by their hit count in descending order (most relevant first).
3. Demonstration
The implementation includes a demonstration section that showcases the functionality of the search_by_keyword function with predefined queries, clearly displaying the results. Additional tests for get_faq_by_id and get_faqs_by_category are also provided to ensure their correctness.
