# What makes a classic? Popularity of works of two great English novelists in relation to readability

## Nicole de Groot (11419156), Lenka Bajčetić (11429488) and Linda Boeckhout (11011246)

### Introduction

Many classic English novelists are still widely read today. It is striking that certain works enjoy a wider contemporary readership than other works of the same author. The object of this research is to ascertain whether there is a correlation between readability of a certain work of a popular author and its contemporary popularity. As an indicative factor in determining popularity we take the ratings from the website Goodreads.com.

* Is the contemporary popularity of a novel related to its readability? ​
* Do differences in readability explain differences in contemporary popularity between various novels of the same author?

The answers of this research are relevant to the field of English literature studies. If readability turns out to be related to the popularity of certain works, it might explain why certain works of acclaimed authors enjoy a wider contemporary popularity than other works. If there is no correlation at all, alternative explanations have to be sought, for instance in the subject matter of the book.

All the members of our group come from very different backgrounds (Mathematics, Communication and Information Studies and Religious Studies). We decided on books as a subject because all of us were interested in doing something with language. Both Lenka and Linda's initial proposals were concerned with change in complexity of language, which in turn lead us to the research questions. 

#### Method

##### Selection of datasets

For this research we have selected the works of Charles Dickens and Jane Austen. We have chosen these authors because their work is readily available on project Gutenberg, and rated on the website Goodreads. Both authors are considered to be part of the canon of English literature. Moreover, they still enjoy a wide contemporary readership and their oeuvres are large enough to compare popular and less popular books. 
 
Jane Austen (16 December 1775 – 18 July 1817) was an English novelist. She is known foremost for for her six major novels. Austen’s protagonists usually belong to the class of British landed gentry. A recurring theme in her work is the dependence of women on marriage, in relation to economic security and social standing. 

Charles Dickens (7 February 1812 – 9 June 1870) was an English writer and a staunch social critic. He is generally regarded as the greatest novelist of the Victorian era.

The work of both authors is frequently adapted for film and television, and often inspires other creative work. Jane Austen's work especially has lead to countless spin-offs and is even the subject of an internet subculture (the Janeites).(Van Steenhuyse et. al, 2013) 
 
##### Selected works of Austen and Dickens
Only fully published novels were selected as part of the dataset. This means that short stories and novellas were excluded. In the case of Jane Austen, this means that the novels that were unfinished at the time of her death were excluded (Lady Susan and Sanditon), as will the Juvenilia, the short stories she wrote before she rose to fame. In the case of Charles Dickens, we will exclude his short stories and novellas like A Christmas Carol as they are usually published in ever-varying collections. This restriction is made because we want to make an accurate comparison between the readability of a novel and the popularity, and the popularity of short stories, individual novellas and compilations is hard to ascertain. Picture books and abridged versions were also excluded: the popularity of certain editions (like picture books) were beyond the scope of this research and abridged versions would not give an accurate representation of the contemporary readability of the original work.

##### Selection of popularity parameters

Goodreads is the world’s largest site for readers and book recommendations. Goodreads states their mission is to help people find and share books they love. Goodreads launched in January 2007.

The parameters for popularity were manually retrieved from Goodreads.com on Thursday the 6th of October. We have taken the following factors into account: 
* Overall rating (scale of 1-5) 
* Number of ratings 
* Number of editions 
* Number of reviews

We have chosen to create our popularity rating, based on all the above mentioned parameters, because we felt it would be unfair to only take the rating into account. Some of the books in our data set are published, rated and reviewed far more often than others. While ratings, number of editions and number of reviews do not say anything about the extent to which these books are valued, it does reveal their popularity. We took Pride and Prejudice, the book with the highest score overall as 100%. While it might sound odd to choose the outlier as the standard, Pride and Prejudice is best scoring classical novel on Goodreads. It is therefore fair to take it as the maximum score for our data set of books. 

![](https://github.com/lindaboeckhout/What-makes-a-classic-Group-A-From-Objects-to-Data/blob/master/IMG_0534.JPG?raw=true)

It is important to realise that the popularity on goodreads.com does not indicate the historical and cultural relevancy of a certain work, nor does it indicate, for instance, whether a book is still widely read and studied in schools and universities. It does, however, indicate the attraction a certain work still holds for contemporary readers, which is relevant to our research.

In order to get the grades in proportion we decided to present them in percentages of the outlier "Pride and Prejudice"  which has the 100% on every scale. Changing these raw values to percentages was easy using RStudio. 

> data<-readODS::read_ods('PopularityDataReadability.ods')

> data$`overall rating` <- as.numeric(data$`overall rating`)

> r<-data$`overall rating`

> rG<-r*100/max(r) // grades were calculated as the percentage of maximum

> total<-(revG+ratG+eG+rG)/4 // total success grade was calculated as the average of four percentages

> data["Overall rating %"]<-rG

> saveRDS(data,file = "data.rds")


##### Retrieval of data

###### Books 
At first, we had planned to retrieve the book data by using the Project Gutenberg API. While we were able to work with the API, it turned out that there were in many cases several versions of a certain book online. We were also able to load books directly into RStudio, which automatically cleaned out the licensing information. However, we were not able to get the text in a workable format. To get the text files that contain an entire book, we had to work with manual retrieval.  

##### Processing the data

###### Parsing the books 
We manually removed the Project Gutenberg license information. To be able to run readability formulas on the text files, we needed to use a tokenizing program called TreeTagger. Getting TreeTagger to work was one of the bigger challenges. The Rstudio package for text analysis, koRpus, does need TreeTagger to tokenize the text. 

Once TreeTagger and koRpus worked, we were able to run several readability formulas instead of limiting ourselves to the proposed Flesch-Kincaid. We took care to repeat our tests a couple of times and checked our data against the scales of the respective readability tests. 

#### Overview of the used readability formulas 

Using readability formulas in RStudio is also rather simple with koRpus package, but time-consuming. In order to have more parameters we decided to use 4 different formulas, 2 that use a word list and 2 that don't. The only thing koRpus needs for you to set up as the environment variable is language. 

> koRpus::set.kRp.env(TT.cmd='treetagger/cmd/tree-tagger-english', lang='en')

> tokSAS<-koRpus::tokenize('Downloads/SenseandSensibility_JaneAusten.txt')

> sasDC<-koRpus::dale.chall(tokSAS,'formatted_list.txt')


##### New Dale-Chall formula 

The New Dale-Chall Formula is considered to be an accurate readability formula. It is based on the use of familiar words, rather than syllable or letter counts. Various research shows that readers usually find it easier to read, understand and remember a text when both words and subject matter is familiar. 

In order to get the list in the required format, we had to use the commands we learned in shell, because the list must have only one word per line.
> cat list.txt | sed -E  "s/\t/\n/" | grep  -E ^[A-Z]?[a-z]+  > formatted_list.txt

##### Flesch-Kincaid formula 

The Flesch–Kincaid formula was developed (under auspices of the U.S. Navy) by J. Peter Kincaid and his team, and partly based on the Flesch reading ease test. It is widely used to assess readability but only takes the length of sentences, syllables and words into account. It does not use a word list. 

##### Bormuth formula 

The Bormuth Readability Index calculates a reading grade level required to read a text based on two factors: 1) character count (average length of characters) rather than syllable count; and 2) average number of familiar words in the sample text. 

##### ARI (Automated Readability Index) 

The Automated Readability Index works with ratios representing word difficulty (number of letters per word) and sentence difficulty (number of words per sentence). 

#### Results, conclusions and observations 

#### Calculation of correlation

In order to see which of our variables are correlated we used the cor formula from RStudio. From this data we could see which formulas gave values that were more connected to the success of the book. Cor formula calculates correlation coefficient of two variables as their covariance divided by the product of their individual standard deviations. It is a normalized measurement of how the two are linearly related. 
> cor(as.numeric(data$'Number of ratings %'), as.numeric(data$'ARI'))

* We did not find any significant correlation for Flesch-Kincaid, Bormuth, Mean Cloze, Unfamiliar words readability grades with the popularity data.
![](https://github.com/lindaboeckhout/What-makes-a-classic-Group-A-From-Objects-to-Data/blob/master/correlation.jpeg?raw=true)
* We did find a slight correlation between ARI and weighed ratings.
![](https://github.com/lindaboeckhout/What-makes-a-classic-Group-A-From-Objects-to-Data/blob/master/Scatterplot%20overall%20success%20vs%20ARI.jpeg?raw=true)
* We found a significant correlation between the Dale-Chall test and number of editions. 
![](https://github.com/lindaboeckhout/What-makes-a-classic-Group-A-From-Objects-to-Data/blob/master/14800976_1241539425897544_1761200825_n.jpg?raw=true)
![](https://github.com/lindaboeckhout/What-makes-a-classic-Group-A-From-Objects-to-Data/blob/master/Scatterplot%20overall%20success%20vs%20D-C.jpeg?raw=true)

* Another interesting finding was the difference between the overall success and the number of editions of Dickens versus the overall success and the number of editions of Austen. 

![](https://github.com/lindaboeckhout/What-makes-a-classic-Group-A-From-Objects-to-Data/blob/master/Means%20number%20of%20editions%20vs%20overall%20success%20for%20Austen%20vs%20Dickens.png?raw=true)

To check the significance between these differences, we ran a Welch's 2-sample t-test and a test for effectsize (Cohen's d, effsize package) in Rstudio, like this:
> t.test(overallsuccessausten, overallsuccessdickens, var.equal=FALSE, paired=FALSE)

> cohen.d(numberofeditions_austen, numberofeditions_dickens, pooled=TRUE, paired=FALSE, na.rm=FALSE, hedges.correction=FALSE, conf.level=0.95, noncentral=FALSE)

The outcome of these tests concluded that, on average, the overall success of Austen's books higher was (M= 53.54), than the overall success of Dickens' books (M= 29.64). This difference, -23.9, BCa 95% CI [-0.69; 43.49], was not significant, t(5.26)= 2.46, p= 0.055, and represented a large effect, d= 1.826. Also, on average, the number of editions for Austen's books was higher (M= 1484), than the number of editions for Dickens' books (M= 510). This difference, -974, BCa 95% CI [241.5; 1706.5] did turn out to be significant, t= 3.18, p= 0.02, and represented a large effect, d= 1.873.

Readability might influence a decision to teach a certain classical novel to secondary school students.  
* All books we tested score in the 30/40% range of unfamiliar words 
* Age is not a factor. Jane Austen's work is a couple of decades older, but it is evidently not harder to read for contemporary readers and does not contain more unfamiliar words than the works by Dickens. 
* Popularity differences between Jane Austen and Charles Dickens cannot explained by readability.

We propose that the enduring popularity of Jane Austen could be explained by her “perennial” subject matter with regards to love and marriage. Charles Dickens social justice themes have in later years perhaps become less urgent and poignant in contemporary western world. Some examples of Dickens' work are apparently somewhat of an acquired taste. They are less widely read, but when people do read them they are rated similarly; like for instance The Mystery of Edwin Drood and Barnaby Rudge. A similar thing happens with Austen's mature novel Persuasion: it is not as widely read but has high ratings. Hard Times has the lowest rating, perhaps because it is very short. 

##### Suggestions for further research 

A lot of exciting research is being done with respect to finding the reasons behind the magic of an alluring book. This technology could even be used for the prediction of the success of a novel. One example is the measuring of a “good read” or at least its critical and commercial success by machine learning through algorithms. One of the factors seem to be an active and not overly descriptive style. It would be interesting to test established classics like the books we used in our research for these qualities.
​
It would also be interesting to test the correlation we found with works of other authors or to conduct a wider analysis of subject matter and other factors in relation to popularity.  

#### Bibliography

Copeland, Edward and Juliet McMaster, eds. The Cambridge Companion to Jane Austen:. 2nd ed. Cambridge Companions to Literature. Cambridge: Cambridge University Press, 2010. doi:10.1017/CCO9780521763080. https://www-cambridge-org.proxy.uba.uva.nl:2443/core/books/the-cambridge-companion-to-jane-austen/DC0152B323BB47D990DB0CB90395C504.

Douglas-Fairhurst, Robert. “Charles Dickens.” In The Cambridge Companion to English Novelists:, by Adrian Poole, edited by Adrian Poole, 132–48. Cambridge: Cambridge University Press, 2009.

Chandler, Otis, "About us" https://www.goodreads.com/about/us, retrieved 18 October 2016. 

Harris, Jocelyn. “Jane Austen.” In The Cambridge Companion to English Novelists:, by Adrian Poole, edited by Adrian Poole, 98–115. Cambridge: Cambridge University Press, 2009.

Van Steenhuyse, V., Krikowa, Natalie, & Edrei, Shawn. (2013). Jane Austen's pride and prejudice in cyberspace: Charting the worldmaking practices of online fandom. Crossing Channels, Crossing Realms : Immersive Worlds and Transmedia Narratives, 2013.

Rothman, Joshua. An Attempt to discover the Laws of Literature. http://www.newyorker.com/books/page-turner/an-attempt-to-discover-the-laws-of-literature

#### Tools 

koRpus package in Rstudio: https://reaktanz.de/R/pckg/koRpus/koRpus.pdf

https://rdrr.io/

http://www.readabilityformulas.com/

https://www.rfp-templates.com/readability-scores/

http://www.r-tutor.com/elementary-statistics/numerical-measures/correlation-coefficient

http://wilderdom.com/301/int/cor.html


