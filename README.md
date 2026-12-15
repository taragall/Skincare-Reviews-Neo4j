## Skincare-Reviews-Neo4j
Big Data project analyzing 75,000 skincare reviews using Neo4j

# Dataset
- 75,000 customer reviews
- 22 original columns
- Source: Hugging Face

# Medallion Architecture
- Bronze: Original raw skincare review dataset
- Silver: Cleaned and transformed data
- Gold: Queries and visualizations
  
# Graph Database Design
Node types: Customer, Review, Product, Brand, SecondaryCategory, TertiaryCategory.
Relationships: WROTE, REVIEWS, MADE_BY, IN_CATEGORY, HAS_SUBCATEGORY.

How to Run
1. Download the dataset from the linked Hugging Face repository (https://huggingface.co/datasets/sheshina/skincare-review-dataset ) file too large to upload
2. Install the required Python packages (pandas, matplotlib, neo4j)
3. Create a Neo4j AuraDB instance (I added fillers for my own credentials)
4. Enter your own Neo4j connection credentials in the notebook
5. Run the notebook cells in order
