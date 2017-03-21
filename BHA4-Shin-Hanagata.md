# Who am I
I am studying interaction design at Yasuaki Kakehi Lab in SFC, Keio Univ, and<br> sometimes making artworks using programming/engineering & bio-phenomena.<br> Also, I sometimes paint with oil colors.<br>
[My portfolio](http://hana-folio.tumblr.com)

# My Project: Bio-Rhythm Clock
人間以外の生き物にも、リズムがあり、当然ながら人間とは異なる時間感覚を持って生きている。<br>
もちろん、私が今育てている、ブラインシュリンプと粘菌にもリズムがある。<br>
そこで、そうした生き物の生み出すノイズを含むリズムや生理現象のペースを用いて、<br>**生命的な気まぐれさを持った時計**を制作する。<br>
<br>
All living things have their own rhythms.
They are different from human being’s.<br>
My pets; brine shrimps and slime mold have also rhythms.<br>
So, using them, I will make **a capricious clock including living noises**.<br>


![brine shrimp(IMAGE)](https://image.space.rakuten.co.jp/lg01/03/0000076403/14/img71733d2cvf9leo.jpeg)
![slime mold](http://rr.img.naver.jp/mig?src=http%3A%2F%2Fnews.mynavi.jp%2Fcolumn%2Fsugaku_recipe%2F035%2Findex.iapp.jpg&twidth=300&theight=300&qlt=80&res_format=jpg&op=r)<br><br>
[brine shrimps mixing color liquid(MOVIE)](https://www.instagram.com/p/BQe6pyQB38N/?taken-by=hngt_a)<br>
<br>


# Design & Implementation


## Plan A; slime mold<br>
![slime mold ver](https://lh3.googleusercontent.com/vnDmeoe5rozoQgkgfONpozXgHE5Kt4Z6W5-VgbYr0y7vs9yFeh6c2XX-sFCJkfR-lfYWMxcfXSmAV08-gNMVrAgi6-6aUXU_5rJDUcj1kujUrRuSs5bz48ztecyWA9EaIkmyHUE-MQH7q5f_40V8P5KsW45zSH1B2NCiIPENEVMRS_237CRbMrKB-6NZuMcAE2B1BKrv4CFxwyq-SQ3EtwWT4V8UHM9iKiG0-n4_0sejOxFdu_bgTJwfS8_B0ddQfY-RiEBlur-AZApJEm5lO5auYD6m0PeuJBf4V-7z4m_CydaVxCNASBZzCRJ89V7bdTCCcDi57_ohvf6hGj9dSrTOD0GKBwiCe0wq1Fi69A9wJicGkWJR-rPNoFyj0RnyXEoOL7I3C5EKG8ybRCeQ8n1CQ9ADsWZuJGl0U1X25_TAWH1fJWkln2Rban3rQlr-Onb6Anz4d9hUGUDzDLGD3n47UOY1qnl-5aafmMBDeyDqTU8xEKx1WLqD6kkmOAOoP1YpXYw1U_eSIix8pdKnMb3OctYLSsVOgisZF-E3llLi75aMoi7i_rYBUyedUQr10O365iXBlzbU1WSkrepm61OQYnlXls8THs3sHt4Di29G3QMV-IQH=w966-h504-no)<br>
### What it is/ How to make
1. **粘菌の移動速度:1cm/hを踏まえて、円周を24cmにしたドーナツ型培地に粘菌を放つ。**<br>According to the moving speed of slime mold: 1cm/h, make doughnut shaped agar whose circumference is 24cm.<br><br>
1. **任意の地点にオートミールを配置し、粘菌を動かす。**<br>Put peaces of oatmeal at optional points, and make the slime mold move.<br><br>
1. **粘菌の動きを背後のwebcamで捉え、円周上のどの地点まで到達したかをOpenCvで認識する。**<br>Set webcam behind the agar, and capture what proportion of the circle is the point that slime mold reaches with image recognition(openframeworks/openCv).<br><br>
1. **円周を24時間と捉え、到達地点の円周に対する割合×24時間として、表示する時刻を決定する。**<br>Regarding 24cm circumference as 24 hours, Decide the time as above propotion × 24 hours.<br><br>
<br>
->気まぐれ時計の出来上がり!<br>
->Finish to make a capricious clock! 

## Plan B; brine shrimp(こっちはやらないかも)
![brine shrimp clock]( https://lh3.googleusercontent.com/9OsOkvd55EtgcfsHnjeuF1JkyKZJDXZgidgflznRupUP691GWxd5tf6mVkMZy4NBy-6gyCKgzbH-NnOZDUd6JriI09gQeyVrzNcfErs59W8nzTsCXcFp-keKuaBFu6zvhEheCQqkCt1-BWWse2KSTVBe6Bd-kOV43i862Iz0J6XZF8HVd4Z1Pb9h5ko50oXivoVlALoG6mcYa0bWttRzB24QJYJvYlpND7wOhMRtp7IHNR9kSLIKOIkUCHpaLMRWoOP-VkeLs3IWlBDnZ-hrVdVe513_5O9mxGa686W8BxPi7NSuAHY2_j4BWSU8ltqa6eEkPhvnBz02gAg4LG9WcP3OnL-m3I18s52Sl2da2-W9OpVhpBMVmFt9ELBhuaOF5PFRhJXP8i5FseQ6l-5HxSLvjAOdO28uC_IB8rjREYpmyJI3kTQhgzrU-6infaG911JiVfMeqXT3kqimaB94A7QlSQzcqdoO4HxMRyPb0XQYfEt9TLFxHqFmal25fK7P5HoBiK35lUOl8g6e6LBl-WBWE2_QP0Ml9wjJIPAqzyfanj32ZCNcWjxDqJCM_z4Ggw7LkulzMqyKXSRuxRLTJMzJs3VLAhqjZ2s4F6bkJm4H336p=w377-h403-no )

# Usage & Application
(基本的にplanAについて書く)<br>
この時計をもとに暮らしてみると、粘菌に基づいたペースで生活を送ることになる。<br>
 **粘菌の気まぐれで、1時間や、1日が伸び縮みする。** 元気がなければゆっくり進み、お腹が空けばすぐに時間が経つだろう。<br>
粘菌ベイスドライフ。<br>
<br>
オートミールに粘菌が到達した時に自分も食事する生活を送ってみるのも良いかもしれない。１オートミールあたり200カロリーなどと決めて、食事をして、食べたら、次のオートミールをおく。これで、粘菌の食事とあなたの食事のバイオリズムがリンクした生活の出来上がり。<br>
この生活を送ったら何を感じるだろうか。<br>
<br>
**他にはどんな使い方があるだろうか？<br>**
**みんなと議論したいです！<br>**
<br>
<br>
(Basically, I write about Plan A)<br>
If you live with this clock, your daily life will be based on the slime mold.<br>
**Caprice of the slime mold causes that hour/day spread/shrink.**<br>
If they are not fine, time will go slowly, and if they are hungry, time will go fast.<br>
That is Slime mold Based Life!<br>
<br>
It is maybe also good life that when the slime mold reaches oatmeal, you also have meal.<br>
For example, you decide 200kcal per 1 peace of oatmeal, and you put a next peace after your meal.<br>
So, you finished to make the life linked your meal with slime mold link!<br>
What do you feel while/after such life?<br>
<br>
**Anything else, What way to use is there?<br>**
**I wanna discuss with everyone!<br>**