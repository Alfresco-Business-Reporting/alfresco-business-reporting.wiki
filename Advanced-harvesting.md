* [Delay property] (#delay-property)
* [Reporting console](#reporting-console)
* [Last-run date](#last-run-date)
* [Many association nodes](#many-association-nodes)
* [Limit subtypes](#limit-subtypes)
* [Query language](#query-language)
* [Blacklist](#blacklist)

#Delay property
Some Alfresco repositories have so much content in them, that it can take a few minutes before it is being indexed by Solr/Lucene. However, the last modified date of a node remains the same, this means that is a harvest run is done AFTER the node is modified, but BEFORE it is indexed, the node will not be updated in the reporting database. To prevent this unwanted behaviour, you can add a delay property containing the amount of milliseconds to 'look back' in the global-properties. For example:  
`reporting.harvest.delay=3600000`

#Reporting console
The reporting console can be found in the `Tools` menu on the `Admin Tools` page.
The reporting console displays the tables, if the harvesting process is running against that table, and some more details:  

[video: Business reporting - Admin panel](https://www.youtube.com/watch?v=KqKLYXG6nIk)

#Last-run date
The tool records the last timestamp the harvesting of that particular table went successful. This enables the tool to only harvest content that has been changed since the start of the last succesful run. There are circumstances that you want to ignore this date, and want to do a full harvesting run. There is a script in the Data `Dictionary/scripts/reporting` called resetLastTimestamp.js If you execute this script, the table maintaining all these last-run details, is flushed. If you need more precise munition, get your SQL tool of choice and modify the timestamp of the table of interest.

Alternative; use the JavaScript console (or a less handy alternative) and execute `reporting.resetLastTimestampTable(tablename);`  
Where you need to substitute tablename with the String value of your table name (e.g. `documents`)

#Many association nodes
The tool captures the noderefs of the parent/child associations as well as the source/target associations. However, if you have a lot of them, you might run into a null-pointer exception. Think of having a folder User Homes stuffed with over 50.000 home folders of users. You don't want to traverse all of them to know it won't work. (Report the other way around, compare the parent noderef on the home folder of your user...).

For your convenience I added the following properties to use in your alfresco-global.properties:
```
reporting.harvest.treshold.child.assocs=10
reporting.harvest.treshold.sourcetarget.assocs=10
```  
10 is the default value. If there are more than 10 associations found, none will be recorded. (No, not even the first xx, because this does not make reporting sense.)

#Limit subtypes
Lucene is greedy in finding stuff. If you do a search for TYPE:documents, it will also find all subtypes.
Depending on the needs, I usually comment out the default, and (though using it as a template for the next) to create queries like:  
```
document=TYPE:document AND NOT TYPE:document-a AND NOT TYPE:document-b
document-a=TYPE:document-a
document-b=TYPE:document-b
```
Alternatively, if you have less types but more aspects you can do something like:
```
document=TYPE:document AND NOT ASPECT:aspect-a AND NOT ASPECT:aspect-b
document-a-TYPE:document AND ASPECT:aspect-a AND NOT aspect-b
document-b:TYPE document AND ASPECT:aspect-b AND NOT ASPECT:aspect-a
```
#Query language
Currently you can use Lucene. Lucene queries will work fine on Solr aswell.

#Blacklist
In `alfresco-global.properties` you can define the blacklist of properties you want to exclude from putting into the reporting database. There are some properties that don't make sense, and eat up valuable (and limited) row length, you just don't want in your reporting database. Exclude these properties by adding this to your `alfresco-global.properties`:  
`reporting.harvest.blacklist=cm_prop1,cm_prop2,my_whatever,your_thingy`  
In the [Advanced installation](https://github.com/Alfresco-Business-Reporting/alfresco-business-reporting/wiki/Advanced-installation) section you can find how the mapping from Alfresco Property types to SQL Column types is defined. This can be changed (preferably not), but more likely you can override the mapping for specific named properties. Sometimes you want to have the 10 noderefs of a folder that point to the child documents. Then increase the size of that particular association. If you don't care, block the entire property, or reduce the size so it is sufficient for ordinary use.