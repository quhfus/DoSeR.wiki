# Word2Vec Rest Server

Our Python Word2Vec Rest Server delivers word2vec similarities between Wikipedia/DBpedia entities. Moreover, it is able to accept sentences/documents and computes a similarity score to one or more entities. 

## Startup
To start the Word2Vec Rest Server, you need the following python packages install:

1. Python 2.7 or later
2. Gensim 0.12.1 or later
3. Gunicorn 19.3.0 or later
4. Flask 0.10 or later

Simply start > startserver to start the server. Default settings: Running on http://0.0.0.0:5000
Settings can be adapted in Word2VecRest.py in the constructor of GunicornApplication.

Possible Settings:
- IP/Port Address: The ip address and port the server is binded to
- Workers: The number of parallel requests
- D2WModel: Path to Document to Vec Model
- W2VModel: Path to Word2Vec Model

If the server should be reachable from another host, you should install a proxy server (e.g. nginx) to forward the request since flask and gunicorn do not provide connection outside of localhost by default.

## Usage
###Word2Vec
To compute the similarities between the entities Alan_Turing and Computer_science as well as Ada_Lovelace and Lord_Byron we use the JSON code below. Generally, you can concatenate as many comparisons as you want.

    {
	"data":["Alan_Turing|Computer_science", "Ada_Lovelace|Lord_Byron"]
    }

We note that the entity names are similar as provided by Wikipedia/DBpedia.

###Doc2Vec

