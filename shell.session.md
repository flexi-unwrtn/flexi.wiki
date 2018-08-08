GCP SHELL session (1/2) {Ctrl+F} Open Find/Replace command

* {FIND} _href="/_ {REPLACE} _href="https://www.imdb.com/_ {ALL}
* {DELETE} text between {**!-- begin TOP_AD --**} ...........{**!-- End TOP_AD --**}
* 
* {FIND} **Previous** {REMOVE} _https://www.imdb.com_
* href=" _https://www.imdb.com_ /title/tt5776870?ref_=tt_ep_pr"
* class="bp_item np_prev" > <div class="bp_content"
* div class="bp_description"><div class="bp_heading">
* **Previous**
* 
* {FIND} **Next** {REMOVE} _https://www.imdb.com_
* href=" _https://www.imdb.com_ /title/tt7550700?ref_=tt_ep_nx"
* class="bp_item np_next" div class="bp_content" 
* div class="bp_description" div class="bp_heading">
* **Next**

