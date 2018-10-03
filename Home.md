Welcome to the Amazon_Photo_Scraper wiki!

# Amazon_Photo_Scraper

#### This class requires that you have CURL installed on your system.



##### Use:
```
include_once "Amazon_Image_Scraper.php";
$scrape = new Amazon_Image_Scraper();
$scrape->get_image($asin, $storage_dir);
```
 or 
 
 ```
 
include_once "Amazon_Image_Scraper.php"; 
 
$asins =array('B06ZY1ZBC1','B00K53X464','B06XPLVMLM','B00JQGLNYQ','B00N2ZLNGU');
$scrape = new Amazon_Image_Scraper();

foreach($asins as $asin)
{
  $scrape->get_image($asin, $storage_dir);
} 
 ```

##### Note: It is against Amazons TOS to scrape their website. This code should only be used as a learning tool, and never ran to scrape images off amazon. Scraping could lead to a ban from amazon. 