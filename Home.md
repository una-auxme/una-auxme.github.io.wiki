# UNA-AuxMe Website for Student Projects and Theses

This wiki will guide you through the process of adding a topic to the overview.

## Prerequisites

If you want to test the site locally you need to:

1. Install [Jekyll](https://jekyllrb.com/docs/installation/).
> It is recommended to use [Bundler](https://bundler.io/) to install Jekyll. For this you need to install [Ruby](https://www.ruby-lang.org/en/documentation/installation/) first.
2. Clone the repository.
3. Navigate to the folder of the repository.
4. Install the necessary Ruby gem dependencies with:
   ```sh
   bundle install
   ```
5. Run the website locally with:
   ```sh
   bundle exec jekyll serve
   ```

You should be able to reach the website at http://127.0.0.1:4000/ now.
> If you run into an error regarding `webrick` you can manually install the package with:
> ```sh
> bundle add webrick
> ```

## Adding new topics

If you want to add new topics to the site the two folders that are used are
- [topics](https://github.com/una-auxme/una-auxme.github.io/tree/main/topics) for the displayed text and
- [assets](https://github.com/una-auxme/una-auxme.github.io/tree/main/assets) for additional resources.

### `assets` folder

The `assets` folder can be used to store additional files for your topic. This includes for example the image that is displayed with your text or additional information that can be linked in your topic (more on that in the [topics section](#topics-folder)).
Inside the folder is a subfolder for each chair member where you can place your files.
> ℹ️ There is no restriction on the exact path since you specify the path yourself in the topic document.

### `topics` folder

The `topics` folder holds all documents with the description of the topics in Markdown. You can find a folder for each individual chair member where your files are stored.
> ⚠️ The leading underscore of the chair member folders is important! Without it the loading of the files will not work!
Simply place the markdown files inside your folder an it will be automatically loaded. Information on how to structure the file is explained [here](#structure-of-topic-files).

### Structure of topic files

> ℹ️ The name of the file can be chosen arbitrarily.

> ℹ️ The displayed image can also be a GIF.

An example of a topic file with all optional configurations can be seen here:

```md
---
lang: de/en
img_src: <path-to-img>
copyright: © Universität Augsburg
additional_info: <path-to-file>/<link>
title: <topic-title>
tags: ["sb", "sm", "fm", "pm", "ba", "ma"]
date: <YYYY-MM-DD>
---

<Topic description>

```

The following table shows an explanation for each part of the file:

|Name|Possible Values|Description|optional|
|-|-|-|-|
|lang|[de, en]|Specifies whether the topic will be displayed on the german or english website (only one of the two can be set)|no|
|img_src|_path-to-img_ or _path-to-gif_|Path to the image file, beginning at `/assets` (e.g. `/assets/trommer/my_awesome_topic.png`)|yes|
|copyright|_copyright-info_|Custom copyright information for the image (if provided, default: @ Universität Augsburg)|yes|
|additional_info|_path-to-file_ or _link_| Path to an additional file inside the `/assets` folder or a link|yes|
|title|_topic-title_|Title of your topic|no|
|tags|["sb", "sm", "fm", "pm", "ba", "ma"]|Tags of your topic, multiple can be selected (see [here](#topic-tags))|no|
|data|_YYYY-MM-DD_|Date when the topic has been posted (in the format Year-Month-Day|no|

#### Topic tags

|Tag|Description|
|-|-|
|sb|Seminar Bachelor|
|sm|Seminar Master|
|fm|Research Module (Forschungsmodul)|
|pm|Project Module (Projektmodul)|
|ba|Bachelor Thesis|
|ma|Master Thesis|