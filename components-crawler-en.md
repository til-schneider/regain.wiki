[Deutsche Übersetzung](components-crawler-de)

Crawler
=======

The **crawler** is the program that creates the [search index](components-search_index-en). This index is needed by the [search mask](components-search_mask-en) in order to perform searches.

It crawles the directories and web sites specified in the configuration file [CrawlerConfiguration.xml](config-crawlerconfiguration_xml-en) for documents. With each document, that is not yet in the search index, the text is extracted using the suitable [preparator](components-preparator-en). This text is included in the index.

Technically spoken the crawler is a Java stand-alone application (`regain-crawler.jar`), that runs on the console, that is without a graphical user interface. Thereby it may be started automated, e.g. by a cron job. 

The [desktop search](project_info-variant_comparison-en) starts the crawler periodically, so there is no need to execute it by hand.
The intervall may be set via configuration page as well as inside [DesktopConfiguration.xml](config-desktopconfiguration_xml-en).

Crawler call should be perfomed from its installation directory, otherwise it may fail on accessing the ressources (e.g. log file, [Preparator](components-preparator-en)en, etc.). A typical call on Windows-Systems is:

    c:
    cd C:\Program files\regain\crawler
    java -jar regain-crawler.jar

Hints:
  * Crawler is not restricted to run on the same engine like the Servlet-Engine with [search mask](components-search_mask-en) ist running.
  * So you may build (parts of) the [search index](components-search_index-en) using the [Preparator](components-preparator-en)s available for Windows only...

[Developer's Documentation of the Crawling Process](components-project_info-crawling_process-en)
