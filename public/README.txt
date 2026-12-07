THE CAT CLUB - A Digital Community for Cat Lovers
=================================================

A six-page, fully responsive website built with HTML5 and CSS3 ONLY.
No JavaScript is used anywhere: every interaction is pure CSS.

PAGES
-----
  index.html          Home - hero, featured breeds, personalities, gallery preview, flip-card facts, call to action
  breeds.html         Cat Breeds - 8 breed cards with origin, physical traits, temperament + comparison table
  personalities.html  Cat Personalities - 6 personality types with CSS-only tabs
  gallery.html        Cat Gallery - CSS Grid gallery, category filters and a :target lightbox
  care.html           Cat Care & Facts - accordion, tabs, CSS-counter checklist, body language, facts
  about.html          About Us - story timeline, mission, contact section and image credits

FOLDER STRUCTURE
----------------
  public/
    *.html              the six pages
    css/style.css       the single shared stylesheet
    images/
      breeds/           breed photographs
      personalities/    personality photographs
      gallery/          gallery photographs
      homepage/         hero / call-to-action photographs
      general/          care and about-page photographs
    README.txt

The logo is drawn entirely with CSS (no image file needed).
Icons come from the free Font Awesome 6 icon font, loaded as a CSS stylesheet
from cdnjs (no JavaScript). An internet connection is needed for icons and fonts.

CSS-ONLY FEATURES
-----------------
  1.  Animated hero (fade-up text, morphing blob frame, floating cards)
  2.  Hover animations on breed cards (lift, image zoom, shine sweep, animated meters)
  3.  Image zoom + text overlays in the gallery
  4.  Navigation dropdowns (:hover and :focus-within)
  5.  Accordion (<details>/<summary> styled with CSS)
  6.  Tabs and filters (hidden radio buttons + :checked + sibling selectors)
  7.  Animated buttons (sliding fill + arrow)
  8.  Responsive navigation: on screens up to 960px the navbar becomes a
      slide-in sidebar menu powered by the checkbox hack (no hover needed)
  9.  Lightbox with previous/next/close using the :target pseudo-class
  10. Flip cards (3D transforms), CSS counters checklist, form validation styling
  11. Smooth transitions everywhere + prefers-reduced-motion support

HOW TO VIEW
-----------
Open public/index.html in any modern browser. No build step or server is required.

IMAGE CREDITS
-------------
All photographs were downloaded from Wikimedia Commons and are used under the
licence listed for each one (Creative Commons, CC0, GFDL or public domain).
Licences such as CC BY and CC BY-SA require attribution, which is given below
and on the About page (about.html#credits).

- images/breeds/bengal.jpg
    Title:   Paintedcats Red Star standing.jpg
    Author:  User:Lightburst
    License: CC BY-SA 4.0
    Source:  https://commons.wikimedia.org/wiki/File:Paintedcats_Red_Star_standing.jpg
- images/breeds/british-shorthair.jpg
    Title:   Mystica from British Empire Cattery.jpg
    Author:  BritishEmpire
    License: CC BY-SA 3.0
    Source:  https://commons.wikimedia.org/wiki/File:Mystica_from_British_Empire_Cattery.jpg
- images/breeds/maine-coon.jpg
    Title:   Mâle Black Silver Blotched Tabby.jpeg
    Author:  See source page
    License: CC BY-SA 4.0
    Source:  https://commons.wikimedia.org/wiki/File:M%C3%A2le_Black_Silver_Blotched_Tabby.jpeg
- images/breeds/persian.jpg
    Title:   Persialainen.jpg
    Author:  The original uploader was Lajoma at Finnish Wikipedia.
    License: CC BY-SA 3.0
    Source:  https://commons.wikimedia.org/wiki/File:Persialainen.jpg
- images/breeds/ragdoll.jpg
    Title:   Ragdoll from Gatil Ragbelas.jpg
    Author:  Simone Johnsson
    License: CC BY-SA 2.0
    Source:  https://commons.wikimedia.org/wiki/File:Ragdoll_from_Gatil_Ragbelas.jpg
- images/breeds/scottish-fold.jpg
    Title:   Scottish Fold - CFF cat show Heinola 2008-05-03 IMG 7882.JPG
    Author:  Heikki Siltala
    License: CC BY 3.0
    Source:  https://commons.wikimedia.org/wiki/File:Scottish_Fold_-_CFF_cat_show_Heinola_2008-05-03_IMG_7882.JPG
- images/breeds/siamese.jpg
    Title:   Siamese cat Vaillante.JPG
    Author:  Meekahoo
    License: CC BY-SA 3.0
    Source:  https://commons.wikimedia.org/wiki/File:Siamese_cat_Vaillante.JPG
- images/breeds/sphynx.jpg
    Title:   Sphynx - cat. img 031.jpg
    Author:  Dmitry Makeev
    License: CC BY-SA 4.0
    Source:  https://commons.wikimedia.org/wiki/File:Sphynx_-_cat._img_031.jpg
- images/gallery/breed-abyssinian.jpg
    Title:   Abyssin.jpg
    Author:  Desaix83, d'après le travail de Martin Bahmann
    License: CC BY-SA 3.0
    Source:  https://commons.wikimedia.org/wiki/File:Abyssin.jpg
- images/gallery/breed-british-tricolor.jpg
    Title:   British Shorthair tricolore.jpg
    Author:  Pascal
    License: CC BY-SA 3.0
    Source:  https://commons.wikimedia.org/wiki/File:British_Shorthair_tricolore.jpg
- images/gallery/breed-calico-black.jpg
    Title:   Taiwanese Dominantly Black Calico Cat.jpg
    Author:  Lepke99
    License: CC BY 4.0
    Source:  https://commons.wikimedia.org/wiki/File:Taiwanese_Dominantly_Black_Calico_Cat.jpg
- images/gallery/breed-siamese-blue.jpg
    Title:   Siam blue point.jpg
    Author:  Valerius Geng
    License: CC BY-SA 3.0
    Source:  https://commons.wikimedia.org/wiki/File:Siam_blue_point.jpg
- images/gallery/fluffy-calico.jpg
    Title:   CalicoCat.jpg
    Author:  Ellisn95
    License: CC BY-SA 4.0
    Source:  https://commons.wikimedia.org/wiki/File:CalicoCat.jpg
- images/gallery/fluffy-ragdoll-young.jpg
    Title:   Juvenile Ragdoll.jpg
    Author:  Leijurv
    License: CC BY-SA 4.0
    Source:  https://commons.wikimedia.org/wiki/File:Juvenile_Ragdoll.jpg
- images/gallery/fluffy-ragdoll.jpg
    Title:   Ragdoll Kater, drei Jahre alt, RAG n 21 seal-tabby-colourpoint, Januar 2015.JPG
    Author:  BlackIceNRW
    License: CC BY-SA 3.0
    Source:  https://commons.wikimedia.org/wiki/File:Ragdoll_Kater,_drei_Jahre_alt,_RAG_n_21_seal-tabby-colourpoint,_Januar_2015.JPG
- images/gallery/funny-catnip.jpg
    Title:   Catnip-effects.jpg
    Author:  Montrealais
    License: CC BY-SA 2.5
    Source:  https://commons.wikimedia.org/wiki/File:Catnip-effects.jpg
- images/gallery/funny-not-pleased.jpg
    Title:   Not Pleased.jpg
    Author:  Tony Alter
    License: CC BY 2.0
    Source:  https://commons.wikimedia.org/wiki/File:Not_Pleased.jpg
- images/gallery/funny-surprised.jpg
    Title:   Surprised cat.jpg
    Author:  TOBERTZ CHAVEZ
    License: CC BY 2.0
    Source:  https://commons.wikimedia.org/wiki/File:Surprised_cat.jpg
- images/gallery/kitten-bear.jpg
    Title:   Bear the kitten with "airplane ears".jpg
    Author:  Shoutout kakapo
    License: CC BY-SA 4.0
    Source:  https://commons.wikimedia.org/wiki/File:Bear_the_kitten_with_%22airplane_ears%22.jpg
- images/gallery/kitten-sfspca.jpg
    Title:   SFSPCA Kitten.jpg
    Author:  Nancy Wong
    License: CC BY-SA 4.0
    Source:  https://commons.wikimedia.org/wiki/File:SFSPCA_Kitten.jpg
- images/gallery/kitten-tuxedo.jpg
    Title:   Tuxedo kitten.jpg
    Author:  TimVickers at English Wikipedia
    License: Public domain
    Source:  https://commons.wikimedia.org/wiki/File:Tuxedo_kitten.jpg
- images/gallery/kittens-resting.jpg
    Title:   Kittens resting close together for warmth and security.jpg
    Author:  Kitten Goes Meow
    License: CC0
    Source:  https://commons.wikimedia.org/wiki/File:Kittens_resting_close_together_for_warmth_and_security.jpg
- images/gallery/play-basket.jpg
    Title:   Abby playing in basket.jpg
    Author:  Lauraprl
    License: CC BY-SA 3.0
    Source:  https://commons.wikimedia.org/wiki/File:Abby_playing_in_basket.jpg
- images/gallery/play-fight.jpg
    Title:   Catplay-fight.JPG
    Author:  Ganesha1 at English Wikipedia
    License: Public domain
    Source:  https://commons.wikimedia.org/wiki/File:Catplay-fight.JPG
- images/gallery/play-mouse.jpg
    Title:   CAT-attacking toy mouse.jpg
    Author:  Nancy Wong
    License: CC BY-SA 4.0
    Source:  https://commons.wikimedia.org/wiki/File:CAT-attacking_toy_mouse.jpg
- images/gallery/sleep-loaf.jpg
    Title:   Cute cat in loaf position.jpg
    Author:  EvanS on en.wikipedia and on Wikimedia Commons.
    License: CC BY-SA 4.0
    Source:  https://commons.wikimedia.org/wiki/File:Cute_cat_in_loaf_position.jpg
- images/gallery/sleep-loafing.jpg
    Title:   Loafing Cat.jpg
    Author:  Percycat13
    License: CC BY-SA 4.0
    Source:  https://commons.wikimedia.org/wiki/File:Loafing_Cat.jpg
- images/gallery/sleep-yawn.jpg
    Title:   Tabby cat-yawning-01.jpg
    Author:  Hisashi
    License: CC BY-SA 2.0
    Source:  https://commons.wikimedia.org/wiki/File:Tabby_cat-yawning-01.jpg
- images/general/communicating.jpg
    Title:   Cats Jip and Noah communicating 28022008(004).jpg
    Author:  Cornetho
    License: Public domain
    Source:  https://commons.wikimedia.org/wiki/File:Cats_Jip_and_Noah_communicating_28022008(004).jpg
- images/general/eyes.jpg
    Title:   Olhos de um gato-3.jpg
    Author:  Olhos_de_um_gato-2.jpg: *Olhos_de_um_gato.jpg: Mark Sebastian from San Jose derivative work: Tm (talk) derivative work: TimVickers (talk)
    License: CC BY-SA 2.0
    Source:  https://commons.wikimedia.org/wiki/File:Olhos_de_um_gato-3.jpg
- images/general/feeding.jpg
    Title:   Cat Eating Catgrass.jpg
    Author:  LisaSympson
    License: CC BY-SA 3.0
    Source:  https://commons.wikimedia.org/wiki/File:Cat_Eating_Catgrass.jpg
- images/general/scratching.jpg
    Title:   Corrugated fiberboard scratch pad with cat.jpg
    Author:  Arria Belli
    License: CC BY-SA 2.0
    Source:  https://commons.wikimedia.org/wiki/File:Corrugated_fiberboard_scratch_pad_with_cat.jpg
- images/general/tabby-profile.jpg
    Title:   Mackerel tabby profile.jpg
    Author:  Worrydream
    License: CC BY-SA 4.0
    Source:  https://commons.wikimedia.org/wiki/File:Mackerel_tabby_profile.jpg
- images/homepage/about-cuddle.jpg
    Title:   Two orange tabby cats greeting by rubbing-Hisashi-01.jpg
    Author:  Hisashi from Japan
    License: CC BY-SA 2.0
    Source:  https://commons.wikimedia.org/wiki/File:Two_orange_tabby_cats_greeting_by_rubbing-Hisashi-01.jpg
- images/homepage/cta.jpg
    Title:   Felis catus-cat on snow.jpg
    Author:  Von.grzanka
    License: CC BY-SA 3.0
    Source:  https://commons.wikimedia.org/wiki/File:Felis_catus-cat_on_snow.jpg
- images/homepage/hero.jpg
    Title:   Domestic Cat Face Shot.jpg
    Author:  Augustus Binu : flickr
    License: CC BY-SA 3.0
    Source:  https://commons.wikimedia.org/wiki/File:Domestic_Cat_Face_Shot.jpg
- images/personalities/affectionate.jpg
    Title:   Cat Cuddle Grey Brown.jpg
    Author:  UnicornPrince
    License: CC BY-SA 4.0
    Source:  https://commons.wikimedia.org/wiki/File:Cat_Cuddle_Grey_Brown.jpg
- images/personalities/curious.jpg
    Title:   Cat in tree03.jpg
    Author:  fir0002 flagstaffotos [at] gmail.com Canon 20D + Canon 70-200mm f/2.8 L
    License: GFDL 1.2
    Source:  https://commons.wikimedia.org/wiki/File:Cat_in_tree03.jpg
- images/personalities/independent.jpg
    Title:   Orange tabby cat sitting on fallen leaves-Hisashi-01A.jpg
    Author:  Orange_tabby_cat_sitting_on_fallen_leaves-Hisashi-01.jpg: Hisashi from Japan derivative work: Caspian blue
    License: CC BY-SA 2.0
    Source:  https://commons.wikimedia.org/wiki/File:Orange_tabby_cat_sitting_on_fallen_leaves-Hisashi-01A.jpg
- images/personalities/mischievous.jpg
    Title:   Cat in a box 3.jpg
    Author:  Catboy69
    License: CC0
    Source:  https://commons.wikimedia.org/wiki/File:Cat_in_a_box_3.jpg
- images/personalities/playful.jpg
    Title:   Kitten playing with a ball (30052653846).jpg
    Author:  Raita Futo from Tokyo, Japan
    License: CC BY 2.0
    Source:  https://commons.wikimedia.org/wiki/File:Kitten_playing_with_a_ball_(30052653846).jpg
- images/personalities/sleepy.jpg
    Title:   Cat yawning Pixabay.jpg
    Author:  Jonathan Sautter
    License: CC0
    Source:  https://commons.wikimedia.org/wiki/File:Cat_yawning_Pixabay.jpg
