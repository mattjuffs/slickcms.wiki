The following specification outlines the URL structure for SlickCMS. The standard URLs utilise the whole QueryString as the identifier for the page, for example:

    http://example.com/?Home

This has proven to work in a production environment, with Search Engines successfully crawling and indexing the pages. However, it’s not as SEO friendly as it could be and doesn’t follow all URL Normalisation methods.

**The entire URL must be lowercase**
* http://example.com/ = correct
* HTTP://Example.com/ = incorrect

**The URL must contain a trailing slash**
* http://example.com/ = correct
* http://example.com = incorrect

**The URL must not expose the default document**
* http://example.com/ = correct
* http://example.com/default.asp = incorrect

**The URL must not contain any QueryString variables**
* http://example.com/pages/about-us/ = correct
* http://example.com/pages.asp?p=about-us = incorrect
* http://example.com/?About%20Us = incorrect

With this in mind, the URL structure is to be as follows:

    [domain]/pages/[page]/

* `[domain]` refers to the full domain of the site, i.e. http://example.com
* `/pages/` is used to distinguish the page URLs from physical directories within the site, i.e. /images/
* `[page]` refers to the page title in lowercase and spaces are replaced with hyphens

Here are a few examples of how this structure would look:

* http://example.com/pages/about-us/
* http://example.com/pages/contact-me/
* http://example.com/pages/copyright/

The use of /pages/ in the URL is essential for ISAPI Rewrite’s rule:

    RewriteRule  /pages/(.*) /urls.asp?page=$1

This redirects all URLs beginning with /pages/ to an .asp page named urls that will handle the URL. The QueryString parameter page is used to access the page requested by the URL.

Within SlickCMS, the page (indicated by the URL following /pages/) is used to reference a page from within the Database. When displaying any navigation to the user, SlickCMS must follow the above specification.

For security reasons, the page should be cleaned using a regular expression, prior to using it within any data retrieval.

This URL specification is adaptable to future development for SlickCMS. It separates the pages from the rest of the content/site to avoid any issues with existing sites. It also would allow for additional virtual URL directories, such as:
* /articles/
* /blog-posts/

And most importantly, to replicate the existing WordPress URL structure on slickhouse:
* /[date]/[post-title]/
* /2009-05-01/an-example-post/

The latter would simply require an ISAPI rewrite rule as per the below:

    RewriteRule  /2(.*) /urls.asp?page=$1

The page parameter would thus be /2009-05-01/an-example-post/ and could be modified to extract the page itself – i.e. remove the prefix/suffix slash and split at the middle slash then take the UBound of the array = `an-example-post`

At the time of writing (2009-05-01) this would interfere with existing WordPress sites, but is an ideal method for when these sites are later migrated to the SlickCMS platform.

The URLs will be referred to as URL within SlickCMS. This will be an optional field to be completed when writing a post. By default, the title of the post will be used as the URL, but following the above specification. For example, a post title of **Hello World** would become a URL of http://example.com/pages/hello-world/ which would be stored within the Database as `hello-world`

However, the user could amend the URL if they needed to, by overriding the default. The user would also be able to enter the same URL for more than one post – however when retrieving the posts from the database, the corresponding SQL queries need to only SELECT TOP 1, ordering by the date published (if applicable) DESC. If this method doesn’t prove to be ideal, then upon saving the post the admin should be intelligent enough to realise the URL has already been used and to then suggest alternatives.

If the SlickCMS implementation was to later use the `[date]/post/` URL format, as per slickhouse WordPress, then this wouldn’t be as much of an issue – as the chances of an author writing a post with the same title more than once a day is slim.
 
# Update 2009-12-15
The additional URLs have been specified on 2009-12-15 and are to be implemented within SlickCMS version 2. SlickCMS is to be backwards compatible with the original URLs listed above.

## Archives

    /YYYY/MM/

These will list all posts within a timeframe. So for /2009/12/ it would list all posts published between 2009-12-01 00:00 and 2009-12-31 23:59. To identify an Archive, the URL rewrite logic should check for numbers as the first character in the URL and then split on / accordingly.

## Categories

    /category/name-of-category/

This will list all posts within a specific category. The first part of the URL ensures categories cannot be confused with individual Pages. To identify a Category, the URL rewrite logic should split on the / and ascertain whether the first part is a string of category.

## Date

    /YYYY-MM-DD/post/

This is an alternative to the original URL specification. The first part has 2 main uses:
1. SEO improvements
2. Allows for multiple posts with the same name, spread over different dates

To identify a post, the URL will be split into the 2 parts and a SQL SELECT query will be used with 2 where clauses – the 2 parts of the URL. For example:

    SELECT * From dbo.Posts WHERE [Name] = [2nd-part] AND [DatePublished] = [1st-part]

To identify a Date, the URL rewrite logic should check for numbers as the first character in the URL and then split on / accordingly.

## Tag

    /tag/name-of-tag/

This will list all posts tagged with a specific tag. This will work in much the same way as Categories. To identify a Tag, the URL rewrite logic should split on the / and ascertain whether the first part is a string of tag.
