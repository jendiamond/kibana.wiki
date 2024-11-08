
```
GET apps-dev-ftva-local-jendiamond-2024-11-08t20-42-43.258z/_search
{
  "size": 0, 
  
  "aggs": {
    "Type Handle": {
      "terms": {
        "field": "typeHandle.keyword",
        "size": 100
      }
    }
  }
}
```

This returned:
```
{
  "took" : 2,
  "timed_out" : false,
  "_shards" : {
    "total" : 1,
    "successful" : 1,
    "skipped" : 0,
    "failed" : 0
  },
  "hits" : {
    "total" : {
      "value" : 587,
      "relation" : "eq"
    },
    "max_score" : null,
    "hits" : [ ]
  },
  "aggregations" : {
    "Type Handle" : {
      "doc_count_error_upper_bound" : 0,
      "sum_other_doc_count" : 0,
      "buckets" : [
        {
          "key" : "ftvaArticle",
          "doc_count" : 445
        },
        {
          "key" : "ftvaCollection",
          "doc_count" : 66
        },
        {
          "key" : "ftvaEvent",
          "doc_count" : 63
        },
        {
          "key" : "eventSeries",
          "doc_count" : 13
        }
      ]
    }
  }
}
```

---

```
GET apps-dev-ftva-local-jendiamond-2024-11-08t20-42-43.258z/_search
{
"query": {
  "match": {
    "typeHandle" : "ftvaCollection"
  }
}
}
```

This returns this:
```
{
  "took" : 9,
  "timed_out" : false,
  "_shards" : {
    "total" : 1,
    "successful" : 1,
    "skipped" : 0,
    "failed" : 0
  },
  "hits" : {
    "total" : {
      "value" : 66,
      "relation" : "eq"
    },
    "max_score" : 2.179525,
    "hits" : [
      {
        "_index" : "apps-dev-ftva-local-jendiamond-2024-11-08t20-42-43.258z",
        "_type" : "_doc",
        "_id" : "cecil-b-demille",
        "_score" : 2.179525,
        "_ignored" : [
          "richText.keyword",
          "imageCarousel.image.srcset.keyword"
        ],
        "_source" : {
          "id" : "3369444",
          "typeHandle" : "ftvaCollection",
          "sectionHandle" : "ftvaCollection",
          "imageCarousel" : [
            {
              "image" : [
                {
                  "id" : "3369443",
                  "src" : "https://static.library.ucla.edu/craftassetstest/FTVA/_fullscreen/cleopatra.jpg",
                  "height" : 1811,
                  "width" : 2560,
                  "srcset" : "https://static.library.ucla.edu/craftassetstest/FTVA/_375xAUTO_crop_center-center_none/cleopatra.jpg 375w, https://static.library.ucla.edu/craftassetstest/FTVA/_960xAUTO_crop_center-center_none/cleopatra.jpg 960w, https://static.library.ucla.edu/craftassetstest/FTVA/_1280xAUTO_crop_center-center_none/cleopatra.jpg 1280w, https://static.library.ucla.edu/craftassetstest/FTVA/_1920xAUTO_crop_center-center_none/cleopatra.jpg 1920w, https://static.library.ucla.edu/craftassetstest/FTVA/_2560xAUTO_crop_center-center_none/cleopatra.jpg 2560w",
                  "alt" : "Cleopatra (1934)",
                  "focalPoint" : [
                    0.5,
                    0.5
                  ]
                }
              ],
              "creditText" : null
            }
          ],
          "title" : "Cecil B. DeMille",
          "sectionTitle" : null,
          "ftvaCollectionType" : [ ],
          "richText" : """<p>Download a sample list of available titles and additional research resources at UCLA in <strong><a href="sites/default/files/Demille.pdf" target="_blank" rel="noreferrer noopener">PDF format</a></strong>.</p><p>"<em>I'm ready for my close-up, Mr. DeMille."</em><br />—Gloria Swanson in Billy Wilder's <em>Sunset Boulevard</em></p><p>Cecil B. DeMille's career as a director and producer spans five decades of motion pictures. After directing his first film, the 1914 silent <em>The Squaw Man</em>, DeMille went on to make seventy features, including westerns, adventures, musical comedies and war pictures before his death in 1959. He gave many actors such as Gloria Swanson their start in films, earning him a reputation as a starmaker. A consummate showman, who knew better than anyone how to promote his films and himself, DeMille is best known as the creator of visually lush epics such as <em>The Ten Commandments</em>, <em>The Crusades</em>, <em>Cleopatra</em> and DeMille's own favorite, <em>The King of Kings</em>, as well as sophisticated comedies such as <em>The Affairs of Anatole</em>, <em>The Cheat</em>, and <em>Madame Satan</em>.</p><p>Also available for study are clips of DeMille directing a scene from <em>This Day and Age</em>, a promotional short showing D. W. Griffith visiting DeMille on the set of <em>The King of Kings</em> and <strong><a href="collections/paramount">Paramount</a></strong> newsreel footage featuring DeMille.</p><p>Many of Cecil B. DeMille's films are available for study and research at the UCLA Film &amp; Television Archive. With generous assistance from the Cecil B. DeMille Trust, the Archive has restored and preserved several DeMille films, including <em>Cleopatra</em>, <em>The Godless Girl</em>, <em>The King of Kings</em>, <em>The Little American</em> and two versions of <em>The Sign of the Cross</em>; the original 1932 release and the re-edited 1944 version. The DeMille prints that the Archive has preserved have been shown in festivals worldwide.</p><p>To arrange onsite research viewing access, please contact the <strong><a href="education/research-archive">Archive Research and Study Center (ARSC)</a></strong>.</p><p>The Literary &amp; Arts Communications Archives at Brigham Young University hold the Cecil B. DeMille Archives. Correspondence, production files and photographs are among the items held in the over 1200 boxes of DeMille Materials. Inquiries can be addressed to:</p><div>DeMille Archives<br />5072 Harold B. Lee Library<br />Brigham Young University<br />Provo, Utah<br />(801) 378-3514</div><h5><strong><a href="collections/collection-profiles"><br />&lt; Back to Collection Profiles<br /><br /></a></strong></h5>""",
          "videoEmbed" : null,
          "viewAllSectionLink" : [ ],
          "infoBlock" : [ ],
          "ftvaRelatedCollections" : [ ],
          "slug" : "cecil-b-demille",
          "to" : "collections/cecil-b-demille"
        }
      },
      {
        "_index" : "apps-dev-ftva-local-jendiamond-2024-11-08t20-42-43.258z",
        "_type" : "_doc",
        "_id" : "creative-film-society",
        "_score" : 2.179525,
        "_ignored" : [
          "richText.keyword",
          "imageCarousel.image.srcset.keyword"
        ],
        "_source" : {
          "id" : "3369459",
          "typeHandle" : "ftvaCollection",
          "sectionHandle" : "ftvaCollection",
          "imageCarousel" : [
            {
              "image" : [
                {
                  "id" : "3369458",
                  "src" : "https://static.library.ucla.edu/craftassetstest/FTVA/_fullscreen/CreativeFilmSociety-collection.jpg",
                  "height" : 1811,
                  "width" : 2560,
                  "srcset" : "https://static.library.ucla.edu/craftassetstest/FTVA/_375xAUTO_crop_center-center_none/CreativeFilmSociety-collection.jpg 375w, https://static.library.ucla.edu/craftassetstest/FTVA/_960xAUTO_crop_center-center_none/CreativeFilmSociety-collection.jpg 960w, https://static.library.ucla.edu/craftassetstest/FTVA/_1280xAUTO_crop_center-center_none/CreativeFilmSociety-collection.jpg 1280w, https://static.library.ucla.edu/craftassetstest/FTVA/_1920xAUTO_crop_center-center_none/CreativeFilmSociety-collection.jpg 1920w, https://static.library.ucla.edu/craftassetstest/FTVA/_2560xAUTO_crop_center-center_none/CreativeFilmSociety-collection.jpg 2560w",
                  "alt" : "Creative Film Society",
                  "focalPoint" : [
                    0.5,
                    0.5
                  ]
                }
              ],
              "creditText" : null
            }
          ],
          "title" : "Creative Film Society",
          "sectionTitle" : null,
          "ftvaCollectionType" : [ ],
          "richText" : """<p>The Creative Film Society (CFS) was formed in 1957 by Robert Pike primarily to distribute independent, experimental and animated short films, with an emphasis on filmmakers in the Southern California region. Pike's curatorial goal was the “consolidating the efforts of the individual West Coast film artists in terms of aiding closer communication of ideas, films and equipment, as well as distributing the finished works of the members.” CFS became an important distributer of the Los Angeles avant-garde film movement playing a significant part in avant-garde film community.</p><p>The CFS collection consists of approximately 825 individual film titles, primarily independent and experimental shorts by such film artists as: Arthur Lipsett, Rautis, Norman McLaren, Peter Foldes, Alan Septoff, David Perry, Kathy Strickland, Pat Sullivan, Paul Dopff, Baur, Dick Corben, Rene Jodoin, Patricia Marx, Charles Fischer, Scott Bartlett, Robert Swarthe and John Mayer, Dave Fleischer, James W. Horne, Frank Olvey and Robert Brown, Norman Gollin, Bill Norton and Steve Rosen, Venezia, Leonard Henny, Rick Friedberg, Mary Ellen Bute, James Glover, Ben Van Meter, Russell Kingston, Kevin Rafferty, Bruce Green, Peter Spoecker, Robert Swarthe and John Mayer, Len Lye, Paulmichel Mielche, Howard Lester, Walerian Borowczyk, Rob Thompson, Stuart Kusher, David Brain, Chuck Menville and Len Janson, Larry Secrist, Christopher McCulloch, Dick Harber, Ryan Larkin, Leonard Lipton, Paul von Shreiber, Robert Green, Bud Fisher, Jerry Fairbanks, Paul Golding, Tom Desimone, and Libby. </p><p>After Robert Pike's death in 1974, his widow, Angeline Pike, continued to operate Creative Film Society until 1999, when she stopped distributing films and donated the bulk of the CFS library to UCLA Film &amp; Television Archive. In many cases, Mrs. Pike was able to donate two prints of each title, one for use and one for conservation. The bulk of the collection consists of 16mm safety prints with a small number of 35mm safety prints.</p><p>To view titles on the UCLA campus for research purposes, please contact the <a href="https://www.cinema.ucla.edu/education/archive-research-study-center-arsc">Archive Research and Study Center (ARSC)</a>.</p><h5><strong><a href="collections/collection-profiles"><br />&lt; Back to Motion Picture Collection Profiles<br /><br /></a></strong></h5>""",
          "videoEmbed" : null,
          "viewAllSectionLink" : [ ],
          "infoBlock" : [ ],
          "ftvaRelatedCollections" : [ ],
          "slug" : "creative-film-society",
          "to" : "collections/creative-film-society"
        }
      },
      {
        "_index" : "apps-dev-ftva-local-jendiamond-2024-11-08t20-42-43.258z",
        "_type" : "_doc",
        "_id" : "disclosure-2020",
        "_score" : 2.179525,
        "_ignored" : [
          "richText.keyword",
          "imageCarousel.image.srcset.keyword"
        ],
        "_source" : {
          "id" : "3369464",
          "typeHandle" : "ftvaCollection",
          "sectionHandle" : "ftvaCollection",
          "imageCarousel" : [
            {
              "image" : [
                {
                  "id" : "3369463",
                  "src" : "https://static.library.ucla.edu/craftassetstest/FTVA/_fullscreen/disclosure-crop.jpeg",
                  "height" : 1920,
                  "width" : 2560,
                  "srcset" : "https://static.library.ucla.edu/craftassetstest/FTVA/_375xAUTO_crop_center-center_none/disclosure-crop.jpeg 375w, https://static.library.ucla.edu/craftassetstest/FTVA/_960xAUTO_crop_center-center_none/disclosure-crop.jpeg 960w, https://static.library.ucla.edu/craftassetstest/FTVA/_1280xAUTO_crop_center-center_none/disclosure-crop.jpeg 1280w, https://static.library.ucla.edu/craftassetstest/FTVA/_1920xAUTO_crop_center-center_none/disclosure-crop.jpeg 1920w, https://static.library.ucla.edu/craftassetstest/FTVA/_2560xAUTO_crop_center-center_none/disclosure-crop.jpeg 2560w",
                  "alt" : "A collage of different trans media makers and on-screen depictions.",
                  "focalPoint" : [
                    0.5,
                    0.5
                  ]
                }
              ],
              "creditText" : null
            }
          ],
          "title" : "Disclosure (2020)",
          "sectionTitle" : null,
          "ftvaCollectionType" : [ ],
          "richText" : """<p><strong><a href="https://cinema.ucla.edu/sites/default/files/UCLAFTVA_Disclosure_CollectionProfile_updatedMay2024.pdf" target="_blank" rel="noreferrer noopener">Download a list</a> (PDF) of extended interviews and research resources at UCLA.</strong></p><p><em>Disclosure</em> (director/producer Sam Feder, producer Amy Scholder, 2020) is a groundbreaking documentary about transgender depictions in film and television. Selected for inclusion at the Sundance Film Festival and the Tribeca Film Festival and released on Netflix in 2020, the film is notable for centering the voices and skills of trans creatives in the production process as well as its unique mentorship program for trans people interested in pursuing filmmaking. The documentary features interviews with: Nick Adams, Alexandra Billings, Laverne Cox, Zackary Drucker, Yance Ford, Bianca Leigh, Tiq Milan, Jen Richards, Brian Michael Smith, Susan Stryker and Lilly Wachowski.</p><p><span>The UCLA Film &amp; Television Archive holds extended interview footage from <em>Disclosure</em>, while the <a href="https://www.library.ucla.edu/visit/locations/library-special-collections/" target="_blank" rel="noreferrer noopener">UCLA Library Special Collections</a> holds documents, artwork, photographs, press highlights, outreach and educational toolkits, and other ephemera relating to the film and its production.<br /><br /></span></p><p>To arrange onsite research viewing access, please contact the <a href="https://cinema.ucla.edu/archive-research-study-center">Archive Research and Study Center (ARSC)</a>.</p><p> </p><h5><strong><a href="collections/collection-profiles">&lt; Back to Motion Picture Collection</a></strong></h5><h5><a href="https://www.cinema.ucla.edu/collections/television-collection">&lt; Back to Television Collection<br /><br /></a></h5>""",
          "videoEmbed" : null,
          "viewAllSectionLink" : [ ],
          "infoBlock" : [ ],
          "ftvaRelatedCollections" : [ ],
          "slug" : "disclosure-2020",
          "to" : "collections/disclosure-2020"
        }
      },
      {
        "_index" : "apps-dev-ftva-local-jendiamond-2024-11-08t20-42-43.258z",
        "_type" : "_doc",
        "_id" : "20th-century-fox",
        "_score" : 2.179525,
        "_ignored" : [
          "richText.keyword",
          "imageCarousel.image.srcset.keyword"
        ],
        "_source" : {
          "id" : "3369417",
          "typeHandle" : "ftvaCollection",
          "sectionHandle" : "ftvaCollection",
          "imageCarousel" : [
            {
              "image" : [
                {
                  "id" : "3369416",
                  "src" : "https://static.library.ucla.edu/craftassetstest/FTVA/_fullscreen/aftertomorrow_0.jpg",
                  "height" : 1811,
                  "width" : 2560,
                  "srcset" : "https://static.library.ucla.edu/craftassetstest/FTVA/_375xAUTO_crop_center-center_none/aftertomorrow_0.jpg 375w, https://static.library.ucla.edu/craftassetstest/FTVA/_960xAUTO_crop_center-center_none/aftertomorrow_0.jpg 960w, https://static.library.ucla.edu/craftassetstest/FTVA/_1280xAUTO_crop_center-center_none/aftertomorrow_0.jpg 1280w, https://static.library.ucla.edu/craftassetstest/FTVA/_1920xAUTO_crop_center-center_none/aftertomorrow_0.jpg 1920w, https://static.library.ucla.edu/craftassetstest/FTVA/_2560xAUTO_crop_center-center_none/aftertomorrow_0.jpg 2560w",
                  "alt" : "After Tomorrow (1932)",
                  "focalPoint" : [
                    0.5,
                    0.5
                  ]
                }
              ],
              "creditText" : null
            }
          ],
          "title" : "20th Century Fox",
          "sectionTitle" : null,
          "ftvaCollectionType" : [
            "motionPicture"
          ],
          "richText" : """<p>Download a sample list of available titles and additional research resources at UCLA in <strong><a href="sites/default/files/fox3.pdf" target="_blank" rel="noreferrer noopener">PDF format</a></strong>.</p><p>The Fox Film Corporation, founded by William Fox, was one of the first movie companies to experiment with sound. Using sound-on-film technology developed by engineer Theodore Case, Fox Movietone News brought financial success for the studio. Directors such as John Ford, Lewis Seiler and <strong><a href="collections/frank-borzage">Frank Borzage</a></strong> honed their skills at Fox, and stars such as Spencer Tracy and Jean Harlow began their feature careers at the studio. Will Rogers' folksy humor in films such as <em>The Connecticut Yankee</em> (1931) proved remarkably popular with audiences in the early 1930s.</p><p>Plagued by financial problems, the Fox Film Corporation merged with Twentieth Century Pictures to form Twentieth Century-Fox Film Corporation. Twentieth Century-Fox produced a string of hits including <em>The Grapes of Wrath</em> and <em>Tobacco Road</em>. Among the studio's most popular features were <em>The Littlest Rebel</em> and <em>Wee Willie Winkie</em> with child star Shirley Temple; <em>One in a Million</em>, ice-skating champion Sonja Henie's first film; and musicals such as <em>King of Burlesque</em> (1936) starring singer Alice Faye and <em>The Dolly Sisters</em> (1945) starring Betty Grable. Tyrone Power joined Faye in <em>In Old Chicago</em> and became a top grossing star for the studio.</p><p>Under Darryl F. Zanuck, the studio produced over 75 Technicolor films, more than any other studio at the time. The studio's B unit churned out the popular <em>Charlie Chan</em>, <em>Ritz Brothers</em> and <em>Mr. Moto</em> series. After World War II, Zanuck produced a number of films with social themes such as <em>Gentleman's Agreement</em> (1947) and <em>Pinky</em> (1949).</p><p>The UCLA Film &amp; Television Archive has preserved a number of Fox titles including <em>I Believed in You</em> (1934), <em>Movietone Follies of 1930 </em>and <em>After Tomorrow</em>, thought at one time to be a lost film.</p><p>To arrange onsite research viewing access, please contact the <strong><a href="education/research-archive">Archive Research and Study Center (ARSC)</a></strong>.</p><h5><strong><a href="collections/collection-profiles"><br />&lt; Back to Motion Picture Collection profiles<br /><br /></a></strong></h5>""",
          "videoEmbed" : null,
          "viewAllSectionLink" : [ ],
          "infoBlock" : [
            {
              "icon" : "icon-download",
              "text" : """<p>Download a sample list of available titles and additional research resources at UCLA in <a href="https://static.library.ucla.edu/craftassetstest/FTVA/fox3.pdf">PDF format</a></p>"""
            }
          ],
          "ftvaRelatedCollections" : [ ],
          "slug" : "20th-century-fox",
          "to" : "collections/20th-century-fox"
        }
      },
      {
        "_index" : "apps-dev-ftva-local-jendiamond-2024-11-08t20-42-43.258z",
        "_type" : "_doc",
        "_id" : "arthur-dong-collection-at-ucla",
        "_score" : 2.179525,
        "_ignored" : [
          "richText.keyword"
        ],
        "_source" : {
          "id" : "3369441",
          "typeHandle" : "ftvaCollection",
          "sectionHandle" : "ftvaCollection",
          "imageCarousel" : [ ],
          "title" : "Arthur Dong Collection at UCLA",
          "sectionTitle" : null,
          "ftvaCollectionType" : [ ],
          "richText" : """<p><img src="https://www.cinema.ucla.edu/sites/default/files/Arthur-Dong_Photo-by-Max-Shapovalov.jpeg" alt="" width="300" height="435" />Acquired in collaboration with the Outfest UCLA Legacy Project and the Sundance Institute, the Arthur Dong Collection at UCLA includes archival masters and invaluable extended interviews and production outtakes from the award-winning independent filmmaker's landmark documentaries <em>Forbidden City, USA </em>(1989), <em>Coming Out Under Fire</em> (1994), <em>Hollywood Chinese</em> (2007) and many others. The extensive collection chronicles Dong's acclaimed 30-year career of writing, producing and directing groundbreaking documentaries that examine Chinese and Chinese American history and representation, LGBTQ and human rights issues, and public policy concerns.</p><p>The recipient of an Academy Award nomination for his personal documentary short, <em>Sewing Woman</em> (1982), about his mother’s immigration to American from China, Dong's socially-conscious and activist-minded works have earned him five Emmy nominations and numerous awards including the George Foster Peabody Award, three Sundance Film Festival awards, the Berlin Film Festival’s Teddy Award, the Historian Award from the Chinese Historical Society of America, the Pioneer Award from the Organization of Chinese Americans, two consecutive GLAAD Media Awards (Gay and Lesbian Alliance Against Defamation), and many more. For Dong's complete biography, please visit his Deep Focus Productions <a href="http://www.deepfocusproductions.com/bio/" target="_blank" rel="noreferrer noopener">website</a>.</p><p><strong><br />Collection highlights include</strong>:</p><p><em>- Public</em> (1970), Dong's animated Super-8 film that explores a child’s response to oppressive societal norms and the culture of violence surrounding him (first prize winner, California High School Film Festival).</p><p>- Outtakes and interviews from <em>Coming Out Under Fire</em> (1994), an examination of the World War II origins of the military’s policies governing gay and lesbian service members.</p><p>- Outtakes and interviews from <em>Family Fundamentals</em> (2002), a look at America’s culture wars over homosexuality as experienced by three conservative Christian families with gay children.</p><p>- Outtakes and interviews from <em>Forbidden City, USA</em> (1989), a groundbreaking account of the Chinese American nightclub scene during World War II.</p><p>- Outtakes and interviews from <em>Hollywood Chinese</em> (2007) a landmark examination of the Chinese in American feature films.</p><p> </p><p><img src="https://www.cinema.ucla.edu/sites/default/files/ForbiddenCity_ArthurDong.jpeg" alt="" width="700" height="430" /></p><p><em>Forbidden City, USA</em> (1989)</p><p><img src="https://www.cinema.ucla.edu/sites/default/files/ComingOutUnderFire-crop.jpeg" alt="" width="700" height="430" /></p><p><em>Coming Out Under Fire</em> (2004)</p><p><img src="https://www.cinema.ucla.edu/sites/default/files/HollywoodChinese_ArthurDong-crop.jpeg" alt="" width="700" height="430" /></p><p>Lady Tsen Mei in <em>Lotus Blossom</em> (1921), part of <em>Hollywood Chinese</em> (2007)</p><p>Image credits: <a href="https://www.deepfocusproductions.com/" target="_blank" rel="noreferrer noopener">Deep Focus Productions</a></p><p> </p><p><strong>To arrange onsite research viewing access, please contact the <a href="http://www.cinema.ucla.edu/education/research-archive">Archive Research and Study Center (ARSC)</a>.</strong></p><p> </p><h5><strong><a href="collections/collection-profiles">&lt; Back to Collection Profiles</a></strong></h5><h5> </h5>""",
          "videoEmbed" : null,
          "viewAllSectionLink" : [ ],
          "infoBlock" : [ ],
          "ftvaRelatedCollections" : [ ],
          "slug" : "arthur-dong-collection-at-ucla",
          "to" : "collections/arthur-dong-collection-at-ucla"
        }
      },
      {
        "_index" : "apps-dev-ftva-local-jendiamond-2024-11-08t20-42-43.258z",
        "_type" : "_doc",
        "_id" : "columbia-pictures",
        "_score" : 2.179525,
        "_ignored" : [
          "richText.keyword",
          "imageCarousel.image.srcset.keyword"
        ],
        "_source" : {
          "id" : "3369454",
          "typeHandle" : "ftvaCollection",
          "sectionHandle" : "ftvaCollection",
          "imageCarousel" : [
            {
              "image" : [
                {
                  "id" : "3369453",
                  "src" : "https://static.library.ucla.edu/craftassetstest/FTVA/_fullscreen/ItHappenedOneNight.jpg",
                  "height" : 1811,
                  "width" : 2560,
                  "srcset" : "https://static.library.ucla.edu/craftassetstest/FTVA/_375xAUTO_crop_center-center_none/ItHappenedOneNight.jpg 375w, https://static.library.ucla.edu/craftassetstest/FTVA/_960xAUTO_crop_center-center_none/ItHappenedOneNight.jpg 960w, https://static.library.ucla.edu/craftassetstest/FTVA/_1280xAUTO_crop_center-center_none/ItHappenedOneNight.jpg 1280w, https://static.library.ucla.edu/craftassetstest/FTVA/_1920xAUTO_crop_center-center_none/ItHappenedOneNight.jpg 1920w, https://static.library.ucla.edu/craftassetstest/FTVA/_2560xAUTO_crop_center-center_none/ItHappenedOneNight.jpg 2560w",
                  "alt" : "It Happened One Night (1934)",
                  "focalPoint" : [
                    0.5,
                    0.5
                  ]
                }
              ],
              "creditText" : null
            }
          ],
          "title" : "Columbia Pictures",
          "sectionTitle" : null,
          "ftvaCollectionType" : [ ],
          "richText" : """<p>Download a sample list of available titles and additional research resources at UCLA in <strong><a href="sites/default/files/Columbia.pdf" target="_blank" rel="noreferrer noopener">PDF format</a></strong>.</p><p>Currently owned by the multinational Sony Corporation, Columbia Pictures began on Hollywood's Poverty Row, an area housing small production companies that churned out low-budget westerns and B pictures. Until his death in 1959, the studio was headed by the indomitable Harry Cohn, who prided himself on producing films quickly and cheaply. In the late 1920s, Columbia began a remarkable collaboration with director Frank Capra, who would make twenty-six films for the studio, among them some of Columbia's most prestigious productions. It was Capra who directed the studio's first all-talking picture <em>The Donavan Affair</em> and who won the studio's first Oscar—for the comedy <em>It Happened One Night</em>.</p><p>Throughout its history, Columbia produced films that reflected the social concerns of the day, beginning with Capra's 1932 interracial love story, <em>The Bitter Tea of General Yen</em>. Among the other films included in the UCLA Film &amp; Television Archive's collection are <em>Blind Alley</em> (1932), <em>All the King's Men</em> (1949), <em>The Caine Mutiny</em> (1954), <em>Porgy and Bess</em> (1959), <em>On the Waterfront</em> (1954), <em>The Bridge On the River Kwai</em> (1957), <em>All the Young Men</em> (1960), <em>Guess Who's Coming to Dinner?</em> (1967), <em>Five Easy Pieces</em> (1970), <em>The Last Detail</em> (1974) and <em>The Big Chill</em> (1983).</p><p>A number of important films have been preserved under the Archive's cooperative preservation program with Columbia <span class="body">Pictures.</span></p><p><span class="body">To arrange onsite research viewing access, please contact the <strong><a href="education/research-archive">Archive Research and Study Center (ARSC)</a></strong>.<br /></span></p><h5><strong><a href="collections/collection-profiles"><br />&lt; Back to Collection Profiles<br /><br /></a></strong></h5>""",
          "videoEmbed" : null,
          "viewAllSectionLink" : [ ],
          "infoBlock" : [ ],
          "ftvaRelatedCollections" : [ ],
          "slug" : "columbia-pictures",
          "to" : "collections/columbia-pictures"
        }
      },
      {
        "_index" : "apps-dev-ftva-local-jendiamond-2024-11-08t20-42-43.258z",
        "_type" : "_doc",
        "_id" : "9-11-and-the-war-on-terror",
        "_score" : 2.179525,
        "_ignored" : [
          "richText.keyword",
          "imageCarousel.image.srcset.keyword"
        ],
        "_source" : {
          "id" : "3369422",
          "typeHandle" : "ftvaCollection",
          "sectionHandle" : "ftvaCollection",
          "imageCarousel" : [
            {
              "image" : [
                {
                  "id" : "3369421",
                  "src" : "https://static.library.ucla.edu/craftassetstest/FTVA/_fullscreen/911-new.gif",
                  "height" : 1811,
                  "width" : 2560,
                  "srcset" : "https://static.library.ucla.edu/craftassetstest/FTVA/_375xAUTO_crop_center-center_none/911-new.gif 375w, https://static.library.ucla.edu/craftassetstest/FTVA/_960xAUTO_crop_center-center_none/911-new.gif 960w, https://static.library.ucla.edu/craftassetstest/FTVA/_1280xAUTO_crop_center-center_none/911-new.gif 1280w, https://static.library.ucla.edu/craftassetstest/FTVA/_1920xAUTO_crop_center-center_none/911-new.gif 1920w, https://static.library.ucla.edu/craftassetstest/FTVA/_2560xAUTO_crop_center-center_none/911-new.gif 2560w",
                  "alt" : "ABC News",
                  "focalPoint" : [
                    0.5,
                    0.5
                  ]
                }
              ],
              "creditText" : null
            }
          ],
          "title" : "9/11 and the \"War on Terror\"",
          "sectionTitle" : null,
          "ftvaCollectionType" : [ ],
          "richText" : """<p>On September 11, 2001 at 8:45 a.m. Eastern Standard Time, hijacked American Airlines Flight 11 struck the north tower building of the World Trade Center (WTC) in lower Manhattan. Commercial television networks immediately covered unfolding events, broadcasting live as a second plane collided with the WTC south tower, and documenting two additional attacks by hijacked planes targeting the Pentagon and White House. In the days following September 11, local and national network television news divisions provided extended coverage of rescue and recovery operations at the collapsed WTC towers and the severely damaged Pentagon building. Profiles of those who had lost their lives in the attacks also featured prominently during the news coverage.</p><div>In response to the events of September 11, the United States government launched a military invasion of Afghanistan and initiated a global manhunt for al-Qaeda leader Osama Bin Laden and other prominent members of his international organization. Television news coverage of these actions was extensive.<p>The UCLA Film and Television Archive's News and Public Affairs Collection (NAPA) holds extensive television news coverage related to the events of September 11 and consequent 'War on Terror' -- through the end of 2003.</p><p>This material is available for viewing at UCLA by advance arrangement through the <strong><a href="http://www.cinema.ucla.edu/education/research-archive">Archive Research and Study Center</a></strong>.</p><p>Download a sample list of available titles and additional research resources at UCLA in <strong><a href="sites/default/files/ARSC_911_Study_Guide_New.pdf" target="_blank" rel="noreferrer noopener">PDF format</a></strong>.</p><p>For more information about the NAPA collection, please visit our <strong><a href="http://www.cinema.ucla.edu/education/NAPA">NAPA page</a></strong> or contact the <strong><a href="http://www.cinema.ucla.edu/education/research-archive">Archive Research and Study Center</a></strong> at 310-206-5388 or <strong><a href="mailto:arsc@cinema.ucla.edu">arsc@cinema.ucla.edu</a></strong>.</p></div>""",
          "videoEmbed" : null,
          "viewAllSectionLink" : [ ],
          "infoBlock" : [ ],
          "ftvaRelatedCollections" : [ ],
          "slug" : "9-11-and-the-war-on-terror",
          "to" : "collections/9-11-and-the-war-on-terror"
        }
      },
      {
        "_index" : "apps-dev-ftva-local-jendiamond-2024-11-08t20-42-43.258z",
        "_type" : "_doc",
        "_id" : "african-american-public-affairs-broadcasting",
        "_score" : 2.179525,
        "_ignored" : [
          "richText.keyword",
          "imageCarousel.image.srcset.keyword"
        ],
        "_source" : {
          "id" : "3369432",
          "typeHandle" : "ftvaCollection",
          "sectionHandle" : "ftvaCollection",
          "imageCarousel" : [
            {
              "image" : [
                {
                  "id" : "3369431",
                  "src" : "https://static.library.ucla.edu/craftassetstest/FTVA/_fullscreen/tony-brown.jpg",
                  "height" : 1811,
                  "width" : 2560,
                  "srcset" : "https://static.library.ucla.edu/craftassetstest/FTVA/_375xAUTO_crop_center-center_none/tony-brown.jpg 375w, https://static.library.ucla.edu/craftassetstest/FTVA/_960xAUTO_crop_center-center_none/tony-brown.jpg 960w, https://static.library.ucla.edu/craftassetstest/FTVA/_1280xAUTO_crop_center-center_none/tony-brown.jpg 1280w, https://static.library.ucla.edu/craftassetstest/FTVA/_1920xAUTO_crop_center-center_none/tony-brown.jpg 1920w, https://static.library.ucla.edu/craftassetstest/FTVA/_2560xAUTO_crop_center-center_none/tony-brown.jpg 2560w",
                  "alt" : "Tony Brown's Journal",
                  "focalPoint" : [
                    0.5,
                    0.5
                  ]
                }
              ],
              "creditText" : null
            }
          ],
          "title" : "AFRICAN AMERICAN PUBLIC AFFAIRS BROADCASTING",
          "sectionTitle" : null,
          "ftvaCollectionType" : [ ],
          "richText" : """<p>Two significant public affairs programs developed to address the gap in African-American participation in television broadcasting during the 1960s and 70s were <em>Black Journal</em>, (currently broadcasting as <em>Tony Brown's Journal</em>), and <em>America's Black Forum</em>. UCLA Film &amp; Television Archive's <strong><a href="http://www.cinema.ucla.edu/education/NAPA">News and Public Affairs Collection (NAPA)</a></strong> holds over 500 titles for each program from the following years: <em>Tony Brown's Journal</em> (1981 - 2003), <em>America's Black Forum</em> (1989 - 2003), covering such topics as allegations of discrimination in the U.S. military, President Clinton's relationship with the Congressional Black Caucus, playwright August Wilson and Malcolm X. </p><p>Additional notable topics covered in these programs include:</p><div>- Tribute to the Tuskegee Airmen</div><div>- Retrospective on the Black Panther movement of the 1960s</div><div>- Racial disparity in crime sentencing</div><div>- Reflections on Dr. Martin Luther King Jr.</div><p>This material is available for viewing at UCLA by advance arrangement through the <strong><a href="http://www.cinema.ucla.edu/education/research-archive">Archive Research and Study Center</a></strong>.</p><p>Download a sample list of available titles and additional research resources at UCLA in <strong><a href="sites/default/files/NAPAPublicAffairs_AfricanAmerican1.pdf" target="_blank" rel="noreferrer noopener">PDF format</a></strong>.</p><p>For more information about the NAPA collection, please visit our <strong><a href="http://www.cinema.ucla.edu/education/NAPA">NAPA page</a></strong> or contact the <strong><a href="http://www.cinema.ucla.edu/education/research-archive">Archive Research and Study Center</a></strong> at 310-206-5388 or <a href="mailto:arsc@cinema.ucla.edu">arsc@cinema.ucla.edu</a>.</p>""",
          "videoEmbed" : null,
          "viewAllSectionLink" : [ ],
          "infoBlock" : [ ],
          "ftvaRelatedCollections" : [ ],
          "slug" : "african-american-public-affairs-broadcasting",
          "to" : "collections/african-american-public-affairs-broadcasting"
        }
      },
      {
        "_index" : "apps-dev-ftva-local-jendiamond-2024-11-08t20-42-43.258z",
        "_type" : "_doc",
        "_id" : "outfest-ucla-legacy-project",
        "_score" : 2.179525,
        "_ignored" : [
          "richText.keyword"
        ],
        "_source" : {
          "id" : "3369589",
          "typeHandle" : "ftvaCollection",
          "sectionHandle" : "ftvaCollection",
          "imageCarousel" : [ ],
          "title" : "Outfest UCLA Legacy Project",
          "sectionTitle" : null,
          "ftvaCollectionType" : [ ],
          "richText" : """<p><img src="https://www.cinema.ucla.edu/sites/default/files/parisisburning_legacyproj.jpg" alt="" width="750" height="450" /></p><p><em>Paris is Burning</em> (1990)<br /><br /></p><p>In 2005, UCLA Film &amp; Television Archive partnered with <a href="http://www.outfest.org" target="_blank" rel="noreferrer noopener">Outfes</a><a href="http://www.outfest.org" target="_blank" rel="noreferrer noopener">t</a> (founded at UCLA in 1982) to create the <strong>Outfest UCLA Legacy Project for LGBTQ Moving Image Preservation</strong>. It is the largest publicly accessible collection of LGBTQ+ films in the world, a vital resource for students, faculty and researchers interested in LGBTQ+ moving images.<br /><br /></p><h3 class="sectioncolor">Collection</h3><p>With over 41,000 holdings in the collection, the Outfest UCLA Legacy Project has established itself as the leading archive for LGBTQ+ moving image media preservation. The first of its kind and landmark in its scope, the Legacy Project contains a diverse range of LGBTQ+ media, from rare titles (the Gay Girls Riding Club's <em>Spy on the Fly</em>, <em>The Roman Spring of Mrs. Stone </em>and <em>Always on Sunday</em>) to more well-known films (Jamie Babbit's <em>But I'm a Cheerleader</em>) and influential independent works (Sankofa Film and Video's <em>The Passion of Remembrance</em>). Material available in the Legacy Project includes submitted and accepted festival entries, features and shorts, activist and experimental works, television programs, public service announcements, commercials, music videos and electronic press kits that provide a unique perspective on issues concerning gay, lesbian, bisexual, transgender, intersex and gender variant identities and experiences.</p><p><strong><a href="https://drive.google.com/file/d/1eq4hvSzjqz13EtHZ3zpPToVktuss-q5U/view?usp=sharing" target="_blank" rel="noreferrer noopener">Download an informal list (PDF)</a> of holdings in the Legacy Project collection.</strong></p><p>To arrange research viewing of Legacy Project titles at UCLA, please contact the <a href="https://www.cinema.ucla.edu/education/archive-research-study-center-arsc">Archive Research and Study Center (ARSC)</a>.<br /><br /></p><p class="sectioncolor"><strong>In the Life</strong></p><p>More than 200 episodes and outtakes from the groundbreaking LGBTQ+ television series <em>In the Life</em> (1992-2012) are available for streaming on the Archive's website, alongside contextualizing essays, oral histories and research resources. Explore the <a href="https://www.cinema.ucla.edu/collections/inthelife"><em>In </em></a><a href="https://www.cinema.ucla.edu/collections/inthelife"><em>the </em></a><a href="https://www.cinema.ucla.edu/collections/inthelife"><em>Life</em> project</a>.</p><p class="sectioncolor"><strong>Legacy Project Collection Sample Areas</strong></p><p>Highlights include the ONE National Gay &amp; Lesbian Archives Collection, the GLAAD Trans and Intersex Media Collection, the Q Network Collection, oral history interviews conducted by media scholar Alexandra Juhasz and home movies by Pat Rocco. <a href="collections/legacy-project-sample-collection-areas">Learn more</a>.</p><p class="sectioncolor"><strong>LGBTQ+ Resources in the Archive's General Collection</strong></p><p>UCLA Film &amp; Television Archive has extensive holdings relevant to LGBTQ studies, including motion pictures, television productions, news broadcasts and public affairs programs. <a href="collections/general-collection-lgbt-resources">Learn more</a>.<strong><a href="collections/general-collection-lgbt-resources"><br /><br /></a></strong></p><p><strong><img src="https://www.cinema.ucla.edu/sites/default/files/QAH_LegacyProj2.jpeg" alt="" width="750" height="450" /></strong></p><p><em>Queens at Heart</em> (1967) before and after restoration</p><p><img src="https://www.cinema.ucla.edu/sites/default/files/watermelon-woman-legacy.jpg" alt="" width="750" height="450" /></p><p><em>The Watermelon Woman</em> (1996)</p><h3 class="sectioncolor">Restorations</h3><p>Because the components of many notable LGBTQ+ titles are degraded, altered or missing, the Legacy Project is working to raise funds to restore these films to their initial release forms. The UCLA Film &amp; Television Archive has restored a number of films for the Legacy Project, including <em>Paris is Burning</em>, <em><a href="https://www.cinema.ucla.edu/events/2017/02/04/desert-hearts">Desert Hearts</a></em>, <em>Parting Glances, <a href="https://www.cinema.ucla.edu/events/2019/02/17/gay-usa" target="_blank" rel="noreferrer noopener">Gay USA</a>, <a href="https://www.cinema.ucla.edu/events/2009-04-24/word-out-stories-some-our-lives-1977" target="_blank" rel="noreferrer noopener">Word is Out</a>, Choosing Children, <a href="events/2011-03-06/highlighting-outfest-legacy-project-three-films-0">Queens at Heart</a>, Common Threads: Stories from the Quilt,</em> <a href="events/2011-03-11/tribute-tom-chomont">films by Tom Chomont</a><em>,</em> <em>The 1st Christopher Street West Parade Footage, </em>and arguably the earliest surviving full-length film that features a gay protagonist,<em> <a href="https://www.cinema.ucla.edu/events/2013-03-09/anders-als-die-andern-different-others">Different From the Others</a>. </em>Learn more about the unique history behind <em>Different From the Others</em> on our <a href="http://www.cinema.ucla.edu/blogs/archive-blog/2012/10/17/different-others%C2%A01919-sneak-peek%C2%A0">blog</a>.</p><h3 class="sectioncolor">Screenings and Events</h3><p>UCLA Film &amp; Television Archive hosts the <a href="events/legacy-project-screening-series">Outfest UCLA Legacy Project Screening Series</a>, a showcase of international LGBTQ+ works and conversations with filmmakers at the Billy Wilder Theater. A selection of post-screening discussions are available on the Archive's <a href="https://www.youtube.com/playlist?list=PLVTStOGUY_UfuxyNIWmbQtoG3lcWGTSiB" target="_blank" rel="noreferrer noopener">YouTube channel</a>.</p><p>In 2006, the Archive Research and Study Center (ARSC) co-sponsored a conference entitled <em><a href="http://www.cinema.ucla.edu/sites/default/files/out_of_the_closet.pdf">Out of the Closet, Into the Vaults</a></em>. Panel discussions between filmmakers and archivists addressed potential strategies to insure LGBTQ+ cinema is preserved for future generations.</p><h3 class="sectioncolor">Research Access</h3><p>To learn more about the Legacy Project collection holdings or arrange onsite research viewing at UCLA, please contact the <a href="https://www.cinema.ucla.edu/education/archive-research-study-center-arsc">Archive Research and Study Center (ARSC)</a>.</p><p>A selection of collection holdings are available on the Archive's <a href="https://www.youtube.com/playlist?list=PLVTStOGUY_UfuxyNIWmbQtoG3lcWGTSiB" target="_blank" rel="noreferrer noopener">YouTube channel</a>.</p><p> </p><p><strong>Former Archive Director Jan-Christopher Horak, Motion Picture Archivist Todd Wiener, and Outfest Board member Leslie Belzberg discuss<br /><em>Different From the Others</em> (1919), restored as part of the Outfest UCLA Legacy Project.</strong></p><p><iframe src="https://www.youtube.com/embed/T3DKSJ_7uv0?rel=0" width="660" height="380" frameborder="0"></iframe></p><p><strong><br /><strong>An <em>In the Life</em> interview with actors <strong>Richard Ganoung, John Bolger, Steve Buscemi and Kathy Kinney on <em>P</em></strong><em>arting Glances</em> (1986),<br />restored as part of the Outfest UCLA Legacy Project.</strong><br /></strong></p><p><iframe src="https://www.youtube.com/embed/f_yvP0Jkhpc?rel=0" width="660" height="380" frameborder="0"></iframe></p><p><strong> <br />The short film <em>Behind Every Good Man</em> (c. 1967) portrays an African-American trans woman in mid-1960s Los Angeles.<br />Restored as part of the Outfest UCLA Legacy Project with funding from the National Film Preservation Foundation. <br /></strong></p><p><iframe src="https://archive.org/embed/UCLABehindEveryGoodMan" width="660" height="450" frameborder="0"></iframe></p><p><strong><br />Three women have a conversation about being lesbian in the short film <em>Lesbians</em> (1986),<br /></strong><strong>which was digitally preserved by UCLA Film &amp; Televsion Archive in conjunction with Outfest UCLA Legacy Project.</strong></p><p><iframe src="https://www.youtube.com/embed/3vevGe-SwOo" width="660" height="415" frameborder="0"></iframe></p><p><br /><strong>Artist Norman Yonemoto recorded this 1988 footage of the historic NAMES Project AIDS Memorial Quilt and gay rights activism<br />in Washington, D.C. and Los Angeles.</strong></p><p><iframe src="https://www.youtube.com/embed/UxwbvS9B5WU" width="660" height="400" frameborder="0"></iframe></p><p><br /><strong>This short pseudo-documentary offers a rare look at trans life and drag ball culture in mid-1960s New York.<br /></strong></p><p><iframe title="YouTube video player" src="https://www.youtube.com/embed/X__VKNw0XiI" width="660" height="415" frameborder="0"></iframe></p><p><br /><strong>Discover more from the collection on the Archive's <a href="https://youtube.com/playlist?list=PLVTStOGUY_UfuxyNIWmbQtoG3lcWGTSiB" target="_blank" rel="noreferrer noopener">YouTube channel</a>.</strong></p><p> </p><h5><strong><a href="https://www.cinema.ucla.edu/collections/collection-profiles">&lt; Back to Motion Picture Collection</a></strong></h5><h5><a href="https://www.cinema.ucla.edu/collections/television-collection">&lt; Back to Television Collection</a></h5><p> </p>""",
          "videoEmbed" : null,
          "viewAllSectionLink" : [ ],
          "infoBlock" : [ ],
          "ftvaRelatedCollections" : [ ],
          "slug" : "outfest-ucla-legacy-project",
          "to" : "collections/outfest-ucla-legacy-project"
        }
      },
      {
        "_index" : "apps-dev-ftva-local-jendiamond-2024-11-08t20-42-43.258z",
        "_type" : "_doc",
        "_id" : "latin-american-institute-film-and-media-collection",
        "_score" : 2.179525,
        "_ignored" : [
          "richText.keyword",
          "imageCarousel.image.srcset.keyword"
        ],
        "_source" : {
          "id" : "3369558",
          "typeHandle" : "ftvaCollection",
          "sectionHandle" : "ftvaCollection",
          "imageCarousel" : [
            {
              "image" : [
                {
                  "id" : "3369557",
                  "src" : "https://static.library.ucla.edu/craftassetstest/FTVA/_fullscreen/juliette.jpg",
                  "height" : 1811,
                  "width" : 2560,
                  "srcset" : "https://static.library.ucla.edu/craftassetstest/FTVA/_375xAUTO_crop_center-center_none/juliette.jpg 375w, https://static.library.ucla.edu/craftassetstest/FTVA/_960xAUTO_crop_center-center_none/juliette.jpg 960w, https://static.library.ucla.edu/craftassetstest/FTVA/_1280xAUTO_crop_center-center_none/juliette.jpg 1280w, https://static.library.ucla.edu/craftassetstest/FTVA/_1920xAUTO_crop_center-center_none/juliette.jpg 1920w, https://static.library.ucla.edu/craftassetstest/FTVA/_2560xAUTO_crop_center-center_none/juliette.jpg 2560w",
                  "alt" : "Quien Diablos Es Juliette? [Who the Hell Is Juliette?, 1997]",
                  "focalPoint" : [
                    0.5,
                    0.5
                  ]
                }
              ],
              "creditText" : null
            }
          ],
          "title" : "Latin American Institute Film and Media Collection",
          "sectionTitle" : null,
          "ftvaCollectionType" : [ ],
          "richText" : """<p>The UCLA Film &amp; Television Archive holds the UCLA Latin American Institute Film and Media Collection of over 300 DVDs. These films and television programs include a wide selection of Latin American titles, including Spanish and Portuguese language telenovelas, documentaries, and feature films. These holdings span from the 1950s to contemporary television series and provide a unique opportunity to survey a history of representations of Latin America.</p><p>Download an informal listing of holdings in the Latin American Institute Film and Media Collection in <strong><a href="sites/default/files/LAI_FATA_COLLECTION.pdf" target="_blank" rel="noreferrer noopener">PDF format</a></strong>.</p><p>To browse the catalog records for select Latin American Institute Film and Media Collection titles:</p><p>1. Begin an <a href="https://search.library.ucla.edu/discovery/search?vid=01UCS_LAL:UCLA&amp;lang=en&amp;mode=advanced" target="_blank" rel="noreferrer noopener">Advanced Search</a> in the UC Library Search catalog</p><p>2. Select "UCLA Film &amp; Television Archive"</p><p>3. Change "Any field" to "Special Collection/Archive"</p><p>4. Enter "LAI" in the search term field<br /><br /></p><p>To arrange onsite research viewing access, please contact the <strong><a href="http://www.cinema.ucla.edu/education/research-archive">Archive Research and Study Center (ARSC)</a></strong>.</p><p>To learn more about <a href="http://www.international.ucla.edu/lai/" target="_blank" rel="noreferrer noopener"><strong>UCLA's Latin American Institute</strong></a> and related resources, please visit their <strong><a href="http://www.international.ucla.edu/lai/" target="_blank" rel="noreferrer noopener">website</a></strong>.</p><h5><strong><a href="collections/collection-profiles"><br />&lt; Back to Motion Picture Collection<br /></a></strong></h5><h5><a href="https://www.cinema.ucla.edu/collections/television-collection">&lt; Back to Television Collection</a></h5><p> </p>""",
          "videoEmbed" : null,
          "viewAllSectionLink" : [ ],
          "infoBlock" : [ ],
          "ftvaRelatedCollections" : [ ],
          "slug" : "latin-american-institute-film-and-media-collection",
          "to" : "collections/latin-american-institute-film-and-media-collection"
        }
      }
    ]
  }
}

```