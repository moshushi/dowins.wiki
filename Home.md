# Proposed JSON format for the data

    {
        "date": "DEFINE-DATE-FORMAT",
        "url": "https://www.instagram.com/p/BPSRWn3Abpe/",
        "img": "path/to/image.jpg",
        "text": "post text",
        "likes": 28,
        "comments": [
            {
                "date": "DEFINE-DATE-FORMAT",
                "author": "Author Nickname",
                "comment": "comment text"
            },
            {
                "date": "DEFINE-DATE-FORMAT",
                "author": "Author Nickname",
                "comment": "comment text"
            },
            ...
        ],
    }