# Obi downloads

Obi (帯) is a Japanese story reader I built, with levels from N5 to N1, and this is where you can download it for **Windows** and **Android**.

The source code is in a private repository. This repo only holds the installers and this page.

![Reading on a phone: tap a word, open the sentence, open one word inside it](docs/reading.gif)

Tap a word and its meaning, reading and romaji open under it. Select a sentence and the whole meaning opens, with every word in it still tappable.

![The shelf](docs/books.png)

## Download

Version 0.4.0, with 70 books:

| | Download | SHA-256 |
|---|---|---|
| **Windows** 10 or 11, 64-bit | [Obi-Setup-0.4.0.exe](../../releases/download/v0.4.0/Obi-Setup-0.4.0.exe) (112 MB) | `5ae1d7c6…e7fe3f` |
| **Android** 7 or newer | [Obi-Android-0.4.0.apk](../../releases/download/v0.4.0/Obi-Android-0.4.0.apk) (9.4 MB) | `cbc8138a…a00fa8` |

Both hold the whole library and work with no internet connection. There is no account, and your words and places stay on your device.

### Windows

Run the installer. It installs for your Windows user and adds Obi to the Start menu and the desktop.

The installer isn't signed with a paid code-signing certificate, so SmartScreen may say "Windows protected your PC". Choose **More info**, then **Run anyway**.

### Android

Download the APK on your phone and open it. Android asks once whether your browser or file manager may install apps; allow it. Play Protect may say it doesn't recognise the app, because it isn't from the Play Store.

### Updating and listening

A newer version installs over the old one and keeps saved words, reviews, places and settings. To carry them to another device, open **Words**, then **Move to another device**, and paste the code there.

The Listen button uses a Japanese voice from your device and stays hidden when there is none. On Windows, add Japanese under Settings, Time & language, Speech. On Android, search the settings for text-to-speech and download the Japanese voice.

## A closer look

![A sentence opened on a laptop](docs/sentence-desktop.png)

![A real book in the app: its author, its level and its chapters](docs/book-page.png)

![The Windows app with a sentence open](docs/windows-app.png)

![The Android app: the shelf, a sentence opened by press and hold, and dark mode](docs/android-app.png)

| Vertical text | Phone, dark |
| --- | --- |
| ![Vertical text](docs/vertical.png) | ![Dark theme on a phone](docs/phone-dark.png) |

- **Word card:** meaning in that sentence, reading, romaji, level, dictionary form, how the form is built, and its kanji with their levels.
- **Sentence card:** translation, tappable words and short grammar notes. Drag across the text, press and hold on a phone, or tap the coloured mark that ends each sentence.
- **Reading aids:** furigana for every kanji, from a level you choose upwards, or for names only. Romaji under words, spaces between words, the book's hardest words underlined, text size, vertical text.
- **Review:** saved words come back after 1, 2, 4, 8, 16 and 30 days, inside the sentence where you met them. The list can be copied into a sheet or Anki.
- **Shelf:** filter by level and kind of story, or search by title, reading, story or chapter.

## What is inside

70 books, 421 chapters, 15,855 sentences, about 398,000 characters: 37 written for this reader and 33 real Japanese books from [Aozora Bunko](https://www.aozora.gr.jp/).

<details>
<summary><b>The 37 books written for this reader</b></summary>

| Level | Book | Kind | Chapters | |
| --- | --- | --- | --- | --- |
| N5 | **あさっての新聞**<br>The Day After Tomorrow's Newspaper | Thriller | 6 | An original light thriller. A tiny shop behind the station sells tomorrow's news a day too early. |
| N5 | **ペン一本から**<br>It Began with One Pen | Comedy | 6 | An original comedy, after the old tale of the straw millionaire. Risa has one red pen and says yes to everybody. Nine days later she has a house. |
| N5 | **七階のボタン**<br>The Button for the Seventh Floor | Horror, Drama | 6 | An original ghost story. A night cleaner works her way down a building with six floors. One night the lift has seven buttons. |
| N5 | **白い部屋と四つのドア**<br>A White Room with Four Doors | Mystery, Thriller | 6 | An original puzzle story. You wake up in a white room with four doors, one hour and a note. The puzzles are fair, and you can solve them before the page does. |
| N5 | **冷蔵庫の中の町**<br>The Town in the Fridge | Fantasy, Comedy | 6 | An original story. Kai opens the fridge at two in the morning. Behind the milk there is a street, a mayor who is an egg, and a town that is afraid of a big hand. |
| N5 | **月のコーヒー**<br>Coffee on the Moon | Science fiction, Drama | 6 | An original story. A café on the moon with one table and two chairs. One customer comes each day, and a day there is a month long. |
| N5 | **おじいさんのカメラ**<br>Grandfather's Camera | Fantasy, Drama | 6 | An original story. There were twelve photographs left in the old camera. She took them last week. The town in them is fifty years old. |
| N5 | **お父さんの七日間**<br>Dad's Seven Days | Comedy | 6 | An original story. Mum is away for a week. A girl of nine keeps the diary, and Dad gets marks out of a hundred. |
| N5 | **交番の長い夜**<br>One Long Night at the Police Box | Comedy, Mystery | 6 | An original story. A young policeman's first night alone. Five people come in before morning, and every one of them has lost something. |
| N5 | **海の下の三日間**<br>Three Days Under the Sea | Folk tale, Fantasy | 6 | Retold from the old Japanese tale of Urashima Taro, with a new ending. A fisherman helps a turtle and spends three days under the sea. Then he asks to go home. |
| N5 to N4 | **趙雲の長い一日**<br>Zhao Yun's Long Day | History, Adventure | 8 | Retold from Romance of the Three Kingdoms, the 14th-century classic. Romance of the Three Kingdoms: one long day in the year 208. One rider, one baby and five thousand enemies, as told by the horse. |
| N5 to N4 | **月の裏の四十八分**<br>Forty-Eight Minutes behind the Moon | History, Adventure | 8 | A true story, retold from Michael Collins's flight in July 1969. Two men walked on the moon. The third went round it alone, with a notebook, a cold-water problem and hot coffee. |
| N5 to N4 | **猫が探偵です**<br>The Detective Is a Cat | Mystery, Comedy | 8 | An original set of small mysteries. Five O'Clock lives in a clock shop and solves everything that happens in his street. The hard part is telling anybody. |
| N4 | **毎晩、パンが一つない**<br>Every Night, One Loaf Is Missing | Mystery | 5 | An original little mystery. A student works at a small bakery. Every night one loaf disappears, and a white flower is left in its place. |
| N4 | **石から生まれたサル**<br>The Monkey Born from Stone | Adventure, Folk tale | 6 | Retold from Journey to the West, 16th century. A monkey hatches from a rock, learns to ride clouds and picks a fight with all of heaven. |
| N4 | **冥王星の郵便局**<br>The Post Office on Pluto | Science fiction, Drama | 7 | An original story. A letter from the Earth takes nine years. One day an envelope arrives that says only: to somebody on Pluto. |
| N4 | **雪女**<br>The Snow Woman | Folk tale, Horror | 7 | Retold from the old tale that Lafcadio Hearn wrote down in 1904, told here by the Snow Woman herself. She breathed on the old man and he died. She looked at the young one and could not do it. This is her side of the story. |
| N4 | **おそい男**<br>The Man Who Came Late | History, Drama | 7 | An original story about the duel of 1612. The boatman who rowed Miyamoto Musashi to the island tells the story every night, for a drink. Every night it is a little different. |
| N4 | **新人は九十歳**<br>The New Hire Is Ninety | Comedy, Drama | 7 | An original story. A software company hires by test only, and the best score belongs to a woman of ninety who learned to program on paper cards. |
| N4 | **夜のバスは海へ行く**<br>The Night Bus Goes to the Sea | Drama, Mystery | 7 | An original story. Two strangers on the last night bus to the sea. At each of the five stops they may ask one question, and the answer has to be true. |
| N4 | **うちのロボットが家を出ました**<br>Our Robot Has Left Home | Science fiction, Comedy | 7 | An original story. The family robot has gone, and it has left a note: please look for me. So for the first time in two years a whole family goes out together. |
| N4 | **二階の音、一階の手紙**<br>Noise Upstairs, Letters Downstairs | Comedy, Drama | 6 | An original story in letters. A new neighbour, one piano, and the same wrong note every evening. The whole story is told in the letters that two people push under each other's doors. |
| N4 | **雨の日のどろぼう**<br>The Thief Who Only Works in the Rain | Comedy, Mystery | 7 | An original story. He steals only on rainy nights, and only the things that people cannot throw away. Then a small girl asks him to steal an hour. |
| N4 to N3 | **三国の風 二**<br>Wind of the Three Kingdoms, Book Two | History | 11 | Retold from Romance of the Three Kingdoms, the 14th-century classic. Romance of the Three Kingdoms, from the borrowed province to the White Emperor's city. Liu Bei wins a country of his own and loses the two men he wanted to share it with. |
| N4 to N3 | **砂の海をわたる**<br>Across the Sea of Sand | History, Adventure | 10 | Retold from the old Chinese biography of Xuanzang and his own book of 646. In 629 a monk walked out of China by night, against the emperor's orders, to read the first Buddhist books in India. He came back seventeen years later. This is what he left out of his own book. |
| N4 to N3 | **アショーカ、戦いの後で**<br>Ashoka, After the War | History, Drama | 9 | An original story about the stone edicts of King Ashoka. A king wins a war and is ashamed of it. A stonecutter from the losing side is told to carve his words, and finds out which ones may not be carved here. |
| N4 to N3 | **九回の裏**<br>Bottom of the Ninth | Drama, Comedy | 9 | An original story. A school with nine players has not scored a run all year, and this is its last inning. One chapter for each batter. |
| N3 | **注文の多い料理店**<br>The Restaurant of Many Orders | Horror, Comedy | 6 | Retold from the story by Miyazawa Kenji, 1924. Two hungry gentlemen find a restaurant in the mountains. It has a great many doors, and something to ask at every one. |
| N3 | **三国の風**<br>Wind of the Three Kingdoms | History | 13 | Retold from Romance of the Three Kingdoms, the 14th-century classic. Romance of the Three Kingdoms, from the peach garden to the burning river. A sandal seller, a giant on the run and a very loud butcher swear to die on the same day. |
| N3 | **最後の駅の次で、忘れ物係になりました**<br>One Stop After the Last, I Became the Lost-Property Clerk | Fantasy, Drama | 10 | An original web-novel serial. Haru sleeps past the last station and wakes where lost things go: umbrellas, voices, a whole Tuesday. One box has his own name on it. |
| N3 | **地下四十階の食堂**<br>The Diner on the Fortieth Floor Down | Fantasy, Comedy | 7 | An original web-novel comedy. Fired from the hero's party at the bottom of a dungeon, a cook does what he knows and opens for business. |
| N3 to N2 | **三国の風 三**<br>Wind of the Three Kingdoms, Book Three | History | 12 | Retold from Romance of the Three Kingdoms, the 14th-century classic. Romance of the Three Kingdoms, from the southern jungle to the last river. Zhuge Liang carries a dead friend's promise north, and across the valley sits the one man who understands him. |
| N3 to N2 | **黒い船が来た日**<br>The Day the Black Ships Came | History, Drama | 10 | An original novel about real people and events, 1853 to 1862. Uraga, 1853. Four ships that breathe smoke have come into the bay, and between them and Japan stands one interpreter with a single sentence of English. |
| N3 to N2 | **象と雪の山**<br>Elephants and the Snow Mountains | History, Adventure | 9 | An original novel after the ancient histories, 218 to 217 BC. Hannibal is taking thirty-seven elephants over the Alps to surprise Rome. Hanno is fourteen, and he looks after the one that is afraid of water. |
| N2 | **小さな星に触れた日**<br>The Day We Touched an Asteroid | Science fiction, Drama | 7 | An original mission-control drama. A probe is about to land on a world with no level ground, four hundred million kilometres from anyone who could help. |
| N1 | **滅びゆく王国の書記官**<br>Scribe to a Dying Kingdom | Fantasy, Drama | 7 | An original fantasy, told as a court record. The sea is taking the kingdom village by village, and the court scribe has orders to write that nothing has happened. |
| N1 | **虎になった詩人**<br>The Poet Who Became a Tiger | Folk tale, Fantasy | 7 | Retold from the Tang-dynasty tale 人虎伝, with a new ending. A missing poet speaks to his old friend out of the tall grass, and will not let him look. |

</details>

<details>
<summary><b>The 33 real books</b></summary>

| Level | Book | Kind | Chapters | |
| --- | --- | --- | --- | --- |
| N4 to N3 | **ごん狐**<br>Gon the Fox | Folk tale, Drama | 6 | Niimi Nankichi, 1932. A lonely little fox steals an eel, regrets it, and tries to make up for it in secret. |
| N3 to N2 | **手袋を買いに**<br>Buying Mittens | Folk tale | 2 | Niimi Nankichi, 1943. On the first snowy night a mother fox changes one paw into a human hand and sends her child to the hat shop alone. |
| N4 to N3 | **飴だま ほか十一話**<br>The Sweet and Eleven More Small Tales | Folk tale | 12 | Niimi Nankichi, about 1935. Twelve tiny stories: a samurai and a sweet, two frogs who quarrel over colours, last year's tree, a crab who opens a barber shop. |
| N2 to N1 | **蜘蛛の糸**<br>The Spider's Thread | Folk tale, Fantasy | 3 | Akutagawa Ryunosuke, 1918. A robber in hell is offered one thin thread that leads up to paradise. |
| N2 to N1 | **杜子春**<br>Toshishun | Fantasy, Folk tale | 6 | Akutagawa Ryunosuke, 1920. A young man who has wasted two fortunes asks an old wizard to make him one too. He only has to stay silent, whatever happens. |
| N2 to N1 | **羅生門**<br>Rashomon | Horror, History | 2 | Akutagawa Ryunosuke, 1915. A servant with nowhere to go shelters under a ruined gate in Kyoto, and hears someone moving among the dead upstairs. |
| N3 to N2 | **藪の中**<br>In a Grove | Mystery, History | 7 | Akutagawa Ryunosuke, 1922. A samurai lies dead in a bamboo grove. Seven people tell what happened, and no two stories agree. The source of the film Rashomon. |
| N3 to N2 | **英雄の器**<br>The Makings of a Hero | History | 1 | Akutagawa Ryunosuke, 1918. The night after Xiang Yu falls, the victors argue whether a man who loses can still be a hero. |
| N2 to N1 | **アグニの神**<br>The God Agni | Mystery, Fantasy | 3 | Akutagawa Ryunosuke, 1921. In a dark house in Shanghai a kidnapped girl plans to fool the witch who keeps her. |
| N4 to N3 | **注文の多い料理店**<br>The Restaurant of Many Orders, the original | Horror, Comedy | 2 | Miyazawa Kenji, 1924. Two hungry hunters find a fine restaurant deep in the mountains. Every door has one more request for the guests. This is Miyazawa Kenji's own text. |
| N4 to N3 | **よだかの星**<br>The Nighthawk Star | Fantasy, Drama | 2 | Miyazawa Kenji, written about 1921. An ugly bird whom nobody likes decides to fly to the stars. |
| N3 to N2 | **オツベルと象**<br>Otsubel and the Elephant | Fantasy, Comedy | 4 | Miyazawa Kenji, 1926. A clever, greedy farmer talks a white elephant into working for him. The elephant has friends. |
| N4 to N3 | **どんぐりと山猫**<br>The Acorns and the Wildcat | Fantasy, Comedy | 3 | Miyazawa Kenji, 1924. A badly spelled postcard invites Ichiro to a trial in the woods: three hundred acorns cannot agree who is the greatest. |
| N1 | **山月記**<br>Moon over the Mountain | Fantasy, Drama | 2 | Nakajima Atsushi, 1942. A proud poet disappears. A year later an old friend meets a man-eating tiger that speaks with his voice. |
| N1 | **名人伝**<br>The Master | Comedy, Fantasy | 2 | Nakajima Atsushi, 1942. A man who wants to be the best archer in the world begins by learning not to blink. |
| N3 to N2 | **夢十夜**<br>Ten Nights of Dreams | Fantasy, Horror | 10 | Natsume Soseki, 1908. "I had this dream." Ten short, strange nights: a hundred years' wait by a grave, a blind child on one's back, a ship that never stops. |
| N2 to N1 | **二銭銅貨**<br>The Two-Sen Copper Coin | Mystery | 8 | Edogawa Ranpo, 1923. Two poor students find a hollow coin with a code inside. The story that began Japanese detective fiction. |
| N2 to N1 | **人間椅子**<br>The Human Chair | Horror, Thriller | 6 | Edogawa Ranpo, 1925. A famous writer opens a letter from a stranger, a chair maker who has something to confess. |
| N2 to N1 | **お文の魂**<br>Inspector Hanshichi: The Ghost of Ofumi | Mystery, History | 8 | Okamoto Kido, 1917. Every night a woman dripping with water stands by the bed. The first case of the Sherlock Holmes of old Edo. |
| N1 | **形**<br>The Armour | History | 1 | Kikuchi Kan, 1920. A famous warrior lends his scarlet armour to a young man for one day. Two pages, and an ending nobody forgets. |
| N2 to N1 | **檸檬**<br>Lemon | Drama | 2 | Kajii Motojiro, 1925. A sick, broke young man buys one lemon, and leaves it in a bookshop like a bomb. |
| N3 to N2 | **きのこ会議**<br>The Mushroom Meeting and Ten More Odd Tales | Comedy, Fantasy | 11 | Yumeno Kyusaku, 1922 to 1929. Mushrooms hold a meeting, a pen quarrels with the ink, a flea with a mosquito. And one egg that is not for children. |
| N3 to N2 | **赤いろうそくと人魚**<br>The Red Candles and the Mermaid | Fantasy, Drama | 5 | Ogawa Mimei, 1921. A mermaid leaves her baby with an old couple by the northern sea, trusting that people are kind. |
| N4 to N3 | **あなうさピーターのはなし**<br>The Tale of Peter Rabbit | Adventure, Comedy | 1 | Beatrix Potter, 1902, in Japanese 2009, translated by Okubo Yu. Peter is told not to go into Mr McGregor's garden. Written all in kana. |
| N3 | **赤毛連盟**<br>Sherlock Holmes: The Red-Headed League | Mystery, Comedy | 10 | Arthur Conan Doyle, 1891, in Japanese 1999, translated by Okubo Yu. A pawnbroker is paid well to copy out an encyclopedia, only because his hair is red. Then the job vanishes, and Holmes laughs, and stops laughing. |
| N2 to N1 | **ボヘミアの醜聞**<br>Sherlock Holmes: A Scandal in Bohemia | Mystery | 7 | Arthur Conan Doyle, 1891, in Japanese 1998, translated by Okubo Yu. A masked king wants one photograph back from Irene Adler, the woman who is a match for Holmes. |
| N4 to N3 | **セロ弾きのゴーシュ**<br>Gauche the Cellist | Fantasy, Comedy | 5 | Miyazawa Kenji, 1934. The worst player in the orchestra has ten days until the concert. Every night an animal knocks at his door and asks for music. |
| N2 to N1 | **一房の葡萄**<br>A Bunch of Grapes | Drama | 3 | Arishima Takeo, 1920. A shy boy steals two tubes of paint from a classmate. What his teacher does then, he never forgets. |
| N2 to N1 | **高瀬舟**<br>The Boat on the River Takase | History, Drama | 4 | Mori Ogai, 1916. A man sentenced for killing his brother sits in the boat to exile, and looks happy. The officer who guards him asks why. |
| N2 to N1 | **鼻**<br>The Nose | Comedy | 2 | Akutagawa Ryunosuke, 1916. A priest with a nose as long as a sausage would do anything to make it shorter. The story that made Akutagawa famous. |
| N3 | **野ばら**<br>Wild Roses | Drama | 1 | Ogawa Mimei, about 1920. An old soldier and a young one guard the same border from two sides and play chess every day. Then their countries go to war. |
| N3 | **金の輪**<br>The Golden Hoop | Fantasy | 2 | Ogawa Mimei, 1919. A boy who has been ill for a long time sees another boy running by with two golden hoops. A very short story with a quiet, sad end. |
| N2 to N1 | **桜の樹の下には**<br>Under the Cherry Trees | Horror | 1 | Kajii Motojiro, 1928. "There are corpses buried under the cherry trees!" Two pages with one of the most famous first lines in Japanese. |

</details>

A book written for this reader uses words up to its level and no harder, apart from names and a few words that the app marks. Books marked with two levels start near the easier one and end near the harder one. Real books are printed as their authors wrote them, so expect new words.

## Good to know

- The stories, translations and notes were written with AI and checked against the dictionary. No native speaker has read them yet. In the real books the Japanese is the author's own; the English and the notes were written with AI.
- The JLPT has published no official word list since 2010, so the levels come from community lists.
- To the best of my knowledge, the real books here are out of copyright or openly licensed in Japan and in the United States. Each book's page in the app names its author, its source and why it is free. If you live elsewhere, check the rules of your country.
- Found a problem? Open an [issue](../../issues).

## Credits

- **Meanings and readings:** [JMdict](https://www.edrdg.org/wiki/index.php/JMdict-EDICT_Dictionary_Project) and [KANJIDIC](https://www.edrdg.org/wiki/index.php/KANJIDIC_Project), property of the [Electronic Dictionary Research and Development Group](https://www.edrdg.org/), used in conformance with the Group's [licence](https://www.edrdg.org/edrdg/licence.html). The word and kanji entries in the app are adapted from them and shared under [CC BY-SA 4.0](https://creativecommons.org/licenses/by-sa/4.0/).
- **Word levels:** [Jonathan Waller's JLPT resources](https://www.tanos.co.uk/jlpt/) (CC BY), through [yomitan-jlpt-vocab](https://github.com/stephenmk/yomitan-jlpt-vocab) and [open-anki-jlpt-decks](https://github.com/jamsinclair/open-anki-jlpt-decks) (MIT).
- **Kanji levels:** [kanji-data](https://github.com/davidluzgouveia/kanji-data) (MIT), with eight gaps filled by hand.
- **Real books:** texts from [Aozora Bunko](https://www.aozora.gr.jp/). The Tale of Peter Rabbit, The Red-Headed League and A Scandal in Bohemia are Japanese translations by Okubo Yu (大久保ゆう), [CC BY 2.1 JP](https://creativecommons.org/licenses/by/2.1/jp/), cut into sentences here, with English and word meanings added.
- **Word splitting:** [SudachiPy](https://github.com/WorksApplications/SudachiPy) (Apache 2.0).
- **Fonts:** Shippori Mincho, Zen Kaku Gothic New, Zen Antique, Yuji Boku, Mochiy Pop One (SIL OFL 1.1).
- **Apps:** built with [Electron](https://www.electronjs.org/) and [Capacitor](https://capacitorjs.com/) (MIT).

The licence texts are in [LICENCES.txt](LICENCES.txt), and inside the app.

Not connected with the Japan Foundation or JEES, who run the JLPT.
