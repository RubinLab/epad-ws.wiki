* **Series deletion issue:** 2.17 version of dcm4chee has issues with deleting a specific series with the scripts. We created a patch for this to run on epad servers. You need to follow the steps below to achieve the same.
1. 
`/home/pacs/dcm4chee-2.17.1-mysql/server/default/conf/xmdesc/dcm4chee-contentedit-xmbean.xml`
should be edited to change the second `moveSeriesToTrash` to `moveSeriesToTrash2()` (The one with series instance uids)
here is the git diff


@@ -398,7 +398,7 @@ about instances moved to trash. Must be activated for compliance with


   ` <operation impact="ACTION">`


       `<description>Move series to trash.`


       `</description>`


`-      <name>moveSeriesToTrash</name>`


`+      <name>moveSeriesToTrash2</name>`


       `<parameter>`


         `<description>Series Instance UIDs</description>`


         `<name>iuids</name>`

2. `dcm4chee-patched0916.jar` and `dcm4che-patched.jar` should be downloaded and copied to `/home/pacs/dcm4chee-2.17.1-mysql/server/default/lib/`. The originals of these files, `dcm4chee.jar` and `dcm4che.jar`, should be removed from the folder
(don’t forget to make copies of the originals just incase.)
