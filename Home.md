# Welcome to the DIU-Result-Sheet wiki!

## What is it?
This is a result making web scrapping JAVA application to make a result sheet. Basically **Daffodil International University** which I study in does not provide a complete result sheet for each student in the website. They give semester wise result in HTML format. Which is why student often face difficulty counting the total CGPA or whatsoever.
That is why I tried to build something like this. 

## How does it work?
It takes ID and Semester range from the user and gets all the result for each semester and through POST method.. And then scrape it to fetch data and build the final result sheet.

## How to use?
* Download [this](https://github.com/mehedi-shafi/DIU-Result-Sheet/blob/master/out/artifacts/Result_Report_jar/Result%20Report.jar) executable jar.
* Run
* you will see the interface.
![](http://i.imgur.com/7LWRg7Y.png)
* After entering credentials and semester range you will see the result.
![](http://i.imgur.com/ugHgoke.png)
* lots of things you cannot do. or might fails your expectation. Watch the limitation section.

***

## How to import?
* Download or Clone the repository to your desktop.
* Import to your favorite JAVA IDE. (I used IntellIJ)
* Add [dependencies](https://github.com/mehedi-shafi/DIU-Result-Sheet/tree/master/Dependencies) JARs to your project path/ structure.
* Build.
* Run.

***

## Limitations
* Since this is a web scrapping process it will only give you result if the website forms data for you. 
* If the data format changes so the app will fail.
* If you have your result blocked you cannot see the result.
* Varsity authority keeps the right to ask me to remove it anytime.
