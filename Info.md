# Project 1

# Make an model that sees sign language and interprets it into words/audio and visa versa.

Features

- Hand Movement to text
- will have an button by pressing that it will produce audio of that text
- 

How?

An OpenCV loop will run constantly and access camera, both left and right hand will make two sprite lists in which simple texts like “Right[time] = pointing towards face / showing 5 finger etc.. will be written” same with left, those array data will go to API which will tell what person wants to say, it will always wait for 10s where no hand movement is happening only then array's will be send to API for processing

## Data About Sign language

- **Handshape** — the configuration of the hands
- **Orientation** — the direction the palms face
- **Location (Place of Articulation)** — where the sign is made in signing space
- **Movement** — how the hands move
- **Non-manual Expression** — facial expressions and body movements

## File structure

- Main File
    - Main loop that will Use Image processing to get data
    - Save Data
    - Use predictor to give Dissection
- Image Processing and data extraction
    - It will take image as Input and return some processes data to work on
- Data
    - will contain liner data of current Image Processing and keep it in json/csv format
    - Data on which Prediction Module is trained
- Prediction Module
    - A Model that will take Data and time as input and return text as output