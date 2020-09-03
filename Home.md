# Welcome to Ontology Wiki
**Problem Statement**
Automating the procedure of ontology mapping for Higher Education Policies using document similarity.
**Ontology**

Representation of formal naming and definition of the categories, properties and relations between the concepts, data and entities that substantiate one, many or all domains.

Structure to link one piece of information to other pieces of information.

[Click here for example](https://github.com/vivekhathwar/Ontology/wiki/Example)

**Concepts used**

1. Tf-idf

2. Word2Vec

3. Cosine Similarity

**Objectives**

The objectives of this project:

● To extract the relevant features from the document for better classification results.

● To classify the document to its variety of interests.

● To obtain better understanding of the document.

● To reduce the effort of running through the entire document manually for identifying the context.

● A document will not always completely talk about a particular topic but it will also talk about other relevant topics as well. The proposed model aims to determine how much relevant a document is to a topic.

**Used Model**

Different sections are explained to understand the used model:

● Collection phase : Documents belonging to different types of categories in education policy are collected. Variety of documents which talk on Funding policies, Temporal policies, Personnel policies, Governance policies, which on a whole belong to Policy category are collected. Similarly documents which emphasize on Baccalaureate, Masters, Doctoral, Continuing levels are collected. Finally the documents whose outcomes are on Scientific development, Cultural development, Technical development, Economic development are collected.

● Corpus generation : A corpus is created for each category separately. Tf-idf scores will be generated from the corpora of each category which will be later used to find the tf-idf score of the query document.

● Document vector generation : After the calculation of tf-idf score of query document, a vector will be generated for that query document. Similarly, the tf-idf scores of various documents that come under Policy category, Level of higher education, and Outcomes are calculated. All these scores are used to generate individual vectors for the different documents.

● Cosine similarity : This is calculated to figure out how similar the vector of query document and the vectors of individual document are. This value is used to determine upto what extent the query document is talking about a particular topic and thus classify the query document to its appropriate category.

**References**

1. India's National Higher Education Policy Recommendations since Independence— An Ontological Analysis by Arkalgud Ramaprasad, Chetan B. Singai, Tanveer Hasan, Thant Syn, Mohan Thirumalai

2. #Applications [https://en.wikipedia.org/wiki/Document_classification](https://en.wikipedia.org/wiki/Document_classification)

3. [https://hal.archives-ouvertes.fr/hal-01535945/document](https://hal.archives-ouvertes.fr/hal-01535945/document)

4. [https://www.academia.edu/1255133/Automatic_Document_Classification_Using_a_Domain_Ontology](https://www.academia.edu/1255133/Automatic_Document_Classification_Using_a_Domain_Ontology)

5. [https://users.ics.aalto.fi/praiko/papers/mlg10.pdf](https://users.ics.aalto.fi/praiko/papers/mlg10.pdf)

6. [https://ieeexplore.ieee.org/document/7960021](https://ieeexplore.ieee.org/document/7960021)

7. [http://www.academia.edu/Documents/in/Semantic_Web_technology_-_Ontologies](http://www.academia.edu/Documents/in/Semantic_Web_technology_-_Ontologies)