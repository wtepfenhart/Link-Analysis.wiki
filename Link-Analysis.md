Welcome to the Link-Analysis wiki!  NOTE THIS WIKI AND THE CODING PROJECT IT DESCRIBES ARE STILL UNDER DEVELOPMENT

# Overview

Link-Analysis is a project for data mining Wikipedia for relationships between people, locations, events, and organizations.  In our research we utilize several open source applications.  We use XOWA to download and retrieve articles from Wikipedia, the Stanford CoreNLP to analyze the text of these articles, and Neo4j to store data from the analyzed text.  

Two of our applications, Six Degree Search and Element Scraper, aid in the retrieval and parsing of Wikipedia articles into paragraphs, which are then analyzed by the CoreNLP.  We are currently constructing applications that parse the output files of the CoreNLP and prepare CSV files that can be used to import data into Neo4j.

The CoreNLP provides XML output to the text files that it analyzes; we run the XML files through our program XML-to-CSV.  This program parses the data provided by the CoreNLP and formats aspects of it into a CSV file, which can then be used to import nodes and relationships into Neo4j.  Currently, our program can parse and combine tokens that the CoreNLP NER annotator flagged as a "named entity" (i.e. proper nouns that are classified as a PERSON, ORGANIZATION, or LOCATION).  From the flagged groups of tokens we make three separate CSV files, one for each entity classification, which are properly formatted to be imported as nodes in Neo4j.  We are working on providing functions that can build relationships between these named entities.

# Requirements

This project requires three open-source applications to run--XOWA, The Stanford CoreNLP, and Neo4j.  All three applications are available for Windows, Linux, and Mac OS X, although the authors of this project use the Linux compatible distributions and Bash scripts for certain tasks.  Finally, Java 8+ is required to run both our applications and the open source software. Links to the download pages and Git repositories are provided below:

### XOWA
[Download](http://xowa.org/home/wiki/Help/Download_XOWA.html)

[Git Repository](https://github.com/gnosygnu/xowa)

### CoreNLP
[Download](https://stanfordnlp.github.io/CoreNLP/)

[Git Repository](https://github.com/stanfordnlp/CoreNLP)

### Neo4j
[Download](https://neo4j.com/download/)

[Git Repository](https://github.com/neo4j)

# Instructions

Clone this repository into a new folder (we called ours Research, so we will now refer to any content from our repository as Research/Link-Analysis).  For ease of use, we will assume that all required software is also saved into the Research folder in appropriate sub-directories.  For example, we assume that all content from the XOWA download is in the folder Research/XOWA, content from the CoreNLP is in the folder Research/CoreNLP, etc. etc.

After you have installed all the required software follow the [instructions](http://xowa.org/home/wiki/App/Import/English_Wikipedia.html) to download English Wikipedia through the XOWA app.  We only require the articles to be downloaded, not the images.

Once the English Wikipedia is installed run XOWA in server mode.  This is done with the following command: 

`java -jar xowa_linux_64.jar --app_mode http_server`

XOWA can be launched in server mode in Mac and Windows environments as well, although the name of the JAR file the user runs should be changed accordingly.  Additionally, it is useful to note that server mode can be launched with a different http port. This is done by adding an additional tag.

`java -jar xowa_linux_64.jar --app_mode http_server --http_server_port 8008`

While XOWA server mode is running, launch a new terminal window and navigate to Research/Link-Analysis.  Create a new text file with a comma separated list of people, places, organizations, and events that you would like to retrieve Wikipedia articles for.  Save the file as input.txt and run the following command:

`java -jar SixDegSearch/SixDegSearch.jar --file input.txt`

Note: there is not default input file.  If you do not specify the input with the `--file` tag you will be prompted for the input file on the command line.  

The program will produce an output file, which by default will be placed in the current directory and called search_results.txt.  You can specify the path of the output and name with the `--output` tag followed by the argument.  By default our program will listen to localhost 8080; a user can change this with the `--http_server_port` tag as shown above with the `xowa_linux_64.jar`. Additional tags can be found using the `--help` tag.

The output file of the `SixDegSearch.jar` will be used as the input file for the next program, the Element Scraper.