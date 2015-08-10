* [Fix import issue](#fix-import-issue)
* [Configuration](#configuration)
  * [Reporting root](#reporting-root)
  * [Reporting container](#reporting-container)
  * [Reporting template](#reporting-template)
* [Scheduled execution](#scheduled-execution)
* [Pentaho report definitions](#pentaho-report-definitions)

There is at least 1 Reporting Root object. Underneath this Reporting Root There are some Reporting Containers. The Reporting Containers own the report execution frequency. Inside the reporting Containers there are the actual Reporting Templates, the Pentaho report definitions.

#Fix import issue
Alfresco does not like to import placeholders like ${site} and ${yyyy}. They get stripped. So, go to `Data Dictionary/Reporting/Daily` and edit the properties of `usersPerSite.prpt`. Change `/documentLibrary/Reports/` into `${site}/documentLibrary/Reports/` and potentially add `${yyyy}-${MM}` to the end of that value. The `${site}` is mandatory though. See:  

[video: Fix import issue](https://www.youtube.com/watch?v=_foQZz_iGbs)

#Configuration
Each of the three levels carries configuration properties. These properties can be accessed by clicking `Edit properties` on a reporting document or folder. Each of the levels can execute all reports underneath by clicking `Execute reports`. The reporting root can also execute all harvest definitions by clicking `Harvest all` on the reporting root (`Data Dictionairy/Reporting`).

##Reporting root
The reporting root owns the switches to enable or disable all report execution containers underneath, and the harvesting definitions underneath. Sometimes it is handy to just disable the thing. Next to that it defines the actual extensions for Excel and pdf.

The thing that is important for site-based reports is the field `Target Queries`. These are named queries. if your Reporting Template is configured properly, and your Pentaho report is clever enough, you can execute your report template against each individual result from the resultset of this named query. Read the last part of this last sentence again: "you can execute your report template against each individual result from the resultset of this named query".

##Reporting container
The reporting container mainly owns the execution frequency. Next to that you can enable/disable the entire container, but that is about all you can do with it.

##Reporting template
The reporting template contains the actual Pentaho report definition. It knows the output format (Excel or PDF) and if the resulting report is versioned or not. Sometimes you want to, sometimes it does not make sense. Parameter substitution is the actual parameterization of the Pentaho reports. You can drive the report from within Alfresco. For example insert hte email address extension of your company, so the report can determine all other email extensions are 'external' people. Could be handy in a generic report showing external Site Managers... You can also substitute a parameter with any property of the base object (the result from the resultset of the query in the Reporting Root). For example the parameter sitename with name of the current site (`sitename=cm:name`).

The targetPath is the path where the resulting report wil be stored. This is a relative path against the base object (that very site for example), or against the targetNode (a Space assigned-by-noderef). You can make this path relative by using for example elements from [Java's SimpleDateFormat](http://docs.oracle.com/javase/7/docs/api/java/text/SimpleDateFormat.html).

The targetNode is the 'named' folder where the resulting reports are stored. (These can be extended with the targetPath)

#Scheduled execution
Report execution is scheduled in 4 frequencies; hourly, daily, weekly and monthly. Some reports need to be more up-to-date than others. Drop your Pentaho report in the proper Space ('Reporting Container') and you are ready to go. Every automated execution is scheduled by a cron definition, and can be overridden using the alfresco-global-properties. The default settings are:
```
# hourly every 5 min past the whole hour, from 6h - 22h, on weekdays only
reporting.execution.frequency.hourly= 0 5 6-22/1 ? * 1-5
# daily at 00:10 on weekdays only
reporting.execution.frequency.daily= 0 10 0 ? * 1-5 
#every monday 0:15
reporting.execution.frequency.weekly= 0 15 0 ? * 1
#every 1st of the month @ 0:20
reporting.execution.frequency.monthly= 0 20 0 1 * ?
```

#Pentaho report definitions
For more information on how to create your own report definitions see:  
[How to create a basic Pentaho report for Alfresco Business Reporting](https://tpeelen.wordpress.com/2013/04/03/how-to-create-a-basic-pentaho-report-for-alfresco-business-reporting/)