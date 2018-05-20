[Deutsche Übersetzung](features-analysis_files-de)

Analysis files
==============

**Analysis files** are files that are created by the [crawler](components-crawler-en) if the [&lt;writeAnalysisFiles&gt; tag](config-crawlerconfiguration_xml-en#writeanalysisfiles-tag) was set to `true`.

They show the [preparation](components-preparator_-en) steps and help to check the quality of the index by showing exactly what is indexed.


How can I use this feature?
---------------------------

Just set the [&lt;writeAnalysisFiles&gt; tag](config-crawlerconfiguration_xml-en#writeanalysisfiles-tag) to `true`.

After the [crawler](components-crawler-en) is finished, the analysis files are located in the [index directory](components-search_index-en#the_index_directory) in the subdirectory `new/analysis` or `index/analysis`, depending on whether the [search mask](components-search_mask-en) has already [switched to the new index](features-hot_deployment_-en).
