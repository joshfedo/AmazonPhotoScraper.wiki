Welcome to the Amazon_Photo_Scraper wiki!

# Amazon_Photo_Scraper

#### This class requires that you have CURL installed on your system.



##### Use:
```
include_once "AmazonImageScraper.php";
$scrape = new AmazonImageScraper();
$scrape->getImage($asin, $storage_dir);
```
 or 
 
 ```
 
include_once "AmazonImageScraper.php"; 
$scrape = new AmazonImageScraper();
$asins =array('B06ZY1ZBC1','B00K53X464','B06XPLVMLM','B00JQGLNYQ','B00N2ZLNGU');
$storageDir = '/folder/path/here';

foreach($asins as $asin)
{
  $scrape->getImage($asin, $storageDir);
} 
 ```

##### Note: It is against Amazons TOS to scrape their website. This code should only be used as a learning tool, and never ran to scrape images off amazon. Scraping could lead to a ban from amazon. 