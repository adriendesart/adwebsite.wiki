For the home page of the website, i decide to create a parallax. Each section of the parallax present a part of the site.

Parallax is built like this : 

```
HTML
<section class="parallax" id="parallax1">
   <div>Swiping text</div>
</section>
<section class="fixedBlock">
</section>
<section class="parallax" id="parallax2">
   <div>Swiping text</div>
</section>

CSS
.parallax{
    background-attachment: fixed;
    background-position: center;
    background-repeat: no-repeat;
    background-size: cover;
}
#parallax1{
    background-image: url(./img/blablu.JPG);
}
#parallax2{
    background-image: url(./img/blebli.JPG);
}
```