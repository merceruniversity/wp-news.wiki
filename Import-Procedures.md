## Summary
### Tools
- WP All Import
- MCMS Users XML Export File
- MCMS Posts XML Export File
- CS Users XML Export File
- CS Posts XML Export File

### Process

##### Posts Import

###### Title &amp; Content

- Title = `{title[1]}`
- Content = `{content[1]}`
- Excerpt = `{excerpt[1]}`
- Advanced Options
    - **Uncheck** Keep line breaks from file
    - **Check** Decode HTML entities with html_entity_decode

###### Images

- Download images hosted elsewhere = `{images[1]}`

###### Taxonomies, Categories, Tags

- Categories
    - Each Post has just one Category = `{categories[1]}`
- Tags
    - Each Post has just one Tag = `{tags[1]}`

###### Other Post Options

- Post Dates
    - As specified = `{post_date[1]}`
- Comments = Closed
- Trackbacks and Pingbacks = Closed
- Post Slug = `{post_slug[1]}`
- Post Author = `{post_author[1]}`

### Step 4

#### WP All Import will merge data into existing Posts

- Post ID = `{unique_identifier[1]}`

#### Advanced Options

- Iterative, Piece-by-Piece Processing
    - In each iteration, process X records = 10

##### Users Import

## References 
* No Trackbacks or Pingbacks [cf. #56](https://github.com/InteractiveDesignAndDevelopment/wp-news/issues/56)