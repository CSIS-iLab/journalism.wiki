## Basic Page Info

**Title** – text Google shows up to 70 characters (including spaces) of a page's title in its search results. The title text can be changed at a later date.

 **Related Posts (Doubled Up)** - Choose the student authors, order alphabetically by last name.

**Featured Image** – choose from Wordpress Media library, upload your own This will appear as at the post of the post.

**Excerpt** - text. This is the page’s description. Google shows up to 370 characters (including spaces) of a page's description in its search results.


***

## Structural Elements

Stories use WPBakery Page Builder to layout page elements.

There are two elements that act as buckets for all content in the article: _Row_ and _Section_.

### Row
“Row“ is the main container element.
Across the top of a row, tabs include:
A. Drag and drop 
B. Column layout (DO NOT USE)
C. Add an empty column below. (DO NOT USE)
D. Hide Row content from view while editing.
E. Edit Row settings (DO NOT USE)
F. Duplicate Row and all its contents
G. Delete Row and all its contents

Each Row automatically includes a Column. And each Column appears as a gray box that holding content. However, because we are not using the Column functionality, it is best to have only ONE Column per Row. The Column options include
A. Prepend a content element to the Column
B. Edit the Column settings (DO NOT USE)
C. Delete Column

### Section
“Section“ is root largest container element that allows you to ‘group’ several rows. You can insert section into root canvas only (section element can not be inserted into any other element, including row). All content in the Section element must be contained inside row elements. If add a title to a section, that name will be added to the dropdown list of links at the top of the published page (titled “Sections”), allowing the user to jump to various areas of the story easily from anywhere on the page. 
left row’s corner) and drag row around (vertical axis).
A. Drag and drop 
C. Add an empty row inside the section.
E. Edit Section settings
F. Duplicate Section and all its contents
G. Delete Section and all its contents

## Content Elements

Content elements hold the text and media. To edit the content of these blocks, hover over block and options will appear:

![alt text](https://user-images.githubusercontent.com/13002217/35530254-8dad36d0-0501-11e8-8842-f08c642cd1c5.png)

(from Left to Right: Drag and drop, Edit, Duplicate, Delete)


### Post Header
This is the first element block that should appear on the page. It contains the Story’s Title and metadata. Options include:

- _Intro_ – textfield (try to stay under 180 characters)
- _Header Style_ – dropdown
  - Full Width
  - Blocks
- _Image Vertical Position_- dropdown
  - Top
  - Middle
  - Bottom
- _Image Horizontal Position_- dropdown
  - Right
  - Center
  - Left
- _Highlight Color_ – Color picker
- _Include featured Image source info_ – checkbox
  - _Source Title_ – text, optional . A link to the audio file
  - _Source URL_ – text, optional . A link to the source 

Note: image is pulled from the “Featured Image” section

### Text Block
A “Text block“ allows you to insert paragraph type text and format it using WYSIWYG editor. Although this block  text block allows adding media(images and videos). Although you have the choice to add media to the text block: DO NOT. Add an image using the Image Block.

### Blockquote
These are pull-quotes from the story. 

- _Content_ – text
- _Full Width_ - checkbox. NOTE: If unchecked, the quote will appear to the right of the text block above
- _Blockquote Style_ – dropdown . Use the same style throughout the entire story
  - _Lines_
    - _Accent Color_ – color picker
  - _Quotes_
    - _Accent Color_ – color picker
  - _Highlight_
    - _Colors pairings_ – dropdown
      - _Yellow_
      - _Black_ 
      - _Gray_
      - _Blue_

### Character Detail
The Character Detail highlights important personalities. This block appears to the right of the text block above

- _Name_ – text
- _Description_ – text
- _Image_ – choose from Wordpress media library, upload your own. Make sure the image is square.
- _Include featured Image source info_ – checkbox
  - _Source Title_ – text, optional . A link to the audio file
  - _Source URL_ – text, optional . A link to the source 

### Dialogue/Transcript
This element allows you to highlight content such as interviews or transcripts.

- _Content_ – WYSIWYG editor Please make sure to use the format of [Name]:[Content]
- _Source Title_ – text, optional A link to the audio file
- _Include featured Image source info_ – checkbox
  - _Source Title_ – text, optional . A link to the audio file
  - _Source URL_ – text, optional . A link to the source 

### Single Image
A single image displays an image. The captions are automatically pulled from the images’ meta information.

- _Full Width_ - checkbox  NOTE: If unchecked, the image will appear to the right of the text block above
- _Image_ – choose from Wordpress Media library, upload your own The caption will be taken from the caption you write when you upload the image to the Media library
- _Include featured Image source info_ – checkbox
  - _Source Title_ – text, optional . A link to the audio file
  - _Source URL_ – text, optional . A link to the source  

### Image Group
The Image Group displays two related images side by side. The captions are automatically pulled from the images’ meta information.

- _Full Width_ - checkbox  NOTE: If unchecked, the images will appear to the right of the text block above
- _Image_ – choose from Wordpress Media library, upload your own Choose 2 images. The caption will be taken from the caption you write when you upload the image to the Media library.

### Text Over Image
This elements allows you to break up the story a little bit by changing the entire reading experience. Text is placed over a large image. Make sure the image is at least 2,000 pixels wide and 1,000 pixels high

- _Content_ – WYSIWYG editor
- _Image_ - choose from Wordpress Media library, upload your own
- _Background Color_– color picker
- _Photo credit has white text_ – checkbox (this will depend on the background image and if it’s easier to read the caption if the text is white)
- _Include featured Image source info_ – checkbox
  - _Source Title_ – text, optional . A link to the audio file
  - _Source URL_ – text, optional . A link to the source 

### Video Player
An element to hold video. 

- _Video title (“Widget title”)_ – text
- _Video link_ – text
- _Video caption_ – text
- _Include featured Image source info_ – checkbox
  - _Source Title_ – text, optional . A link to the audio file
  - _Source URL_ – text, optional . A link to the source 

### Audio Player
An element to hold audio clips. This block appears to the right of the text block above.

- _Title_ – text
- _Description_ – text
- _Url_ – text; A link to the audio file. 
- _Highlight Color_ – color picker
- _Include featured Image source info_ – checkbox
  - _Source Title_ – text, optional . A link to the audio file
  - _Source URL_ – text, optional . A link to the source 

### Raw HTML
The iLab will inject code to show data visualizations.

- _HTML_ – text
- _Full Width_ - checkbox. NOTE: If checked, the content will take up the entire width of the window. If unchecked, the content will appear as wide as the paragraphs.


