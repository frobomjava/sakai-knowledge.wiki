### Change Code in SimplePageBean.java

**File Path :** **_sakai\lessonbuilder\tool\src\java\org\sakaiproject\lessonbuildertool\tool\beans\SimplePageBean.java_**.<br>
Inside **_public void addMultimediaFile(MultipartFile file, boolean first, String name)_** function,
before **_mimeType = file.getContentType();_** call function that convert ppt to pdf/swf.

### Related Database Table

Uploaded file is saved in **CONTENT_RESOURCE_BODY_BINARY** table as blob type.<br>
Uploaded file name is saved in **name** field of **lesson_builder_items** table.

### 1. SlideShow (ppt/pptx) to pdf by using apache.poi

Using Apache poi, convert PowerPoint file to PDF file and save as .pdf format in database.
So PowerPoint file can be viewed on lesson page as PDF and also user can download it as PDF file.
Both .ppt and .pptx file can’t be converted well to PDF because of some languages and graphic.

### 2. SlideShow (ppt) to swf by using jodconverter and OpenOffice as service

Using JODConverter (Java OpenDocument Converter),  convert PowerPoint file to SWF file.
JODConverter automates conversions that are actually performed by OpenOffice.org. 
But it can’t read the powerpoint(pptx) well when it comes to some language characters and graphic worse than the way to convert to PDF.
Therefore, we decided not to continue to fix Sakai code for converting PPTX to SWF with JODConverter.

### 3. SlideShow (ppt/pptx) to swf by using online-converter.com API

Using online-converter API (http://apiv2.online-convert.com/),  convert PowerPoint file to SWF file.
- This API is available in two flavours: a free version and a paid version for professional use. For both types you need a personal API key. Register for free to obtain this key. After you have confirmed your email address, you will see your API key on the subscription page.<br>
   **Free API Limitation**
   - Amount of free conversion minutes within 24 hours: 30
   - Maximum upload size per file: 100 MB
   - You need to put a logo of online-convert.com on your website and link it to http://www.online-convert.com/
   - You are allowed to use only one API-key per website/project/company/individual
- Download source code from github : https://github.com/onlineconvert/onlineconvert-api-sdk-java.<br>
(We got error while testing sample2.java. That's why we change in the following file.)<br>
_**onlineconvert-api-sdk-java-master\src\main\java\io\swagger\client\model\InputFile.java**_<br>
Change _**@JsonProperty("id")**_ to _**@JsonProperty("input")**_<br>
Then, we made jar file.