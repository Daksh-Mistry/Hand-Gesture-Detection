# Hand-Gesture-Detection

Hand Geststure to Text/Audio Translation 
I made main.py what starts webcam
how we will devide project into phases so it becomes easy to follow and progress. 

<hr>

# Phase 1

### Gole: Now sines our webcam is working, We want data about data out of it so we can Proceed and make desision and create logic for it

I dig up a bit and learned about existence of few libraries and major two that we should furter look into are as below 

- **MediaPipe**   

    this is library from google which give raw info about pic, it detects something called *landmarks* in image and gives info about it, we need to learn and dig up into it to get our raw data  

    <img src="Images/image.png" alt="Alt text" width="800">
    <img src="Images/image2.png" alt="Alt text" width="300" height="300">
    <img src="Images/image3.png" alt="Alt text" height="300"> ***landmarks***  
    

- **A git hub Project**

    - *https://github.com/emnikhil/Sign-Language-To-Text-Conversion*
    
    - This is ready made project in github that i found, it is way too detailed and we can take insperations from it, let me ilabrate:
    <br>
         - In this project someone created custom CNN model which takes video feed and give A single TxT as output
    <br>
        - There are some uniqule defined hand signes and each one of them returns single charater, like forming O with hand will propt **O** buy using we can write ***but our project differs from it cause we will be using orginal language insted of pre defined signs thet we mention.***  


I'll keep Updating this file and tell the progress we made till now, and if Anyone else adds a portion in this file pls make a sign or something so we can diffrenciate our actions and catch upto progress