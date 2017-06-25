To access trending.root files one must be a part of alice-dpg-qa-tools group.  
To join this group you have to log in to https://account.cern.ch/account/ and choose E-Groups Membership. On the shown page you need to find alice-dpg-qa-tools group and click "subscribe" button on the right. After a while you should be able to access trending.root files.  
  
Next step for obtaining those files is to log in to lxplus. Once you're in you can use:  
`find /eos/user/a/aliqatpc/www/data -name trending.root`  
command to list all those files. Next use a tool like scp to copy interesting files.  
  
Other way to get your hands on those files is to use web interface to get them.   
Fill the address : https://aliqatpc.web.cern.ch/aliqatpc/data/ with the result of find query to download those files directly from web browser.