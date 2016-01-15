copy_media.php


请求：<br/>
"fid"::familyId；<br/>
"{g:[{gno:?,cid:?}]"::setGroupInfo;<br/>
"type":int:类型；（photo:0;video:1）;<br/>
"creation":date:takenTime;<br/>
"copy_server_id"::copy_server_id;<br/>
"local_id"::uuid;<br/>
"group_no"::group_no;<br/>
"duration":double:duration(如果类型为1，则有时长值);<br/>
"so":int:screenOrientation;<br/>
"{g:[{gno:?,cid:?}]"::generateMemberAndGroupInfos;<br/>
"cover":FILE:如果是VIDEO，还有封面文件;<br/>
以上包裹在"json"中；<br/>

返回值：<br/>
"id":number:server_id<br/>
