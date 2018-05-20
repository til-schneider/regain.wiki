[Deutsche Übersetzung](project_info-variant_comparison-de)

Comparison of the regain variants
=================================

There are two variants of regain: The **desktop search** and the **server search**.

Funktional differences
----------------------

The **desktop search** is meant for those who want to use regain on their workstation, or who want to give regain a try. The **server search** is meant for administrators of a web server, who want to integrate a search in their web site or intranet site. Such a search may also include documents that are not accessible over the web server. For example it is possible to offer a search for net drives.

So if you are not sure which variant you should download, take the **desktop search**.

The following table shows the differences of the two variants:

| | regain desktop search | regain server search |
| --- | --- | --- |
| Best choice for newbies | ![yes](yes.png) | ![no](no.png) |
| regain [crawler](components-crawler-en) | ![yes](yes.png) | ![yes](yes.png) |
| regain [search mask](components-search_mask-en) | ![yes](yes.png) | ![yes](yes.png) |
| Complete configuration of the [crawler](componenents-crawler-en) in one XML file | ![yes](yes.png) | ![yes](yes.png) |
| Simple configuration of the [crawler](componenents-crawler-en) over a web interface | ![yes](yes.png) | ![no](no.png) |
| Complete configuration of the [search mask](componenents-search_mask-en) in one XML file | ![yes](yes.png) | ![yes](yes.png) |
| Customizable look of the [search mask](componenents-search_mask-en) by JSPs | ![yes](yes.png) | ![yes](yes.png) |
| Integrated web server | ![yes](yes.png) | ![no](no.png) |
| Runs in a servlet engine (e.g. Tomcat) | ![no](no.png) | ![yes](yes.png) |
| Integration in the task bar | ![yes](yes.png) | ![no](no.png) |

Technical differences
---------------------

The core of both variants is the same. Both include the [crawler](components-crawler-en), which is needed to create the [search index](components-search_index-en), and the [search mask](components-search_mask-en), which is needed for searching on a search index. Also the configuration of both variants is done on the same way: The XML files [CrawlerConfiguration.xml](config-crawlerconfiguration_xml-en) and [SearchConfiguration.xml](config-searchconfiguration_xml-en), but the desktop search offers a web interface, that writes the most important settings to these two files.

The **desktop search** also comes with a small program that manages these two parts. This program integrates itself in the task bar and automatically starts the crawler, so the search index is updated regularily or whenever the configuration has changed. Furthermore it provides a web server, which is needed by the search mask in order to work.

At the **server search** the crawler is an independent program, which the administrator has to call by hand (or automated) in order to update the search index. Furthermore the admistrator has to run the search mask in a servlet engine. The web server is not delivered with regain.

Technically speaking the **desktop search** is a stand-alone application. That is an application that needs -- aside from Java -- no more programs to work. The **server search** is split in the crawler on the one hand, which is a stand-alone console application, and the search mask on the other hand, which is a .war archive that has to be integrated in a Java servlet engine (like Tomcat).
