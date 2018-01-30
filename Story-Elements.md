## Basic Page Info

**Title** – Google shows up to 70 characters (including spaces) of a page's title in its search results. The title text can be changed at a later date.

**Excerpt** - This is the page’s description. Google shows up to 370 characters (including spaces) of a page's description in its search results.

 **Related Posts (Doubled Up)** - Select the student authors, order alphabetically by last name.

**Featured Image** – This will appear in the post's header. Images should be chosen and optimized for the header design. 

<br><br>
***

## Structural Elements

Stories use WPBakery Page Builder to layout page elements.

There are two elements that act as buckets for all content in the article: _Row_ and _Section_.

### <img src="https://user-images.githubusercontent.com/13002217/35536658-7b59a6a8-0515-11e8-8c12-a5cfd8c31e08.png" width="20"> Row

“Row“ is the main container element.
Across the top of a row, tabs include:

   <img src="https://user-images.githubusercontent.com/13002217/35536665-7be43dae-0515-11e8-91f8-ec2408435fef.png" width="30"> Drag and drop  

   <img src="https://user-images.githubusercontent.com/13002217/35536645-7aade71e-0515-11e8-8bb3-628467e9eed7.png" width="30"> Column layout (DO NOT USE)  

   <img src="https://user-images.githubusercontent.com/13002217/35537526-83a4bffc-0518-11e8-929f-96d99f7d4456.png" width="30"> Add an empty column below. (DO NOT USE)

   <img src="https://user-images.githubusercontent.com/13002217/35536663-7bbaa778-0515-11e8-946a-132156ceb07f.png" width="30"> Hide Row content from view while editing.

   <img src="https://user-images.githubusercontent.com/13002217/35536654-7b1c1f2c-0515-11e8-9060-3bcc6da150c1.png" width="30"> Edit Row settings (DO NOT USE)

   <img src="https://user-images.githubusercontent.com/13002217/35536653-7b15098a-0515-11e8-99d3-8e53c3aa38a7.png" width="30"> Duplicate Row and all its contents

   <img src="https://user-images.githubusercontent.com/13002217/35536650-7ae118c8-0515-11e8-8688-abc82ba5a606.png" width="30"> Delete Row and all its contents

Each Row automatically includes a Column. However, because we are not using the Column functionality, every column  appears to stretch the entire width of the row. Do not mistake a Column box for a Row box! **Please ensure there is only ONE Column per Row**. 

<img src="https://user-images.githubusercontent.com/13002217/35575916-ab9ab7d0-05ab-11e8-8b06-97b8c331aa7c.png">

The Column options include:

- Prepend a content element to the Column
- Edit the Column settings (DO NOT USE)
- Delete Column

<br><br>

### <img src="https://user-images.githubusercontent.com/13002217/35536659-7b68b170-0515-11e8-8761-619096138eb5.png" width="20"> Section

“Section“ is root largest container element that allows you to ‘group’ several rows. You can insert section into root canvas only (section element can not be inserted into any other element, including row). All content in the Section element must be contained inside row elements. If add a title to a section, that name will be added to the dropdown list of links at the top of the published page (titled “Sections”), allowing the user to jump to various areas of the story easily from anywhere on the page. 
left row’s corner) and drag row around (vertical axis).


   <img src="https://user-images.githubusercontent.com/13002217/35536665-7be43dae-0515-11e8-91f8-ec2408435fef.png" width="30"> Drag and drop 

   <img src="https://user-images.githubusercontent.com/13002217/35537526-83a4bffc-0518-11e8-929f-96d99f7d4456.png" width="30"> Add an empty row inside the section.

   <img src="https://user-images.githubusercontent.com/13002217/35536654-7b1c1f2c-0515-11e8-9060-3bcc6da150c1.png" width="30"> Edit Section settings

   <img src="https://user-images.githubusercontent.com/13002217/35536653-7b15098a-0515-11e8-99d3-8e53c3aa38a7.png" width="30"> Duplicate Section and all its contents

   <img src="https://user-images.githubusercontent.com/13002217/35536650-7ae118c8-0515-11e8-8688-abc82ba5a606.png" width="30"> Delete Section and all its contents

<br><br>
**View of backend editor**. Red outlines a Section, Blue outlines a row
![alt text](https://user-images.githubusercontent.com/13002217/35537548-983b57aa-0518-11e8-9184-c3ff0543d174.png)   

<br><br>
**View of backend editor**. Red = Section Options, Blue = Row Options, Green = Column Options
<img src="https://user-images.githubusercontent.com/13002217/35576480-16a36b52-05ad-11e8-8a8e-38c9c0cdbf11.png">

<br><br><br><br>
***
## Content Elements

Content elements hold the text and media. To edit the content of these blocks, hover over block and options will appear:

![alt text](https://user-images.githubusercontent.com/13002217/35536670-7c3aa644-0515-11e8-916b-b4ed5acdc269.png)
(from Left to Right: Drag and drop, Edit, Duplicate, Delete)

<br><br>
### <img src="https://user-images.githubusercontent.com/13002217/35536666-7bf5cd9e-0515-11e8-93a8-baada036ae7a.png" width="20"> Post Header

This is the first element block that should appear on the page. It contains the Story’s Title and metadata. Options include:

- _Intro_ – textfield (try to stay under 180 characters)
- _Header Style_ – dropdown
  - Full Width

      <img src="https://user-images.githubusercontent.com/13002217/35536672-7d053f30-0515-11e8-98dc-1495157c0c24.png" width="600">

  - Blocks

      <img src="https://user-images.githubusercontent.com/13002217/35536673-7d325f42-0515-11e8-8901-3def278ece53.png" width="600">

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

<br><br>

### <img src="https://user-images.githubusercontent.com/13002217/35536661-7ba48132-0515-11e8-8434-21eacc4b51fc.png" width="20"> Text Block

A “Text block“ allows you to insert paragraph type text and format it using WYSIWYG editor. Although this block  text block allows adding media(images and videos). Although you have the choice to add media to the text block: DO NOT. Add an image using the Image Block.

<br><br>


### <img src="https://user-images.githubusercontent.com/13002217/35536648-7ac18ae4-0515-11e8-8650-e4de3e0150d5.png" width="20"> Blockquote

These are pull-quotes from the story. 

- _Content_ – text
- _Full Width_ - checkbox.  
   NOTE: If unchecked, the quote will appear to the right of the text block directly below (make sure both elements are in the same Column).
- _Blockquote Style_ – dropdown . Use the same style throughout the entire story
  - _Lines_
    - _Accent Color_ – color picker
![alt text](https://user-images.githubusercontent.com/13002217/35536669-7c204fd8-0515-11e8-9430-0b0687df2673.png)
  - _Quotes_
    - _Accent Color_ – color picker
![alt text](https://user-images.githubusercontent.com/13002217/35536667-7c04f8dc-0515-11e8-8be2-025bb07d46eb.png)
  - _Highlight_
    - _Colors pairings_ – dropdown
      - _Yellow_
      - _Black_ 
      - _Gray_
      - _Blue_  
![alt text](https://user-images.githubusercontent.com/13002217/35536668-7c13959a-0515-11e8-8ab1-8e68b95f77e7.png)

<br><br>


### <img src="https://user-images.githubusercontent.com/13002217/35536649-7ad116a8-0515-11e8-9ca1-874e9b46e0e5.png" width="20"> Character Detail

The Character Detail highlights important personalities. This block appears to the right of the text block directly below (make sure both elements are in the same Column).

<img src="https://user-images.githubusercontent.com/13002217/35538251-1fb496cc-051b-11e8-9076-86b90fd18c8d.png" width="700">

- _Name_ – text
- _Description_ – text
- _Image_ – choose from Wordpress media library, upload your own.  
   NOTE: Make sure the image is square. You can crop an image by editing it on Wordpress.
- _Include featured Image source info_ – checkbox
  - _Source Title_ – text, optional . A link to the audio file
  - _Source URL_ – text, optional . A link to the source 

<br><br>


### <img src="https://user-images.githubusercontent.com/13002217/35536652-7b03d5d4-0515-11e8-8218-7fee109233ec.png" width="20"> Transcript

This element allows you to highlight content such as interviews or transcripts.

<img src="https://user-images.githubusercontent.com/13002217/35536676-7d7fc714-0515-11e8-9b32-ea9673a6302b.png" width="300"> 

- _Content_ – WYSIWYG editor   
   NOTE: Please make sure to use the format of `[Name]:[Content]`
- _Source Title_ – text, optional A link to the audio file
- _Include featured Image source info_ – checkbox
  - _Source Title_ – text, optional . A link to the audio file
  - _Source URL_ – text, optional . A link to the source 

<br><br>


### <img src="https://user-images.githubusercontent.com/13002217/35536660-7b781b42-0515-11e8-8dc4-87697513830c.png" width="20"> Single Image

A single image displays an image. The captions are automatically pulled from the images’ meta information.

<img src="https://user-images.githubusercontent.com/13002217/35536674-7d3ecdea-0515-11e8-89cb-14dd377a0ac9.png" width="500"> 

- _Full Width_ - checkbox  
     NOTE: If unchecked, the image will appear to the right of the text block directly below (make sure both elements are in the same Column).
- _Image_ – choose from Wordpress Media library, upload your own   
   NOTE: The caption will be taken from the caption you write when you upload the image to the Media library
- _Include featured Image source info_ – checkbox
  - _Source Title_ – text, optional . A link to the audio file
  - _Source URL_ – text, optional . A link to the source  

<br><br>


### <img src="https://user-images.githubusercontent.com/13002217/35536664-7bc76562-0515-11e8-94cc-c46539a74120.png" width="20"> Image Group

The Image Group displays two related images side by side. The captions are automatically pulled from the images’ meta information.

- _Full Width_ - checkbox  NOTE: If unchecked, the images will appear to the right of the text block directly below (make sure both elements are in the same Column).
- _Image_ – choose from Wordpress Media library, upload your own . Choose 2 images.  
   NOTE: The caption will be taken from the caption you write when you upload the image to the Media library.

<br><br>


### <img src="https://user-images.githubusercontent.com/13002217/35536679-7dea3130-0515-11e8-97b2-5d3855847d7b.png" width="20"> Text Over Image

This elements allows you to break up the story a little bit by changing the entire reading experience. Text is placed over a large image. Make sure the image is at least 2,000 pixels wide and 1,000 pixels high

![alt text](https://user-images.githubusercontent.com/13002217/35536675-7d4977e0-0515-11e8-95f1-0d448ab66c7f.png)

- _Content_ – WYSIWYG editor
- _Image_ - choose from Wordpress Media library, upload your own
- _Background Color_– color picker
- _Photo credit has white text_ – checkbox  
   NOTE: the color will depend on the background image and if it’s easier to read the caption if the text is white
- _Include featured Image source info_ – checkbox
  - _Source Title_ – text, optional . A link to the audio file
  - _Source URL_ – text, optional . A link to the source 

<br><br>


### <img src="https://user-images.githubusercontent.com/13002217/35536662-7bac7be4-0515-11e8-9bdd-03d118dd3dc1.png" width="20"> Video Player

An element to hold video. 

![alt text](https://user-images.githubusercontent.com/13002217/35537528-83c196d6-0518-11e8-8734-8617c5e94e42.png)

- _Video title (“Widget title”)_ – text
- _Video link_ – text
- _Video caption_ – text
- _Include featured Image source info_ – checkbox
  - _Source Title_ – text, optional . A link to the audio file
  - _Source URL_ – text, optional . A link to the source 

<br><br>


### <img src="" width="https://user-images.githubusercontent.com/13002217/35536647-7ab9aa4a-0515-11e8-9647-d90afa12bf6f.png"> Audio Player

An element to hold audio clips. This block appears to the right of the text block directly below (make sure both elements are in the same Column).

<img src="https://user-images.githubusercontent.com/13002217/35538261-23c3eefc-051b-11e8-82af-76957b7ed0a1.png" width="500">

- _Title_ – text
- _Description_ – text
- _Url_ – text; A link to the audio file. 
- _Highlight Color_ – color picker
- _Include featured Image source info_ – checkbox
  - _Source Title_ – text, optional . A link to the audio file
  - _Source URL_ – text, optional . A link to the source 

<br><br>


### <img src="https://user-images.githubusercontent.com/13002217/35536656-7b35b5e0-0515-11e8-8e4b-4ac498a70fbf.png" width="20"> Raw HTML

The iLab will inject code to show data visualizations.

- _HTML_ – text
- _Full Width_ - checkbox.  
   NOTE: If checked, the content will take up the entire width of the window. If unchecked, the content will appear as wide as the paragraphs.

<br><br>


### <img src="https://user-images.githubusercontent.com/13002217/35536655-7b2686ba-0515-11e8-8d73-ec83c5bad59f.png" width="20"> Empty Space

Inject some extra space, just in case.

- _Height in pixels_ 

