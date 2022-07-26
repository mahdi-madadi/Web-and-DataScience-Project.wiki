
# Netflix Movies and TV Shows

# About this Dataset: 
## Netflix is one of the most popular media and video streaming platforms. They have over 8000 movies or tv shows available on their platform, as of mid-2021, they have over 200M Subscribers globaly. This tabular dataset consists of listings of all the movies and tv shows available on Netflix, along with details such as - cast, directors, rating, release year, duration, etc.

# Features Informations
### shows_id -----------> Unique ID for every Movie/ Tv Show
### type -------------------> Identifier - A movie or TV Show
### title --------------------> Title of the Movie / Tv Show
### director --------------> Director of the Movie
### cast -------------------> Actors involved in the Movie / Tv Show
### country --------------> Country where the Movie / Tv Show was produced
### date_added --------> Date it was added on Netflix
### release_year ------> Actual Release year of the Movie / Tv Show
### rating ----------------> TV Rating of the Movie / Tv Show
### duration ------------> Total Duration - in minutes or number of seasons
### listed_in ------------> The Genere of the movie and tv show
### description --------> The story which movie is about


# Interesting Task Ideas for This Dataset
## 1. Understanding what content is available in different countries
## 2. Does Netflix have more focus on TV Shows than movies in recent years?


```python
# libraries for data cleaning and visualiziation
import pandas as pd
import numpy as np
import os
import statistics
import matplotlib.pyplot as plt
import seaborn as sns

# Load Libraries for decision tree classifier
from sklearn.tree import DecisionTreeClassifier
from sklearn.model_selection import train_test_split
from sklearn.metrics import accuracy_score
```


```python
movies = pd.read_csv("dataset/netflix_titles.csv")
movies
```




<div>
<style scoped>
    .dataframe tbody tr th:only-of-type {
        vertical-align: middle;
    }

    .dataframe tbody tr th {
        vertical-align: top;
    }

    .dataframe thead th {
        text-align: right;
    }
</style>
<table border="1" class="dataframe">
  <thead>
    <tr style="text-align: right;">
      <th></th>
      <th>show_id</th>
      <th>type</th>
      <th>title</th>
      <th>director</th>
      <th>cast</th>
      <th>country</th>
      <th>date_added</th>
      <th>release_year</th>
      <th>rating</th>
      <th>duration</th>
      <th>listed_in</th>
      <th>description</th>
    </tr>
  </thead>
  <tbody>
    <tr>
      <th>0</th>
      <td>s1</td>
      <td>Movie</td>
      <td>Dick Johnson Is Dead</td>
      <td>Kirsten Johnson</td>
      <td>NaN</td>
      <td>United States</td>
      <td>September 25, 2021</td>
      <td>2020</td>
      <td>PG-13</td>
      <td>90 min</td>
      <td>Documentaries</td>
      <td>As her father nears the end of his life, filmm...</td>
    </tr>
    <tr>
      <th>1</th>
      <td>s2</td>
      <td>TV Show</td>
      <td>Blood &amp; Water</td>
      <td>NaN</td>
      <td>Ama Qamata, Khosi Ngema, Gail Mabalane, Thaban...</td>
      <td>South Africa</td>
      <td>September 24, 2021</td>
      <td>2021</td>
      <td>TV-MA</td>
      <td>2 Seasons</td>
      <td>International TV Shows, TV Dramas, TV Mysteries</td>
      <td>After crossing paths at a party, a Cape Town t...</td>
    </tr>
    <tr>
      <th>2</th>
      <td>s3</td>
      <td>TV Show</td>
      <td>Ganglands</td>
      <td>Julien Leclercq</td>
      <td>Sami Bouajila, Tracy Gotoas, Samuel Jouy, Nabi...</td>
      <td>NaN</td>
      <td>September 24, 2021</td>
      <td>2021</td>
      <td>TV-MA</td>
      <td>1 Season</td>
      <td>Crime TV Shows, International TV Shows, TV Act...</td>
      <td>To protect his family from a powerful drug lor...</td>
    </tr>
    <tr>
      <th>3</th>
      <td>s4</td>
      <td>TV Show</td>
      <td>Jailbirds New Orleans</td>
      <td>NaN</td>
      <td>NaN</td>
      <td>NaN</td>
      <td>September 24, 2021</td>
      <td>2021</td>
      <td>TV-MA</td>
      <td>1 Season</td>
      <td>Docuseries, Reality TV</td>
      <td>Feuds, flirtations and toilet talk go down amo...</td>
    </tr>
    <tr>
      <th>4</th>
      <td>s5</td>
      <td>TV Show</td>
      <td>Kota Factory</td>
      <td>NaN</td>
      <td>Mayur More, Jitendra Kumar, Ranjan Raj, Alam K...</td>
      <td>India</td>
      <td>September 24, 2021</td>
      <td>2021</td>
      <td>TV-MA</td>
      <td>2 Seasons</td>
      <td>International TV Shows, Romantic TV Shows, TV ...</td>
      <td>In a city of coaching centers known to train I...</td>
    </tr>
    <tr>
      <th>5</th>
      <td>s6</td>
      <td>TV Show</td>
      <td>Midnight Mass</td>
      <td>Mike Flanagan</td>
      <td>Kate Siegel, Zach Gilford, Hamish Linklater, H...</td>
      <td>NaN</td>
      <td>September 24, 2021</td>
      <td>2021</td>
      <td>TV-MA</td>
      <td>1 Season</td>
      <td>TV Dramas, TV Horror, TV Mysteries</td>
      <td>The arrival of a charismatic young priest brin...</td>
    </tr>
    <tr>
      <th>6</th>
      <td>s7</td>
      <td>Movie</td>
      <td>My Little Pony: A New Generation</td>
      <td>Robert Cullen, José Luis Ucha</td>
      <td>Vanessa Hudgens, Kimiko Glenn, James Marsden, ...</td>
      <td>NaN</td>
      <td>September 24, 2021</td>
      <td>2021</td>
      <td>PG</td>
      <td>91 min</td>
      <td>Children &amp; Family Movies</td>
      <td>Equestria's divided. But a bright-eyed hero be...</td>
    </tr>
    <tr>
      <th>7</th>
      <td>s8</td>
      <td>Movie</td>
      <td>Sankofa</td>
      <td>Haile Gerima</td>
      <td>Kofi Ghanaba, Oyafunmike Ogunlano, Alexandra D...</td>
      <td>United States, Ghana, Burkina Faso, United Kin...</td>
      <td>September 24, 2021</td>
      <td>1993</td>
      <td>TV-MA</td>
      <td>125 min</td>
      <td>Dramas, Independent Movies, International Movies</td>
      <td>On a photo shoot in Ghana, an American model s...</td>
    </tr>
    <tr>
      <th>8</th>
      <td>s9</td>
      <td>TV Show</td>
      <td>The Great British Baking Show</td>
      <td>Andy Devonshire</td>
      <td>Mel Giedroyc, Sue Perkins, Mary Berry, Paul Ho...</td>
      <td>United Kingdom</td>
      <td>September 24, 2021</td>
      <td>2021</td>
      <td>TV-14</td>
      <td>9 Seasons</td>
      <td>British TV Shows, Reality TV</td>
      <td>A talented batch of amateur bakers face off in...</td>
    </tr>
    <tr>
      <th>9</th>
      <td>s10</td>
      <td>Movie</td>
      <td>The Starling</td>
      <td>Theodore Melfi</td>
      <td>Melissa McCarthy, Chris O'Dowd, Kevin Kline, T...</td>
      <td>United States</td>
      <td>September 24, 2021</td>
      <td>2021</td>
      <td>PG-13</td>
      <td>104 min</td>
      <td>Comedies, Dramas</td>
      <td>A woman adjusting to life after a loss contend...</td>
    </tr>
    <tr>
      <th>10</th>
      <td>s11</td>
      <td>TV Show</td>
      <td>Vendetta: Truth, Lies and The Mafia</td>
      <td>NaN</td>
      <td>NaN</td>
      <td>NaN</td>
      <td>September 24, 2021</td>
      <td>2021</td>
      <td>TV-MA</td>
      <td>1 Season</td>
      <td>Crime TV Shows, Docuseries, International TV S...</td>
      <td>Sicily boasts a bold "Anti-Mafia" coalition. B...</td>
    </tr>
    <tr>
      <th>11</th>
      <td>s12</td>
      <td>TV Show</td>
      <td>Bangkok Breaking</td>
      <td>Kongkiat Komesiri</td>
      <td>Sukollawat Kanarot, Sushar Manaying, Pavarit M...</td>
      <td>NaN</td>
      <td>September 23, 2021</td>
      <td>2021</td>
      <td>TV-MA</td>
      <td>1 Season</td>
      <td>Crime TV Shows, International TV Shows, TV Act...</td>
      <td>Struggling to earn a living in Bangkok, a man ...</td>
    </tr>
    <tr>
      <th>12</th>
      <td>s13</td>
      <td>Movie</td>
      <td>Je Suis Karl</td>
      <td>Christian Schwochow</td>
      <td>Luna Wedler, Jannis Niewöhner, Milan Peschel, ...</td>
      <td>Germany, Czech Republic</td>
      <td>September 23, 2021</td>
      <td>2021</td>
      <td>TV-MA</td>
      <td>127 min</td>
      <td>Dramas, International Movies</td>
      <td>After most of her family is murdered in a terr...</td>
    </tr>
    <tr>
      <th>13</th>
      <td>s14</td>
      <td>Movie</td>
      <td>Confessions of an Invisible Girl</td>
      <td>Bruno Garotti</td>
      <td>Klara Castanho, Lucca Picon, Júlia Gomes, Marc...</td>
      <td>NaN</td>
      <td>September 22, 2021</td>
      <td>2021</td>
      <td>TV-PG</td>
      <td>91 min</td>
      <td>Children &amp; Family Movies, Comedies</td>
      <td>When the clever but socially-awkward Tetê join...</td>
    </tr>
    <tr>
      <th>14</th>
      <td>s15</td>
      <td>TV Show</td>
      <td>Crime Stories: India Detectives</td>
      <td>NaN</td>
      <td>NaN</td>
      <td>NaN</td>
      <td>September 22, 2021</td>
      <td>2021</td>
      <td>TV-MA</td>
      <td>1 Season</td>
      <td>British TV Shows, Crime TV Shows, Docuseries</td>
      <td>Cameras following Bengaluru police on the job ...</td>
    </tr>
    <tr>
      <th>15</th>
      <td>s16</td>
      <td>TV Show</td>
      <td>Dear White People</td>
      <td>NaN</td>
      <td>Logan Browning, Brandon P. Bell, DeRon Horton,...</td>
      <td>United States</td>
      <td>September 22, 2021</td>
      <td>2021</td>
      <td>TV-MA</td>
      <td>4 Seasons</td>
      <td>TV Comedies, TV Dramas</td>
      <td>Students of color navigate the daily slights a...</td>
    </tr>
    <tr>
      <th>16</th>
      <td>s17</td>
      <td>Movie</td>
      <td>Europe's Most Dangerous Man: Otto Skorzeny in ...</td>
      <td>Pedro de Echave García, Pablo Azorín Williams</td>
      <td>NaN</td>
      <td>NaN</td>
      <td>September 22, 2021</td>
      <td>2020</td>
      <td>TV-MA</td>
      <td>67 min</td>
      <td>Documentaries, International Movies</td>
      <td>Declassified documents reveal the post-WWII li...</td>
    </tr>
    <tr>
      <th>17</th>
      <td>s18</td>
      <td>TV Show</td>
      <td>Falsa identidad</td>
      <td>NaN</td>
      <td>Luis Ernesto Franco, Camila Sodi, Sergio Goyri...</td>
      <td>Mexico</td>
      <td>September 22, 2021</td>
      <td>2020</td>
      <td>TV-MA</td>
      <td>2 Seasons</td>
      <td>Crime TV Shows, Spanish-Language TV Shows, TV ...</td>
      <td>Strangers Diego and Isabel flee their home in ...</td>
    </tr>
    <tr>
      <th>18</th>
      <td>s19</td>
      <td>Movie</td>
      <td>Intrusion</td>
      <td>Adam Salky</td>
      <td>Freida Pinto, Logan Marshall-Green, Robert Joh...</td>
      <td>NaN</td>
      <td>September 22, 2021</td>
      <td>2021</td>
      <td>TV-14</td>
      <td>94 min</td>
      <td>Thrillers</td>
      <td>After a deadly home invasion at a couple’s new...</td>
    </tr>
    <tr>
      <th>19</th>
      <td>s20</td>
      <td>TV Show</td>
      <td>Jaguar</td>
      <td>NaN</td>
      <td>Blanca Suárez, Iván Marcos, Óscar Casas, Adriá...</td>
      <td>NaN</td>
      <td>September 22, 2021</td>
      <td>2021</td>
      <td>TV-MA</td>
      <td>1 Season</td>
      <td>International TV Shows, Spanish-Language TV Sh...</td>
      <td>In the 1960s, a Holocaust survivor joins a gro...</td>
    </tr>
    <tr>
      <th>20</th>
      <td>s21</td>
      <td>TV Show</td>
      <td>Monsters Inside: The 24 Faces of Billy Milligan</td>
      <td>Olivier Megaton</td>
      <td>NaN</td>
      <td>NaN</td>
      <td>September 22, 2021</td>
      <td>2021</td>
      <td>TV-14</td>
      <td>1 Season</td>
      <td>Crime TV Shows, Docuseries, International TV S...</td>
      <td>In the late 1970s, an accused serial rapist cl...</td>
    </tr>
    <tr>
      <th>21</th>
      <td>s22</td>
      <td>TV Show</td>
      <td>Resurrection: Ertugrul</td>
      <td>NaN</td>
      <td>Engin Altan Düzyatan, Serdar Gökhan, Hülya Dar...</td>
      <td>Turkey</td>
      <td>September 22, 2021</td>
      <td>2018</td>
      <td>TV-14</td>
      <td>5 Seasons</td>
      <td>International TV Shows, TV Action &amp; Adventure,...</td>
      <td>When a good deed unwittingly endangers his cla...</td>
    </tr>
    <tr>
      <th>22</th>
      <td>s23</td>
      <td>Movie</td>
      <td>Avvai Shanmughi</td>
      <td>K.S. Ravikumar</td>
      <td>Kamal Hassan, Meena, Gemini Ganesan, Heera Raj...</td>
      <td>NaN</td>
      <td>September 21, 2021</td>
      <td>1996</td>
      <td>TV-PG</td>
      <td>161 min</td>
      <td>Comedies, International Movies</td>
      <td>Newly divorced and denied visitation rights wi...</td>
    </tr>
    <tr>
      <th>23</th>
      <td>s24</td>
      <td>Movie</td>
      <td>Go! Go! Cory Carson: Chrissy Takes the Wheel</td>
      <td>Alex Woo, Stanley Moore</td>
      <td>Maisie Benson, Paul Killam, Kerry Gudjohnsen, ...</td>
      <td>NaN</td>
      <td>September 21, 2021</td>
      <td>2021</td>
      <td>TV-Y</td>
      <td>61 min</td>
      <td>Children &amp; Family Movies</td>
      <td>From arcade games to sled days and hiccup cure...</td>
    </tr>
    <tr>
      <th>24</th>
      <td>s25</td>
      <td>Movie</td>
      <td>Jeans</td>
      <td>S. Shankar</td>
      <td>Prashanth, Aishwarya Rai Bachchan, Sri Lakshmi...</td>
      <td>India</td>
      <td>September 21, 2021</td>
      <td>1998</td>
      <td>TV-14</td>
      <td>166 min</td>
      <td>Comedies, International Movies, Romantic Movies</td>
      <td>When the father of the man she loves insists t...</td>
    </tr>
    <tr>
      <th>25</th>
      <td>s26</td>
      <td>TV Show</td>
      <td>Love on the Spectrum</td>
      <td>NaN</td>
      <td>Brooke Satchwell</td>
      <td>Australia</td>
      <td>September 21, 2021</td>
      <td>2021</td>
      <td>TV-14</td>
      <td>2 Seasons</td>
      <td>Docuseries, International TV Shows, Reality TV</td>
      <td>Finding love can be hard for anyone. For young...</td>
    </tr>
    <tr>
      <th>26</th>
      <td>s27</td>
      <td>Movie</td>
      <td>Minsara Kanavu</td>
      <td>Rajiv Menon</td>
      <td>Arvind Swamy, Kajol, Prabhu Deva, Nassar, S.P....</td>
      <td>NaN</td>
      <td>September 21, 2021</td>
      <td>1997</td>
      <td>TV-PG</td>
      <td>147 min</td>
      <td>Comedies, International Movies, Music &amp; Musicals</td>
      <td>A tangled love triangle ensues when a man fall...</td>
    </tr>
    <tr>
      <th>27</th>
      <td>s28</td>
      <td>Movie</td>
      <td>Grown Ups</td>
      <td>Dennis Dugan</td>
      <td>Adam Sandler, Kevin James, Chris Rock, David S...</td>
      <td>United States</td>
      <td>September 20, 2021</td>
      <td>2010</td>
      <td>PG-13</td>
      <td>103 min</td>
      <td>Comedies</td>
      <td>Mourning the loss of their beloved junior high...</td>
    </tr>
    <tr>
      <th>28</th>
      <td>s29</td>
      <td>Movie</td>
      <td>Dark Skies</td>
      <td>Scott Stewart</td>
      <td>Keri Russell, Josh Hamilton, J.K. Simmons, Dak...</td>
      <td>United States</td>
      <td>September 19, 2021</td>
      <td>2013</td>
      <td>PG-13</td>
      <td>97 min</td>
      <td>Horror Movies, Sci-Fi &amp; Fantasy</td>
      <td>A family’s idyllic suburban life shatters when...</td>
    </tr>
    <tr>
      <th>29</th>
      <td>s30</td>
      <td>Movie</td>
      <td>Paranoia</td>
      <td>Robert Luketic</td>
      <td>Liam Hemsworth, Gary Oldman, Amber Heard, Harr...</td>
      <td>United States, India, France</td>
      <td>September 19, 2021</td>
      <td>2013</td>
      <td>PG-13</td>
      <td>106 min</td>
      <td>Thrillers</td>
      <td>Blackmailed by his company's CEO, a low-level ...</td>
    </tr>
    <tr>
      <th>...</th>
      <td>...</td>
      <td>...</td>
      <td>...</td>
      <td>...</td>
      <td>...</td>
      <td>...</td>
      <td>...</td>
      <td>...</td>
      <td>...</td>
      <td>...</td>
      <td>...</td>
      <td>...</td>
    </tr>
    <tr>
      <th>8777</th>
      <td>s8778</td>
      <td>Movie</td>
      <td>Yes or No</td>
      <td>Saratswadee Wongsomphet</td>
      <td>Sushar Manaying, Supanart Jittaleela, Arisara ...</td>
      <td>Thailand</td>
      <td>December 6, 2018</td>
      <td>2010</td>
      <td>TV-PG</td>
      <td>111 min</td>
      <td>International Movies, LGBTQ Movies, Romantic M...</td>
      <td>Traditional girl Pie is initially uncomfortabl...</td>
    </tr>
    <tr>
      <th>8778</th>
      <td>s8779</td>
      <td>Movie</td>
      <td>Yes or No 2</td>
      <td>Saratswadee Wongsomphet</td>
      <td>Supanart Jittaleela, Sushar Manaying, Nisa Boo...</td>
      <td>Thailand</td>
      <td>November 8, 2018</td>
      <td>2012</td>
      <td>TV-PG</td>
      <td>112 min</td>
      <td>International Movies, LGBTQ Movies, Romantic M...</td>
      <td>No longer university girls, Kim and Pie face n...</td>
    </tr>
    <tr>
      <th>8779</th>
      <td>s8780</td>
      <td>Movie</td>
      <td>Yes or No 2.5</td>
      <td>Kirati Nakintanon</td>
      <td>Supanart Jittaleela, Pimpakan Bangchawong, Cha...</td>
      <td>Thailand</td>
      <td>November 8, 2018</td>
      <td>2015</td>
      <td>TV-PG</td>
      <td>107 min</td>
      <td>International Movies, LGBTQ Movies, Romantic M...</td>
      <td>Roommates Wine and Pie find their lives turned...</td>
    </tr>
    <tr>
      <th>8780</th>
      <td>s8781</td>
      <td>TV Show</td>
      <td>Yo-Kai Watch</td>
      <td>NaN</td>
      <td>Johnny Yong Bosch, J.W. Terry, Alicyn Packard,...</td>
      <td>United States</td>
      <td>April 1, 2016</td>
      <td>2015</td>
      <td>TV-Y7</td>
      <td>1 Season</td>
      <td>Anime Series, Kids' TV</td>
      <td>Nate frees a mythical being trapped in a magic...</td>
    </tr>
    <tr>
      <th>8781</th>
      <td>s8782</td>
      <td>Movie</td>
      <td>Yo-Kai Watch: The Movie</td>
      <td>Mark Risley</td>
      <td>Johnny Yong Bosch, Joey D'Auria, Alicyn Packar...</td>
      <td>Japan, United States</td>
      <td>December 1, 2016</td>
      <td>2016</td>
      <td>TV-Y7</td>
      <td>96 min</td>
      <td>Anime Features, Children &amp; Family Movies</td>
      <td>Nate's special Yo-Kai Watch is missing. He tra...</td>
    </tr>
    <tr>
      <th>8782</th>
      <td>s8783</td>
      <td>Movie</td>
      <td>Yoga Hosers</td>
      <td>Kevin Smith</td>
      <td>Harley Quinn Smith, Lily-Rose Depp, Johnny Dep...</td>
      <td>United States</td>
      <td>December 2, 2016</td>
      <td>2016</td>
      <td>PG-13</td>
      <td>88 min</td>
      <td>Comedies, Horror Movies, Independent Movies</td>
      <td>With an all-important high school party at sta...</td>
    </tr>
    <tr>
      <th>8783</th>
      <td>s8784</td>
      <td>TV Show</td>
      <td>Yoko</td>
      <td>NaN</td>
      <td>Eileen Stevens, Alyson Leigh Rosenfeld, Sarah ...</td>
      <td>NaN</td>
      <td>June 23, 2018</td>
      <td>2016</td>
      <td>TV-Y</td>
      <td>1 Season</td>
      <td>Kids' TV</td>
      <td>Friends Mai, Oto and Vik's games at the park b...</td>
    </tr>
    <tr>
      <th>8784</th>
      <td>s8785</td>
      <td>Movie</td>
      <td>Yoko and His Friends</td>
      <td>NaN</td>
      <td>Eileen Stevens, Alyson Leigh Rosenfeld, Sarah ...</td>
      <td>Russia, Spain</td>
      <td>June 23, 2018</td>
      <td>2015</td>
      <td>TV-Y</td>
      <td>78 min</td>
      <td>Children &amp; Family Movies</td>
      <td>Vik meets new friends in a new city, where the...</td>
    </tr>
    <tr>
      <th>8785</th>
      <td>s8786</td>
      <td>TV Show</td>
      <td>YOM</td>
      <td>NaN</td>
      <td>Sairaj, Devyani Dagaonkar, Ketan Singh, Mayur ...</td>
      <td>NaN</td>
      <td>June 7, 2018</td>
      <td>2016</td>
      <td>TV-Y7</td>
      <td>1 Season</td>
      <td>Kids' TV</td>
      <td>With the mind of a human being, and the body o...</td>
    </tr>
    <tr>
      <th>8786</th>
      <td>s8787</td>
      <td>Movie</td>
      <td>You Can Tutu</td>
      <td>James Brown</td>
      <td>Lily O'Regan, Jeannettsy Enriquez Borges, Joel...</td>
      <td>United Kingdom</td>
      <td>December 31, 2017</td>
      <td>2017</td>
      <td>TV-G</td>
      <td>87 min</td>
      <td>Children &amp; Family Movies</td>
      <td>A gifted young ballet dancer struggles to find...</td>
    </tr>
    <tr>
      <th>8787</th>
      <td>s8788</td>
      <td>Movie</td>
      <td>You Can’t Fight Christmas</td>
      <td>Kenny Young</td>
      <td>Brely Evans, Andra Fuller, Persia White, Porsc...</td>
      <td>United States</td>
      <td>December 19, 2017</td>
      <td>2017</td>
      <td>TV-PG</td>
      <td>85 min</td>
      <td>Comedies, Romantic Movies</td>
      <td>After stepping in to revitalize his family's h...</td>
    </tr>
    <tr>
      <th>8788</th>
      <td>s8789</td>
      <td>Movie</td>
      <td>You Carry Me</td>
      <td>Ivona Juka</td>
      <td>Lana Baric, Vojislav Brajovic, Natasa Janjic, ...</td>
      <td>Croatia, Slovenia, Serbia, Montenegro</td>
      <td>July 1, 2016</td>
      <td>2015</td>
      <td>TV-MA</td>
      <td>157 min</td>
      <td>Dramas, International Movies</td>
      <td>A soap opera producer, director and makeup art...</td>
    </tr>
    <tr>
      <th>8789</th>
      <td>s8790</td>
      <td>Movie</td>
      <td>You Changed My Life</td>
      <td>Cathy Garcia-Molina</td>
      <td>John Lloyd Cruz, Sarah Geronimo, Rayver Cruz, ...</td>
      <td>Philippines</td>
      <td>February 27, 2019</td>
      <td>2009</td>
      <td>TV-PG</td>
      <td>116 min</td>
      <td>Comedies, Dramas, International Movies</td>
      <td>Laida and Miggy think they've found perfect ha...</td>
    </tr>
    <tr>
      <th>8790</th>
      <td>s8791</td>
      <td>Movie</td>
      <td>You Don't Mess with the Zohan</td>
      <td>Dennis Dugan</td>
      <td>Adam Sandler, John Turturro, Emmanuelle Chriqu...</td>
      <td>United States</td>
      <td>September 1, 2019</td>
      <td>2008</td>
      <td>UR</td>
      <td>113 min</td>
      <td>Action &amp; Adventure, Comedies</td>
      <td>An Israeli counterterrorism soldier with a sec...</td>
    </tr>
    <tr>
      <th>8791</th>
      <td>s8792</td>
      <td>Movie</td>
      <td>Young Adult</td>
      <td>Jason Reitman</td>
      <td>Charlize Theron, Patton Oswalt, Patrick Wilson...</td>
      <td>United States</td>
      <td>November 20, 2019</td>
      <td>2011</td>
      <td>R</td>
      <td>94 min</td>
      <td>Comedies, Dramas, Independent Movies</td>
      <td>When a divorced writer gets a letter from an o...</td>
    </tr>
    <tr>
      <th>8792</th>
      <td>s8793</td>
      <td>Movie</td>
      <td>Young Tiger</td>
      <td>Mu Chu</td>
      <td>Qiu Yuen, Charlie Chin, Jackie Chan, Hu Chin, ...</td>
      <td>Hong Kong</td>
      <td>November 1, 2016</td>
      <td>1973</td>
      <td>NR</td>
      <td>81 min</td>
      <td>Action &amp; Adventure, International Movies</td>
      <td>Aided only by a tough female police officer, a...</td>
    </tr>
    <tr>
      <th>8793</th>
      <td>s8794</td>
      <td>Movie</td>
      <td>Yours, Mine and Ours</td>
      <td>Raja Gosnell</td>
      <td>Dennis Quaid, Rene Russo, Sean Faris, Katija P...</td>
      <td>United States</td>
      <td>November 20, 2019</td>
      <td>2005</td>
      <td>PG</td>
      <td>88 min</td>
      <td>Children &amp; Family Movies, Comedies</td>
      <td>When a father of eight and a mother of 10 prep...</td>
    </tr>
    <tr>
      <th>8794</th>
      <td>s8795</td>
      <td>Movie</td>
      <td>اشتباك</td>
      <td>Mohamed Diab</td>
      <td>Nelly Karim, Hany Adel, Tarek Abdel Aziz, Ahme...</td>
      <td>Egypt, France</td>
      <td>October 11, 2018</td>
      <td>2016</td>
      <td>TV-14</td>
      <td>98 min</td>
      <td>Dramas, Independent Movies, International Movies</td>
      <td>Amid the tumult following Egyptian President M...</td>
    </tr>
    <tr>
      <th>8795</th>
      <td>s8796</td>
      <td>TV Show</td>
      <td>Yu-Gi-Oh! Arc-V</td>
      <td>NaN</td>
      <td>Mike Liscio, Emily Bauer, Billy Bob Thompson, ...</td>
      <td>Japan, Canada</td>
      <td>May 1, 2018</td>
      <td>2015</td>
      <td>TV-Y7</td>
      <td>2 Seasons</td>
      <td>Anime Series, Kids' TV</td>
      <td>Now that he's discovered the Pendulum Summonin...</td>
    </tr>
    <tr>
      <th>8796</th>
      <td>s8797</td>
      <td>TV Show</td>
      <td>Yunus Emre</td>
      <td>NaN</td>
      <td>Gökhan Atalay, Payidar Tüfekçioglu, Baran Akbu...</td>
      <td>Turkey</td>
      <td>January 17, 2017</td>
      <td>2016</td>
      <td>TV-PG</td>
      <td>2 Seasons</td>
      <td>International TV Shows, TV Dramas</td>
      <td>During the Mongol invasions, Yunus Emre leaves...</td>
    </tr>
    <tr>
      <th>8797</th>
      <td>s8798</td>
      <td>TV Show</td>
      <td>Zak Storm</td>
      <td>NaN</td>
      <td>Michael Johnston, Jessica Gee-George, Christin...</td>
      <td>United States, France, South Korea, Indonesia</td>
      <td>September 13, 2018</td>
      <td>2016</td>
      <td>TV-Y7</td>
      <td>3 Seasons</td>
      <td>Kids' TV</td>
      <td>Teen surfer Zak Storm is mysteriously transpor...</td>
    </tr>
    <tr>
      <th>8798</th>
      <td>s8799</td>
      <td>Movie</td>
      <td>Zed Plus</td>
      <td>Chandra Prakash Dwivedi</td>
      <td>Adil Hussain, Mona Singh, K.K. Raina, Sanjay M...</td>
      <td>India</td>
      <td>December 31, 2019</td>
      <td>2014</td>
      <td>TV-MA</td>
      <td>131 min</td>
      <td>Comedies, Dramas, International Movies</td>
      <td>A philandering small-town mechanic's political...</td>
    </tr>
    <tr>
      <th>8799</th>
      <td>s8800</td>
      <td>Movie</td>
      <td>Zenda</td>
      <td>Avadhoot Gupte</td>
      <td>Santosh Juvekar, Siddharth Chandekar, Sachit P...</td>
      <td>India</td>
      <td>February 15, 2018</td>
      <td>2009</td>
      <td>TV-14</td>
      <td>120 min</td>
      <td>Dramas, International Movies</td>
      <td>A change in the leadership of a political part...</td>
    </tr>
    <tr>
      <th>8800</th>
      <td>s8801</td>
      <td>TV Show</td>
      <td>Zindagi Gulzar Hai</td>
      <td>NaN</td>
      <td>Sanam Saeed, Fawad Khan, Ayesha Omer, Mehreen ...</td>
      <td>Pakistan</td>
      <td>December 15, 2016</td>
      <td>2012</td>
      <td>TV-PG</td>
      <td>1 Season</td>
      <td>International TV Shows, Romantic TV Shows, TV ...</td>
      <td>Strong-willed, middle-class Kashaf and carefre...</td>
    </tr>
    <tr>
      <th>8801</th>
      <td>s8802</td>
      <td>Movie</td>
      <td>Zinzana</td>
      <td>Majid Al Ansari</td>
      <td>Ali Suliman, Saleh Bakri, Yasa, Ali Al-Jabri, ...</td>
      <td>United Arab Emirates, Jordan</td>
      <td>March 9, 2016</td>
      <td>2015</td>
      <td>TV-MA</td>
      <td>96 min</td>
      <td>Dramas, International Movies, Thrillers</td>
      <td>Recovering alcoholic Talal wakes up inside a s...</td>
    </tr>
    <tr>
      <th>8802</th>
      <td>s8803</td>
      <td>Movie</td>
      <td>Zodiac</td>
      <td>David Fincher</td>
      <td>Mark Ruffalo, Jake Gyllenhaal, Robert Downey J...</td>
      <td>United States</td>
      <td>November 20, 2019</td>
      <td>2007</td>
      <td>R</td>
      <td>158 min</td>
      <td>Cult Movies, Dramas, Thrillers</td>
      <td>A political cartoonist, a crime reporter and a...</td>
    </tr>
    <tr>
      <th>8803</th>
      <td>s8804</td>
      <td>TV Show</td>
      <td>Zombie Dumb</td>
      <td>NaN</td>
      <td>NaN</td>
      <td>NaN</td>
      <td>July 1, 2019</td>
      <td>2018</td>
      <td>TV-Y7</td>
      <td>2 Seasons</td>
      <td>Kids' TV, Korean TV Shows, TV Comedies</td>
      <td>While living alone in a spooky town, a young g...</td>
    </tr>
    <tr>
      <th>8804</th>
      <td>s8805</td>
      <td>Movie</td>
      <td>Zombieland</td>
      <td>Ruben Fleischer</td>
      <td>Jesse Eisenberg, Woody Harrelson, Emma Stone, ...</td>
      <td>United States</td>
      <td>November 1, 2019</td>
      <td>2009</td>
      <td>R</td>
      <td>88 min</td>
      <td>Comedies, Horror Movies</td>
      <td>Looking to survive in a world taken over by zo...</td>
    </tr>
    <tr>
      <th>8805</th>
      <td>s8806</td>
      <td>Movie</td>
      <td>Zoom</td>
      <td>Peter Hewitt</td>
      <td>Tim Allen, Courteney Cox, Chevy Chase, Kate Ma...</td>
      <td>United States</td>
      <td>January 11, 2020</td>
      <td>2006</td>
      <td>PG</td>
      <td>88 min</td>
      <td>Children &amp; Family Movies, Comedies</td>
      <td>Dragged from civilian life, a former superhero...</td>
    </tr>
    <tr>
      <th>8806</th>
      <td>s8807</td>
      <td>Movie</td>
      <td>Zubaan</td>
      <td>Mozez Singh</td>
      <td>Vicky Kaushal, Sarah-Jane Dias, Raaghav Chanan...</td>
      <td>India</td>
      <td>March 2, 2019</td>
      <td>2015</td>
      <td>TV-14</td>
      <td>111 min</td>
      <td>Dramas, International Movies, Music &amp; Musicals</td>
      <td>A scrappy but poor boy worms his way into a ty...</td>
    </tr>
  </tbody>
</table>
<p>8807 rows × 12 columns</p>
</div>




```python
movies.shape
```




    (8790, 12)




```python
# Statistical information about the dataset
movies.describe()
```




<div>
<style scoped>
    .dataframe tbody tr th:only-of-type {
        vertical-align: middle;
    }

    .dataframe tbody tr th {
        vertical-align: top;
    }

    .dataframe thead th {
        text-align: right;
    }
</style>
<table border="1" class="dataframe">
  <thead>
    <tr style="text-align: right;">
      <th></th>
      <th>release_year</th>
    </tr>
  </thead>
  <tbody>
    <tr>
      <th>count</th>
      <td>8790.000000</td>
    </tr>
    <tr>
      <th>mean</th>
      <td>2014.183163</td>
    </tr>
    <tr>
      <th>std</th>
      <td>8.825466</td>
    </tr>
    <tr>
      <th>min</th>
      <td>1925.000000</td>
    </tr>
    <tr>
      <th>25%</th>
      <td>2013.000000</td>
    </tr>
    <tr>
      <th>50%</th>
      <td>2017.000000</td>
    </tr>
    <tr>
      <th>75%</th>
      <td>2019.000000</td>
    </tr>
    <tr>
      <th>max</th>
      <td>2021.000000</td>
    </tr>
  </tbody>
</table>
</div>




```python
# Information about the dataset
movies.info()
```

    <class 'pandas.core.frame.DataFrame'>
    Int64Index: 8790 entries, 0 to 8806
    Data columns (total 12 columns):
    show_id         8790 non-null object
    type            8790 non-null object
    title           8790 non-null object
    director        8790 non-null object
    cast            8790 non-null object
    country         8790 non-null object
    date_added      8790 non-null object
    release_year    8790 non-null int64
    rating          8790 non-null object
    duration        8790 non-null object
    listed_in       8790 non-null object
    description     8790 non-null object
    dtypes: int64(1), object(11)
    memory usage: 892.7+ KB
    

# Picturing my analysis & what to clean
### 1. the dataset is good. There is not much to clean.
### 2. However, in the cleaning we will look only for duplicates or nulls.


```python
# Because there are not any duplicate data, so we don't need to clean them
movies.duplicated().sum()
```




    0




```python
# Shape of data before cleaning
movies.shape
```




    (8790, 12)



# Handling missing values
## We will not drop columns or rows with null values, because some feature have too many null values, and they are valueable. If we delete them, the accuracy of the data will go down.


```python
# Filling null values with specific strings
movies.director.fillna('No Director', inplace=True)
movies.cast.fillna('No Cast', inplace=True)
movies.country.fillna('Country Unavailable', inplace=True)
movies.dropna(subset=['date_added','rating','duration'],inplace=True)

```


```python
# Shape after handling missing values
movies.shape
```




    (8790, 12)




```python
# Null values
movies.isnull().sum()
```




    show_id         0
    type            0
    title           0
    director        0
    cast            0
    country         0
    date_added      0
    release_year    0
    rating          0
    duration        0
    listed_in       0
    description     0
    dtype: int64



# Compare Netflix Content through Type


```python
# Showing the precentage of 'TV Shows' and 'Movies' in graph
plt.figure(figsize=(12,6))
plt.title("Percentage of Netflix Titles that are either Movies or TV Shows")
g = plt.pie(movies.type.value_counts(), 
            explode=(0.025,0.025),labels=movies.type.value_counts().index,
            colors=['red','yellow'],autopct='%1.1f%%',startangle=180)
plt.show()
```


![png](output_17_0.png)


# Total Content added across all years up to now


```python
netflix_year = movies['release_year'].value_counts().to_frame().reset_index().rename(columns={'index':'year',
                                                                                              'release_year':'count'})
netflix_year = netflix_year[netflix_year.year > 2009]

# netflix_year2 = movies[['type','release_year']]

movie_year = movies[movies['type']=='Movie'].release_year.value_counts().reset_index().rename(columns={'index':'year',
                                                                                                       'release_year':'count'})
movie_year = movie_year[movie_year.year > 2009]

show_year = movies[movies['type']=='TV Show'].release_year.value_counts().reset_index().rename(columns={'index':'year',
                                                                                                        'release_year':'count'})
show_year = show_year[show_year.year > 2009]

# Release content each year
fig, ax = plt.subplots(figsize=(13,7))

sns.lineplot(data=netflix_year, x='year',y='count')
sns.lineplot(data=movie_year, x='year',y='count')
sns.lineplot(data=show_year, x='year',y='count')
ax.set_xticks(np.arange(2009,2022,1))

plt.title('Total Content added each year (from 2009 to 2021)')
plt.legend(['Total','Movie','TV Show'])
plt.ylabel('Release')
plt.xlabel('Year')
plt.show()
```


![png](output_19_0.png)


# Countries by Amount of Produced Content


```python
filtered_countries = movies.set_index('title').country.str.split(', ',expand=True).stack().reset_index(level=1, drop=True)
filtered_countries = filtered_countries[filtered_countries != 'Country Unavailable']
plt.figure(figsize=(13,7))
g = sns.countplot(y=filtered_countries, order=filtered_countries.value_counts().index[:15])
plt.title('Top 15 Countries Contributor on Netflix')
plt.xlabel('Titles')
plt.ylabel('Country')
plt.show()
```


![png](output_21_0.png)


# Top Directors on Netflix


```python
filtered_directors = movies.set_index('title').director.str.split(', ',expand=True).stack().reset_index(level=1, drop=True)
filtered_directors = filtered_directors[filtered_directors != 'No Director']
plt.figure(figsize=(13,7))
g = sns.countplot(y=filtered_directors, order=filtered_directors.value_counts().index[:10],palette='Blues')
plt.title('Top 10 Director Based on The Number of Titles')
plt.xlabel('Count')
plt.ylabel('Directors')
plt.show()

```


![png](output_23_0.png)


# Top Geners on Netflix


```python
filtered_generes = movies.set_index('title').listed_in.str.split(', ',expand=True).stack().reset_index(level=1, drop=True)
# filtered_generes = filtered_generes[filtered_generes != 'No Director']
plt.figure(figsize=(10,10))
g = sns.countplot(y=filtered_generes, order=filtered_generes.value_counts().index[:20])
plt.title('Top 20 Generes on Netflix')
plt.xlabel('Titles')
plt.ylabel('Generes')
plt.show()
```


![png](output_25_0.png)


# Content By Rating


```python
netflix_movies = movies[movies['type'] == 'Movie']
netflix_shows = movies[movies['type'] == 'TV Show']

movies.rating.unique()

count_movies = netflix_movies.groupby('rating')['title'].count().reset_index()
count_shows = netflix_shows.groupby('rating')['title'].count().reset_index()
count_shows = count_shows.append([{"rating":"NC-17","title":0},{"rating":"PG-13","title":0},{"rating":"UR","title":0}],
                                 ignore_index=True)
count_shows.sort_values(by="rating",ascending=True)
plt.figure(figsize=(13,7))
plt.title('Amount of Content by Rating (Movies vs TV Shows)')
plt.bar(count_movies.rating, count_movies.title)
plt.bar(count_shows.rating, count_shows.title, bottom=count_shows.title)
plt.legend(['TV Shows','Movies'])
plt.show()
```


![png](output_27_0.png)


# Top Actors on Netflix Depending on Total Titles


```python
netflix_movies = movies[movies['type'] == 'Movie']

filtered_cas_movies = netflix_movies[netflix_movies != 'No Cast'].set_index('title').cast.str.split(', '
                                                            ,expand=True).stack().reset_index(level=1,drop=True)
plt.figure(figsize=(13,7))
plt.title('Top 10 Actor Movies Based on The Number of Titles')
sns.countplot(y=filtered_cas_movies, order=filtered_cas_movies.value_counts().index[:10],palette='pastel')
plt.show()
```


![png](output_29_0.png)



```python
netflix_shows = movies[movies['type'] == 'TV Show']

filtered_cast_shows = netflix_shows[netflix_shows != 'No Cast'].set_index('title').cast.str.split(', '
                                                    ,expand=True).stack().reset_index(level=1,drop=True)
plt.figure(figsize=(13,7))
plt.title('Top 10 Actor TV Shows Based on The Number of Titles')
sns.countplot(y=filtered_cast_shows, order=filtered_cast_shows.value_counts().index[:10],palette='pastel')
plt.show()
```


![png](output_30_0.png)


# Conclusion

## . A country by the amount of content produces is the United States.
## . A general streaming platform in progress getting traction after the year 2014. Since that time, the added content has been growing significantly, but after 2019 it started reducing.
## . International Movies is the genere, which is mainly on Netflix.
## . The biggest count of the Netflix content is done with the "TV-MA" ratings.
## . The maximum content type on Netflix is Movies.
## . The most well-known actor on the Netflix TV Shows depending on total titles is Takahiro Sakurai.
## . The most well-known actor on the Netflix Movie depending on total titles is Anupam Kher.
## . The most widespread director on Netflix having maximum titles is Rajiv Chilaka


# Machine Learning Algoritms
### As machin learning algoritms we want to predict that a new movie belongs to which type (tv show or movie) with decision tree classifier


```python
# drop the show id columns from data set
new_data = movies.drop(columns=['show_id'])
new_data.head(1)
```




<div>
<style scoped>
    .dataframe tbody tr th:only-of-type {
        vertical-align: middle;
    }

    .dataframe tbody tr th {
        vertical-align: top;
    }

    .dataframe thead th {
        text-align: right;
    }
</style>
<table border="1" class="dataframe">
  <thead>
    <tr style="text-align: right;">
      <th></th>
      <th>type</th>
      <th>title</th>
      <th>director</th>
      <th>cast</th>
      <th>country</th>
      <th>date_added</th>
      <th>release_year</th>
      <th>rating</th>
      <th>duration</th>
      <th>listed_in</th>
      <th>description</th>
    </tr>
  </thead>
  <tbody>
    <tr>
      <th>0</th>
      <td>Movie</td>
      <td>Dick Johnson Is Dead</td>
      <td>Kirsten Johnson</td>
      <td>No Cast</td>
      <td>United States</td>
      <td>September 25, 2021</td>
      <td>2020</td>
      <td>PG-13</td>
      <td>90 min</td>
      <td>Documentaries</td>
      <td>As her father nears the end of his life, filmm...</td>
    </tr>
  </tbody>
</table>
</div>




```python
# input and output data
input_data = new_data.drop(columns=['type'])
output_data = new_data['type'] # class
# ----------------------------------
# decision tree doesn't accept nominal data, for that we should change nominal to numerical data
# converting to float 
for col_name in input_data.columns:
    if(input_data[col_name].dtype == 'object'):
        input_data[col_name] = input_data[col_name].astype('category')
        input_data[col_name] = input_data[col_name].cat.codes
# ----------------------------------

model = DecisionTreeClassifier()
model.fit(input_data,output_data)

# ----------------------------
# new data
columns = ["title","director","cast","country","date_added","release_year","rating","duration","listed_in","description"]
new_input_data = pd.DataFrame([['Sankofa','Haile Gerima','Kofi Ghanaba, Oyafunmike Ogunlano, Alexandra D...','United States, Ghana, Burkina Faso, United Kin...','September 24, 2021','1993','TV-MA','125 min','Dramas, Independent Movies, International Movies','As her father nears the end of his life, filmm...']],columns=columns)
for col in new_input_data.columns:
    if(new_input_data[col].dtype == 'object'):
        new_input_data[col] = new_input_data[col].astype('category')
        new_input_data[col] = new_input_data[col].cat.codes
        
# -----------------------------
predictions = model.predict(new_input_data)
predictions


```




    array(['TV Show'], dtype=object)




```python
# counting the accuracy
input_train_data, input_test_data, output_train_data, output_test_data = train_test_split(pd.get_dummies(input_data), output_data, test_size=0.3)

model = DecisionTreeClassifier()
model.fit(input_train_data, output_train_data)

predictions = model.predict(input_test_data)
score = accuracy_score(output_test_data, predictions)
round(score*100)
```




    99.0




```python

```
