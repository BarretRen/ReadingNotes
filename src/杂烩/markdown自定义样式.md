
## Light theme

```css
/* RESET
=============================================================================*/

html, body, div, span, applet, object, iframe, h1, h2, h3, h4, h5, h6, p, blockquote, pre, a, abbr, acronym, address, big, cite, code, del, dfn, em, img, ins, kbd, q, s, samp, small, strike, strong, sub, sup, tt, var, b, u, i, center, dl, dt, dd, ol, ul, li, fieldset, form, label, legend, table, caption, tbody, tfoot, thead, tr, th, td, article, aside, canvas, details, embed, figure, figcaption, footer, header, hgroup, menu, nav, output, ruby, section, summary, time, mark, audio, video {
  margin: 0;
  padding: 0;
  border: 0;
}

/* BODY
=============================================================================*/

body {
  font-family: "JetBrainsMono NFM", "微软雅黑", Consolas;
  font-size: 15px;
  line-height: 1.6;
  color: #333;
  background-color: #f3f2ee;
  padding: 20px;
  margin: 0 auto;
  word-wrap: break-word;
  max-width: none !important;
  width: auto !important;
}

body>*:first-child {
  margin-top: 0 !important;
}

body>*:last-child {
  margin-bottom: 0 !important;
}

body.wordWrap pre {
  white-space: pre-wrap;
}
/* BLOCKS
=============================================================================*/

p, blockquote, ul, ol, dl, table, pre {
  margin: 15px 0;
}

/* HEADERS
=============================================================================*/

h1, h2, h3, h4, h5, h6 {
  margin: 20px 0 10px;
  padding: 0;
  font-weight: 300;
  -webkit-font-smoothing: antialiased;
}

h1 tt, h1 code, h2 tt, h2 code, h3 tt, h3 code, h4 tt, h4 code, h5 tt, h5 code, h6 tt, h6 code {
  font-size: inherit;
}

h1 {
  font-weight: 300;
  text-align: center;
  font-size: 28px;
  color: #933D3F;
}

h2 {
  font-size: 26px;
  border-bottom: 1px solid #ccc;
  color: #933D3F;
  padding-left: 15px;
  position: relative;
}

h3 {
  font-size: 22px;
  border-bottom: 1px solid #ccc;
  color: #1E90FF;
  padding-left: 15px;
  position: relative;
}

h4 {
  font-size: 20px;
  border-bottom: 1px solid #ccc;
  color: #800080;
  padding-left: 15px;
  position: relative;
}

h5 {
  font-size: 18px;
  border-bottom: 1px solid #ccc;
  color: #008B8B;
  padding-left: 15px;
  position: relative;
}

h6 {
  font-size: 16px;
  border-bottom: 1px solid #ccc;
  padding-left: 15px;
  position: relative;
}

h2:before,h3:before,h4:before,h5:before,h6:before {
    content: '';
    width: 5px;
    background: #f66;
    position: absolute;
    left: 0px;
    height: 75%;
    top: 12%;
}

body>h2:first-child, body>h1:first-child, body>h1:first-child+h2, body>h3:first-child, body>h4:first-child, body>h5:first-child, body>h6:first-child {
  margin-top: 0;
  padding-top: 0;
}

a:first-child h1, a:first-child h2, a:first-child h3, a:first-child h4, a:first-child h5, a:first-child h6 {
  margin-top: 0;
  padding-top: 0;
}

h1+p, h2+p, h3+p, h4+p, h5+p, h6+p {
  margin-top: 10px;
}

/* LINKS
=============================================================================*/

a {
  color: #AE3737;
  text-decoration: none;
}

a:hover {
  text-decoration: underline;
}

/* LISTS
=============================================================================*/

ul, ol {
  padding-left: 30px;
}

ul li > :first-child, 
ol li > :first-child, 
ul li ul:first-of-type, 
ol li ol:first-of-type, 
ul li ol:first-of-type, 
ol li ul:first-of-type {
  margin-top: 0px;
}

ul ul, ul ol, ol ol, ol ul {
  margin-bottom: 0;
}

dl {
  padding: 0;
}

dl dt {
  font-size: 14px;
  font-weight: bold;
  font-style: italic;
  padding: 0;
  margin: 15px 0 5px;
}

dl dt:first-child {
  padding: 0;
}

dl dt>:first-child {
  margin-top: 0px;
}

dl dt>:last-child {
  margin-bottom: 0px;
}

dl dd {
  margin: 0 0 15px;
  padding: 0 15px;
}

dl dd>:first-child {
  margin-top: 0px;
}

dl dd>:last-child {
  margin-bottom: 0px;
}

/* CODE
=============================================================================*/

pre code, pre tt, code, tt {
  font-size: 15px;
  font-family: "JetBrainsMono NFM", "微软雅黑", Consolase;
}

code, tt {
  margin: 0 0px;
  padding: 0px 0px;
  white-space: nowrap;
  /* word-break: break-all; */
  border: 1px solid #eaeaea;
  background-color: #dadada;
  border-radius: 3px;
}

pre code {
  margin: 0;
  padding: 0;
  white-space: pre-wrap;
  border: none;
  background: transparent;
  overflow: auto;
}

pre {
  background-color: #f8f8f8;
  border: 1px solid #ccc;
  font-size: 14px;
  line-height: 19px;
  overflow: auto;
  padding: 6px 10px;
  border-radius: 3px;
}

pre code, pre tt {
  background-color: transparent;
  border: none;
}

kbd {
    -moz-border-bottom-colors: none;
    -moz-border-left-colors: none;
    -moz-border-right-colors: none;
    -moz-border-top-colors: none;
    background-color: #DDDDDD;
    background-image: linear-gradient(#F1F1F1, #DDDDDD);
    background-repeat: repeat-x;
    border-color: #DDDDDD #CCCCCC #CCCCCC #DDDDDD;
    border-image: none;
    border-radius: 2px 2px 2px 2px;
    border-style: solid;
    border-width: 1px;
    font-family: "JetBrainsMono NFM", "微软雅黑", Consolas;
    line-height: 10px;
    padding: 1px 4px;
}

/* QUOTES
=============================================================================*/

blockquote {
  border-top: 1px dotted #CDC7BC;
  border-bottom: 1px dotted #CDC7BC;
  padding: 0 15px;
  background-color: #F8EDDA;
  color: #777;
}

blockquote>:first-child {
  margin-top: 0px;
}

blockquote>:last-child {
  margin-bottom: 0px;
}

/* HORIZONTAL RULES
=============================================================================*/

hr {
  clear: both;
  margin: 15px 0;
  height: 0px;
  overflow: hidden;
  border: none;
  background: transparent;
  border-bottom: 4px solid #ddd;
  padding: 0;
}

/* TABLES
=============================================================================*/

table th {
  font-weight: bold;
}

table th, table td {
  border: 1px solid #ccc;
  padding: 6px 13px;
}

table tr {
  border-top: 1px solid #ccc;
  background-color: #fff;
}

table tr:nth-child(2n) {
  background-color: #f8f8f8;
}

/* IMAGES
=============================================================================*/

img {
  max-width: 100%;
  display: block;
}
</style>
<style type="text/css">
.highlight  { background: #ffffff; }
.highlight .c { color: #999988; font-style: italic } /* Comment */
.highlight .err { color: #a61717; background-color: #e3d2d2 } /* Error */
.highlight .k { font-weight: bold } /* Keyword */
.highlight .o { font-weight: bold } /* Operator */
.highlight .cm { color: #999988; font-style: italic } /* Comment.Multiline */
.highlight .cp { color: #999999; font-weight: bold } /* Comment.Preproc */
.highlight .c1 { color: #999988; font-style: italic } /* Comment.Single */
.highlight .cs { color: #999999; font-weight: bold; font-style: italic } /* Comment.Special */
.highlight .gd { color: #000000; background-color: #ffdddd } /* Generic.Deleted */
.highlight .gd .x { color: #000000; background-color: #ffaaaa } /* Generic.Deleted.Specific */
.highlight .ge { font-style: italic } /* Generic.Emph */
.highlight .gr { color: #aa0000 } /* Generic.Error */
.highlight .gh { color: #999999 } /* Generic.Heading */
.highlight .gi { color: #000000; background-color: #ddffdd } /* Generic.Inserted */
.highlight .gi .x { color: #000000; background-color: #aaffaa } /* Generic.Inserted.Specific */
.highlight .go { color: #888888 } /* Generic.Output */
.highlight .gp { color: #555555 } /* Generic.Prompt */
.highlight .gs { font-weight: bold } /* Generic.Strong */
.highlight .gu { color: #aaaaaa } /* Generic.Subheading */
.highlight .gt { color: #aa0000 } /* Generic.Traceback */
.highlight .kc { font-weight: bold } /* Keyword.Constant */
.highlight .kd { font-weight: bold } /* Keyword.Declaration */
.highlight .kp { font-weight: bold } /* Keyword.Pseudo */
.highlight .kr { font-weight: bold } /* Keyword.Reserved */
.highlight .kt { color: #445588; font-weight: bold } /* Keyword.Type */
.highlight .m { color: #009999 } /* Literal.Number */
.highlight .s { color: #d14 } /* Literal.String */
.highlight .na { color: #008080 } /* Name.Attribute */
.highlight .nb { color: #0086B3 } /* Name.Builtin */
.highlight .nc { color: #445588; font-weight: bold } /* Name.Class */
.highlight .no { color: #008080 } /* Name.Constant */
.highlight .ni { color: #800080 } /* Name.Entity */
.highlight .ne { color: #990000; font-weight: bold } /* Name.Exception */
.highlight .nf { color: #990000; font-weight: bold } /* Name.Function */
.highlight .nn { color: #555555 } /* Name.Namespace */
.highlight .nt { color: #000080 } /* Name.Tag */
.highlight .nv { color: #008080 } /* Name.Variable */
.highlight .ow { font-weight: bold } /* Operator.Word */
.highlight .w { color: #bbbbbb } /* Text.Whitespace */
.highlight .mf { color: #009999 } /* Literal.Number.Float */
.highlight .mh { color: #009999 } /* Literal.Number.Hex */
.highlight .mi { color: #009999 } /* Literal.Number.Integer */
.highlight .mo { color: #009999 } /* Literal.Number.Oct */
.highlight .sb { color: #d14 } /* Literal.String.Backtick */
.highlight .sc { color: #d14 } /* Literal.String.Char */
.highlight .sd { color: #d14 } /* Literal.String.Doc */
.highlight .s2 { color: #d14 } /* Literal.String.Double */
.highlight .se { color: #d14 } /* Literal.String.Escape */
.highlight .sh { color: #d14 } /* Literal.String.Heredoc */
.highlight .si { color: #d14 } /* Literal.String.Interpol */
.highlight .sx { color: #d14 } /* Literal.String.Other */
.highlight .sr { color: #009926 } /* Literal.String.Regex */
.highlight .s1 { color: #d14 } /* Literal.String.Single */
.highlight .ss { color: #990073 } /* Literal.String.Symbol */
.highlight .bp { color: #999999 } /* Name.Builtin.Pseudo */
.highlight .vc { color: #008080 } /* Name.Variable.Class */
.highlight .vg { color: #008080 } /* Name.Variable.Global */
.highlight .vi { color: #008080 } /* Name.Variable.Instance */
.highlight .il { color: #009999 } /* Literal.Number.Integer.Long */
.pl-c {
    color: #969896;
}

.pl-c1,.pl-mdh,.pl-mm,.pl-mp,.pl-mr,.pl-s1 .pl-v,.pl-s3,.pl-sc,.pl-sv {
    color: #0086b3;
}

.pl-e,.pl-en {
    color: #795da3;
}

.pl-s1 .pl-s2,.pl-smi,.pl-smp,.pl-stj,.pl-vo,.pl-vpf {
    color: #333;
}

.pl-ent {
    color: #63a35c;
}

.pl-k,.pl-s,.pl-st {
    color: #a71d5d;
}

.pl-pds,.pl-s1,.pl-s1 .pl-pse .pl-s2,.pl-sr,.pl-sr .pl-cce,.pl-sr .pl-sra,.pl-sr .pl-sre,.pl-src,.pl-v {
    color: #df5000;
}

.pl-id {
    color: #b52a1d;
}

.pl-ii {
    background-color: #b52a1d;
    color: #f8f8f8;
}

.pl-sr .pl-cce {
    color: #63a35c;
    font-weight: bold;
}

.pl-ml {
    color: #693a17;
}

.pl-mh,.pl-mh .pl-en,.pl-ms {
    color: #1d3e81;
    font-weight: bold;
}

.pl-mq {
    color: #008080;
}

.pl-mi {
    color: #333;
    font-style: italic;
}

.pl-mb {
    color: #333;
    font-weight: bold;
}

.pl-md,.pl-mdhf {
    background-color: #ffecec;
    color: #bd2c00;
}

.pl-mdht,.pl-mi1 {
    background-color: #eaffea;
    color: #55a532;
}

.pl-mdr {
    color: #795da3;
    font-weight: bold;
}

.pl-mo {
    color: #1d3e81;
}
.task-list {
padding-left:10px;
margin-bottom:0;
}

.task-list li {
    margin-left: 20px;
}

.task-list-item {
list-style-type:none;
padding-left:10px;
}

.task-list-item label {
font-weight:400;
}

.task-list-item.enabled label {
cursor:pointer;
}

.task-list-item+.task-list-item {
margin-top:3px;
}

.task-list-item-checkbox {
display:inline-block;
margin-left:-20px;
margin-right:3px;
vertical-align:1px;
}
```



## Dark theme

```css
/* RESET
=============================================================================*/

html, body, div, span, applet, object, iframe, h1, h2, h3, h4, h5, h6, p, blockquote, pre, a, abbr, acronym, address, big, cite, code, del, dfn, em, img, ins, kbd, q, s, samp, small, strike, strong, sub, sup, tt, var, b, u, i, center, dl, dt, dd, ol, ul, li, fieldset, form, label, legend, table, caption, tbody, tfoot, thead, tr, th, td, article, aside, canvas, details, embed, figure, figcaption, footer, header, hgroup, menu, nav, output, ruby, section, summary, time, mark, audio, video {
  margin: 0;
  padding: 0;
  border: 0;
}

/* BODY
=============================================================================*/

body {
  font-family: "JetBrainsMono NFM", "微软雅黑", Consolas;
  font-size: 15px;
  line-height: 1.6;
  color: #F8F8F2;
  background-color: #272822;
  padding: 20px;
  margin: 0 auto;
  word-wrap: break-word;
  max-width: none !important;
  width: auto !important;
}

body>*:first-child {
  margin-top: 0 !important;
}

body>*:last-child {
  margin-bottom: 0 !important;
}

/* BLOCKS
=============================================================================*/

p, blockquote, ul, ol, dl, table, pre {
  margin: 15px 0;
}

/* HEADERS
=============================================================================*/

h1, h2, h3, h4, h5, h6 {
  margin: 20px 0 10px;
  padding: 0;
  font-weight: 300;
  -webkit-font-smoothing: antialiased;
}

h1 tt, h1 code, h2 tt, h2 code, h3 tt, h3 code, h4 tt, h4 code, h5 tt, h5 code, h6 tt, h6 code {
  font-size: inherit;
}

h1 {
  font-weight: 300;
  text-align: center;
  font-size: 28px;
  color: #E88385;
}

h2 {
  font-size: 26px;
  border-bottom: 1px solid #555;
  color: #E88385;
  padding-left: 15px;
  position: relative;
}

h3 {
  font-size: 22px;
  border-bottom: 1px solid #555;
  color: #5BAEFF;
  padding-left: 15px;
  position: relative;
}

h4 {
  font-size: 20px;
  border-bottom: 1px solid #555;
  color: #C792EA;
  padding-left: 15px;
  position: relative;
}

h5 {
  font-size: 18px;
  border-bottom: 1px solid #555;
  color: #4DB8B8;
  padding-left: 15px;
  position: relative;
}

h6 {
  font-size: 16px;
  border-bottom: 1px solid #555;
  padding-left: 15px;
  position: relative;
}

h2:before,h3:before,h4:before,h5:before,h6:before {
    content: '';
    width: 5px;
    background: #E06C75;
    position: absolute;
    left: 0px;
    height: 75%;
    top: 12%;
}

body>h2:first-child, body>h1:first-child, body>h1:first-child+h2, body>h3:first-child, body>h4:first-child, body>h5:first-child, body>h6:first-child {
  margin-top: 0;
  padding-top: 0;
}

a:first-child h1, a:first-child h2, a:first-child h3, a:first-child h4, a:first-child h5, a:first-child h6 {
  margin-top: 0;
  padding-top: 0;
}

h1+p, h2+p, h3+p, h4+p, h5+p, h6+p {
  margin-top: 10px;
}

/* LINKS
=============================================================================*/

a {
  color: #D27D7D;
  text-decoration: none;
}

a:hover {
  text-decoration: underline;
}

/* LISTS
=============================================================================*/

ul, ol {
  padding-left: 30px;
}

ul li > :first-child, 
ol li > :first-child, 
ul li ul:first-of-type, 
ol li ol:first-of-type, 
ul li ol:first-of-type, 
ol li ul:first-of-type {
  margin-top: 0px;
}

ul ul, ul ol, ol ol, ol ul {
  margin-bottom: 0;
}

dl {
  padding: 0;
}

dl dt {
  font-size: 14px;
  font-weight: bold;
  font-style: italic;
  padding: 0;
  margin: 15px 0 5px;
}

dl dt:first-child {
  padding: 0;
}

dl dt>:first-child {
  margin-top: 0px;
}

dl dt>:last-child {
  margin-bottom: 0px;
}

dl dd {
  margin: 0 0 15px;
  padding: 0 15px;
}

dl dd>:first-child {
  margin-top: 0px;
}

dl dd>:last-child {
  margin-bottom: 0px;
}

/* CODE
=============================================================================*/

pre code, pre tt, code, tt {
  font-size: 15px;
  color: #f8f8f2;
  font-family: "JetBrainsMono NFM", "微软雅黑", Consolas;
}

code, tt {
  margin: 0 0px;
  padding: 0px 0px;
  white-space: nowrap;
  border: 1px solid #444;
  background-color: #272822;
  border-radius: 3px;
}

pre code {
  margin: 0;
  padding: 0;
  white-space: pre-wrap;
  border: none;
  background: transparent;
  overflow: auto;
}

pre {
  background-color: #3E3D32;
  border: 1px solid #555;
  font-size: 14px;
  line-height: 19px;
  overflow: auto;
  padding: 6px 10px;
  border-radius: 3px;
}

pre code, pre tt {
  background-color: transparent;
  border: none;
}

kbd {
    -moz-border-bottom-colors: none;
    -moz-border-left-colors: none;
    -moz-border-right-colors: none;
    -moz-border-top-colors: none;
    background-color: #2d2d2d;
    background-image: linear-gradient(#3a3a3a, #1f1f1f);
    background-repeat: repeat-x;
    border-color: #1f1f1f #111 #111 #1f1f1f;
    border-image: none;
    border-radius: 2px 2px 2px 2px;
    border-style: solid;
    border-width: 1px;
    font-family: "JetBrainsMono NFM", "微软雅黑", Consolas;
    line-height: 10px;
    padding: 1px 4px;
    color: #f8f8f2;
}

/* QUOTES
=============================================================================*/

blockquote {
  border-top: 1px dotted #5A5648;
  border-bottom: 1px dotted #5A5648;
  padding: 0 15px;
  background-color: #3C3A2E;
  color: #BBB8AC;
}

blockquote>:first-child {
  margin-top: 0px;
}

blockquote>:last-child {
  margin-bottom: 0px;
}

/* HORIZONTAL RULES
=============================================================================*/

hr {
  clear: both;
  margin: 15px 0;
  height: 0px;
  overflow: hidden;
  border: none;
  background: transparent;
  border-bottom: 4px solid #555;
  padding: 0;
}

/* TABLES
=============================================================================*/

table th {
  font-weight: bold;
}

table th, table td {
  border: 1px solid #555;
  padding: 6px 13px;
}

table tr {
  border-top: 1px solid #555;
  background-color: #3E3D32;
}

table tr:nth-child(2n) {
  background-color: #34332A;
}

/* IMAGES
=============================================================================*/

img {
  max-width: 100%;
  display: block;
}

/* TASK LIST
=============================================================================*/

.task-list {
  padding-left: 10px;
  margin-bottom: 0;
}

.task-list li {
  margin-left: 20px;
}

.task-list-item {
  list-style-type: none;
  padding-left: 10px;
}

.task-list-item label {
  font-weight: 400;
}

.task-list-item.enabled label {
  cursor: pointer;
}

.task-list-item+.task-list-item {
  margin-top: 3px;
}

.task-list-item-checkbox {
  display: inline-block;
  margin-left: -20px;
  margin-right: 3px;
  vertical-align: 1px;
}

<style type="text/css">
.highlight  { background: #282922; }
.highlight .c { color: #7f848e; font-style: italic } /* Comment */
.highlight .err { color: #f44747 } /* Error */
.highlight .k { color: #C678DD } /* Keyword */
.highlight .o { color: #56B6C2 } /* Operator */
.highlight .cm { color: #7f848e; font-style: italic } /* Comment.Multiline */
.highlight .cp { color: #7f848e } /* Comment.Preproc */
.highlight .c1 { color: #7f848e; font-style: italic } /* Comment.Single */
.highlight .cs { color: #7f848e; font-style: italic } /* Comment.Special */
.highlight .gd { color: #e06c75 } /* Generic.Deleted */
.highlight .gd .x { color: #e06c75 } /* Generic.Deleted.Specific */
.highlight .ge { font-style: italic } /* Generic.Emph */
.highlight .gr { color: #e06c75 } /* Generic.Error */
.highlight .gh { color: #e5c07b } /* Generic.Heading */
.highlight .gi { color: #98c379 } /* Generic.Inserted */
.highlight .go { color: #7f848e } /* Generic.Output */
.highlight .gp { color: #7f848e } /* Generic.Prompt */
.highlight .gs { font-weight: bold } /* Generic.Strong */
.highlight .gu { color: #7f848e } /* Generic.Subheading */
.highlight .gt { color: #e06c75 } /* Generic.Traceback */
.highlight .kc { color: #C678DD } /* Keyword.Constant */
.highlight .kd { color: #C678DD } /* Keyword.Declaration */
.highlight .kp { color: #C678DD } /* Keyword.Pseudo */
.highlight .kr { color: #C678DD } /* Keyword.Reserved */
.highlight .kt { color: #E5C07B } /* Keyword.Type */
.highlight .m { color: #D19A66 } /* Literal.Number */
.highlight .s { color: #98C379 } /* Literal.String */
.highlight .na { color: #E06C75 } /* Name.Attribute */
.highlight .nb { color: #E5C07B } /* Name.Builtin */
.highlight .nc { color: #E5C07B } /* Name.Class */
.highlight .no { color: #E5C07B } /* Name.Constant */
.highlight .ni { color: #D19A66 } /* Name.Entity */
.highlight .ne { color: #E06C75 } /* Name.Exception */
.highlight .nf { color: #61AFEF } /* Name.Function */
.highlight .nn { color: #E5C07B } /* Name.Namespace */
.highlight .nt { color: #E06C75 } /* Name.Tag */
.highlight .nv { color: #E06C75 } /* Name.Variable */
.highlight .ow { color: #56B6C2 } /* Operator.Word */
.highlight .w { color: #7f848e } /* Text.Whitespace */
.highlight .mf { color: #D19A66 } /* Literal.Number.Float */
.highlight .mh { color: #D19A66 } /* Literal.Number.Hex */
.highlight .mi { color: #D19A66 } /* Literal.Number.Integer */
.highlight .mo { color: #D19A66 } /* Literal.Number.Oct */
.highlight .sb { color: #98C379 } /* Literal.String.Backtick */
.highlight .sc { color: #98C379 } /* Literal.String.Char */
.highlight .sd { color: #98C379 } /* Literal.String.Doc */
.highlight .s2 { color: #98C379 } /* Literal.String.Double */
.highlight .se { color: #98C379 } /* Literal.String.Escape */
.highlight .sh { color: #98C379 } /* Literal.String.Heredoc */
.highlight .si { color: #98C379 } /* Literal.String.Interpol */
.highlight .sx { color: #98C379 } /* Literal.String.Other */
.highlight .sr { color: #98C379 } /* Literal.String.Regex */
.highlight .s1 { color: #98C379 } /* Literal.String.Single */
.highlight .ss { color: #98C379 } /* Literal.String.Symbol */
.highlight .bp { color: #7f848e } /* Name.Builtin.Pseudo */
.highlight .vc { color: #E06C75 } /* Name.Variable.Class */
.highlight .vg { color: #E06C75 } /* Name.Variable.Global */
.highlight .vi { color: #E06C75 } /* Name.Variable.Instance */
.highlight .il { color: #D19A66 } /* Literal.Number.Integer.Long */

.pl-c {
    color: #7f848e;
}

.pl-c1,.pl-mdh,.pl-mm,.pl-mp,.pl-mr,.pl-s1 .pl-v,.pl-s3,.pl-sc,.pl-sv {
    color: #61AFEF;
}

.pl-e,.pl-en {
    color: #C678DD;
}

.pl-s1 .pl-s2,.pl-smi,.pl-smp,.pl-stj,.pl-vo,.pl-vpf {
    color: #abb2bf;
}

.pl-ent {
    color: #98C379;
}

.pl-k,.pl-s,.pl-st {
    color: #C678DD;
}

.pl-pds,.pl-s1,.pl-s1 .pl-pse .pl-s2,.pl-sr,.pl-sr .pl-cce,.pl-sr .pl-sra,.pl-sr .pl-sre,.pl-src,.pl-v {
    color: #E5C07B;
}

.pl-id {
    color: #E06C75;
}

.pl-ii {
    background-color: #E06C75;
    color: #282c34;
}

.pl-sr .pl-cce {
    color: #98C379;
    font-weight: bold;
}

.pl-ml {
    color: #D19A66;
}

.pl-mh,.pl-mh .pl-en,.pl-ms {
    color: #61AFEF;
    font-weight: bold;
}

.pl-mq {
    color: #56B6C2;
}

.pl-mi {
    color: #abb2bf;
    font-style: italic;
}

.pl-mb {
    color: #abb2bf;
    font-weight: bold;
}

.pl-md,.pl-mdhf {
    background-color: #2d1f22;
    color: #E06C75;
}

.pl-mdht,.pl-mi1 {
    background-color: #1f2d26;
    color: #98C379;
}

.pl-mdr {
    color: #C678DD;
    font-weight: bold;
}

.pl-mo {
    color: #61AFEF;
}

/** code highlight —— CodeMirror One Dark */

.cm-s-inner .cm-variable,
.cm-s-inner .cm-operator,
.cm-s-inner .cm-property {
    color: #b8bfc6;
}

.cm-s-inner .cm-keyword {
    color: #C88FD0;
}

.cm-s-inner .cm-tag {
    color: #7DF46A;
}

.cm-s-inner .cm-attribute {
    color: #7575E4;
}

.CodeMirror div.CodeMirror-cursor {
    border-left: 1px solid #b8bfc6;
    z-index: 3;
}

.cm-s-inner .cm-string {
    color: #D26B6B;
}

.cm-s-inner .cm-comment,
.cm-s-inner.cm-comment {
    color: #DA924A;
}

.cm-s-inner .cm-header,
.cm-s-inner .cm-def,
.cm-s-inner.cm-header,
.cm-s-inner.cm-def {
    color: #8d8df0;
}

.cm-s-inner .cm-quote,
.cm-s-inner.cm-quote {
    color: #57ac57;
}

.cm-s-inner .cm-hr {
    color: #d8d5d5;
}

.cm-s-inner .cm-link {
    color: #d3d3ef;
}

.cm-s-inner .cm-negative {
    color: #d95050;
}

.cm-s-inner .cm-positive {
    color: #50e650;
}

.cm-s-inner .cm-string-2 {
    color: #f50;
}

.cm-s-inner .cm-meta,
.cm-s-inner .cm-qualifier {
    color: #b7b3b3;
}

.cm-s-inner .cm-builtin {
    color: #f3b3f8;
}

.cm-s-inner .cm-bracket {
    color: #997;
}

.cm-s-inner .cm-atom,
.cm-s-inner.cm-atom {
    color: #84B6CB;
}

.cm-s-inner .cm-number {
    color: #64AB8F;
}

.cm-s-inner .cm-variable {
    color: #b8bfc6;
}

.cm-s-inner .cm-variable-2 {
    color: #9FBAD5;
}

.cm-s-inner .cm-variable-3 {
    color: #1cc685;
}

.CodeMirror-selectedtext,
.CodeMirror-selected {
    background: #4a89dc;
    color: #fff !important;
    text-shadow: none;
}

.CodeMirror-gutters {
    border-right: none;
}
```


## 合并版（跟随 VSCode 主题自动切换）

> VSCode Markdown 预览会自动在 `<body>` 上注入 `.vscode-light` / `.vscode-dark` 类名，我们利用这个特性 + CSS 变量实现深浅主题自动切换。
> 无需手动选择，切换 VSCode 主题时预览样式会同步更新。

```css
/* ============================================================
   CSS 变量 —— 浅色默认值
   ============================================================ */

body.vscode-light,
body.vscode-high-contrast-light {
  --fg-color:           #333;
  --bg-color:           #f3f2ee;
  --text-muted:         #777;

  --h1-color:           #933D3F;
  --h2-color:           #933D3F;
  --h3-color:           #1E90FF;
  --h4-color:           #800080;
  --h5-color:           #008B8B;

  --border-subtle:      #ccc;
  --border-light:       #eaeaea;

  --link-color:         #AE3737;

  --inline-code-bg:     #dadada;
  --inline-code-border: #eaeaea;
  --pre-bg:             #f8f8f8;

  --blockquote-bg:      #F8EDDA;
  --blockquote-border:  #CDC7BC;
  --blockquote-color:   #777;

  --table-bg:           #fff;
  --table-bg-alt:       #f8f8f8;

  --hr-color:           #ddd;

  --sidebar-bar:        #f66;

  --highlight-bg:       #ffffff;
}

/* 深色覆盖 */

body.vscode-dark,
body.vscode-high-contrast {
  --fg-color:           #F8F8F2;
  --bg-color:           #272822;
  --text-muted:         #c0c0b8;

  --h1-color:           #E88385;
  --h2-color:           #E88385;
  --h3-color:           #5BAEFF;
  --h4-color:           #C792EA;
  --h5-color:           #4DB8B8;

  --border-subtle:      #555;
  --border-light:       #444;

  --link-color:         #D27D7D;

  --inline-code-bg:     #272822;
  --inline-code-border: #444;
  --pre-bg:             #3E3D32;

  --blockquote-bg:      #3C3A2E;
  --blockquote-border:  #5A5648;
  --blockquote-color:   #BBB8AC;

  --table-bg:           #3E3D32;
  --table-bg-alt:       #34332A;

  --hr-color:           #555;

  --sidebar-bar:        #E06C75;

  --highlight-bg:       #282922;
}


/* ============================================================
   RESET
   ============================================================ */

html, body, div, span, applet, object, iframe, h1, h2, h3, h4, h5, h6, p, blockquote, pre, a, abbr, acronym, address, big, cite, code, del, dfn, em, img, ins, kbd, q, s, samp, small, strike, strong, sub, sup, tt, var, b, u, i, center, dl, dt, dd, ol, ul, li, fieldset, form, label, legend, table, caption, tbody, tfoot, thead, tr, th, td, article, aside, canvas, details, embed, figure, figcaption, footer, header, hgroup, menu, nav, output, ruby, section, summary, time, mark, audio, video {
  margin: 0;
  padding: 0;
  border: 0;
}


/* ============================================================
   BODY
   ============================================================ */

body {
  font-family: "JetBrainsMono NFM", "微软雅黑", Consolas;
  font-size: 15px;
  line-height: 1.6;
  color: var(--fg-color);
  background-color: var(--bg-color);
  padding: 20px;
  margin: 0 auto;
  word-wrap: break-word;
  max-width: none !important;
  width: auto !important;
}

body>*:first-child {
  margin-top: 0 !important;
}

body>*:last-child {
  margin-bottom: 0 !important;
}

body.wordWrap pre {
  white-space: pre-wrap;
}


/* ============================================================
   BLOCKS
   ============================================================ */

p, blockquote, ul, ol, dl, table, pre {
  margin: 15px 0;
}


/* ============================================================
   HEADERS
   ============================================================ */

h1, h2, h3, h4, h5, h6 {
  margin: 20px 0 10px;
  padding: 0;
  font-weight: 300;
  -webkit-font-smoothing: antialiased;
}

h1 tt, h1 code, h2 tt, h2 code, h3 tt, h3 code, h4 tt, h4 code, h5 tt, h5 code, h6 tt, h6 code {
  font-size: inherit;
}

h1 {
  font-weight: 300;
  /* text-align: center; */
  font-size: 28px;
  color: var(--h1-color);
}

body.vscode-dark h1,
body.vscode-high-contrast h1 {
  text-align: left;
}

h2 {
  font-size: 26px;
  border-bottom: 1px solid var(--border-subtle);
  color: var(--h2-color);
  padding-left: 15px;
  position: relative;
}

h3 {
  font-size: 22px;
  border-bottom: 1px solid var(--border-subtle);
  color: var(--h3-color);
  padding-left: 15px;
  position: relative;
}

h4 {
  font-size: 20px;
  border-bottom: 1px solid var(--border-subtle);
  color: var(--h4-color);
  padding-left: 15px;
  position: relative;
}

h5 {
  font-size: 18px;
  border-bottom: 1px solid var(--border-subtle);
  color: var(--h5-color);
  padding-left: 15px;
  position: relative;
}

h6 {
  font-size: 16px;
  border-bottom: 1px solid var(--border-subtle);
  padding-left: 15px;
  position: relative;
}

h2:before, h3:before, h4:before, h5:before, h6:before {
  content: '';
  width: 5px;
  background: var(--sidebar-bar);
  position: absolute;
  left: 0px;
  height: 75%;
  top: 12%;
}

body>h2:first-child, body>h1:first-child, body>h1:first-child+h2, body>h3:first-child, body>h4:first-child, body>h5:first-child, body>h6:first-child {
  margin-top: 0;
  padding-top: 0;
}

a:first-child h1, a:first-child h2, a:first-child h3, a:first-child h4, a:first-child h5, a:first-child h6 {
  margin-top: 0;
  padding-top: 0;
}

h1+p, h2+p, h3+p, h4+p, h5+p, h6+p {
  margin-top: 10px;
}


/* ============================================================
   LINKS
   ============================================================ */

a {
  color: var(--link-color);
  text-decoration: none;
}

a:hover {
  text-decoration: underline;
}


/* ============================================================
   LISTS
   ============================================================ */

ul, ol {
  padding-left: 30px;
}

ul li > :first-child,
ol li > :first-child,
ul li ul:first-of-type,
ol li ol:first-of-type,
ul li ol:first-of-type,
ol li ul:first-of-type {
  margin-top: 0px;
}

ul ul, ul ol, ol ol, ol ul {
  margin-bottom: 0;
}

dl {
  padding: 0;
}

dl dt {
  font-size: 14px;
  font-weight: bold;
  font-style: italic;
  padding: 0;
  margin: 15px 0 5px;
}

dl dt:first-child {
  padding: 0;
}

dl dt>:first-child {
  margin-top: 0px;
}

dl dt>:last-child {
  margin-bottom: 0px;
}

dl dd {
  margin: 0 0 15px;
  padding: 0 15px;
}

dl dd>:first-child {
  margin-top: 0px;
}

dl dd>:last-child {
  margin-bottom: 0px;
}


/* ============================================================
   CODE
   ============================================================ */

pre code, pre tt, code, tt {
  font-size: 15px;
  font-family: "JetBrainsMono NFM", "微软雅黑", Consolas;
}

body.vscode-dark pre > *,
body.vscode-high-contrast pre > * {
  color: #f8f8f2;
}

code, tt {
  margin: 0 0px;
  padding: 0px 0px;
  white-space: nowrap;
  border: 1px solid var(--inline-code-border);
  background-color: var(--inline-code-bg);
  border-radius: 3px;
}

pre code {
  margin: 0;
  padding: 0;
  white-space: pre-wrap;
  border: none;
  background: transparent;
  overflow: auto;
}

pre {
  background-color: var(--pre-bg);
  border: 1px solid var(--border-subtle);
  font-size: 14px;
  line-height: 19px;
  overflow: auto;
  padding: 6px 10px;
  border-radius: 3px;
}

pre code, pre tt {
  background-color: transparent;
  border: none;
}

kbd {
  -moz-border-bottom-colors: none;
  -moz-border-left-colors: none;
  -moz-border-right-colors: none;
  -moz-border-top-colors: none;
  background-color: #DDDDDD;
  background-image: linear-gradient(#F1F1F1, #DDDDDD);
  background-repeat: repeat-x;
  border-color: #DDDDDD #CCCCCC #CCCCCC #DDDDDD;
  border-image: none;
  border-radius: 2px 2px 2px 2px;
  border-style: solid;
  border-width: 1px;
  font-family: "JetBrainsMono NFM", "微软雅黑", Consolas;
  line-height: 10px;
  padding: 1px 4px;
}


/* ============================================================
   QUOTES
   ============================================================ */

blockquote {
  border-top: 1px dotted var(--blockquote-border);
  border-bottom: 1px dotted var(--blockquote-border);
  padding: 0 15px;
  background-color: var(--blockquote-bg);
  color: var(--blockquote-color);
}

blockquote>:first-child {
  margin-top: 0px;
}

blockquote>:last-child {
  margin-bottom: 0px;
}


/* ============================================================
   HORIZONTAL RULES
   ============================================================ */

hr {
  clear: both;
  margin: 15px 0;
  height: 0px;
  overflow: hidden;
  border: none;
  background: transparent;
  border-bottom: 4px solid var(--hr-color);
  padding: 0;
}


/* ============================================================
   TABLES
   ============================================================ */

table th {
  font-weight: bold;
}

table th, table td {
  border: 1px solid var(--border-subtle);
  padding: 6px 13px;
}

table tr {
  border-top: 1px solid var(--border-subtle);
  background-color: var(--table-bg);
}

table tr:nth-child(2n) {
  background-color: var(--table-bg-alt);
}


/* ============================================================
   IMAGES
   ============================================================ */

img {
  max-width: 100%;
  display: block;
}


/* ============================================================
   TASK LIST
   ============================================================ */

.task-list {
  padding-left: 10px;
  margin-bottom: 0;
}

.task-list li {
  margin-left: 20px;
}

.task-list-item {
  list-style-type: none;
  padding-left: 10px;
}

.task-list-item label {
  font-weight: 400;
}

.task-list-item.enabled label {
  cursor: pointer;
}

.task-list-item+.task-list-item {
  margin-top: 3px;
}

.task-list-item-checkbox {
  display: inline-block;
  margin-left: -20px;
  margin-right: 3px;
  vertical-align: 1px;
}


/* ============================================================
   CODE HIGHLIGHT —— GitHub Light (浅色主题)
   ============================================================ */

body.vscode-light .highlight,
body.vscode-high-contrast-light .highlight { background: var(--highlight-bg); }
body.vscode-light .highlight .c,
body.vscode-high-contrast-light .highlight .c { color: #999988; font-style: italic }
body.vscode-light .highlight .err,
body.vscode-high-contrast-light .highlight .err { color: #a61717; background-color: #e3d2d2 }
body.vscode-light .highlight .k,
body.vscode-high-contrast-light .highlight .k { font-weight: bold }
body.vscode-light .highlight .o,
body.vscode-high-contrast-light .highlight .o { font-weight: bold }
body.vscode-light .highlight .cm,
body.vscode-high-contrast-light .highlight .cm { color: #999988; font-style: italic }
body.vscode-light .highlight .cp,
body.vscode-high-contrast-light .highlight .cp { color: #999999; font-weight: bold }
body.vscode-light .highlight .c1,
body.vscode-high-contrast-light .highlight .c1 { color: #999988; font-style: italic }
body.vscode-light .highlight .cs,
body.vscode-high-contrast-light .highlight .cs { color: #999999; font-weight: bold; font-style: italic }
body.vscode-light .highlight .gd,
body.vscode-high-contrast-light .highlight .gd { color: #000000; background-color: #ffdddd }
body.vscode-light .highlight .gd .x,
body.vscode-high-contrast-light .highlight .gd .x { color: #000000; background-color: #ffaaaa }
body.vscode-light .highlight .ge,
body.vscode-high-contrast-light .highlight .ge { font-style: italic }
body.vscode-light .highlight .gr,
body.vscode-high-contrast-light .highlight .gr { color: #aa0000 }
body.vscode-light .highlight .gh,
body.vscode-high-contrast-light .highlight .gh { color: #999999 }
body.vscode-light .highlight .gi,
body.vscode-high-contrast-light .highlight .gi { color: #000000; background-color: #ddffdd }
body.vscode-light .highlight .gi .x,
body.vscode-high-contrast-light .highlight .gi .x { color: #000000; background-color: #aaffaa }
body.vscode-light .highlight .go,
body.vscode-high-contrast-light .highlight .go { color: #888888 }
body.vscode-light .highlight .gp,
body.vscode-high-contrast-light .highlight .gp { color: #555555 }
body.vscode-light .highlight .gs,
body.vscode-high-contrast-light .highlight .gs { font-weight: bold }
body.vscode-light .highlight .gu,
body.vscode-high-contrast-light .highlight .gu { color: #aaaaaa }
body.vscode-light .highlight .gt,
body.vscode-high-contrast-light .highlight .gt { color: #aa0000 }
body.vscode-light .highlight .kc,
body.vscode-high-contrast-light .highlight .kc { font-weight: bold }
body.vscode-light .highlight .kd,
body.vscode-high-contrast-light .highlight .kd { font-weight: bold }
body.vscode-light .highlight .kp,
body.vscode-high-contrast-light .highlight .kp { font-weight: bold }
body.vscode-light .highlight .kr,
body.vscode-high-contrast-light .highlight .kr { font-weight: bold }
body.vscode-light .highlight .kt,
body.vscode-high-contrast-light .highlight .kt { color: #445588; font-weight: bold }
body.vscode-light .highlight .m,
body.vscode-high-contrast-light .highlight .m { color: #009999 }
body.vscode-light .highlight .s,
body.vscode-high-contrast-light .highlight .s { color: #d14 }
body.vscode-light .highlight .na,
body.vscode-high-contrast-light .highlight .na { color: #008080 }
body.vscode-light .highlight .nb,
body.vscode-high-contrast-light .highlight .nb { color: #0086B3 }
body.vscode-light .highlight .nc,
body.vscode-high-contrast-light .highlight .nc { color: #445588; font-weight: bold }
body.vscode-light .highlight .no,
body.vscode-high-contrast-light .highlight .no { color: #008080 }
body.vscode-light .highlight .ni,
body.vscode-high-contrast-light .highlight .ni { color: #800080 }
body.vscode-light .highlight .ne,
body.vscode-high-contrast-light .highlight .ne { color: #990000; font-weight: bold }
body.vscode-light .highlight .nf,
body.vscode-high-contrast-light .highlight .nf { color: #990000; font-weight: bold }
body.vscode-light .highlight .nn,
body.vscode-high-contrast-light .highlight .nn { color: #555555 }
body.vscode-light .highlight .nt,
body.vscode-high-contrast-light .highlight .nt { color: #000080 }
body.vscode-light .highlight .nv,
body.vscode-high-contrast-light .highlight .nv { color: #008080 }
body.vscode-light .highlight .ow,
body.vscode-high-contrast-light .highlight .ow { font-weight: bold }
body.vscode-light .highlight .w,
body.vscode-high-contrast-light .highlight .w { color: #bbbbbb }
body.vscode-light .highlight .mf,
body.vscode-high-contrast-light .highlight .mf { color: #009999 }
body.vscode-light .highlight .mh,
body.vscode-high-contrast-light .highlight .mh { color: #009999 }
body.vscode-light .highlight .mi,
body.vscode-high-contrast-light .highlight .mi { color: #009999 }
body.vscode-light .highlight .mo,
body.vscode-high-contrast-light .highlight .mo { color: #009999 }
body.vscode-light .highlight .sb,
body.vscode-high-contrast-light .highlight .sb { color: #d14 }
body.vscode-light .highlight .sc,
body.vscode-high-contrast-light .highlight .sc { color: #d14 }
body.vscode-light .highlight .sd,
body.vscode-high-contrast-light .highlight .sd { color: #d14 }
body.vscode-light .highlight .s2,
body.vscode-high-contrast-light .highlight .s2 { color: #d14 }
body.vscode-light .highlight .se,
body.vscode-high-contrast-light .highlight .se { color: #d14 }
body.vscode-light .highlight .sh,
body.vscode-high-contrast-light .highlight .sh { color: #d14 }
body.vscode-light .highlight .si,
body.vscode-high-contrast-light .highlight .si { color: #d14 }
body.vscode-light .highlight .sx,
body.vscode-high-contrast-light .highlight .sx { color: #d14 }
body.vscode-light .highlight .sr,
body.vscode-high-contrast-light .highlight .sr { color: #009926 }
body.vscode-light .highlight .s1,
body.vscode-high-contrast-light .highlight .s1 { color: #d14 }
body.vscode-light .highlight .ss,
body.vscode-high-contrast-light .highlight .ss { color: #990073 }
body.vscode-light .highlight .bp,
body.vscode-high-contrast-light .highlight .bp { color: #999999 }
body.vscode-light .highlight .vc,
body.vscode-high-contrast-light .highlight .vc { color: #008080 }
body.vscode-light .highlight .vg,
body.vscode-high-contrast-light .highlight .vg { color: #008080 }
body.vscode-light .highlight .vi,
body.vscode-high-contrast-light .highlight .vi { color: #008080 }
body.vscode-light .highlight .il,
body.vscode-high-contrast-light .highlight .il { color: #009999 }


/* ============================================================
   CODE HIGHLIGHT —— One Dark (深色主题)
   ============================================================ */

body.vscode-dark .highlight,
body.vscode-high-contrast .highlight { background: var(--highlight-bg); }
body.vscode-dark .highlight .c,
body.vscode-high-contrast .highlight .c { color: #7f848e; font-style: italic }
body.vscode-dark .highlight .err,
body.vscode-high-contrast .highlight .err { color: #f44747 }
body.vscode-dark .highlight .k,
body.vscode-high-contrast .highlight .k { color: #C678DD }
body.vscode-dark .highlight .o,
body.vscode-high-contrast .highlight .o { color: #56B6C2 }
body.vscode-dark .highlight .cm,
body.vscode-high-contrast .highlight .cm { color: #7f848e; font-style: italic }
body.vscode-dark .highlight .cp,
body.vscode-high-contrast .highlight .cp { color: #7f848e }
body.vscode-dark .highlight .c1,
body.vscode-high-contrast .highlight .c1 { color: #7f848e; font-style: italic }
body.vscode-dark .highlight .cs,
body.vscode-high-contrast .highlight .cs { color: #7f848e; font-style: italic }
body.vscode-dark .highlight .gd,
body.vscode-high-contrast .highlight .gd { color: #e06c75 }
body.vscode-dark .highlight .gd .x,
body.vscode-high-contrast .highlight .gd .x { color: #e06c75 }
body.vscode-dark .highlight .ge,
body.vscode-high-contrast .highlight .ge { font-style: italic }
body.vscode-dark .highlight .gr,
body.vscode-high-contrast .highlight .gr { color: #e06c75 }
body.vscode-dark .highlight .gh,
body.vscode-high-contrast .highlight .gh { color: #e5c07b }
body.vscode-dark .highlight .gi,
body.vscode-high-contrast .highlight .gi { color: #98c379 }
body.vscode-dark .highlight .go,
body.vscode-high-contrast .highlight .go { color: #7f848e }
body.vscode-dark .highlight .gp,
body.vscode-high-contrast .highlight .gp { color: #7f848e }
body.vscode-dark .highlight .gs,
body.vscode-high-contrast .highlight .gs { font-weight: bold }
body.vscode-dark .highlight .gu,
body.vscode-high-contrast .highlight .gu { color: #7f848e }
body.vscode-dark .highlight .gt,
body.vscode-high-contrast .highlight .gt { color: #e06c75 }
body.vscode-dark .highlight .kc,
body.vscode-high-contrast .highlight .kc { color: #C678DD }
body.vscode-dark .highlight .kd,
body.vscode-high-contrast .highlight .kd { color: #C678DD }
body.vscode-dark .highlight .kp,
body.vscode-high-contrast .highlight .kp { color: #C678DD }
body.vscode-dark .highlight .kr,
body.vscode-high-contrast .highlight .kr { color: #C678DD }
body.vscode-dark .highlight .kt,
body.vscode-high-contrast .highlight .kt { color: #E5C07B }
body.vscode-dark .highlight .m,
body.vscode-high-contrast .highlight .m { color: #D19A66 }
body.vscode-dark .highlight .s,
body.vscode-high-contrast .highlight .s { color: #98C379 }
body.vscode-dark .highlight .na,
body.vscode-high-contrast .highlight .na { color: #E06C75 }
body.vscode-dark .highlight .nb,
body.vscode-high-contrast .highlight .nb { color: #E5C07B }
body.vscode-dark .highlight .nc,
body.vscode-high-contrast .highlight .nc { color: #E5C07B }
body.vscode-dark .highlight .no,
body.vscode-high-contrast .highlight .no { color: #E5C07B }
body.vscode-dark .highlight .ni,
body.vscode-high-contrast .highlight .ni { color: #D19A66 }
body.vscode-dark .highlight .ne,
body.vscode-high-contrast .highlight .ne { color: #E06C75 }
body.vscode-dark .highlight .nf,
body.vscode-high-contrast .highlight .nf { color: #61AFEF }
body.vscode-dark .highlight .nn,
body.vscode-high-contrast .highlight .nn { color: #E5C07B }
body.vscode-dark .highlight .nt,
body.vscode-high-contrast .highlight .nt { color: #E06C75 }
body.vscode-dark .highlight .nv,
body.vscode-high-contrast .highlight .nv { color: #E06C75 }
body.vscode-dark .highlight .ow,
body.vscode-high-contrast .highlight .ow { color: #56B6C2 }
body.vscode-dark .highlight .w,
body.vscode-high-contrast .highlight .w { color: #7f848e }
body.vscode-dark .highlight .mf,
body.vscode-high-contrast .highlight .mf { color: #D19A66 }
body.vscode-dark .highlight .mh,
body.vscode-high-contrast .highlight .mh { color: #D19A66 }
body.vscode-dark .highlight .mi,
body.vscode-high-contrast .highlight .mi { color: #D19A66 }
body.vscode-dark .highlight .mo,
body.vscode-high-contrast .highlight .mo { color: #D19A66 }
body.vscode-dark .highlight .sb,
body.vscode-high-contrast .highlight .sb { color: #98C379 }
body.vscode-dark .highlight .sc,
body.vscode-high-contrast .highlight .sc { color: #98C379 }
body.vscode-dark .highlight .sd,
body.vscode-high-contrast .highlight .sd { color: #98C379 }
body.vscode-dark .highlight .s2,
body.vscode-high-contrast .highlight .s2 { color: #98C379 }
body.vscode-dark .highlight .se,
body.vscode-high-contrast .highlight .se { color: #98C379 }
body.vscode-dark .highlight .sh,
body.vscode-high-contrast .highlight .sh { color: #98C379 }
body.vscode-dark .highlight .si,
body.vscode-high-contrast .highlight .si { color: #98C379 }
body.vscode-dark .highlight .sx,
body.vscode-high-contrast .highlight .sx { color: #98C379 }
body.vscode-dark .highlight .sr,
body.vscode-high-contrast .highlight .sr { color: #98C379 }
body.vscode-dark .highlight .s1,
body.vscode-high-contrast .highlight .s1 { color: #98C379 }
body.vscode-dark .highlight .ss,
body.vscode-high-contrast .highlight .ss { color: #98C379 }
body.vscode-dark .highlight .bp,
body.vscode-high-contrast .highlight .bp { color: #7f848e }
body.vscode-dark .highlight .vc,
body.vscode-high-contrast .highlight .vc { color: #E06C75 }
body.vscode-dark .highlight .vg,
body.vscode-high-contrast .highlight .vg { color: #E06C75 }
body.vscode-dark .highlight .vi,
body.vscode-high-contrast .highlight .vi { color: #E06C75 }
body.vscode-dark .highlight .il,
body.vscode-high-contrast .highlight .il { color: #D19A66 }


/* ============================================================
   GITHUB-STYLE (.pl-*) HIGHLIGHT —— 浅色
   ============================================================ */

body.vscode-light .pl-c,
body.vscode-high-contrast-light .pl-c { color: #969896; }

body.vscode-light .pl-c1,
body.vscode-light .pl-mdh,
body.vscode-light .pl-mm,
body.vscode-light .pl-mp,
body.vscode-light .pl-mr,
body.vscode-light .pl-s1 .pl-v,
body.vscode-light .pl-s3,
body.vscode-light .pl-sc,
body.vscode-light .pl-sv,
body.vscode-high-contrast-light .pl-c1,
body.vscode-high-contrast-light .pl-mdh,
body.vscode-high-contrast-light .pl-mm,
body.vscode-high-contrast-light .pl-mp,
body.vscode-high-contrast-light .pl-mr,
body.vscode-high-contrast-light .pl-s1 .pl-v,
body.vscode-high-contrast-light .pl-s3,
body.vscode-high-contrast-light .pl-sc,
body.vscode-high-contrast-light .pl-sv { color: #0086b3; }

body.vscode-light .pl-e,
body.vscode-light .pl-en,
body.vscode-high-contrast-light .pl-e,
body.vscode-high-contrast-light .pl-en { color: #795da3; }

body.vscode-light .pl-s1 .pl-s2,
body.vscode-light .pl-smi,
body.vscode-light .pl-smp,
body.vscode-light .pl-stj,
body.vscode-light .pl-vo,
body.vscode-light .pl-vpf,
body.vscode-high-contrast-light .pl-s1 .pl-s2,
body.vscode-high-contrast-light .pl-smi,
body.vscode-high-contrast-light .pl-smp,
body.vscode-high-contrast-light .pl-stj,
body.vscode-high-contrast-light .pl-vo,
body.vscode-high-contrast-light .pl-vpf { color: #333; }

body.vscode-light .pl-ent,
body.vscode-high-contrast-light .pl-ent { color: #63a35c; }

body.vscode-light .pl-k,
body.vscode-light .pl-s,
body.vscode-light .pl-st,
body.vscode-high-contrast-light .pl-k,
body.vscode-high-contrast-light .pl-s,
body.vscode-high-contrast-light .pl-st { color: #a71d5d; }

body.vscode-light .pl-pds,
body.vscode-light .pl-s1,
body.vscode-light .pl-s1 .pl-pse .pl-s2,
body.vscode-light .pl-sr,
body.vscode-light .pl-sr .pl-cce,
body.vscode-light .pl-sr .pl-sra,
body.vscode-light .pl-sr .pl-sre,
body.vscode-light .pl-src,
body.vscode-light .pl-v,
body.vscode-high-contrast-light .pl-pds,
body.vscode-high-contrast-light .pl-s1,
body.vscode-high-contrast-light .pl-s1 .pl-pse .pl-s2,
body.vscode-high-contrast-light .pl-sr,
body.vscode-high-contrast-light .pl-sr .pl-cce,
body.vscode-high-contrast-light .pl-sr .pl-sra,
body.vscode-high-contrast-light .pl-sr .pl-sre,
body.vscode-high-contrast-light .pl-src,
body.vscode-high-contrast-light .pl-v { color: #df5000; }

body.vscode-light .pl-id,
body.vscode-high-contrast-light .pl-id { color: #b52a1d; }

body.vscode-light .pl-ii,
body.vscode-high-contrast-light .pl-ii { background-color: #b52a1d; color: #f8f8f8; }

body.vscode-light .pl-sr .pl-cce,
body.vscode-high-contrast-light .pl-sr .pl-cce { color: #63a35c; font-weight: bold; }

body.vscode-light .pl-ml,
body.vscode-high-contrast-light .pl-ml { color: #693a17; }

body.vscode-light .pl-mh,
body.vscode-light .pl-mh .pl-en,
body.vscode-light .pl-ms,
body.vscode-high-contrast-light .pl-mh,
body.vscode-high-contrast-light .pl-mh .pl-en,
body.vscode-high-contrast-light .pl-ms { color: #1d3e81; font-weight: bold; }

body.vscode-light .pl-mq,
body.vscode-high-contrast-light .pl-mq { color: #008080; }

body.vscode-light .pl-mi,
body.vscode-high-contrast-light .pl-mi { color: #333; font-style: italic; }

body.vscode-light .pl-mb,
body.vscode-high-contrast-light .pl-mb { color: #333; font-weight: bold; }

body.vscode-light .pl-md,
body.vscode-light .pl-mdhf,
body.vscode-high-contrast-light .pl-md,
body.vscode-high-contrast-light .pl-mdhf { background-color: #ffecec; color: #bd2c00; }

body.vscode-light .pl-mdht,
body.vscode-light .pl-mi1,
body.vscode-high-contrast-light .pl-mdht,
body.vscode-high-contrast-light .pl-mi1 { background-color: #eaffea; color: #55a532; }

body.vscode-light .pl-mdr,
body.vscode-high-contrast-light .pl-mdr { color: #795da3; font-weight: bold; }

body.vscode-light .pl-mo,
body.vscode-high-contrast-light .pl-mo { color: #1d3e81; }


/* ============================================================
   GITHUB-STYLE (.pl-*) HIGHLIGHT —— 深色 (One Dark 适配)
   ============================================================ */

body.vscode-dark .pl-c,
body.vscode-high-contrast .pl-c { color: #7f848e; }

body.vscode-dark .pl-c1,
body.vscode-dark .pl-mdh,
body.vscode-dark .pl-mm,
body.vscode-dark .pl-mp,
body.vscode-dark .pl-mr,
body.vscode-dark .pl-s1 .pl-v,
body.vscode-dark .pl-s3,
body.vscode-dark .pl-sc,
body.vscode-dark .pl-sv,
body.vscode-high-contrast .pl-c1,
body.vscode-high-contrast .pl-mdh,
body.vscode-high-contrast .pl-mm,
body.vscode-high-contrast .pl-mp,
body.vscode-high-contrast .pl-mr,
body.vscode-high-contrast .pl-s1 .pl-v,
body.vscode-high-contrast .pl-s3,
body.vscode-high-contrast .pl-sc,
body.vscode-high-contrast .pl-sv { color: #61AFEF; }

body.vscode-dark .pl-e,
body.vscode-dark .pl-en,
body.vscode-high-contrast .pl-e,
body.vscode-high-contrast .pl-en { color: #C678DD; }

body.vscode-dark .pl-s1 .pl-s2,
body.vscode-dark .pl-smi,
body.vscode-dark .pl-smp,
body.vscode-dark .pl-stj,
body.vscode-dark .pl-vo,
body.vscode-dark .pl-vpf,
body.vscode-high-contrast .pl-s1 .pl-s2,
body.vscode-high-contrast .pl-smi,
body.vscode-high-contrast .pl-smp,
body.vscode-high-contrast .pl-stj,
body.vscode-high-contrast .pl-vo,
body.vscode-high-contrast .pl-vpf { color: #abb2bf; }

body.vscode-dark .pl-ent,
body.vscode-high-contrast .pl-ent { color: #98C379; }

body.vscode-dark .pl-k,
body.vscode-dark .pl-s,
body.vscode-dark .pl-st,
body.vscode-high-contrast .pl-k,
body.vscode-high-contrast .pl-s,
body.vscode-high-contrast .pl-st { color: #C678DD; }

body.vscode-dark .pl-pds,
body.vscode-dark .pl-s1,
body.vscode-dark .pl-s1 .pl-pse .pl-s2,
body.vscode-dark .pl-sr,
body.vscode-dark .pl-sr .pl-cce,
body.vscode-dark .pl-sr .pl-sra,
body.vscode-dark .pl-sr .pl-sre,
body.vscode-dark .pl-src,
body.vscode-dark .pl-v,
body.vscode-high-contrast .pl-pds,
body.vscode-high-contrast .pl-s1,
body.vscode-high-contrast .pl-s1 .pl-pse .pl-s2,
body.vscode-high-contrast .pl-sr,
body.vscode-high-contrast .pl-sr .pl-cce,
body.vscode-high-contrast .pl-sr .pl-sra,
body.vscode-high-contrast .pl-sr .pl-sre,
body.vscode-high-contrast .pl-src,
body.vscode-high-contrast .pl-v { color: #E5C07B; }

body.vscode-dark .pl-id,
body.vscode-high-contrast .pl-id { color: #E06C75; }

body.vscode-dark .pl-ii,
body.vscode-high-contrast .pl-ii { background-color: #E06C75; color: #282c34; }

body.vscode-dark .pl-sr .pl-cce,
body.vscode-high-contrast .pl-sr .pl-cce { color: #98C379; font-weight: bold; }

body.vscode-dark .pl-ml,
body.vscode-high-contrast .pl-ml { color: #D19A66; }

body.vscode-dark .pl-mh,
body.vscode-dark .pl-mh .pl-en,
body.vscode-dark .pl-ms,
body.vscode-high-contrast .pl-mh,
body.vscode-high-contrast .pl-mh .pl-en,
body.vscode-high-contrast .pl-ms { color: #61AFEF; font-weight: bold; }

body.vscode-dark .pl-mq,
body.vscode-high-contrast .pl-mq { color: #56B6C2; }

body.vscode-dark .pl-mi,
body.vscode-high-contrast .pl-mi { color: #abb2bf; font-style: italic; }

body.vscode-dark .pl-mb,
body.vscode-high-contrast .pl-mb { color: #abb2bf; font-weight: bold; }

body.vscode-dark .pl-md,
body.vscode-dark .pl-mdhf,
body.vscode-high-contrast .pl-md,
body.vscode-high-contrast .pl-mdhf { background-color: #2d1f22; color: #E06C75; }

body.vscode-dark .pl-mdht,
body.vscode-dark .pl-mi1,
body.vscode-high-contrast .pl-mdht,
body.vscode-high-contrast .pl-mi1 { background-color: #1f2d26; color: #98C379; }

body.vscode-dark .pl-mdr,
body.vscode-high-contrast .pl-mdr { color: #C678DD; font-weight: bold; }

body.vscode-dark .pl-mo,
body.vscode-high-contrast .pl-mo { color: #61AFEF; }


/* ============================================================
   CODEMIRROR (编辑器内代码高亮 —— 仅深色 One Dark)
   ============================================================ */

.cm-s-inner .cm-variable,
.cm-s-inner .cm-operator,
.cm-s-inner .cm-property {
    color: #b8bfc6;
}

.cm-s-inner .cm-keyword {
    color: #C88FD0;
}

.cm-s-inner .cm-tag {
    color: #7DF46A;
}

.cm-s-inner .cm-attribute {
    color: #7575E4;
}

.CodeMirror div.CodeMirror-cursor {
    border-left: 1px solid #b8bfc6;
    z-index: 3;
}

.cm-s-inner .cm-string {
    color: #D26B6B;
}

.cm-s-inner .cm-comment,
.cm-s-inner.cm-comment {
    color: #DA924A;
}

.cm-s-inner .cm-header,
.cm-s-inner .cm-def,
.cm-s-inner.cm-header,
.cm-s-inner.cm-def {
    color: #8d8df0;
}

.cm-s-inner .cm-quote,
.cm-s-inner.cm-quote {
    color: #57ac57;
}

.cm-s-inner .cm-hr {
    color: #d8d5d5;
}

.cm-s-inner .cm-link {
    color: #d3d3ef;
}

.cm-s-inner .cm-negative {
    color: #d95050;
}

.cm-s-inner .cm-positive {
    color: #50e650;
}

.cm-s-inner .cm-string-2 {
    color: #f50;
}

.cm-s-inner .cm-meta,
.cm-s-inner .cm-qualifier {
    color: #b7b3b3;
}

.cm-s-inner .cm-builtin {
    color: #f3b3f8;
}

.cm-s-inner .cm-bracket {
    color: #997;
}

.cm-s-inner .cm-atom,
.cm-s-inner.cm-atom {
    color: #84B6CB;
}

.cm-s-inner .cm-number {
    color: #64AB8F;
}

.cm-s-inner .cm-variable {
    color: #b8bfc6;
}

.cm-s-inner .cm-variable-2 {
    color: #9FBAD5;
}

.cm-s-inner .cm-variable-3 {
    color: #1cc685;
}

.CodeMirror-selectedtext,
.CodeMirror-selected {
    background: #4a89dc;
    color: #fff !important;
    text-shadow: none;
}

.CodeMirror-gutters {
    border-right: none;
}
```