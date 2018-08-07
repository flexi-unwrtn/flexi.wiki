Here are "How to.." steps; Capture IMDb pages

* login to [imdb.flexi.ai](https://accounts.google.com/ServiceLogin?hl=en&passive=true&continue=https://www.google.com/)
* login to [sh.flexi.ai](https://console.cloud.google.com/)
* start shell session
* upload flexi.csv (desktop) to (shell)
* run$ python flexi.py
* run$ flexi.sh
* editor session
* 
* {FIND} href="/ {REPLACE} href="https://www.imdb.com/ {ALL}
* {DELETE} text between {<!-- begin TOP_AD -->} ...........{<!-- End TOP_AD -->}
* 
* {FIND} **Previous** {REMOVE} https://www.imdb.com
* <a href="**https://www.imdb.com**/title/tt5776870?ref_=tt_ep_pr"
* class="bp_item np_prev" > <div class="bp_content">
* <div class="bp_description">
* <div class="bp_heading">
* **Previous**
* 
* {FIND} **Next** {REMOVE} https://www.imdb.com
* </a><a href="**https://www.imdb.com**/title/tt7550700?ref_=tt_ep_nx"
* class="bp_item np_next" > <div class="bp_content">
* <div class="bp_description">
* <div class="bp_heading">
* **Next**
