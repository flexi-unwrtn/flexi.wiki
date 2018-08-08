GCP SHELL session {Ctrl+F} Open Find/Replace command

* {FIND} href="/ {REPLACE} href="https://m.imdb.com/ {ALL}
* {DELETE} text between {**!-- begin TOP_AD --**} ...........{**!-- End TOP_AD --**}
* 
* {FIND} **Previous** {REMOVE} https://m.imdb.com 
* href=" **https://m.imdb.com** /title/tt5776870?ref_=tt_ep_pr"
* class="bp_item np_prev" > <div class="bp_content"
* div class="bp_description">
* **Previous**
* 
* {FIND} **Next** {REMOVE} https://m.imdb.com 
* href=" **https://m.imdb.com** /title/tt7550700?ref_=tt_ep_nx"
* class="bp_item np_next" div class="bp_content"
* div class="bp_description" div class="bp_heading">
* **Next**