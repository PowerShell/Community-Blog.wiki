# Markdown cheatsheet

Template to add at the top of a GitHub file
---
post_title: 'Post Title'
username: Author username as seen in wordpress, not github ID
categories: existingcategory1, existingcategory2
tags: tag1,tag2
featured_image: check instructions below  
summary: summary of the post
---

Add your blog post here
In the header above please try to fill in all sections. post_title, summary, and user_login are required fields.

For featured image, please follow the guidance for images in general : https://dev.azure.com/devdiv/DevDiv/_wiki/wikis/DevDiv.wiki/10339/Drafting-in-GitHub?anchor=images%3A

See guidance below for specific elements of content e.g. code, gists etc.

Post Content Reference : General formatting
Headers
Use # in front of a header to identify it as a header and also to auto-generate a section-link for that header.

# for H1
## for H2
### for H3
#### for H4
##### for H5
###### for H6 
Alternatively, for H1 and H2, an underline-ish style also works

Alt-H1
======
Alt-H2
------
(note: this method of generating headers will not automatically create links on sec

Emphasis
Emphasis, aka italics, with asterisks or underscores : * asterisks * or _ underscores _ (use without spaces)
Strong emphasis, aka bold, with double asterisks or double underscores : ** double asterisks ** or __ double underscore s__ (use without spaces)
Combined emphasis with asterisks and underscores : ** asterisks and _underscores _** (use without spaces)
Strikethrough uses two tildes. Scratch this. : ~~ Scratch this. ~~ (use without spaces)

Lists
First ordered list item
Another item
⋅⋅* Unordered sub-list.
Actual numbers don't matter, just that it's a number
⋅⋅1. Ordered sub-list
And another item.
⋅⋅⋅You can have properly indented paragraphs within list items. Notice the blank line above, and the leading spaces (at least one, but we'll use three here to also align the raw Markdown).

⋅⋅⋅To have a line break without a paragraph, you will need to use two trailing spaces.⋅⋅
⋅⋅⋅Note that this line is separate, but within the same paragraph.⋅⋅
⋅⋅⋅(This is contrary to the typical GFM line break behavior, where trailing spaces are not required.)

* For unordered list use asterisks
- Or minuses
+ Or pluses
they all generate the same result

For unordered list use asterisks
Or minuses
Or pluses
Post Content Reference : Code
Code blocks
Code blocks can be added in using standard code syntax using ```. See example below.

```csharp
services.AddMvc()    
        .AddNewtonsoftJson();
```
Code within text
Code within a para can be added using standard code syntax using <`>. See example below.

this is a sentence with `code example` in between.
this is a sentence with code example in between.

Gists
Typically gists are added using script tags, like this (without spaces)

[gist src="https://gist.github.com/richlander/7213b5dcaf011ad0cbe3d2582697b228.js"]
Post Content Reference : Media
**note: please ensure all media files are less than / equal to 1mb in size.**
Images
1. Images in public space e.g. public github repo
If the images are in a public space like docs, or already in the blog media folder, or a public github repo, simply add them in the standard markdown format as shown below. remember to add alt text for all your images)

![alttext](https://devblogsarchiv.wpengine.com/wp-content/uploads/2020/02/allmycomments.jpg)
If you want images from public site, to be copied over to your blog's media folder, then follow the steps mentioned in the images in private repo section

2. Images in your private github repo
Images in a private repo are not visible to everyone. So if you chose to draft a post in github with images that are in a private repo you need to follow these steps.

#### Manual process

Move the images manually to your blog's media folder (in WordPress). Then add links to those images in your draft in github. Or you can add the media files after your post gets pushed to WordPress. (using "add media" button in WordPress editor).

#### Automated process

If you want the images moved over for you, then there are 2 ways to mention the images in your draft

For images that are in the same folder as your .md file, you can simply mention the image in either of these formats

![alt-text](image-name.ext)


<or>


![alt-text](./image-name.ext)
For images in an subfolders from where your .md blog post draft lives

![alt-text](foldername/image-name.ext)

![alt-text](subfolderlevel1/foldername/image-name.ext)
For images in folders above your markdown file

one level above
../image.png

two levels above
.../image.png
If the images are in an entirely different location than your draft, the image URLs need to be added in full and need to use their raw image URL (with token for images in private repo). To do so, follow these steps.

for an image URL like this : https://github.com/tcNickolas/test-qsharp-blog-repo/blob/master/DefaultFeaturedImage.jpg 
replace the blob part of url with raw
when you hit enter, the URL should modify to something like this : https://raw.githubusercontent.com/tcNickolas/test-qsharp-blog-repo/master/DefaultFeaturedImage.jpg?token=ADJGGR6ZIW2KDKWNQRUJSNS64JMRI 
-- note @ token in the end : only images in private repo will have token, images in public repo will not have token.
paste this URL into your blog post so that when pushed to wordpress we can move the image for you
Gifs
For gifs, use the same way as the guidance for images shown above

Videos
For videos directly uploaded to the WordPress media folder, you can add the video links in github with this video shortcode.

[video src="https://devblogs.microsoft.com/powershell/wp-content/uploads/sites/30/2020/05/PSNativePSPathResolution.mp4"]
For videos uploaded to the github repo, if you add a link to the video in github repo, we don't yet have a way to bring it into the media folder in WordPress. So all such videos will need to be uploaded to the WordPress media library then added to the draft in WordPress, or added to the draft in github via the video shortcode, example shown above.

Youtube Videos
Here is how you can add Youtube Videos - with / without iframe or Videos on Channel 9 as well, as long as you use the iframe tag.

Typically youtube embed code looks like this :

<iframe width="320" height="240" src="https://www.youtube.com/embed/hLFyycJVo0I" frameborder="0" allow="accelerometer; autoplay; encrypted-media; gyroscope; picture-in-picture" allowfullscreen>
</iframe>
You can also add youtube videos directly as is without the iframe shortcode. Simply paste in the URL like below.

https://www.youtube.com/embed/hLFyycJVo0I

Note: Adding the link directly works well in markdown editor in WordPress or Visual editor (not text editor) 
Video alignment
To align the video use <p> tag like shown below

<p align="right">
[iframe src="https://www.youtube.com/embed/hLFyycJVo0I" width="320" height="240"]
</p>
Post Content Reference : other content types
Links
Links can be added using standard markdown link ref. See example below.

[tidy up the ASP.NET Core shared framework](https://blogs.msdn.microsoft.com/webdev/2018/10/29/a-first-look-at-changes-coming-in-asp-net-core-3-0/), Json.NET is being removed from the shared framework and now needs to be added as a package.
Call To Action Button
A call to action button should be used when you want to highlight a specific action in your post. This helps focus clicks on one specific high value action you want your readers to take, compared to the many links showcased in your post.

The CTA button can be added anywhere in your post using the below shortcode. Apart from the obvious button text and click URL, it has 2 areas of customizations like alignment and color.

[cta-button align='center' text='Button Text' url='#'  color='#D83B01']
Table of Contents & Links within posts
##Table of Contents
 1. [Section 1](#section-1)
 2. [Section 2](#section-2)
     - [Subsection a](#subsection-a)
     - [Subsection b](#subsection-b)
 
## Section 1 {#section-1}
Lorem ipsum dolor sit amet, consectetur adipiscing elit. In tellus nibh, cursus eu eros sit amet, placerat gravida dolor. Donec sit amet porta enim. In ut interdum sapien, at hendrerit tortor. Vivamus leo lectus, vestibulum ac accumsan 

## Section 2 {#section-2}
id, rutrum in quam. Donec condimentum lorem eu imperdiet placerat. Vestibulum ante ipsum primis in faucibus orci luctus et ultrices posuere cubilia Curae; Phasellus massa orci, euismod vitae neque nec, fringilla eleifend eros.
(Or)

[toc content=".entry-content" headers="h1,h2,h3"]
## Section 1
 Lorem ipsum dolor sit amet, consectetur adipiscing elit. In tellus nibh, cursus eu eros sit amet, placerat gravida dolor. Donec sit amet porta enim. In ut interdum sapien, at hendrerit tortor. Vivamus leo lectus, vestibulum ac accumsan 

 ## Section 2
id, rutrum in quam. Donec condimentum lorem eu imperdiet placerat. Vestibulum ante ipsum primis in faucibus orci luctus et ultrices posuere cubilia Curae; Phasellus massa orci, euismod vitae neque nec, fringilla eleifend eros.
Note: You can use headers h1,h2,h3

Table
We can add html tags if we need more attributes for table tag

And for internal things like alignment (left,center,right). See examples below.

| Syntax      | Description | Test Text     |
| :---        |    :----:   |          ---: |
| Header      | Title       | Here's this   |
| Paragraph   | Text        | And more      |
This is what the basic table will look like:

First Header	Second Header
Content Cell	Content Cell
Content Cell	Content Cell