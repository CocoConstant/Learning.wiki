> DECLARATION: THIS IS A STUDY RECORDING DOCUMENT AND IT BELONGS TO PERSONAL PROPERTY, WHICH JUST PROVIDE FOR STUDYING AND REFERENCING. WITHOUT THE PERMISSION OF AUTHOR, EVERYONE CAN NOT FORWARD AND USE IT FOR COMMERCIAL PURPOSE. VIOLATING THIS DECLARATION UNDERTAKES THE CONSEQUENCE BY YOUR OWN ACCOUNT.

# Introduction
Graph database is used to an increasing number of scenes such as patient and disease, which is reasonable and foreseeable. With these advantages that directly and naturally show relationship of realistic world, efficiently insert abundant data, and professional algorithms and tools, it is no surprising that graph database applies into many scenes. `Neo4j` is a high-performance NOSQL database with merits of nested model and lightweight class, which are more and more popular with programmers.  
  
Here, I need to construct a complex virus-host network to present its relationship including taxon and invasion. The challenges about this work is not how to use `Neo4j` graph database or utilize `Cypher` language, but how to process data. The row data stems from `Virion` database and there is a link to [Virion](https://viralemergence.github.io/virion/Virion.csv.gz) . (attention: The data downloaded from Virion database is not a standard csv format)  

# Pre-process
The row data just provides taxid without another available information for constructing virus-host network. So, this is the first question that crosses the taxid to get the taxon. Fortunately, the `taxonkit` can deal with this problem. More importantly, the `taxonkit` can output not only the taxon corresponding to a taxon, but also the taxon corresponding to the taxon of that taxid.  
  
There some worth records of using `taxonkit` to get information.
```
14:35:44.875 [WARN] taxid 1214956 was merged into 2870366
14:35:44.877 [WARN] taxid 1248135 was merged into 2691036
14:35:44.893 [WARN] taxid 1523052 was merged into 2848328
14:35:44.961 [WARN] taxid 2301498 was merged into 2709242
14:35:44.970 [WARN] taxid 2499623 was deleted
14:35:44.972 [WARN] taxid 2560820 was deleted
14:35:44.975 [WARN] taxid 2509281 was merged into 2748958
14:35:44.980 [WARN] taxid 2707651 was merged into 2848071
14:35:44.980 [WARN] taxid 2707652 was merged into 2847049
14:35:44.980 [WARN] taxid 2707653 was merged into 2847181
14:35:44.989 [WARN] taxid 2734517 was deleted
14:35:45.003 [WARN] taxid 39113 was merged into 2847087
14:35:47.706 [WARN] taxid 132907 was merged into 2933645
14:35:47.710 [WARN] taxid 218804 was merged into 2893490
14:35:47.713 [WARN] taxid 323368 was merged into 101675
14:35:47.721 [WARN] taxid 699554 was merged into 2848748
14:35:47.722 [WARN] taxid 77234 was merged into 77230
14:35:47.722 [WARN] taxid 77235 was merged into 2853157
14:35:47.724 [WARN] taxid 9790 was merged into 89252
```
  
The next step is that split the csv file into enormous small csv files with two columns in order to import `Neo4j`. It is easy to do in local environment with excel. All codes of this step are showm in `graduation/virus_host`, but excel processes are not presentd.

# Construct virus-host work





![image](https://user-images.githubusercontent.com/110228235/192678472-353476fe-d4d6-4a1b-8bd0-8faee9b75119.png)











