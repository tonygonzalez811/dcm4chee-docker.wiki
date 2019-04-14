```
function abreOsirix(){
	var g=mygrid;
	var instance=g.getValue(g.row,'UUID');
	var patid=g.getValue(g.row,'CEDULA');
	if (!instance) return false;
	
	var obj=_('osirix');
	if (!obj) {
	    obj=document.createElement('iframe');
	    obj.id='osirix';
	    obj.style.display='none';
	    document.body.appendChild(obj);
	}
	var obj2=_('osirix2');
	if (!obj2) {
	    obj2=document.createElement('iframe');
	    obj2.id='osirix2';
	    obj2.style.display='none';
	    document.body.appendChild(obj2);
	}
	var src="osirix://?methodName=DownloadURL&Display=YES&URL='http://"+window.location.host+"/pacs/rs/studies/"+instance+"?accept=application/zip'";
	// var aet='CEDINOR';
	// var src="osirix://?methodName=DownloadURL&Display=YES&URL='http://"+window.location.host+":8080/dcm4chee-arc/aets/"+aet+"/rs/studies/"+instance+"?accept=application/zip'";
	// var src='osirix://?methodName=retrieve&serverName=AUTANA&filterKey=StudyInstanceUID&filterValue='+instance+'&execute=Open&Display=YES&a='+Math.random();
	obj.src=src;
	/*window.focus();
	setTimeout(function(){
		var src="osirix://?methodName=displayStudy&StudyInstanceUID="+instance;
	    obj2.src=src+"&a="+Math.random();
	},1000);*/
}
```