Jquery, when we first touched it, was probably the scariest and most nonsensical thing I had ever seen.  Since then, it has become something between a best friend and a translator for its long winded cousin called JavaScript.  The best feature for me, was definitely the JQuery $ selector.  In vanilla JS there were a multitude of selectors in order to find or obtain the item you were looking for in your html including getElementBy and querySelector.  Jquery made all that simple in that it figures out exactly what you want with a single simplified selector. For example, if I wanted to grab the <h1> element in this html snippet:

<div>
  <h1 class="bug" id="not-food"></h1>
</div>

I could, in vanilla JS, get the <h1> by calling getElementByTagName("h1"), getElementById("not-food"), getElementByClass("bug"), or even querySelector(".bug").  There are so many methods, but each would have its own drawback or require additional code to select more than one of the type you are looking for.

With JQuery, the selection method is simple.  If I want the <h1> element, I simply write $("h1").  It really was a revelation to me that JQuery could simplify the JavaScript so much, and while to me the $ selector was a prime example, the simplicity offered by JQuery is the case across most of the JavaScript I have seen thus far.