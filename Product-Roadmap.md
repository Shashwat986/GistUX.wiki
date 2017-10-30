### Critical:

* ~~Move dropdown, because not everything can be dragged and dropped~~
* ~~Introduction text~~
* ~~See what happens when I add a Secret Gist hash to the config file with the no-privys key.~~
* ~~Dropping folder into itself deletes it. Fix, and create delete folder functionality~~

### Important:

* ~~Drag and drop folders~~
* Export/import JSONs as folders
  - As a fun side-effect of the code, JSONs of anyone's secret repos can be added. great to share folders across GistUX
* Select multiple files
* Filters
  - ~~Filetype~~
  - File Name/Description
  - ~~Secret/Public~~
* Search
  - v1: iFrame with GitHub search - Not Doable. Framebuster
  - v2: Parse all content of all files. Too slow?
* ~~Donate button~~ (BTC done)
* Breadcrumb has current folder selectable. Looks bad.
* ~~[OAuth Flow](https://developer.github.com/apps/building-integrations/setting-up-and-registering-oauth-apps/about-authorization-options-for-oauth-apps/)~~ - Not doable client-side

### Nice To Have:

* ~~New folder creation, auto-focus on create~~
* Neater UX while `bundle.js` is downloading
* ~~Work on breadcrumb positioning too~~
* Embed Gists so that the user isn't taken away from the interface - Hard to do with <script> tag embedding disallowed by Vue
* Download entire folder as list of URLs / CSV?