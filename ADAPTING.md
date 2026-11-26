# How to adapt to your edition
You only need to create a page displaying two versions of your work. 
Give them IDs so you can fetch their HTML contents:

    let lhs_html = de_entify(document.getElementById("lhs_body").innerHTML);
    let rhs_html = de_entify(document.getElementById("rhs_body").innerHTML);

The de-entify routine reduces all HTML entitites to their character 
equivlents. Otherwise the offsets computed by the uk-compare will be put 
out of whack. Now strip the HTML of its tags:

    let lhs_text = html_strip(lhs_html);
    let rhs_text = html_strip(rhs_html);

You can put the HTML tags back later since you still have the original HTML.
For now, uk-compare really needs the see the text devoid of its markup.

    similarities = calc_alignments(lhs_text,rhs_text);

similarities is an array of aligments computed by the algorithm. 
Now we add them to the original HTML:

    lhs_html = html_add_diffs(similarities,lhs_html,1);
    rhs_html = html_add_diffs(similarities,rhs_html,2);

Finally, fit the recomputed HTML back into the two elements they came from:

    document.getElementById("lhs_body").innerHTML = lhs_html;
    document.getElementById("rhs_body").innerHTML = rhs_html;

The rest: selecting which versions to compare and when to activate the 
comparison is left as an exercise for the reader.
