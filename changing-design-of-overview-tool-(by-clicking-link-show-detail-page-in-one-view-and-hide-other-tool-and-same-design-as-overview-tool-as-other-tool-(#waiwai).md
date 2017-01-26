C:\opt\tomcat\sakai\announcement\announcement-tool\tool\src\webapp\vm\announcement\chef_announcements-metadata.vm
<!--changing design of announcement tool in overview page-->
<script type="text/JavaScript">
 function showFrameAnnouncement(){
    var divsToHide1= parent.document.getElementsByClassName("Mrphs-container Mrphs-sakai-iframe-site");
    for(var j = 0; j < divsToHide1.length; j++){
        divsToHide1[j].style.display='block';
    }
    var divsToHide2 =parent.document.getElementsByClassName("Mrphs-container Mrphs-sakai-schedule");
    for(var k = 0; k < divsToHide2.length; k++){
    divsToHide2[k].style.display ='block';
    }
  }
window.onload=function(){   
    var divsToHide1 = parent.document.getElementsByClassName("Mrphs-container Mrphs-sakai-iframe-site");
    for(var j = 0; j < divsToHide1.length; j++){
   	 divsToHide1[j].style.display = 'none';
    }
    var divsToHide2 = parent.document.getElementsByClassName("Mrphs-container Mrphs-sakai-schedule");
    for(var k = 0; k < divsToHide2.length; k++) {
   		 divsToHide2[k].style.display ='none';
    }
     
    
};
</script>

<!--changing design page as class message-body-->
C:\opt\tomcat\sakai\calendar\calendar-tool\tool\src\webapp\vm\calendar\chef_calendar_viewActivity.vm
<div style="display:block;width: 100%;padding-top:5px;font-size: 90%;color: #5D5D5D;background-color:#f2f2f2;padding:15px;margin-bottom:20px;border:1px solid #e6e6e6;border-radius:4px;">
		<p>$validator.escapeHtmlFormattedText($message.body)</p>
</div>

<!--set function showFrameAnnouncement()-->	
<input type="submit" name="eventSubmit_doLinkcancel" value="$tlang.getString("meta.retlis")" onclick="javascript:showFrameAnnouncement()"/>


<!--changing design of calendar tool in overview page-->
<script type="text/JavaScript">

function showFrame(){
    
    var divsToHideiframe = parent.document.getElementsByClassName("Mrphs-container Mrphs-sakai-iframe-site");

    for(var j = 0; j < divsToHideiframe.length; j++)
    {
    divsToHideiframe[j].style.display='block';
    }
    var divsToHideannouncement =parent.document.getElementsByClassName("Mrphs-container Mrphs-sakai-announcements");

    for(var k = 0; k < divsToHideannouncement.length; k++)
    {
    divsToHideannouncement[k].style.display ='block';
    }
        }	
window.onload=function(){

 	var divsToHideannouncement =parent.document.getElementsByClassName("Mrphs-container Mrphs-sakai-announcements");
    for(var k = 0; k < divsToHideannouncement.length; k++)
    {
    divsToHideannouncement[k].style.display ='none';
    }
    var divsToHideiframe =parent.document.getElementsByClassName("Mrphs-container Mrphs-sakai-iframe-site");

    for(var k = 0; k < divsToHideiframe.length; k++)
    {
    divsToHideiframe[k].style.display ='none';
    }
        
   
};
</script>

<!--set function call showFrame()-->
<input type="submit" name="eventSubmit_doToday" value="$tlang.getString('view.gotoday')" />
				<a href="#" onclick="location='#toolLink("$action" "doOk")';return false;"><input type="button" value="$tlang.getString("gen.backtolist")" onclick="javascript:showFrame()"/></a>
				





