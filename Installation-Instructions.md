NOTE THIS WIKI AND THE CODING PROJECT IT DESCRIBES ARE STILL UNDER DEVELOPMENT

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

# Installation

Clone this repository into a new folder (we called ours Research, so we will now refer to any content from our repository as Research/Link-Analysis).  For ease of use, we will assume that all required software is also saved into the Research folder in appropriate sub-directories.  For example, we assume that all content from the XOWA download is in the folder Research/XOWA, content from the CoreNLP is in the folder Research/CoreNLP, etc. etc.

After you have installed all the required software follow the [instructions](http://xowa.org/home/wiki/App/Import/English_Wikipedia.html) to download English Wikipedia through the XOWA app.  We only require the articles to be downloaded, not the images.

Once the English Wikipedia is installed run XOWA in server mode.  This is done with the following command: 

`java -jar xowa_linux_64.jar --app_mode http_server`

XOWA can be launched in server mode in Mac and Windows environments as well, although the name of the JAR file the user runs should be changed accordingly.  Additionally, it is useful to note that server mode can be launched with a different http port. This is done by adding an additional tag.

`java -jar xowa_linux_64.jar --app_mode http_server --http_server_port 8008`

While XOWA server mode is running, launch a new terminal window and navigate to Research/Link-Analysis.  Create a new text file with a comma separated list of people, places, organizations, and events that you would like to retrieve Wikipedia articles for.  Save the file as input.txt and run the following command:

`java -jar SixDegSearch/SixDeg_10_5_2018.jar --file input.txt`

Note: there is not default input or output file names.  If you do not specify the input with the `--file` tag you will be prompted for the input file on the command line. Similarly, if you do not specify the output with the `--output` tag you will be prompted for the path of the output file.  If the path to the output file does not exist currently, one will be created.  We recommend calling this output file `search_results.txt`.

By default our program will listen to localhost 8080; a user can change this with the `--http_server_port` tag as shown above with the `xowa_linux_64.jar`. Also, you can specify a different wiki to search, assuming that you have the Wiki downloaded through XOWA, with the `--wiki` tag.  Our program is currently only working for articles in English.  The output file of the Six Degree Search will be used as the input file for the next program, the Element Scraper.

Using the Element Scraper is simple.  Make sure you still have XOWA running in server mode, and simply type the following into a command line:

`java -jar ElementScraper/ElementScraper.jar`

The program will then prompt you for two inputs.  The first input should be a `search_results.txt` file.  The second is a directory.  We will use our convention that we described above and name this directory Research/Workspace; if it does not already exist, our program will create it.  

The Workspace folder features two major sub-directories: Workspace/Lists and Workspace/Paragraphs.  The Lists directory is initially empty, but will later be populated with a script.  The Paragraphs directory will contain a directory for each article that was searched.  Each of these directories will have two sub-directories: \<article\>/text_paragraphs and \<article\>/xml_paragraphs, where \<article\> is an arbitrary article selected in the Six Degree Search.  

The Element Scraper will generate text paragraphs from the Wikipedia articles that were selected by the Six Degree Search and save them in the \<article\>/text_paragraphs folder per article.

The next step is analyzing each of the text files by the CoreNLP.  We have a bash script written to easily examine each text file for every article in the Research/Workspace directory, and place the XML output in the corresponding \<article\>/xml_paragraphs folder.
