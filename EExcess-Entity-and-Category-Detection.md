# Entity and Category Detection
Our Entity and Category Detection service detects entities and categories of paragraphs. We offer a Json rest interface which can be easily used to perform these tasks.

### Download
For the Eexcess functions you have to download the following: 
* Eexcess Stand-alone jar
* Doc2Vec Model
* DBpedia HDT Files
* Configuration file

The files can be downloaded under this [Link](https://www.dropbox.com/s/qbsbp9zfpc7h8sx/eexcess_package.tar?dl=0)

* DBpedia Spotlight & English/German Models [DBpedia Spotlight](https://github.com/dbpedia-spotlight/dbpedia-spotlight/wiki/Run-from-a-JAR)

### Installation
Put Eexcess Stand-Alone jar and the configuration file into the same directory and adapt the configuration file accordingly. Executing the jar file starts an Apache Tomcat 7 server deploying the Eexcess web application. 

Additionally, the eexcess application requires our Word2Vec Server [Server](https://github.com/quhfus/DoSeR/wiki/Word2Vec-Rest-Server) to run properly.

### Input Json Format
* Set of Paragraphes: A textual paragraph containing "headline", "id" and "content".
* Paragraph#Headline: The paragraph's headline
* Paragraph#Id: Unique identifier to address the paragraph
* Paragraph#Content: The textual main content, that should be annotated.

#### Input Example Format


    {
	"paragraphs" : [{
			"headline" : "Childhood",
			"id" : "0",
			"content" : "Ada Lovelace was born Augusta Ada Byron on 10 December 1815, the child of the poet George Gordon Byron, 6th Baron Byron, and Anne Isabella \"Annabella\" Milbanke, Baroness Byron. George Byron expected his baby to be a \"glorious boy\" and was disappointed when his wife gave birth to a girl. Augusta was named after Byron's half-sister, Augusta Leigh, and was called \"Ada\" by Byron himself."
		}
	]
    }

### Output Json Format
The sample code below shows a possible response to the given query above. We omit several entities and categories in the code below due to space constraints. 

    {"paragraphs":[{"id":"0","topic":{"text":"Anne Isabella Byron, Baroness Byron","entityUri":"http://dbpedia.org/resource/Anne_Isabella_Byron,_Baroness_Byron","categories":[],"type":"","offset":[]},"time":[{"mention":"10 December 1815","relevantEntities":[{"text":"Ada Lovelace","entityUri":"http://dbpedia.org/resource/Ada_Lovelace","categories":[{"name":"Ada programming language","uri":"http://dbpedia.org/resource/Category:Ada_programming_language"}],"type":"Person","offset":0}]}],"statistic":[{"key":{"text":"Lord Byron","entityUri":"http://dbpedia.org/resource/Lord_Byron","categories":[{"name":"People educated at Aberdeen Grammar School","uri":"http://dbpedia.org/resource/Category:People_educated_at_Aberdeen_Grammar_School"},{"name":"Burials in the East Midlands","uri":"http://dbpedia.org/resource/Category:Burials_in_the_East_Midlands"}],"type":"Person","offset":[83]},"value":4}]}]}
### Request URL
Our Rest service is currently reachable under the following URL<br>
[http://zaire.dimis.fim.uni-passau.de:8999/doser-disambiguationserverstable/webclassify/entityAndCategoryStatistic](http://zaire.dimis.fim.uni-passau.de:8999/doser-disambiguationserverstable/webclassify/entityAndCategoryStatistic)
