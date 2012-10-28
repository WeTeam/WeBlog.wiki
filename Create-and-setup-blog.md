# Creating and setting up your blog #

## Create new blog ##

To create a new blog you can create a new item from `/sitecore/templates/branches/modules/weblog/blog`. The branch template will create a new blog for you, and also all standard folders and items.



[[Image(Create a blog.png)]]

When you created a new blog, you need to fill in some settings. You can do this by clicking on the "Blog settings" button in the blog ribbon.
[[Image(Blog Settings.png)]]

Here you can enter the name of the blog you want to create and your email as well as some settings for your blog.

Now that you have created your first blog it is time to populate it with some entries. So click the new entry button and enter the name of your entry and you should get a new entry
that you can edit in the page editor like so

[[Image(EviBlog3.png)]]

All the fields are edible with inline editing.

If you need to go back and change the title for your blog or some of the other settings that you set when first creating the blog, you can simply click the blog button in the settings chunk to get this window.

[[Image(EviBlog4.png)]]

The same can be done for the entry that you created in which you will see something like this

[[Image(EviBlog5.png)]]

== What you get in the content tree when you create a new blog (RSS, categories) ==

When you have created your blog besides being able to edit it in the page designer some items are also created in the Content Editor.

[[Image(EviBlog6.png)]]

Here you can edit the same information as in the page designer and as well as the configuration for the RSS feed for your blog. You can read more about the RSS settings in the Setting up the RSS feeds for your blog section below.

== What controls do you have available to add to your blog. ==

In the blog sidebar you have a number of controls that you can add in order to customize the look of your blog.

You can list the different categories that you have used on your posts and there is also a tag cloud so you can filter your posts by your defined categories and tags that you have on your blog entries.

You also get a control to view the latest comments for your blog and the administration control informs you what user you are logged in with.

== Themes ==

Customizing an existing theme or creating your own is as simple as editing a style sheet file.  In the Content Editor on the blog item you can in the blog settings section find the theme.

[[Image(EviBlog7.png)]]

This is pointing to a section under system/modules/WeBlog/Themes. You need to register your theme if you are creating a new one here.

[[Image(EviBlog8.png)]]

== Setting up the RSS feeds for your blog ==

In the content editor you should have a RSS icon where you can customize the blogs RSS feed.

[[Image(EviBlog9.png)]]

In the data section you can set the title used for the feed as well as a description.

[[Image(EviBlog10.png)]]

Additional metadata 

[[Image(EviBlog11.png)]]

In the Caching field you can set the duration in the time span format (00:00:00)

[[Image(EviBlog12.png)]]

In the Extensibility field you can enter the name of the class where you have overridden the default feed behavior.

[[Image(EviBlog13.png)]]
