The theme has various configuration options to customize the way theme works, including the look and feel. The configuration is saved in a [JSON file](https://github.com/apvarun/productlog-nextjs-theme/blob/main/config.json) at the root of the project. Below are the supported options:

## Data Sources:

### Local filesystem data

```
"data": {
  "type": "local",
  "name": "data"
}
```

`name` property is used to indicate the folder in which the markdown files are stored. These Markdown files are used to store the changelog of each release.

Content folder's structure:

```
Folder
│
└───year-1
│   │   release-1.md
│   │   release-2.md
│   │   ...
│   
└───year-2
│   │   release-n.md
│   │   release-n+1.md
│   │   ...
│   
│   ...
```

### Notion as data source

```
"data": {
  "type": "notion",
  "name": "cbde2cdc46a14dfcaf5169eab225c30b"
}
```

`name` is the ID of the notion page. 

Here is a sample notion page that can be used as a database for changelogs: [https://polar-shoulder-194.notion.site/cbde2cdc46a14dfcaf5169eab225c30b](https://polar-shoulder-194.notion.site/cbde2cdc46a14dfcaf5169eab225c30b)

