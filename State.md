```javascript

presentable_state

{
    entities: {​​
        artists: {
​​​            1: {​​​​
                id: 1
                artist_name: "Pink Floyd"
                about: "trippy"
                ​​​​artist_image: "pinkfloyd.jpg"
                date_formed: 1965
            }
            2: {
​​​​                id: 2
                ​​​​artist_name: "Flaming Lips"
                artist_image: "flaminglips.jpg"
​​​​                ​​​}
            3: { id: 3, artist_name: "Vitamin String Quartet", artist_image: "vsq.jpg" }
            ​​​4: { id: 4, artist_name: "Easy Star All-Stars", artist_image: "easystar.jpg" }
        }
        songs: {
        ​​​    1: {        ​​​​
                id: 1
                title: "Speak to Me"
                album_name: "Dark Side of the Moon"
            2: { id: 2, title: "Breathe", album_name: "Dark Side of the Moon" }
            3: { id: 3, title: "On The Run", album_name: "Dark Side of the Moon" }
            4: { id: 4, title: "Time", album_name: "Dark Side of the Moon" }
            5: { id: 5, title: "The Great Gig In The Sky", album_name: "Dark Side of the Moon" }
            6: { id: 6, title: "Money", album_name: "Dark Side of the Moon" }
            7: { id: 7, title: "Us And Them", album_name: "Dark Side of the Moon" }
            8: { id: 8, title: "Any Colour You Like", album_name: "Dark Side of the Moon" }
            9: { id: 9, title: "Brain Damage", album_name: "Dark Side of the Moon" }
           10: { id: 10, title: "Eclipse", album_name: "Dark Side of the Moon" }
            ​​​}
        }
​    }
    errors: {
        session: []
​​​    }
​
    session: {​​
        currentUser: 1
    }
}


~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~


theoretical_state

{
    entities: {
        artists: {
            1: {
                id: 1,
                name: Pink Floyd,
                dateFormed: 1965,
                imageURL: the_prism.jpg,
                recordedSongs: [5,6,7]
            }
            2: {
                id: 2,
                name: The Beatles,
                dateFormed: 1960,
                imageURL: shaggy_boys.gif,
                recordedSongs: [1,2,3]
            }
            3: {
                id: 3,
                name: Bob the Dylan,
                dateFormed: 1941,
                imageURL: blonde.blonde,
                recordedSongs: [4]
            }
        }
        songs: {
            1: {
                id: 1,
                name: Hold your Ham,
                artistId: 2,
                albumArt: British.food
            }
            2: { 
                id: 2,
                name: Scrambled Eggs,
                artistdId: 2,
                albumArt: SadPaul.png
            }
            3: {
                id: 3,
                name: Halp,
                artistId: 2,
                albumArt: iNeed.somebody
            }
            4: {
                id: 4,
                name: Norwegian Wood,
                artistId: 3,
                albumArt: 4ᵗʰtime.around
            }
            5: {
                id: 5, 
                name: Dark Side of the Moon,
                artistId: 1,
                albumArt: Emerald.city
            }
            6: {
                id: 6, 
                name: Dark Side of the Moon,
                artistId: 1,
                albumArt: yourLittleDog.2
            }
            7: {
                id: 7, 
                name: Dark Side of the Moon,
                artistId: 1,
                albumArt: manBehindthe.curtain
            }
        }
        purchases: {
            1: {
                id: 1,
                song_id: 7
            }
            2: {
                id: 2,
                song_id: 3
            }
        }
        follows: {
            1: {
                id: 1,
                artistId: 3
            }
        }
    }
    session: {
        currentUser: randomSecure,
        artist: false
    }
    ui: {
        loading: always
    }
    errors: {
        none: :yet
    }
}
```