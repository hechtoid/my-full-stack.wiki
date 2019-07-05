```javascript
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