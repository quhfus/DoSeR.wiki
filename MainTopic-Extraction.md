# MainTopic Extraction

A Rest interface to determine a main topic (in form of a Wikipedia entity) given an arbitrary input text

## Input Json Format
* Text: A sentence or a paragraph which is used as topic detection input.

#### Input Example Format

    {
	"input" : "Ada Lovelace was born Augusta Ada Byron on 10 December 1815, the child of the poet George Gordon Byron, 6th Baron Byron, and Anne Isabella \"Annabella\" Milbanke, Baroness Byron. George Byron expected his baby to be a \"glorious boy\" and was disappointed when his wife gave birth to a girl. Augusta was named after Byron's half-sister, Augusta Leigh, and was called \"Ada\" by Byron himself."
    }

## Output Json Format
* uri: The DBpedia entity url of the extracted main topic 
* label: The DBpedia label of the main topic entity
* categories: A list of dbpedia categories describing the main topic


#### Output Example Format

    {
	"url" : "http://dbpedia.org/resource/Ada_Lovelace",
        "label": "Ada Lovelace",
        "categories":"..."
    }
