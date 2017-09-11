## Creating a Custom Posts Feed with Featured Images for Your Site

#### Many WordPress sites typically use the front page of their site as their blog feed page. But, what if you don’t want your front page to house the blog feed. What if you want to have a Static Home Page for your WordPress site? Where do you put your blog feed?

### Fortunately for you, you can assign your blog feed to occupy a standard page that you set up in your site.

## Requirements:

### 1) You are going to need to set your blog feed to occupy a page in your site by going to Settings > Reading. Doing so will set your blog page to use the (index.php) file.
![Setting Reading Blog](https://github.com/pianohagens/web170/blob/master/settingBlog.png)
### 2) Take The Content function out of The Loop within the (index.php) file and replace it with The Excerpt or Get the Excerpt function. Make sure that you place content in your Excerpt field.
![Added Filters to the Loop](https://github.com/pianohagens/web170/blob/master/added-filters-to-the-loop.png)
### 3) Create a byline and add the The Time, The Author and The Category to it.
### 4) Add theme support for Post Thumbnails in your (functions.php) file.
### 5) Upload a Featured Image to your Media Library.
### 6) Place the Post Thumbnail function within The Loop in your (index.php) file.
### 7) Go ahead and style your post thumbnail.
### 8) Add an article tag around your feed objects and then style it to prevent the great collapse from happening.
### 9) Add a permalink to your post thumbnail and create a read more link using The Permalink function.
### 10) Add the byline to your (single.php) template.
