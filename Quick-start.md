* [Prerequisite](#prerequisite)
* [Harvesting](#harvesting)
* [Reporting](#reporting)

### Prerequisite
[Installing Alfresco Business Reporting](https://github.com/Alfresco-Business-Reporting/alfresco-business-reporting/wiki/Installation)

# Harvesting
Harvesting is used to 'harvest' the data from Alfresco and save it to the reporting database. This needs te be done before you can start reporting. Navigate to `Repository/Data dictionary/` via the Share interface and click `Harvest all` on the folder `Reporting`.  

For more details see [Harvesting](https://github.com/Alfresco-Business-Reporting/alfresco-business-reporting/wiki/Harvesting)

# Reporting
A reporting template defines what data should be included in what way in the report. By executing the reporting template, the report will be genereated with the actual data. Navigate to `Repository/Data dictionary/Reporting/Daily MySQL/sitesPerUser.prpt` and click on `Execute report(s)` to execute this reporting template. The actual report can now be found under `Repository/Data dictionary/Reporting/Reports/Daily MySQL`.  

For more details see [Reporting](https://github.com/Alfresco-Business-Reporting/alfresco-business-reporting/wiki/Reporting)