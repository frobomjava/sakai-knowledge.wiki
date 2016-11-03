### Change Code in SimplePageBean.java

**File Path :** **_sakai\lessonbuilder\tool\src\java\org\sakaiproject\lessonbuildertool\tool\beans\SimplePageBean.java_**.<br>
Inside **_public void addMultimediaFile(MultipartFile file, boolean first, String name)_** function,
before **_mimeType = file.getContentType();_** call function that convert ppt to pdf/swf.

### Related Database Table

Uploaded file is saved in **CONTENT_RESOURCE_BODY_BINARY** table as blob type.<br>
Uploaded file name is saved in **name** field of **lesson_builder_items** table.