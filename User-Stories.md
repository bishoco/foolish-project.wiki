**Story 1:** As a user of the website I would like to see a home page with a list of articles so that I may read the fine content your website creates.

**Acceptance Criteria**
* There is a main article prominently displayed on the page. (Technical requirement: The main article should be the first one with slug=10-promise)
* There are three random articles displayed on the page less prominently than the main article
* None of the three random articles should be the main article
* The headline of each article should link to the article page
* The author, date and summary are listed for the main article
* The picture is displayed for each article
* The main article should have a Read More link after the promo which links to the article
* On the sub articles, there should be a Read More link after the promo which links to the articles

**Story 2:** As a user of the website when I click on an article I shall see the full article so that I may peruse it at my leisure

**Acceptance Criteria**
* The author, date and summary are listed for each article
* The main content of the article is displayed with all formatting properly working
* There is a list of article headlines so that the user can see headlines for other articles.

***

**Story 3:** As a user of the website as I am reading a article, I need to see stock ticker symbols so that I shall know I am reading a business website

**Acceptance Criteria**
* Stocks listed should be the ones associated with the article (technical requirement: stocks in the "instruments" element for each article in content_api.json)
* Each stock ticker should list the name, stock exchange and symbol
* Each stock ticker should list the price, change in value and percentage change
* There is a button below the Stock Quotes sidebar that, when clicked, will shuffle the order of the stock quote items

***

**Story 4:** As a user of the website I shall be able to enter comments on an article that I am reading so that the internet shall benefit from my prodigious wisdom

**Acceptance Criteria**
* There is an field to enter an anonymous comment on the article
* There is a button to press to submit a comment once it is crafted
* There is a list of existing comments on the article
* The user is prompted when the comments field is blank and they try to submit

**Story 5:** As a user of the website, I need to be able to search for articles so that I can find articles quickly

**Acceptance Criteria**
* There is a search field in the top tool bar
* The user is prompted when the search field is blank and they try to search
* When the user enters a search term they are taken to a results page