# How to adapt uk-compare to your edition
You need to include ukkonen.js, html\_strip.js and optionally synchro\_scroll.js, which can be 
found in the bin directory, in your HTML &lt;head&gt; element:

    <script src="html_strip.js"></script>
    <script type="module" src="ukkonen.js"></script>
    <script src="synchro_scroll.js"></script>

In the body of your page you will need two &lt;div&gt; elements to hold the left and right sides of 
the comparison. Give them IDs so you can fetch their HTML contents:

    let lhs_html = de_entify(document.getElementById("lhs_body").innerHTML);
    let rhs_html = de_entify(document.getElementById("rhs_body").innerHTML);

The de-entify routine reduces all HTML entitites to their character 
equivalents. Otherwise the offsets computed by uk-compare will be put 
out of alignment. Now strip the HTML of its tags:

    let lhs_text = html_strip(lhs_html);
    let rhs_text = html_strip(rhs_html);

You can put the HTML tags back later since you still have the original HTML.
For now, uk-compare really needs the see the text devoid of its markup.

    similarities = calc_alignments(lhs_text,rhs_text);

similarities is an array of aligments computed by the algorithm. 
Now we add them to the original HTML:

    lhs_html = html_add_diffs(similarities,lhs_html,1);
    rhs_html = html_add_diffs(similarities,rhs_html,2);

The 1 and 2 parameters control whether to compute for the left (1) or 
right (2) sides.

Next, fit the recomputed HTML back into the two elements from 
whence they came:

    document.getElementById("lhs_body").innerHTML = lhs_html;
    document.getElementById("rhs_body").innerHTML = rhs_html;

Finally, if you want the synchro-scrolling turned on, you will need to build the scroll-tables:

    synchro_scroller.build_scroll_tables("lhs_body","rhs_body");

## The rest
Selecting which versions to compare and when to activate the 
comparison is left as an exercise for the reader.
