---
date: '{{ .Date }}'
title: '{{ replace .File.ContentBaseName "-" " " | title }}'
draft: true # edit to false or remove to publish this post

featured_image: './no-image.webp'
categories: 
- 'uncategory'

#portfolio info
porto:
    project : 'Website' 
    madewith: 'HUGO CMS' 
    preview : 
        name: 'docslogor'
        link: 'https://docslogor.pages.dev'
---
