# Category Suggestion
The Category Suggestion Service suggests as set of Categories, given a input String. The category service is reachable under

     /disambiguation/categorysuggestion-proxy

### Input

Input: String (required)

Description: Any string 

Input: language (optional)

Description: Default language is english. Basically the entered string is interpreted as english language. If another language is given, appropriate categories to this language should be returned (if available in knowledge base). 

**JSON Example**

    {
      "input": "Machine l",
      "language": "en",
    }

Process: The Category Suggestion Service searches relevant categories of the entered string. The optional language field is used for other languages than english language.

Output: List of Categories

Description: Each category contains its URI and label

        uri: The uri of the category
        label: The label of the category 

Output Example:

    {
       "categories":[
        {
            "uri":"http://dbpedia.org/resource/Category:Machine_learning",
            "label":"Machine Learning"
        },
        {
            "uri":"http://dbpedia.org/resource/Category:Machine_learning_algorithms",
            "label":"Machine Learning Algorithms"
        }
    }
